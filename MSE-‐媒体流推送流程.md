在 MSE（Media Source Extensions）的链路中，数据的流动经历了从网络（Fetch）到 JavaScript 堆内存（ArrayBuffer），再到浏览器内核堆内存（SourceBuffer）的过程。
整体流程图：
<img width="1408" height="768" alt="data_push_final" src="https://github.com/user-attachments/assets/4ee3fe62-6db7-4b0a-bdff-321a8cb722fc" />


##  数据获取过程 (Fetch Phase)
 JS 发起请求： 开发者使用 fetch() 或 XMLHttpRequest 请求媒体切片（如 .m4s 或 .webm）。
 数据流转： 响应以 ReadableStream 形式返回，JS 调用 response.arrayBuffer() 将其转换为二进制对象。
 初次申请： 此时，V8 引擎会在 JS Heap 中申请一块内存来存放这个 ArrayBuffer，并最终会申请一段Backing Store的内存存放音视频数据。

## 数据传递与存储 (JS to C++ Phase)
 appendBuffer() 调用： 当 JS 调用此方法时，数据通过 Mojo IPC（跨进程通信）从渲染进程的 JS 引擎传递到 Chromium 的媒体模块。
 当你调用Source Buffer 中的appendBuffer(data) 时，Chromium 内核会创建一个 C++ 引用 指向那个 Backing Store。
### 当你调用 appendBuffer(data) 时：

数据就在那里： data 参数是一个 v8::ArrayBuffer 对象，它内部持有的就是 BackingStore 的指针。

所有权共享： 为了让 C++ 层的 SourceBuffer 能够处理这些数据，Chromium 会把这个 BackingStore 封装成一个 blink::DOMArrayBuffer。

避免拷贝： SourceBuffer 逻辑不会把整个 ArrayBuffer 复制一份（这在 1GB RAM 设备上太奢侈了），它直接拿着 Backing Store 的地址，告诉解封装器（Demuxer）：“你去这个内存地址读吧”。

 二次申请： 这是一个关键点！ChunkDemuxer 通常会复制一份数据到 C++ 堆内存中（使用 base::AlignedAlloc），用于流式解析。这意味着短时间内，内存中可能存在两份相同的数据拷贝。

3 内存申请与解析 (Memory Allocation Phase)
  解析器工作： StreamParser（如 MP4 解析器）扫描字节流，提取出视频帧。
  StreamParserBuffer 创建： 每一个提取出的帧都会调用 StreamParserBuffer::CopyFrom。
  申请位置： 系统堆内存（Heap）。这里申请的是Decoder Buffer Queue.
  底层player需要数据的时候，会去decoder buffer中读取数据。

4 内存水位控制 (Memory Limit)
  Quota 检查： SourceBufferStream 会持续监控已占用的内存总和。
  GC 触发： 当占用达到 GetDemuxerStreamVideoMemoryLimit 定义的水位线时，系统不再盲目申请，而是先释放（Free）掉时间戳较早的旧 Buffer，腾出空间给新数据。

  及时释放： 确认 appendBuffer 完成后，尽快手动将 JS 侧的 ArrayBuffer 设为 null 或超出作用域，触发 JS GC。