# SPARK集群部署（Standalone）

### 1.下载Spark安装包

https://archive.apache.org/dist/spark/spark-2.1.1/

| 注意：一般下载二进制文件（如：spark-2.0.0-bin-hadoop2.7.tgz），当spark需要hive支持的时候需下载源码进行编译。注：搭建的时候直接按照Standalone模式搭建就行 |
| ------------------------------------------------------------ |

### 2.

1. **解压Spark安装包**

   ```
   tar -zxvf /export/servers/spark安装包 -C /export/servers
   ```

2. **修改文件名**

   ```
   mv /export/servers/spark原文件名 /export/servers/修改后的文件名
   ```

3. **配置spark-env.sh**

   ```
   cd /export/servers/spark/conf
   #修改配置文件名
   mv spark-env.sh.template spark-env.sh
   #添加下面内容
   #环境配置
   export JAVA_HOME=jdk的安装路径 
   export SCALA_HOME=scala的安装路径 
   export HADOOP_HOME=hadoop的安装路径 
   export HADOOP_CONF_DIR=hadoop的安装路径/etc/hadoop 
   export SPARK_DIST_CLASSPATH=$(${HADOOP_HOME}/bin/hadoop classpath) #完成spark和hadoop的挂接
   #其他配置
   SPARK_MASTER_HOST=master	#主机名
   SPARK_MASTER_PORT=7070	#端口
   SPARK_MASTER_WEBUI_PORT=8080
   SPARK_WORKER_CORES=2	#指定当前机器上的每个worker进程允许分配的逻辑CPU核数
   SPARK_WORKER_MEMORY=2g	#指定当前机器上的每个worker允许分配的内存大小（可以认为是逻辑内存）
   
   SPARK_WORKER_PORT=7071
   SPARK_WORKER_WEBUI_PORT=8081
   SPARK_WORKER_INSTANCES=2		#指定当前机器上的Worker的数量
   ```

4. **配置slaves**

   ```
   cd /export/servers/spark/conf
   vi slaves
   #删掉localhost添加以下内容
   master
   slave1
   slave2
   ```

5. **配置Spark的环境变量并刷新**

   ```
   vi /etc/profile
   #末尾添加以下内容
   export SPARK_HOME=/usr/local/src/spark
   export PATH=$PATH:$SPARK_HOME/bin:$SPARK_HOME/sbin
   #保存退出
   shift+:wq
   #刷新环境变量
   source /etc/profile
   ```

6. **分发spark文件和环境变量文件**

   ```
   scp -r /export/servers/spark root@slave1:/export/servers 
   scp -r /export/servers/spark root@slave2:/export/servers 
   scp /etc/profile root@slave1:/etc 
   scp /etc/profile root@slave2:/etc 
   #注意：分发完环境变量文件后要都要刷新环境变量source /etc/profile
   ```

7. **启动服务**

   ```
   cd /export/servers/spark
   #1.启动主节点（Master）
   ./sbin/start-master.sh
   访问WEBUI：http://master的ip:8080/    	#成功则正常访问
   #2.启动从节点（Worker）
   ./sbin/start-slave.sh spark://master:7070
   #3.查看进程
   jps
   #结果有两个Worker一个Master
   #4.关闭所有服务
   ./sbin/stop-all.sh
   #5.可以直接启动所有服务
   ./sbin/start-all.sh
   #注意：启动和关闭所有服务的前提是由ssh免秘钥登录
   ```

8. **启动Spark交互命令行**

   ```
   bin/spark-shell
   ```

9. **关闭spark集群**

   ```
   cd /export/servers/spark/sbin #切换到spark的sbin目录下 
   ./stop-all.sh
   ```

