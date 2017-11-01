# Introduction
In this article, I introduce my performance tuning practice with the jvisualvm. It is also mentioned in of the [01_Java进程高CPU使用调查方法简介]. 

It is not complex, but it is very useful in most of the cases. I hope it will give you a brief  idea on how similar issue will be resovled normally.  

# What's the problem
We have a java application. It took about 80 milliseconds to process a message(based on our test). This app will communicate with an external server. The 80ms does not include the time of the exernal server.
note: the 80 milliseconds is got by randomly check several log lines. It is not measured by any script. So, it is not an exact value. But it is helpful/even critical for me to know about the roughly performance of this app. 
* note: the latency of the message processing = latency internally + latency externally. we study the latency internally in this article.
* note: I already had some basic idea on the overall workflow, because I am familiar on the whole system. It is very important. 
* note: my colleague has analyzed the logs, explained me on both internal processing tie, and external processing time. Please listen to others. They will help you. Don't dive into a problem. Look around, and talk around. You will get surprise.

Based on my experience/understanding, message processing should be fast. It should NOT take so long(80ms). I expect just 3~5ms normally, and even less.
* note: you have to give some basic idea on what is expected normally. it will guide to where to go next
* note: the more you did ,the more experience you have

So, I decide to do cpu performance analysis on it.

# How I begin
I know that jvisualvm support to sample jvm applications, and get how many cpu time used by each method.
note: jvisualvm support two ways: sampling and profling. I use sampling normally, although it is not as accurate as profling. Sampling will periodically(each 50ms?) sample the application, and track and calc relate cpu usage. It is good enough normally. Profling is a little heavy, and maybe itself will consume more resource.
* note: HPROF also support cpu profiling(and heap profling). But it is not as convenient as jvisualvm. JVisualvm is prefered if possible.http://docs.oracle.com/javase/7/docs/technotes/samples/hprof.html
* note: jvisualvm also support memory profiling.


I use a script to send messages to the application.
* note: the script is prepared specificly for this test. It support to execute some message in specific rate. 
* note: i prepared this script quickly(3hours?), because I have some basic libray at hand(BaoyingUtil). E.g. a framework(just a class) to invoke method at specific rate, a SocketReader thread which support customized tag as separator.
* note: 3 hours - i try to understand how the app works, debug the scripts, setup app  with the help of QA.
* note: communication is important. QA helped me much on setup the env. You are a tech guy. But you are in a team. You could progress quickly by ask help from others. They will be happy to help you. They will be much happy to help you, if you helped them before.
* note: a script will always be very useful for performance test. It will help you do thing automatically.

I use jvisualvm to get a snapshot of cpu sampling. It is straight forward to find who is using cpu. Of coz, it need some basic analysis. But normally, you could easily spot the problem.
note: record timestamp always in your script

I find below highlighted parts with the 52.394 seconds
1. wait 26.6 seconds - black boxs - I highly suspect it has problem since wait means wasting time, and did a quick check below.
2. log4j - 9.7 seconds - yellow - i will introduce this one most of below parts
3. socket read - 14.796 seconds - blue - not easy to change this one, since all time is on BufferedReader.read. Skip it.

![cpu_practice_jvisualvm.log4j_1st.png](https://github.com/baoyingwang/JVM_TroubleShooting/wiki/images/cpu_practice_jvisualvm.log4j_1st.png)


1. wait 26.6 seconds - black boxs - I highly suspect it has problem since wait means wasting time, and did a quick check below.
* note: wait should be taken care always. You should be clear why waiting, and whether possible performance bottleneck
here, any tool will not help you, but read source code. So, I did.

I checked the app code. It is waiting, because of a a-sync invokation. It will wake up, once it is notified after the async is back. That means here should be ok. The time here means the external latency. 
But DON'T STOP ANALYSIS DIRECTLY. I calculated 1)how many messages are processed during this period. 2) avg latency of the external app. I multiply #1 and #2, the result is almost same with the time here. If you cannot understand, read it again.
![cpu_practice_jvisualvm.log4j_2nd.png](https://github.com/baoyingwang/JVM_TroubleShooting/wiki/images/cpu_practice_jvisualvm.log4j_2nd.png)

2. log4j - 9.7 seconds - yellow - i will introduce this one most of below parts
When I found this time, it is definitely probem. Log should not take so much time. So, I dig in.
As we can see, all time is on flush(). Why so many time on flush? Several possible reason 1) the buffer is full because of big message 2) enforced flush on each log

* the buffer is full because of big message 
I checked related log file, and found the message is very small. And as I know, the log4j default buffersize is 8096. It will flush after many messages.
So, I believe it is not the problem of big message.
note: I have the experience to study log4j buffer with many detail including how OS IO works on buffer/flush, and did sharing. So, I can quickly identify the root cause. That is an enhancement on another application. Your previous experience/summary will help you.

* enforced flush on each log
I suspect it is because of the flush on the application standard output/console. This app will startup a windows console.
I am almost sure it is the problem. So, I try to remove std out on log4j.
note: I suspect the sdtout, because I read a book<understanding computer system, ..> 2 years ago, which mentioned that the standard C IO library/stream will flush each line for console output. So, I suspect, it is related with this issue. You should try to read the good books about OS, and understand related topics. It will help you later.

Then, I removed the stdout from log4j configuration, and test again.
The perfomrance improve 15% overall. We could calculate it roughly from above screenshot (9.7 / 52 ) = 20%
Get another jvisulvm,  I cannot see the Category.info line anymore. I suspect it is too fast, and the sampler cannot catch it at all!!
* note: GUESS work sometime helps. If you know about what's sampler, you could give reasonable guess.



# Finally
1. Try your best.
2. Open your mind.
* note: during this investigation, my another collegue has provided many suggestions on the performance improvement, e.g. network, workflow change, async processing, etc. It is very important. You have to consider the problem overall. 
* note: jumping into the detail should NOT be the first step, unless it is just a quick check. 
3. Keep in mind that you are here to resolve the problem, rather than verify your expertise on any aspect. It is good to improve your expertise during resolve problem. It is win-win.


