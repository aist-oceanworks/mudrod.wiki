# Introduction
Mudrod log ingestion is a parallel process which is optimized to run on a distributed processing engine such as [Apache Spark](http://spark.apache.org). This document explains exactly how to do that. Please note that you should have already follow the [Mudrod installation instructions](https://github.com/mudrod/mudrod#installation) prior to following this page. 

# The Anatomy of the Mudrod Log Ingestion Process

# Executing Log Ingestion

The primary mechanism for executing a log ingestion workflow is via the [Spark submit](http://spark.apache.org/docs/latest/submitting-applications.html#launching-applications-with-spark-submit) utility tool. If one were to execute the log ingestion task incorrect, Mudrod will print the following help for you.
```
usage: MudrodEngine: 'logDir' argument is mandatory. User must also
       provide an ingest method. [-a] [-esHost <host_name>] [-esPort
       <port_num>] [-esTCPPort <port_num>] [-f] [-h] [-l] -logDir
       </path/to/log/directory> [-p] [-s] [-v]
 -a,--addSimFromMetadataAndOnto                          begin adding
                                                         metadata and
                                                         ontology results
 -esHost,--elasticSearchHost <host_name>                 elasticsearch
                                                         cluster unicast
                                                         host
 -esPort,--elasticSearchHTTPPort <port_num>              elasticsearch
                                                         HTTP/REST port
 -esTCPPort,--elasticSearchTransportTCPPort <port_num>   elasticsearch
                                                         transport TCP
                                                         port
 -f,--fullIngest                                         begin full ingest
                                                         Mudrod workflow
 -h,--help                                               show this help
                                                         message
 -l,--logIngest                                          begin log ingest
                                                         without any
                                                         processing only
 -logDir,--logDirectory </path/to/log/directory>         the log directory
                                                         to be processed
                                                         by Mudrod
 -p,--processingWithPreResults                           begin processing
                                                         with
                                                         preprocessing
                                                         results
 -s,--sessionReconstruction                              begin session
                                                         reconstruction
 -v,--vocabSimFromLog                                    begin similarity
                                                         calulation from
                                                         web log Mudrod
                                                         workflow
```
A correct submission therefore looks as follows
```
$ spark-submit --class esiptestbed.mudrod.main.MudrodEngine $MUDROD_HOME/core/target/mudrod-core-uber-0.0.1-SNAPSHOT.jar -f -logDir /path/to/log/directory/
```
Once the application (MudrodEngine) and resources (logDir parameter) are both packaged and submitted to the spark cluster, you can consult the mudrod.log file which is generated. This provides all application logging. Additionally, you can also consult your Spark dashboard which may be located at http://localhost:8080/.