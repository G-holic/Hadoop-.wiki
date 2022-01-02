# Flink Standalone独立集群模式

1. **集群规划**

   \- 服务器: master(Master + Slave): JobManager + TaskManager

   \- 服务器: slave1(Slave): TaskManager

   \- 服务器: slave2(Slave): TaskManager

2. **修改flink-conf.yaml**

   ```
   vi /export/servers/flink/conf/flink-conf.yaml
   ```

   ```
   #修改以下内容
   jobmanager.rpc.address: master
   taskmanager.numberOfTaskSlots: 2
   web.submit.enable: true
   
   #添加以下内容
   #历史服务器
   jobmanager.archive.fs.dir: hdfs://master:8020/flink/completed-jobs/
   historyserver.web.address: master
   historyserver.web.port: 8082
   historyserver.archive.fs.dir: hdfs://master:8020/flink/completed-jobs/
   
   ```

3. **修改masters**

   ```
   vi /export/servers/flink/conf/masters
   master:8081
   ```

4. **修改slaves**

   ```
   vi /export/servers/flink/conf/slaves
   #添加以下内容
   master
   slave1
   slave2
   ```

5. **添加HADOOP_CONF_DIR环境变量**

   ```
   vi /etc/profile
   #最后面添加
   export HADOOP_CONF_DIR=/export/servers/hadoop-2.7.7/etc/hadoop
   ```

6. **分发相关文件和环境变量**

   ```
   scp -r /export/servers/flink root@slave1:/export/servers/flink
   
   scp -r /export/servers/flink root@slave2:/export/servers/flink
   
   scp /etc/profile root@slave1:/etc/profile
   
   scp /etc/profile root@slave2:/etc/profile
   ```

7. **刷新环境变量**（三台都要）

   ```
   source /etc/profile
   ```

8. **启动集群，在master上执行如下命令**

   ```
   cd /export/servers/flink
   bin/start-cluster.sh
   ```

   

9. **启动历史服务器**

   ```
   cd /export/servers/flink
   bin/historyserver.sh start
   ```

10. ****

    **访问Flink UI界面或使用jps查看**

    ```
    http://192.168.95.130:8081/
    
    http://192.168.95.130:8082/
    
    jps
    若没有StandaloneSessionClusterEntrypoint 进程
    原因：8081端口被占用
    查看端口
    netstat -lnp|gerp 8081
    #找不到命令就 yum -y install net-tools
    杀死占用的端口
    kill -9 进程名
    关闭flink进程
    bin/start-cluster.sh
    开启flink进程
    bin/stop-cluster.sh
    ```

- **执行官方测试案例**

  ```
  cd /export/servers/flink/
  bin/flink run /export/servers/flink/examples/batch/WordCount.jar
  ```

- **停止Flink集群**

  ```
  cd /export/servers/flink/
  bin/stop-cluster.sh
  ```

  



