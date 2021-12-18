# Welcome to the Building-Hadoop-Application wiki!

`[cloudera@quickstart ~]$ hdfs dfs -ls /`

Found 6 items

drwxrwxrwx   - hdfs  supergroup          0 2017-10-23 09:15 /benchmarks

drwxr-xr-x   - hbase supergroup          0 2021-12-17 13:27 /hbase

drwxr-xr-x   - solr  solr                0 2017-10-23 09:18 /solr

drwxrwxrwt   - hdfs  supergroup          0 2021-12-17 13:28 /tmp

drwxr-xr-x   - hdfs  supergroup          0 2017-10-23 09:17 /user

drwxr-xr-x   - hdfs  supergroup          0 2017-10-23 09:17 /var

`[cloudera@quickstart ~]$ ls`

cloudera-manager  eclipse                     Music      Videos
cm_api.py         enterprise-deployment.json  parcels    WordCount.jar
Desktop           express-deployment.json     Pictures   workspace
Documents         kerberos                    Public
Downloads         lib                         Templates

`[cloudera@quickstart ~]$ cat > /home/cloudera/Processfile1.txt`

Mansoor
Ahmed
Cloudera
Assignment
Cloud
CNC
ETC^Z
[1]+  Stopped                 cat > /home/cloudera/Processfile1.txt

`[cloudera@quickstart ~]$ cat /home/cloudera/Processfile1.txt `

Mansoor


Ahmed

Cloudera

Assignment

Cloud

CNC

`[cloudera@quickstart ~]$ hdfs dfs -ls /`

Found 6 items
drwxrwxrwx   - hdfs  supergroup          0 2017-10-23 09:15 /benchmarks
drwxr-xr-x   - hbase supergroup          0 2021-12-17 13:27 /hbase
drwxr-xr-x   - solr  solr                0 2017-10-23 09:18 /solr
drwxrwxrwt   - hdfs  supergroup          0 2021-12-17 13:28 /tmp
drwxr-xr-x   - hdfs  supergroup          0 2017-10-23 09:17 /user
drwxr-xr-x   - hdfs  supergroup          0 2017-10-23 09:17 /var

`[cloudera@quickstart ~]$ hdfs dfs -mkdir /inputfolder1`

`[cloudera@quickstart ~]$ hdfs dfs -put /home/cloudera/Processfile1.txt /inputfolder1/`

`[cloudera@quickstart ~]$ hdfs dfs -cat /inputfolder1/Processfile1.txt`

Mansoor

Ahmed

Cloudera

Assignment

Cloud

CNC

`[cloudera@quickstart ~]$ hadoop jar /home/cloudera/WordCount.jar WordCount /inputfolder1/Processfile1.txt /out1`

21/12/17 19:52:29 INFO client.RMProxy: Connecting to ResourceManager at /0.0.0.0:8032
21/12/17 19:52:31 WARN mapreduce.JobResourceUploader: Hadoop command-line option parsing not performed. Implement the Tool interface and execute your application with ToolRunner to remedy this.
21/12/17 19:52:32 INFO input.FileInputFormat: Total input paths to process : 1
21/12/17 19:52:32 WARN hdfs.DFSClient: Caught exception 
java.lang.InterruptedException
	at java.lang.Object.wait(Native Method)
	at java.lang.Thread.join(Thread.java:1281)
	at java.lang.Thread.join(Thread.java:1355)
	at org.apache.hadoop.hdfs.DFSOutputStream$DataStreamer.closeResponder(DFSOutputStream.java:967)
	at org.apache.hadoop.hdfs.DFSOutputStream$DataStreamer.endBlock(DFSOutputStream.java:705)
	at org.apache.hadoop.hdfs.DFSOutputStream$DataStreamer.run(DFSOutputStream.java:894)
21/12/17 19:52:32 INFO mapreduce.JobSubmitter: number of splits:1
21/12/17 19:52:33 INFO mapreduce.JobSubmitter: Submitting tokens for job: job_1639776195968_0001
21/12/17 19:52:35 INFO impl.YarnClientImpl: Submitted application application_1639776195968_0001
21/12/17 19:52:36 INFO mapreduce.Job: The url to track the job: http://quickstart.cloudera:8088/proxy/application_1639776195968_0001/
21/12/17 19:52:36 INFO mapreduce.Job: Running job: job_1639776195968_0001
21/12/17 19:53:08 INFO mapreduce.Job: Job job_1639776195968_0001 running in uber mode : false
21/12/17 19:53:08 INFO mapreduce.Job:  map 0% reduce 0%
21/12/17 19:53:31 INFO mapreduce.Job:  map 100% reduce 0%
21/12/17 19:53:52 INFO mapreduce.Job:  map 100% reduce 100%
21/12/17 19:53:54 INFO mapreduce.Job: Job job_1639776195968_0001 completed successfully
21/12/17 19:53:54 INFO mapreduce.Job: Counters: 49
	File System Counters
		FILE: Number of bytes read=86
		FILE: Number of bytes written=286875
		FILE: Number of read operations=0
		FILE: Number of large read operations=0
		FILE: Number of write operations=0
		HDFS: Number of bytes read=170
		HDFS: Number of bytes written=56
		HDFS: Number of read operations=6
		HDFS: Number of large read operations=0
		HDFS: Number of write operations=2
	Job Counters 
		Launched map tasks=1
		Launched reduce tasks=1
		Data-local map tasks=1
		Total time spent by all maps in occupied slots (ms)=17843
		Total time spent by all reduces in occupied slots (ms)=18599
		Total time spent by all map tasks (ms)=17843
		Total time spent by all reduce tasks (ms)=18599
		Total vcore-milliseconds taken by all map tasks=17843
		Total vcore-milliseconds taken by all reduce tasks=18599
		Total megabyte-milliseconds taken by all map tasks=18271232
		Total megabyte-milliseconds taken by all reduce tasks=19045376
	Map-Reduce Framework
		Map input records=6
		Map output records=6
		Map output bytes=68
		Map output materialized bytes=86
		Input split bytes=126
		Combine input records=6
		Combine output records=6
		Reduce input groups=6
		Reduce shuffle bytes=86
		Reduce input records=6
		Reduce output records=6
		Spilled Records=12
		Shuffled Maps =1
		Failed Shuffles=0
		Merged Map outputs=1
		GC time elapsed (ms)=540
		CPU time spent (ms)=3960
		Physical memory (bytes) snapshot=362192896
		Virtual memory (bytes) snapshot=3017682944
		Total committed heap usage (bytes)=226365440
	Shuffle Errors
		BAD_ID=0
		CONNECTION=0
		IO_ERROR=0
		WRONG_LENGTH=0
		WRONG_MAP=0
		WRONG_REDUCE=0
	File Input Format Counters 
		Bytes Read=44
	File Output Format Counters 
		Bytes Written=56

`[cloudera@quickstart ~]$ hdfs dfs -ls /out1`

Found 2 items
-rw-r--r--   1 cloudera supergroup          0 2021-12-17 19:53 /out1/_SUCCESS
-rw-r--r--   1 cloudera supergroup         56 2021-12-17 19:53 /out1/part-r-00000

`[cloudera@quickstart ~]$ hdfs dfs -cat /out1/part-r-00000`

Ahmed	1

Assignment	1

CNC	1

Cloud	1

Cloudera	1

Mansoor	1
