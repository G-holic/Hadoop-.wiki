# spark集群搭建（zookeeper，jdk，hadoop前提）

## 	scala的安装

1. **解压**

   ```
   cd /export/servers/
   rz(将scala的安装包放入此目录)
   tar -zxvf scala安装包
   rm -rf scala安装包
   mv scala安装包 scala(改名)
   ```

   

2. **配置环境变量**（主机和从机都要配置相同的环境变量）

   ```
   vi /etc/profile
   export SCALA_HOME=/export/servers/scala(scala的文件路径)
   export PATH=$PATH:$SCALA_HOME/bin
   ```

   **刷新环境变量**

   ```
   source /etc/profile
   ```

3. **分发scala和环境变量到从机**

   ```
   scp -r /export/servers/scala root@slave1:/export/servers
   scp -r /export/servers/scala root@slave2:/export/servers
   scp /etc/profile root@slave1:/etc
   scp /etc/profile root@slave2:/etc
   ```

   **刷新环境变量**(两台从机都要)

   ```
   source /etc/profile
   ```

4. **验证scala安装是否成功**

   ```
   cd /export/servers/scala/bin
   scala(进入scala shell交互式界面)
   ```

   **退出scala shell交互式界面**

   ```
   :quit
   ```

## 	安装Spark

1. **解压spark并且重命名**

   ```
   cd /export/servers/
   rz(将spark安装包放入该目录下)
   tar -zxvf spark安装包
   rm -rf spark安装包
   mv saprk安装后的名字 spark(新的名字)
   ```

2. **修改spark的用户权限（如果在root路径不用修改）**

   ```
   chmod a+x 文件名
   ```

3. **配置环境变量**(主机和从机都要配置相同的环境变量)

   ```
   vi /etc/profile
   export SPARK_HOME=/export/servers/spark(spark文件路径)
   export PATH=$PATH:$SPARK_HOME/bin
   ```

   **刷新环境变量**

   ```
   source /etc/profile
   ```

4. **修改spark参数**

   ```
   cd /export/servers/spark/conf
   mv spark-env.sh.template spark-env.sh
   vi spark-env.sh
   ```

   **添加以下内容**

   ```
   export JAVA_HOME=/export/servers/jdk(jdk的路径)
   export HADOOP_HOME=/export/servers/hadoop(hadoop的路径)
   export SCALA_HOME=/export/servers/scala(scala的路径)
   export SPARK_MSATER_IP=master(主机ip)
   export HADOOP_CONF_DIR=/export/servers/hadoop-2.7.1/etc/hadoop(hadoop下etc后的hadoop路径)
   export SPARK_DIST_CLASSPATH=$(${HADOOP_HOME}/bin/hadoop classpath)
   ```

5. **配置slave文件**

   **重命名slaves.template**

   ```
   mv slaves.template slaves
   ```

   ```
   vi slaves
   添加以下内容
   master
   slave1
   slave2
   
   ```

6. **把文件和环境变量分发到从机**

   ```
   scp -r /export/servers/spark root@slave1:/export/servers
   scp -r /export/servers/spark root@slave2:/export/servers
   scp /etc/profile root@slave1:/etc
   scp /etc/profile root@slave1:/etc
   ```

7. **运行**

   - **启动zookeeper，进入/zookeeper/bin，输入以下命令**

     ```
     cd /export/servers/zookeeper/bin
     zkServer.sh start
     ```

   - **启动Hadoop集群,进入/Hadoop/sbin,输入以下命令**

     ```
     cd /export/servers/hadoop/sbin
     start-all.sh
     ```

   - **进入spark,输入以下命令**

     ```
     ./bin/spark-submit --class org.apache.spark.examples.SparkPi --master local examples/jars/spark-examples_2.11-2.1.1.jar(jar包视spark而定)
     ```

   