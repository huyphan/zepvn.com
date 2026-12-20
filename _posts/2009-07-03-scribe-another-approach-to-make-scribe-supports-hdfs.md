---
title: '[Scribe] Another approach to supporting HDFS'
author: zepvn
layout: post
categories:
  - linux
  - Programming
tags:
  - c/c++
  - distributed computing
  - facebook
  - log collector
  - scribe
excerpt: My effort to make Scribe support HDFS.
---
#### 1. What is Scribe?

*“Scribe is a server for aggregating log data streamed in real time from a large number of servers. It is designed to be scalable, extensible without client-side modification, and robust to failure of the network or any specific machine. Scribe was developed at Facebook and released as open source”*

#### 2. Scribe’s latest announcement about HDFS support

Since 2009-06-06, Scribe announced that it had started supporting HDFS (read the full message [here][1]).  Scribe writes to HDFS directly using libhdfs (the C interface to HDFS provided by Hadoop package) without waiting for the file to be rotated. Unfortunately, the HDFS Append feature (which is required by Scribe) is not enabled in any stable version of Hadoop, and your only choice is to use the trunk version of Hadoop.  
**

*“It has been disabled in the 0.20.0 release due to stability issues. It has also been disabled in 0.19.1, which means that there is currently no stable Hadoop release with a functioning HDFS append function.”*  
(quoted from cloudera.com)

I’ve tried to set up Scribe with the trunk version of Hadoop. After fixing some minor bugs caused by incompatible function calls, I still could not make Scribe log messages to HDFS. Then I switched everything to the stable version and started to customize Scribe in my way.

#### 3. Another way to make Scribe support HDFS

I added a new feature to Scribe named “HDFSSync”, you can check out the code at:  
[http://github.com/huyphan/Scribe-with-HDFS-support/tree/master][2]

This feature is implemented as a new “store type” for Scribe ( the current HDFS support on trunk is implemented as a new “file type” )

The approach is quite simple: instead of appending the messages to an HDFS file every time, Scribe logs the messages to the local machine and sends the file to HDFS when it’s rotated. As the stable version of Scribe only supports daily and hourly rotation, I created a new configuration parameter to allow rotating after several minutes.

This is an example of a configuration file:

> port=1463  
> max\_msg\_per_second=2000000  
> check_interval=3
> 
> \# DEFAULT
> 
> <store>
> 
> category=default  
> type=hdfssync
> 
> file_path=/tmp/scribetest  
> hdfs_dir=hdfs://192.168.4.93:9000/scribe  
> period_length=10  
> add_newlines=1
> 
> target\_write\_size=20480  
> max\_write\_interval=1  
> buffer\_send\_rate=2  
> retry_interval=30  
> retry\_interval\_range=10  
> base\_filename=digit\_log
> 
> </store>

There are 3 parameters needed by HDFSSync:  
- **file_path** : directory on the local machine to store temporary log file before sending it to HDFS  
- **hdfs_dir** : destination directory that the log files will be copied to.  
- **period_length** : the time (in minutes) to rotate the log file.

(The rotate_period parameter will be ignored when using this store type).  
This customized version is working with all the versions of Hadoop from 0.18.3 to 0.20. I’ve run some stress tests and the results were quite good.

 [1]: http://sourceforge.net/forum/forum.php?forum_id=962339
 [2]: http://github.com/huyphan/Scribe-with-HDFS-support/tree/master "http://github.com/huyphan/Scribe-with-HDFS-support/tree/master"
