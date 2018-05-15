A few tips. Nothing new, but helpful to go through it periodically(every 3 months?) or when starting a probject.


2. memory - record application activities, by journal logs ( to support replay)
3. memory - monitor recorded activities, and alert if possible issue
maybe this is not required, since we will always print the GC activities. You can setup a script to monitor the GC activity files changes. Maybe there is already such open source monitor platform(name?)

4. thread - record thread count every X(e.g. X=20) seconds. It will help you to identify thread leak if any.
5. code - if there is recursive, be aware of the thread stack depth
See : MaxJavaStackTraceDepth parameter at https://github.com/FoxxMD/intellij-jvm-options-explained and https://stackoverflow.com/questions/19864293/which-arguments-stand-for-what-in-jvm-memory-options
6. code - thread - immutable object always 
7. code - string concat in loop or massive usage during xml parsing(practice LBN code enhancement)
note: since java 7(?), append is used during the direct concat(string + string). But it cannot help with multi method invokation.
8.  thread - single thread > no/less sharing > simple thread model 
e.g. AKKA, LMAX Discruptor
e.g. use blocking queue , or other concurrent collections(e.g. LBN enhancement)
9. thread - always assign reasonable thread name, including executors
```
_marketDataBus = new AsyncEventBus("async evt MD bus - for all engines", Executors.newSingleThreadExecutor(new ThreadFactory() {
			   @Override
			   public Thread newThread(Runnable r){ return new Thread(r, "Thread - async evt MD bus - for all engines"); }
		   }
	)
);

OR

_marketDataBus = new AsyncEventBus("async evt MD bus - for all engines"
                                   , Executors.newSingleThreadExecutor( r -> new Thread( r, 
								                                                         "Thread - async evt MD bus - for all engines"
																					   )
																	  )
								  );

```
10. thread - if there is IO operation, or long time wait, please evaluate the impact
11. thread - avoid check/sleep, but use blocking queue. Yes, you can see such code sometimes.
12. thread - log thread start/stop. note: cann't do it for executor.
13. log - log during problem, or critical events, e.g. connection up/down
what's critical event?
14. trouble shooting/performance tuning - high cpu method/high cpu thread
15. troublt shooting/memory issue - for offline check, heap issue by MAT
16. troublt shooting/memory issue - for online check, 1) brief the heap info, 2)put GC output into utility, e.g easygc.io 3) more the overall health status - check all metrics (cpu, memory, thread, app message rate, OS IO, etc) 4) others - file descriptors (many issues are related with out of file descriptor)
17. code - be aware the object.wait(), and semaphore.await()
yes. maybe it is just a typo.
