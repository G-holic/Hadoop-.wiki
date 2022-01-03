# Redis集群部署

**1.解压**

```
tar -zxvf redis-4.0.1.tar.gz -C /export/servers/
```

**2.改名**

```
cd /export/servers/
mv redis-4.0.1/ redis
```

**3.安装c++**

```
cd /export/servers/redis
yum -y install gcc-c++
```

**4.安装tcl**

```
yum -y install tcl
```

**5.**redis编译

```
cd /export/servers/redis
make MALLOC=libc
make test && make istall PREFIX=/export/servers/redis/
```

**6.修改redis.conf文件**

```
cd /export/servers/redis
#先创建一下文件夹
mkdir log
mkdir data
vi redis.conf（以下修改的东西前面都没#）
bind 127.0.0.1 master
daemonzie yes
logfile "/export/servers/redis/log/redis/log"
dir /export/servers/redis/data
```

**7.启动redis**

```
cd /export/servers/redis
src/redis-server redis.conf
#查看
ps aux | grep redis
```

**8.关闭redis**

```
src/redis-cli -h master -p 6379 shutdown
```

**9.连接redis客户端**

```
cd /export/servers/redis
src/redis-server redis.conf
#连接客户端
src/redis-cli -h 192.168.95.130
```

