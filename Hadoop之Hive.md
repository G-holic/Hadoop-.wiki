## hive组件的部署
### 环境变量的配置
进入/etc/profile文件输入以下代码<br>
```bash
export HIVE_HOME=/root/hive  # Hive 安装目录 
export PATH=$HIVE_HOME/bin:$PATH # 添加将 Hive 的 bin 目录 
export HIVE_CONF_DIR=$HIVE_HOME/conf
```
### 重启生效
```bash
source /etc/profile
```

### MySQL的安装与启动
#### 第一步 卸载原有的MariaDB
查看<br>
```bash
rpm -qa | grep mariadb 
```
卸载<br>
```bash
rpm -e --nodeps mariadb-libs-5.5.56-2.el7.x86_64（版本名字）
```
#### 第二步 使用 rpm 安装 mysql
进入MySql<br>
##### 安装顺序
```bash
[root@master mysql-5.7.18]rpm -ivh mysql-community-common-5.7.18-1.el7.x86_64.
rpm 
[root@master mysql-5.7.18] rpm -ivh mysql-community-libs-5.7.18-1.el7.x86_64.rpm 
[root@master mysql-5.7.18] rpm -ivh mysql-community-client-5.7.18-1.el7.x86_64.rpm 
加 --force --nodeps
[root@master mysql-5.7.18] rpm -ivh mysql-community-server-5.7.18-1.el7.x86_64.rpm --force --nodeps
```
##### 查看安装情况
```bash
rpm -qa | grep mysql
```

```
#### 启动 mysql 服务和查看其状态 （进入MySQL文件启动）
```bash
systemctl start mysqld（启动）
systemctl status mysqld （查看）
```
#### 获得初始密码（进入MySQL文件）
```bah
cat /var/log/mysqld.log | grep password 
```

#### 进入MySQL

### 方法
直接依靠初始密码进入MySQL<br>
```bash
mysql -uroot -p(回车)
#输入初始密码(初始密码)
```
修改密码<br>
```bash
SET PASSWORD = PASSWORD('Passwd123.');
```




## 第三步 
### 新建 Hive 用户与元数据 
进入MySQL<br>

设置远程访问<br>
```bash
GRANT ALL PRIVILEGES ON *.* TO 'root'@'%' IDENTIFIED BY 'Password123.';
grant all privileges on *.* to 'root'@'%' identified by 'Password123.';
```

运行生效
```bash
mysql>flush privileges; 
```

#### 配置hive参数
##### 第一步 配置hive-site.xml
将文件重命名<br>
```bash
mv hive-default.xml.template hive-site.xml
```
修改hive-site.xml配置
进入修改对应的参数（内容较多可以用查找功能/）

```bash
<configuration> 
配置一（主机名和数据库名字）
<property> 
	<name>javax.jdo.option.ConnectionURL</name> 
	<value>jdbc:mysql://master:3306/hive_db?createDatabaseIfNotExist=true</value> 
</property> 
配置二（新建的用户）
<!--mysql 用户名--> 
<property> 
	<name>javax.jdo.option.ConnectionUserName</name> 
	<value>root</value> 
</property> 
配置三（新建用户的密码）
<!--mysql 中 hive 用户密码--> 
<property> 
	<name>javax.jdo.option.ConnectionPassword</name> 
	<value>Password123.</value> 
</property> 
配置四（驱动文件）
<!--mysql 驱动--> 
<property> 
	<name>javax.jdo.option.ConnectionDriverName</name> 
	<value>com.mysql.jdbc.Driver</value> 
</property> 
配置五(tmp文件路径)
<property> 
	<name>hive.downloaded.resources.dir</name> 
	<value>/opt/apache-hive-2.3.4-bin/tmp</value> 
</property> 
配置六（tmp文件路径）
<property>  
	<name>hive.exec.local.scratchdir</name> 
	<value>/opt/apache-hive-2.3.4-bin/tmp/${hive.session.id}_resources</value> 
</property> 
配置七（tmp文件路径）
<property> 
	<name>hive.querylog.location</name> 
	<value>/opt/apache-hive-2.3.4-bin/tmp</value> 
</property> 
配置八
<property> （tmp文件路径）
	<name>hive.server2.logging.operation.log.location</name> 
	<value>/opt/apache-hive-2.3.4-bin/tmp/operation_logs</value> 
</property> 

```
在hive文件夹下新建tmp文件
```
mkdir tmp
```
#### 第二步 
配置hive-evn.xml(进入/hive/conf文件配置)
重命名<br>

```bash
mv  hive-env.sh.template  hive-env.sh
```
进入hive-env.sh进行如下配置（注意：文件名字不要错）
```bash
export JAVA_HOME=/root/java （Java安装路径） 
export HADOOP_HOME=/root/hadoop （Hadoop安装路径
export HIVE_CONF_DIR=/root/hive/conf （hive安装路径） 
export HIVE_AUX_JARS_PATH=/root/hive/lib（驱动文件的路径hive路径）
```
***将驱动文件放入/hive/lib文件夹***<br>
初始化hive<br>

```bash
schematool -initSchema -dbType mysql 
```
当显示 schemaTool completed 时，初始化成功<br>
若无法启动<br>
```bash
cd hadoop/share/hadoop/yarn/lib/
```
删除 jline-0.9.94.jar
### 启动
输入hive
#### 创建新表验证MySQL
~~~bash
hive> show databases; 
hive> create database hive_test_db; 
hive> use hive_test_db; 
hive> create table t_user(id int, name string);  
hive> show tables;
~~~
退出hive<br>
~~~bash
exit；
~~~
打开MySQL<br>
```bash
mysql -uroot -pPassword123. （新密码）
mysql> use hive_db; 
mysql> select * from TBLS; 
```
退出MySQL
```bash
exit
```

进入hive检测是否安装成功<br>
新建一个数据库<br>
```bash
create database test;
```
查看是否创建成功<br>
```bash
show databases;
```
或者进入HDFS查看
```bash
hadoop fs -ls -R /
```
