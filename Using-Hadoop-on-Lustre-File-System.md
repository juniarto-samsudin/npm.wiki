Hadoop typically use its own file-system, HDFS (Hadoop Distributed File System). However, since our HPC file system use Lustre FS, it poses a problem in using Hadoop in HPC infrastructure, since Lustre FS and HDFS are both distributed. This document provides a step by step instruction in to use hadoop on Lustre FS. HDFS is ignored.

Source Code and Binary

Lustre FS
Lustre Connector For Hadoop
Topology
