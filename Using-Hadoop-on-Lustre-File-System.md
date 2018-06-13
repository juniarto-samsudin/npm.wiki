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

**IMPORTANT NOTE**<br>
If you have not disable IPV6, you may encounter your application-master cannot reach your resource-manager.<br>
To quickly check if this is the case, do a<br>
       netstat -aln  | grep 8030<br>
If you get something similar to :::8030, then your resource-manager is indeed listening on IPv6 port.<br>
If its a IPv4 port, you should see something similar to 0.0.0.0:8030.<br>

Disable IPV6<br>
1. Add the followings in /etc/sysctl.conf:<br>
   _net.ipv6.conf.all.disable_ipv6 = 1_<br>
   _net.ipv6.conf.default.disable_ipv6 = 1_<br>
2. To make the settings effective, execute:<br>
   **#sysctl -p<br>##


Follow the instruction from lustre-connector-for-hadoop. One caveat, you've got to edit yarn-site.xml, add the followings:<br>
```Configuration
<configuration>
<property>
<name>yarn.resourcemanager.hostname</name>
<value>centos4</value>
</property>
<property>
<name>yarn.nodemanager.aux-services</name>
<value>mapreduce_shuffle</value>
</property>
<property>
<name>yarn.resourcemanager.scheduler.class</name>
<value>org.apache.hadoop.yarn.server.resourcemanager.scheduler.fair.FairScheduler</value>
</property>
</configuration>
```










