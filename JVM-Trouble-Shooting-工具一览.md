# 开始之前

生产环境中，请确保设定一下JVM参数。其将极大有利于问题调查与恢复
Always dump heap on OOM (https://github.com/baoyingwang/JVM_TroubleShooting/wiki/JVM-Options-Suggestions)
Always print GC activities (https://github.com/baoyingwang/JVM_TroubleShooting/wiki/JVM-Options-Suggestions)

# 工具一览 - 不停服务排查

## visualvm - 如果你打开了相关端口的话，可以远程链接

该工具visualvm + MAT + jstack是我最常用三个之一。 它的功能及其强大。我一般用visualvm
* 查看内存使用情况（开发测试环境）。安装了vsiual gc插件，各内存区域情况一目了然。
* 查看cpu使用情况。通过Sampler-CPU, 实时查看各个线程，各个方法在sampling期间都是用了多少cpu。简直是performance调优的利器。
* 查看memory使用情况。通过Sampler-Memory, 实时查看各个线程，各个方法在sampling期间都是分配了多少内存。


JVM启动时，如果加了这样的参数，就可以不停机使用visualvm直接连接查看内存，cpu，线程等
-Dcom.sun.management.jmxremote.port=3333  -Dcom.sun.management.jmxremote.ssl=false  -Dcom.sun.management.jmxremote.authenticate=false

如果你有多个网卡，还需要指定监听的IP -Djava.rmi.server.hostname=YOUR_IP YOUR_APP

## 各种jvm自带的命令，如jmap，jstack,jstat等

jstack是非常实用/常用的命令。获取当前jvm的线程调用情况。
jstack pid
我们经常使用它与ps命令结合起来调查那个线程使用的cpu更多一些（参考：https://github.com/baoyingwang/JVM_TroubleShooting/wiki/CPU---01_Java%E8%BF%9B%E7%A8%8B%E9%AB%98CPU%E4%BD%BF%E7%94%A8%E8%B0%83%E6%9F%A5%E6%96%B9%E6%B3%95%E7%AE%80%E4%BB%8B）

对于jmap与jstat， 一般来说，由于我们已经打开了GC activite，其信息已经非常丰富。所以，其他获取gc等活动的命令的重要性，不是那么大。
* jmap -heap pid 查看overview 
* jstat -gc pid 查看gc
更多查看官方文档

## 操作系统自带的命令，如top, ps等

* top可以查看操作系统负载,按照使资源(cpu, memory)使用情况给进程配徐。 TODO : 给出系统负载的那个解释
the top, and uptime will show the load in the past 1, 5, 15 minutes
Normally, each cpu core should be <3 load.
note: the load means the average process number in execution queue. A process is in execution queue, if it is not waiting IO, and it is not terminted(not waiting to be terminated), and not in wait API system call.

* ps 通过组合各种参数，查看进程，或者内部线程(light weight process)的内部情况. TODO : 给出常用参数列表
* pmap 这个命令可以查看进程(任何linux进程，不只jvm）的内存地址分配。有一些深入的内存问题，可能需要查看这个。TODO : 给出java NMT的分析与pmap的关系。
* TODO 其他命令

# 工具一览 - 线下排查

## MAT - 强大的heap解析工具，直接给出线程溢出报告。而且可以方便的查看heap中各个变量的值！同时支持查看线程信息。绝对是居家必备。
## Java 8 NMT 查看jvm native memory的利器。不过，我暂时还没有在实际问题中使用过这个工具。只是作为学习使用过，参考：
Java内存之本地内存分析神器： NMT 和 pmap http://blog.csdn.net/jicahoo/article/details/50933469
## 线上排查的工具，可以作为平时开发测试时随手使用的工具，如visualvm等

