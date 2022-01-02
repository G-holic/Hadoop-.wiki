# Hadoop集群搭建-全分布式

1. **解压Hadoop**

   ```
   1.	tar -zxvf /export/servers/hadoop安装包
   	rm -rf hadooap安装包
   或者
   2. tar -zxvf /export/software/hadoop安装包 -C /export/servers
   ```

2. **配置hadoop的环境变量**

   ```
   vi /etc/profile
   export HADOOP_HOME=/export/servers/hadoop-2.7.7
   export PATH=$PATH:$HADOOP_HOME/bin:$HADOOP_HOME/sbin
   ```

3. **刷新配置环境变量**

   ```
   source /etc/profile
   hadoop version(验证版本信息)
   ```

4. **配置hadoop-env.sh**

   ```
   cd /export/servers/hadoop-2.7.7/etc/hadoop
   vi hadoop-env.sh
   export JAVA_HOME=jdk的文件路径（找到这一行更改)
   ```

5. **配置core-site.xml**

   ```
   vi core-site.xml
   ```

   ```
   <configuration>
   	<property>
   		<name>fs.defaultFS</name>
   		<value>hdfs://master:9000</value>
   	</property>
   	<property>
   		<name>hadoop.tmp.dir</name>
   		<value>/export/servers/hadoop-2.7.7/tmp</value>
   	</property>
   </configuration>
   ```

6. **配置hdfs-site.xml**

   ```
   vi hdfs-site.xml
   ```

   ```
   <configuration>
   	<property>
   		<name>dfs.replication</name>
   		<value>3</value>
   	</property>
   </configuration>
   ```

7. **配置mapred-site.xml**

   ```
   cp mapred-site.xml.template mapred-site.xml
   vi mapred-site.xml
   ```

   ```
   <configuration>
   	<property>
   		<name>mapreduce.framework.name</name>
   		<value>yarn</value>
   	</property>
   </configuration>
   ```

8. **配置yarn-site.xml**

   ```
   vi yarn-site.xml	
   ```

   ```
   <configuration>
   	<property>
   		<name>yarn.nodemanager.aux-services</name>
   		<value>mapreduce_shuffle</value>
   	</property>
	<property>
        		<name>yarn.resourcemanager.hostname</name>
        		<value>master</value>
    	</property>
   </configuration>
   ```

9. **配置salves**

   ```
   vi slaves
   ```

   **添加以下内容**

   ```
   master
   slave1
   slave2
   ```

10. 分发hadoop和环境变量

    ```
    scp -r /export/servers/hadoop-2.7.7 root@slave1:/export/servers
    scp -r /export/servers/hadoop-2.7.7 root@slave2:/export/servers
    scp /etc/profile root@slave1:/etc
    scp /etc/profile root@slave2:/etc
    ```

    **刷新环境变量文件**

    ```
    source /etc/profile(都要进行)
    ```

11. **初始化hadoop**

    ```
    hadoop namenode -format (只在master执行)
    ```

    (看到status 0 就说明成功，如果不成功先检查步骤，再删除元数据文件夹 （在三台机器分别执行 **rm -rf /export/servers/hadoop-2.7.7/tmp**）然后再重新格式化)

12. **启动hadoop**

    ```
    start-all.sh (已经配置环境变量，在任意路径都可以执行)
    ```

    **注意：**如果有问题，先stop-all.sh再检查修改

13. **检查进程**（三台机器都要）

    ```
    jps
    ```

14. **验证hadoop命令可以用**（三台机器都可以操作，但只用操作一台就1行）

    ```
    hdfs dfs -mkdir /test (在集群上创建目录)
    hdfs dfs -ls -R /  (查看目录)
    ```

15. **检查界面是否可用**

```
mastere的ip:50070 （在浏览器输入）
```

