# Introduction

This page the level between #1 and #2. It will give you the brief, but will not give too many details. It will give you the direction, on how to proceed.
This page is for beginners, who hope to have a overall idea on java memory.

Why this page is introduced, since there are already many good articles? like
1. there are many long articles to explain with in-depth knowledge. 
2. the stackoverflow to explain many questions, with excellent answers

After read this(and maybe google related topics)
1. have brief idea on the java memory layout, from code level.
2. have brief idea on how a simple GC works
3. be aware of the memory limitations, and avoid issues on them

# What's on thread stack, and heap

Explain below code, what's on stack, and what's on heap
```
public class StackOrHeap{
    class Something{
       private int f1 = 5;    
    }
    public static void main(String[] args){
        Thread t = new Thread(new Runnable(){
            public void run(){
              byte[] someData = new byte[100];
              int x = 5;
              Something s = new Sometime();
              //PLS explain, what's on stack, and what's on heap, when the program comes here
            }
        });
        t.start();

    }


}

```

## Stack

2 thread stack 1) main thread, 2) the new thread
* new thread stack :  someData(only the class reference, not the full byte array); x; s reference
* main thread stack: the t reference

## heap
* the byte[100] data 
* the s data
* the thread: t data


You have to know what's thread stack, and what's heap. You can find many memory layout diagram, e.g.
![JVM-Architecture.png](http://www.javainterviewpoint.com/wp-content/uploads/2016/01/JVM-Architecture.png)
-- from https://dzone.com/articles/jvm-architecture-explained

# Limitations on java memory

* heap size
* stack size ( each thread has its own stack) e.g.: -Xss1M . Check https://github.com/FoxxMD/intellij-jvm-options-explained
* stack depth
See : MaxJavaStackTraceDepth parameter at https://github.com/FoxxMD/intellij-jvm-options-explained and https://stackoverflow.com/questions/19864293/which-arguments-stand-for-what-in-jvm-memory-options
Try
java -XX:+PrintFlagsFinal -version | grep MaxJavaStackTraceDepth

* native memory size

Think about how/why your application would meet problem because of the limitations; how can you identify the issue and resolve it; how can you avoid the issue during coding.

* heap size : slow consumer issue; 
* stack size : ?
* stack depth : recursive too deep, e.g. merge sort depth on sorted array , length 10240
* native memory size - too many threads




# Explain GC with example, e.g. ParNew + CMS

note: glad to find that this link(https://github.com/FoxxMD/intellij-jvm-options-explained) has provided the options for ParNew+CMS and G1 parameters, and many others.
For CMS -XX:+UseConcMarkSweepGC -XX:+UseParNewGC
For G1 -XX:+UseG1GC

TODO : add more details, by analyze the GC output
There are many articles which explain the out, but I still provide a brief version here. It will help myself, and readers to have a quick view on it.


# Finally, if you hope to know more
pls
* google it
* see KB - GC Overview, which will cover more on each GC algo, and related parameters
* see KB - memory layout with pmap, which will cover more from OS level, including NMT(https://docs.oracle.com/javase/8/docs/technotes/guides/troubleshoot/tooldescr007.html)

note: the KB article will be put to github shortly