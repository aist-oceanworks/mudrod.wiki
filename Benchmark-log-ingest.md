Log mining in MUDROD includes [four preprocessing steps](https://github.com/mudrod/mudrod/blob/master/core/src/main/java/esiptestbed/mudrod/discoveryengine/WeblogDiscoveryEngine.java#L108), which are log ingest, user identification, crawler detection and session identification. The whole process is compute-intensive and time-consuming.

Take [201401 PODAAC logs](https://drive.google.com/open?id=0BwHfRxX3bkBTampjVm53NzdoaEU) for example, the size is 3.52GB and it has 67,27,710 ( ~7 million) lines in total. It took **more than one hour (3873s)** to finish the whole process one virtual machine (8 CPU cores, 16GB RAM). 

To speed up log mining process, we leveraged cloud computing and a Hadoop-Elasticsearch based framework to improve the log mining performance.

A cluster with five VMs is set up for performance testing, in which one VM works as master node, and the other four VMs are worker nodes. Each of them has 16GB RAM and 8 GPU cores. The processing time of the same log decreased from 3873s to **589s**.

We also developed [a log partition algorithm](https://github.com/mudrod/mudrod/blob/master/core/src/main/java/esiptestbed/mudrod/weblog/pre/LogAbstract.java#L111) to further improve performance. The processing time is as slow as **278s** when logs are pre-partitioned.


