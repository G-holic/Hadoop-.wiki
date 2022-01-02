# Flink On Yarn搭建

1. **操作**

   - 关闭yarn的内存检查

     ```
     vi /export/servers/hadoop-2.7.7/etc/hadoop/yarn-site.xml
     ```

     

     ```
     <!-- 关闭yarn内存检查 -->
         <property>
             <name>yarn.nodemanager.pmem-check-enabled</name>
             <value>false</value>
         </property>
         <property>
             <name>yarn.nodemanager.vmem-check-enabled</name>
             <value>false</value>
         </property>
     ```

   - 分发

     ```
     scp -r /export/servers/hadoop-2.7.7/etc/hadoop/yarn-site.xml slave1:/export/servers/hadoop-2.7.7/etc/hadoop/yarn-site.xml
     scp -r /export/servers/hadoop-2.7.7/etc/hadoop/yarn-site.xml slave2:/export/servers/hadoop-2.7.7/etc/hadoop/yarn-site.xml
     ```

     

   - 重启yarn(三台都要)

     ```
     cd /export/servers/hadoop-2.7.7
     sbin/stop-yarn.sh
     cd /export/servers/hadoop-2.7.7
     sbin/start-yarn.sh
     ```

1. **测试**

   - **Session会话模式**

     | 在Yarn上启动一个Flink集群,并重复使用该集群,后续提交的任务都是给该集群,资源会被一直占用,除非手动关闭该集群----适用于大量的小任务 |
     | ------------------------------------------------------------ |

   - **前置条件**

     ```
     https://repo.maven.apache.org/maven2/org/apache/flink/flink-shaded-hadoop-2-uber/	#下载jar包
     #这里下的是 2.7.5-10.0/       
     #放入flink的lib文件夹中
     cd /export/servers/filnk/lib
     ```
   
   1. 在yarn上启动一个Flink集群/会话，master上执行以下命令
   
      ```
      cd /export/servers/flink
      bin/yarn-session.sh -n 2 -tm 800 -s 1 -d
      ```
   
      ```
      说明:
      
      申请2个CPU、1600M内存
      
      \# -n 表示申请2个容器，这里指的就是多少个taskmanager
      
      \# -tm 表示每个TaskManager的内存大小
      
      \# -s 表示每个TaskManager的slots数量
      
      \# -d 表示以后台程序方式运行
      ```
   
      ```
      
      注意:
      
      该警告不用管
      
      WARN  org.apache.hadoop.hdfs.DFSClient  - Caught exception 
      
      java.lang.InterruptedException
      ```
   
   2. 查看UI界面
   
      ```
      http://192.168.95.130:8088/cluster
      ```
   
   3. 使用flink run提交任务：
   
      ```
      cd /export/servers/flink
      bin/start-cluster.sh
      bin/flink run /export/servers/flink/examples/batch/WordCount.jar
      ```

      

      | 运行完之后可以继续运行其他的小任务 |
      | ---------------------------------- |
   
      ```
      cd /export/server/flink
      bin/flink run /export/servers/flink/examples/batch/....jar
      ```

   4. 通过上方的ApplicationMaster可以进入Flink的管理界面
   
   5. 关闭yarn-session：
   
      ```
      yarn application -kill application_1609508087977_0005
      ```
   
   
   





