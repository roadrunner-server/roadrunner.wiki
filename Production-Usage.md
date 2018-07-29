There are multiple tips and suggestions which must be acknowledged while running RoadRuner in production.

- database connections and any pipe/socket is the potential point of failure. Close all the connections after each iteration.
- make sure to close all descriptors, even in case fatal exceptions (especially in case of fatal exceptions). 
- consider calling gc_collect_cycles after each execution if you want to keep the memory low.
- watch memory leaks - you have to be more picky about what components you use. Workers will be restarted in case of memory leak but it should not be hard to completely avoid this issue by properly designing your application.
- watch the state pollution (i.e. globals or user data cache in memory), again, with PSR7 it is much easier to avoid.
- make sure that you are not using RR to serve too many static files (prefer using it for APIs). RR can handle it without any problem but it is always better to use nginx at top of it (in proxy mode) since it has been optimized for such tasks.
- streaming content from PHP is not supported yet, so avoid sending large files to the output (until the next version is released), again, it should not be a problem for the APIs.
- make sure NOT to listen 0.0.0.0 in RPC service.
- connect to worker using pipes for higher performance (unix sockets just a bit slower).
- tweak your pool timings to the values you like (right now it's 60 seconds to allocate worker = request timeout).
- a number of workers = number of CPU threads in your system.
- consider using `maxJobs` for your workers if you experience any issues with application stability over time.