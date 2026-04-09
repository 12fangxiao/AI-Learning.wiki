在 MSE（Media Source Extensions）的链路中，数据的流动经历了从网络（Fetch）到 JavaScript 堆内存（ArrayBuffer），再到浏览器内核堆内存（SourceBuffer）的过程。

# 数据获取过程 (Fetch Phase)
## JS 发起请求： 开发者使用 fetch() 或 XMLHttpRequest 请求媒体切片（如 .m4s 或 .webm）。
## 数据流转： 响应以 ReadableStream 形式返回，JS 调用 response.arrayBuffer() 将其转换为二进制对象。
## 初次申请： 此时，V8 引擎会在 JS Heap 中申请一块内存来存放这个 ArrayBuffer。

# 数据传递与存储 (JS to C++ Phase)
## appendBuffer() 调用： 当 JS 调用此方法时，数据通过 Mojo IPC（跨进程通信）从渲染进程的 JS 引擎传递到 Chromium 的媒体模块。
## ChunkDemuxer 接收： C++ 层的 ChunkDemuxer 接收到这些字节。

## 二次申请： 这是一个关键点！ChunkDemuxer 通常会复制一份数据到 C++ 堆内存中（使用 base::AlignedAlloc），用于流式解析。这意味着短时间内，内存中可能存在两份相同的数据拷贝。

# 内存申请与解析 (Memory Allocation Phase)
## 解析器工作： StreamParser（如 MP4 解析器）扫描字节流，提取出视频帧。
## StreamParserBuffer 创建： 每一个提取出的帧都会调用 StreamParserBuffer::CopyFrom。
## 申请位置： 系统堆内存（Heap）。
实现： 调用 base::AlignedAlloc，通常按 32 字节对齐，以满足硬件解码器或 SIMD 指令的要求。
队列存储： 申请好的 Buffer 被推入 SourceBufferStream 的 tracks_ 队列中。

# 内存水位控制 (Memory Limit)
## Quota 检查： SourceBufferStream 会持续监控已占用的内存总和。
## GC 触发： 当占用达到 GetDemuxerStreamVideoMemoryLimit 定义的水位线时，系统不再盲目申请，而是先释放（Free）掉时间戳较早的旧 Buffer，腾出空间给新数据。


## 及时释放： 确认 appendBuffer 完成后，尽快手动将 JS 侧的 ArrayBuffer 设为 null 或超出作用域，触发 JS GC。