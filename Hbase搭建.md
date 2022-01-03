# hbase的搭建
进入/hbase/conf<br>
第一步 配置 hbase-env.sh<br>
```bash
export JAVA_HOME=/export/servers/jdk
export HBASE_PID_DIR=/export/servers/hadoop/pids
export HBASE_MANAGES_ZK=false
```
需在Hadoop创建pids文件夹<br>

第二部配置 hbase-site.xml<br> 
vim hbase/conf/hbase-site.xml 添加以下代码<br>

```bash
        <property>
                <name>hbase.cluster.distributed</name>
                <value>true</value>
        </property>
        <property>
                <name>hbase.rootdir</name>（root目录）
                <value>hdfs://master:9000/hbase</value>
        </property>
        <property>
                <name>hbase.zookeeper.quorum</name>（zookeeper服务器列表，使用逗号分隔）
                <value>mster,s1,s2</value>
        </property>
        <property>
                <name>hbase.zookeeper.property.datadir</name>（财产数据目录）
                <value>/root/zookeeper/data/</value>
        </property>
```
第三步 配置regionservers<br>
```bash
master
slave1
slave2
```
第四步 拷贝文件到slave1,2<br>
```bash
scp -r hbase root@slave1:~/
```
第四步 启动（进入HBASE的bin目录下启动）<br>
```bash
./start-hbse.sh
```
第五步 查看状态
```
http://ip:16010
```