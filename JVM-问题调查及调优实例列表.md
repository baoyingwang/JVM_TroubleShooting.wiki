
XXX GW - capacity / max connections
- thread number and native memory, with heap
- pmap and process memory structure 
- jstack to understand thread number of each connection
- thread model of application
- jvisualvm for heap. We find that heap is not the bottleneck, 

XXX GW - Crash because of continouns full GC on QA
- not OOM
- related with internal design: shutdown itself on connections lost with back end server. The connection is lost on heartbeat due . Heatbeat due takes place on continuous full GC(20~36 seconds), since par old is used.
- why so many? No such case on pod(how to avoid on prod ? Check lbn queue num)
- use concurrent GC on old gen
- print GC output always, understand the  GC output. 
- Understand the business/design/thread model of gateway. Otherwise, hard to link the due with full GC, and with the crash.

A Trading Application - slow(bad latency) during a period
- too many young gc, because of more market data
- increase memory, young generation.

An adapter out of memory at client side
- can not reproduce ( journal logs/design is helful with re-play feature)
- reproduce at client side, with dump heap on OOM
- why not OOM with same trades and ticket range during QA? Java string memory feature.
- MAT. Query Language , Leak report, extract java list, understand the memory path/retainable memory


A restful service - improve performance
- use jvisual vm to find the cpu usage
- found the cpu cost , which it a surplus re-generate a heavy object. That can be re-used

A standalone application - performance improvement
- disable console output will improve 15%
- by visualvm cpu sampleing 
- test scripts to send massive deals


