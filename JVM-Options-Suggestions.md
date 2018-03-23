
# Recommendations

## Setup GC strategy
* For CMS -XX:+UseParNewGC -XX:+UseConcMarkSweepGC 
* For G1  -XX:+UseG1GC

I will suggest CMS with java 8, (and maybe java 9).
If G1 is upgraded/proved better than CMS, we can switch to G1(with higher java 10?)

## Recommended JVM Options - set min/max heap

-Xms2048m -Xmx2048m

* note: to reduce the time of memory allocation, it is recommended to set same Xms(min) value with Xmx(max) value.
* note: for 32bit jvm, don't put to too big(I suggest it be less than 2048m for 32bit jvm), since we have to leave some memory for native memory, where threads will reside.

## Recommended JVM Options - record GC activities

-XX:+PrintGC -XX:+PrintGCDateStamps -XX:+PrintGCDetails -XX:+PrintGCTimeStamps -Xloggc:Your_GC$(date '+%Y/%m/%d %H:%M:%S').txt

refer: https://docs.oracle.com/javase/8/docs/technotes/tools/unix/java.html

note: rolling gc logs
* java 7  -XX:+UseGCLogFileRotation  -XX:NumberOfGClogFiles=1 -XX:GCLogFileSize=1024K 
see http://www.oracle.com/technetwork/java/javase/tech/vmoptions-jsp-140102.html
* java 8/9 : does not support the rotation anymore!!! see: https://www.azul.com/jdk-9-pitfalls-for-the-unwary/ So, I added the start time as part of GC output file name, to mitigate this problem.


## Recommended JVM Options - heap dump and exit on OOM
-XX:+HeapDumpOnOutOfMemoryError -XX:+ExitOnOutOfMemoryError 

note: the ExitOnOutOfMemoryError requires 1.8_92 or above
note: I have tested that the heap are generated before exit
note: -XX:HeapDumpPath=java_memory.dump.hprof you can specify the heap path, rather than default start path 


## Recommended JVM Options - print stopped time for tuning
-XX:+PrintGCApplicationStoppedTime 

see http://www.oracle.com/technetwork/java/javase/tech/vmoptions-jsp-140102.html#PerformanceTuning

# Reference

Java VM Options You Should Always Use in Production http://blog.sokolenko.me/2014/11/javavm-options-production.html
