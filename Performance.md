In our [CloudDP paper](http://csr.lanl.gov/pubs/filemap-clouddp14.pdf) we compared performance across a variety of platforms:
 * a single laptop
 * a 48-core SMP 
 * a 1000-node Hadoop cluster
 * a distributed cloud

Platform | Baseline Description | Baseline Time | FileMap Time | Speedup | Comments
-------- | ------------------- | ----- | ----- | ---- | -------
Laptop   | Serial              | 315.7 | 410.6 | 0.8x | No opportunity for parallelism
Laptop   | Serial (gzip)       | 227.4 | 378.5 | 0.6x | Scheduler attempts to run second process; results in disk thrashing
SMP      | Serial              | 246.3 | 236.4 | 1x   | Disk I/O is the bottleneck
SMP      | Serial (gzip)       | 236.4 |  24.3 | 10x  | Reduced I/O enables parallelism
Cluster  | Hadoop Streaming    | 104.0 |  52.6 | 2x  | Lower overhead than Hadoop Streaming
Cloud    | Get + Serial        | 403.2 |  29.3 | 14x  | Nearly the same as co-located SMP
Cloud    | Get + Serial (gzip) | 348.9 |  35.4 | 10x | Ratio of CPU/disk favors uncompressed
