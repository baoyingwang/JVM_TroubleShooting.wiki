# Introduction

what's dead lock.
It is a common concept. "Deadlock describes a situation where two or more threads are blocked forever, waiting for each other." [Ref 1] 

Here, I hope to tell
1. how to identify dead lock
2. how to explain the dead lock from jstack
3. how to avoid deadlock

# how to identify dead lock

1. from jvisualvm, it will alert if there is any deadlock. 
2. from jstack output, it will provide deadlock at the tailing part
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

# TODO
I cannot find the address e.g. 0x000000076c89c0c8, 0x000000076c89c080; or 0x000000001c1d8d88, 0x000000001c1db828 from heap dump. WHY? MAT support find object by address. I tried short address, too, e.g.0x76c89c0c8


# Reference

[Ref 1] https://docs.oracle.com/javase/tutorial/essential/concurrency/deadlock.html