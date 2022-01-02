# sqoop的搭建
sqoop配置(启动hadoop)<br>
1、配置mysql连接器<br>
把数据库连接器jar包放到sqoop的lib库下<br>
2、配置sqoop-env.sh文件<br>
```bash
cp sqoop-env-template.sh sqoop-env.sh
```
添加以下内容<br>
```bash
export HADOOP_COMMON_HOME=/usr/local/hadoop
export HADOOP_MAPRED_HOME=/usr/local/hadoop
export HBASE_HOME=/usr/local/src/hbase
export HIVE_HOME=/usr/local/：src/hive
```
3、验证sqoop（进入sqoop的bin目录启动）<br>
```bash
./sqoop-version
```