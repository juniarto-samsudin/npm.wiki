Hadoop typically use its own file-system, HDFS (Hadoop Distributed File System). However, since our HPC file system use Lustre FS, it poses a problem in using Hadoop in HPC infrastructure, since Lustre FS and HDFS are both distributed. This document provides a step by step instruction in to use hadoop on Lustre FS. HDFS is ignored.

**Source Code and Binary**<br>
1.[Lustre FS](http://lustre.org/)<br>
2.[Lustre Connector For Hadoop](https://github.com/intel-hpdd/lustre-connector-for-hadoop)<br>


**Topology**<br>
We are using 5(five) Virtual Machines [VM]. All of them in the same network.<br>
1. 3(three) VMs are lustre clustre [ 1 VM as Meta Data Server[MDS], 2 VMs as Object Storage Server[OSS]).<br>
2. 2(two)   VMs are Hadoop Cluster [without HDFS]<br><br>

![](https://github.com/juniarto-samsudin/npm/blob/master/topology.jpg)

**Lustre Setup**<br>
We just follow the setup instruction in [Lustre Documentation Page](http://doc.lustre.org/lustre_manual.xhtml). It is quite straighforward. One caveat you've got to pay attention to is interface binding. Please refer to [binding lustre to specific interface documentation](https://github.com/juniarto-samsudin/dataocean/blob/master/Binding%20lustre%20to%20a%20specific%20interface)<br><br>

**Compiling The Connector**<br>
Download the source code from [Lustre Connector For Hadoop](https://github.com/intel-hpdd/lustre-connector-for-hadoop)<br>
    -mvn compile<br>
    -mvn install<br>
In the target directory, we can find **hadoop-lustre-plugin-3.2.0.jar**. We need to copy this file to **$HADOOP_HOME/share/hadoop/common/lib** in our hadoop node.<br><br>

**Hadoop Node Installation**<br>
Follow the instruction from lustre-connector-for-hadoop. One caveat, you've got to edit yarn-site.xml, add the followings:<br>
```<configuration><br>
<property><br>
<name>yarn.nodemanager.aux-services</name><br>
<value>mapreduce_shuffle</value><br>
</property><br>
<property><br>
<name>yarn.resourcemanager.scheduler.class</name><br>
<value>org.apache.hadoop.yarn.server.resourcemanager.scheduler.fair.FairScheduler</value><br>
</property><br>
</configuration><br>











