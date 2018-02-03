# Introduction

what's dead lock.
It is a common concept. "Deadlock describes a situation where two or more threads are blocked forever, waiting for each other." [Ref 1] 

Here, I hope to tell
1. how to avoid deadlock - put the first for impatient reader
1. how to identify dead lock
1. how to explain the dead lock from jstack


# how to avoid deadlock
1. be clear on deadlock mechnism
2. be aware the locks sequence if there are multi-locks in your own code. Lock A/B/C, and unlock C/B/A. 
3. be clear on the thread-model. Since maybe you don't lock the object by your own code, but there are still dead lock. e.g. below section: 'another real example of dead lock - my dead lock on matching engine with vert.x TCP'

# how to identify dead lock

1. from jvisualvm, it will alert if there is any deadlock. 
2. from jstack output(by jstack cmd, or visualvm), it will provide deadlock at the tailing part
e.g.
```
Found one Java-level deadlock:
=============================
"Thread-1":
  waiting to lock monitor 0x000000001c1d8d88 (object 0x000000076c89c080, a thread.Deadlock$Friend),
  which is held by "Thread-0"
"Thread-0":
  waiting to lock monitor 0x000000001c1db828 (object 0x000000076c89c0c8, a thread.Deadlock$Friend),
  which is held by "Thread-1"

Java stack information for the threads listed above:
===================================================
"Thread-1":
	at thread.Deadlock$Friend.bowBack(Deadlock.java:21)
	- waiting to lock <0x000000076c89c080> (a thread.Deadlock$Friend)
	at thread.Deadlock$Friend.bow(Deadlock.java:18)
	- locked <0x000000076c89c0c8> (a thread.Deadlock$Friend)
	at thread.Deadlock$2.run(Deadlock.java:40)
	at java.lang.Thread.run(Thread.java:745)
"Thread-0":
	at thread.Deadlock$Friend.bowBack(Deadlock.java:21)
	- waiting to lock <0x000000076c89c0c8> (a thread.Deadlock$Friend)
	at thread.Deadlock$Friend.bow(Deadlock.java:18)
	- locked <0x000000076c89c080> (a thread.Deadlock$Friend)
	at thread.Deadlock$1.run(Deadlock.java:36)
	at java.lang.Thread.run(Thread.java:745)

Found 1 deadlock.
```
The source code is from [Ref 1]. 

# how to explain the deadlock from the jstack output
You can see the dead lock as shown above. It is straight forard.
- Each thread a lock one of the two objects are locked (Thread-0 : locked <0x000000076c89c080> (a thread.Deadlock$Friend), Thread-1: locked <0x000000076c89c0c8> (a thread.Deadlock$Friend)).
- Each thread hope to access the other object(waiting to lock <0x...>). They have to wait.
- Since no thread will give up the current object, the wait will be forever(dead-lock)

From MAT, you can find the two thread.Deadlock$Friend objects are marked as 'Busy Monitor'. That does NOT mean dead lock, but
"Busy Monitor: Everything that has called wait() or notify() or that is synchronized. For example, by calling synchronized(Object) or by entering a synchronized method. Static method means class, non-static method means object."
http://help.eclipse.org/oxygen/index.jsp?topic=%2Forg.eclipse.mat.ui.help%2Fconcepts%2Fgcroots.html&resultof=%22Busy%20Monitor%22%20%22busy%22%20%22monitor%22%20

# another real example of dead lock - my dead lock on matching engine with vert.x TCP
```
final RecordParser parser = RecordParser.newDelimited("\n", messageBuffer -> {
	
	nextSocket = selectNextSocket(messageBuffer);
	
	//here is problem. You are holding the lock of the receiving socket
	//your are also going to lock the nextSocket
	nextSocket.send(some_data);
	
	//expected way. the vertx will coordinate the thread to avoid thread lock
	//_vertx.runOnContext((v)->{ nextSocket.send(some_data); }
	
});

sockets.forEach(socket ->{

	socket.handler(buffer -> {
		parser.handle(buffer);
	});
});
```
for the full source code, see https://github.com/baoyingwang/OrderBook/blob/260f4f353660e27cf51edeefc2d4dc2028d3072f/src/main/java/baoying/orderbook/testtool/vertx/VertxClientRoundBatch.java

here is the deadlock jstack output 
```
Found one Java-level deadlock:
=============================
"pool-2-thread-1":
  waiting to lock monitor 0x0000000056b49ae8 (object 0x00000000f2b972f8, a io.vertx.core.net.impl.NetSocketImpl),
  which is held by "vert.x-eventloop-thread-0"
"vert.x-eventloop-thread-0":
  waiting to lock monitor 0x000000005352c5e8 (object 0x00000000f2b81838, a io.vertx.core.net.impl.NetSocketImpl),
  which is held by "vert.x-eventloop-thread-1"
"vert.x-eventloop-thread-1":
  waiting to lock monitor 0x0000000056b49ae8 (object 0x00000000f2b972f8, a io.vertx.core.net.impl.NetSocketImpl),
  which is held by "vert.x-eventloop-thread-0"

Java stack information for the threads listed above:
===================================================
"pool-2-thread-1":
	at io.vertx.core.net.impl.ConnectionBase.writeToChannel(ConnectionBase.java:109)
	- waiting to lock <0x00000000f2b972f8> (a io.vertx.core.net.impl.NetSocketImpl)
	at io.vertx.core.net.impl.ConnectionBase.writeToChannel(ConnectionBase.java:127)
	at io.vertx.core.net.impl.NetSocketImpl.write(NetSocketImpl.java:396)
	at io.vertx.core.net.impl.NetSocketImpl.write(NetSocketImpl.java:140)
	at baoying.orderbook.testtool.vertx.VertxClientRoundBatch.sendNextOrder(VertxClientRoundBatch.java:208)
	at baoying.orderbook.testtool.vertx.VertxClientRoundBatch.lambda$execute$6(VertxClientRoundBatch.java:177)
	at baoying.orderbook.testtool.vertx.VertxClientRoundBatch$$Lambda$49/223693919.run(Unknown Source)
	at java.util.concurrent.Executors$RunnableAdapter.call(Executors.java:511)
	at java.util.concurrent.FutureTask.runAndReset(FutureTask.java:308)
	at java.util.concurrent.ScheduledThreadPoolExecutor$ScheduledFutureTask.access$301(ScheduledThreadPoolExecutor.java:180)
	at java.util.concurrent.ScheduledThreadPoolExecutor$ScheduledFutureTask.run(ScheduledThreadPoolExecutor.java:294)
	at java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1142)
	at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:617)
	at java.lang.Thread.run(Thread.java:745)
"vert.x-eventloop-thread-0":
	at io.vertx.core.net.impl.ConnectionBase.writeToChannel(ConnectionBase.java:109)
	- waiting to lock <0x00000000f2b81838> (a io.vertx.core.net.impl.NetSocketImpl)
	at io.vertx.core.net.impl.ConnectionBase.writeToChannel(ConnectionBase.java:127)
	at io.vertx.core.net.impl.NetSocketImpl.write(NetSocketImpl.java:396)
	at io.vertx.core.net.impl.NetSocketImpl.write(NetSocketImpl.java:140)
	at baoying.orderbook.testtool.vertx.VertxClientRoundBatch.sendNextOrder(VertxClientRoundBatch.java:208)
	at baoying.orderbook.testtool.vertx.VertxClientRoundBatch.lambda$null$2(VertxClientRoundBatch.java:135)
	at baoying.orderbook.testtool.vertx.VertxClientRoundBatch$$Lambda$38/2095064787.handle(Unknown Source)
	at io.vertx.core.parsetools.impl.RecordParserImpl.parseDelimited(RecordParserImpl.java:191)
	at io.vertx.core.parsetools.impl.RecordParserImpl.handleParsing(RecordParserImpl.java:165)
	at io.vertx.core.parsetools.impl.RecordParserImpl.handle(RecordParserImpl.java:224)
	at baoying.orderbook.testtool.vertx.VertxClientRoundBatch.lambda$null$3(VertxClientRoundBatch.java:148)
	at baoying.orderbook.testtool.vertx.VertxClientRoundBatch$$Lambda$39/272678513.handle(Unknown Source)
	at io.vertx.core.net.impl.NetSocketImpl$DataMessageHandler.handle(NetSocketImpl.java:389)
	at io.vertx.core.net.impl.NetSocketImpl.handleMessageReceived(NetSocketImpl.java:356)
	- locked <0x00000000f2b972f8> (a io.vertx.core.net.impl.NetSocketImpl)
	at io.vertx.core.net.impl.NetClientImpl$1.handleMessage(NetClientImpl.java:247)
	at io.vertx.core.net.impl.NetClientImpl$1.handleMessage(NetClientImpl.java:244)
	at io.vertx.core.net.impl.VertxHandler.lambda$channelRead$1(VertxHandler.java:150)
	at io.vertx.core.net.impl.VertxHandler$$Lambda$48/1445600043.run(Unknown Source)
	at io.vertx.core.impl.ContextImpl.lambda$wrapTask$2(ContextImpl.java:342)
	at io.vertx.core.impl.ContextImpl$$Lambda$32/424731199.run(Unknown Source)
	at io.vertx.core.impl.ContextImpl.executeFromIO(ContextImpl.java:200)
	at io.vertx.core.net.impl.VertxHandler.channelRead(VertxHandler.java:148)
	at io.netty.channel.AbstractChannelHandlerContext.invokeChannelRead(AbstractChannelHandlerContext.java:362)
	at io.netty.channel.AbstractChannelHandlerContext.invokeChannelRead(AbstractChannelHandlerContext.java:348)
	at io.netty.channel.AbstractChannelHandlerContext.fireChannelRead(AbstractChannelHandlerContext.java:340)
	at io.netty.channel.DefaultChannelPipeline$HeadContext.channelRead(DefaultChannelPipeline.java:1359)
	at io.netty.channel.AbstractChannelHandlerContext.invokeChannelRead(AbstractChannelHandlerContext.java:362)
	at io.netty.channel.AbstractChannelHandlerContext.invokeChannelRead(AbstractChannelHandlerContext.java:348)
	at io.netty.channel.DefaultChannelPipeline.fireChannelRead(DefaultChannelPipeline.java:935)
	at io.netty.channel.nio.AbstractNioByteChannel$NioByteUnsafe.read(AbstractNioByteChannel.java:134)
	at io.netty.channel.nio.NioEventLoop.processSelectedKey(NioEventLoop.java:645)
	at io.netty.channel.nio.NioEventLoop.processSelectedKeysOptimized(NioEventLoop.java:580)
	at io.netty.channel.nio.NioEventLoop.processSelectedKeys(NioEventLoop.java:497)
	at io.netty.channel.nio.NioEventLoop.run(NioEventLoop.java:459)
	at io.netty.util.concurrent.SingleThreadEventExecutor$5.run(SingleThreadEventExecutor.java:858)
	at java.lang.Thread.run(Thread.java:745)
"vert.x-eventloop-thread-1":
	at io.vertx.core.net.impl.ConnectionBase.writeToChannel(ConnectionBase.java:109)
	- waiting to lock <0x00000000f2b972f8> (a io.vertx.core.net.impl.NetSocketImpl)
	at io.vertx.core.net.impl.ConnectionBase.writeToChannel(ConnectionBase.java:127)
	at io.vertx.core.net.impl.NetSocketImpl.write(NetSocketImpl.java:396)
	at io.vertx.core.net.impl.NetSocketImpl.write(NetSocketImpl.java:140)
	at baoying.orderbook.testtool.vertx.VertxClientRoundBatch.sendNextOrder(VertxClientRoundBatch.java:208)
	at baoying.orderbook.testtool.vertx.VertxClientRoundBatch.lambda$null$2(VertxClientRoundBatch.java:135)
	at baoying.orderbook.testtool.vertx.VertxClientRoundBatch$$Lambda$38/2095064787.handle(Unknown Source)
	at io.vertx.core.parsetools.impl.RecordParserImpl.parseDelimited(RecordParserImpl.java:191)
	at io.vertx.core.parsetools.impl.RecordParserImpl.handleParsing(RecordParserImpl.java:165)
	at io.vertx.core.parsetools.impl.RecordParserImpl.handle(RecordParserImpl.java:224)
	at baoying.orderbook.testtool.vertx.VertxClientRoundBatch.lambda$null$3(VertxClientRoundBatch.java:148)
	at baoying.orderbook.testtool.vertx.VertxClientRoundBatch$$Lambda$39/272678513.handle(Unknown Source)
	at io.vertx.core.net.impl.NetSocketImpl$DataMessageHandler.handle(NetSocketImpl.java:389)
	at io.vertx.core.net.impl.NetSocketImpl.handleMessageReceived(NetSocketImpl.java:356)
	- locked <0x00000000f2b81838> (a io.vertx.core.net.impl.NetSocketImpl)
	at io.vertx.core.net.impl.NetClientImpl$1.handleMessage(NetClientImpl.java:247)
	at io.vertx.core.net.impl.NetClientImpl$1.handleMessage(NetClientImpl.java:244)
	at io.vertx.core.net.impl.VertxHandler.lambda$channelRead$1(VertxHandler.java:150)
	at io.vertx.core.net.impl.VertxHandler$$Lambda$48/1445600043.run(Unknown Source)
	at io.vertx.core.impl.ContextImpl.lambda$wrapTask$2(ContextImpl.java:342)
	at io.vertx.core.impl.ContextImpl$$Lambda$32/424731199.run(Unknown Source)
	at io.vertx.core.impl.ContextImpl.executeFromIO(ContextImpl.java:200)
	at io.vertx.core.net.impl.VertxHandler.channelRead(VertxHandler.java:148)
	at io.netty.channel.AbstractChannelHandlerContext.invokeChannelRead(AbstractChannelHandlerContext.java:362)
	at io.netty.channel.AbstractChannelHandlerContext.invokeChannelRead(AbstractChannelHandlerContext.java:348)
	at io.netty.channel.AbstractChannelHandlerContext.fireChannelRead(AbstractChannelHandlerContext.java:340)
	at io.netty.channel.DefaultChannelPipeline$HeadContext.channelRead(DefaultChannelPipeline.java:1359)
	at io.netty.channel.AbstractChannelHandlerContext.invokeChannelRead(AbstractChannelHandlerContext.java:362)
	at io.netty.channel.AbstractChannelHandlerContext.invokeChannelRead(AbstractChannelHandlerContext.java:348)
	at io.netty.channel.DefaultChannelPipeline.fireChannelRead(DefaultChannelPipeline.java:935)
	at io.netty.channel.nio.AbstractNioByteChannel$NioByteUnsafe.read(AbstractNioByteChannel.java:134)
	at io.netty.channel.nio.NioEventLoop.processSelectedKey(NioEventLoop.java:645)
	at io.netty.channel.nio.NioEventLoop.processSelectedKeysOptimized(NioEventLoop.java:580)
	at io.netty.channel.nio.NioEventLoop.processSelectedKeys(NioEventLoop.java:497)
	at io.netty.channel.nio.NioEventLoop.run(NioEventLoop.java:459)
	at io.netty.util.concurrent.SingleThreadEventExecutor$5.run(SingleThreadEventExecutor.java:858)
	at java.lang.Thread.run(Thread.java:745)

Found 1 deadlock.

```

# TODO
I cannot find the address e.g. 0x000000076c89c0c8, 0x000000076c89c080; or 0x000000001c1d8d88, 0x000000001c1db828 from heap dump. WHY? MAT support find object by address. I tried short address, too, e.g.0x76c89c0c8


# Reference

[Ref 1] https://docs.oracle.com/javase/tutorial/essential/concurrency/deadlock.html