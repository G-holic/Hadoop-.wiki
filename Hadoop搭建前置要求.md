
# Hadoop集群搭建-前置要求(先克隆)

1. **配置IP地址**

   ```
   vi /etc/sysconfig/network-scripts/ifcfg-ens33
   ```

   **添加下面内容**

   ```
   ONBOOT=yes
   BOOTRROT=static
   GATEWAY=网关
   NETMASK=子网掩码
   IPADDR=ip地址
   DNS1=8.8.8.8
   
   ```

2. **重启网络服务**

   ```
   service network restart
   ```

   (三台机器都要重启)

3. **修改主机名**

   ```
   hostnamectl set-hostname 主机名
   ```

   (三台机器都要修改)

4. **ip映射**

   ```
   vi /etc/hosts
   ```

   **添加下面内容**

   ```
   第一台ip地址 master
   第二台ip地址 slave1
   第三台ip地址 slave2
   ```

   (三台机器都要修改)

5. **ssh免密**

   ```
   ssh-keygen -t rsa
   ssh-copy-id 第一台机器
   ssh-copy-id 第二台机器
   ssh-copy-id 第三台机器
   ```

   (三台机器都要修改)

6. **关闭防火墙**

   ```
   systemctl stop firewalld
   systemctl disable firewalld (关闭开机重启)
   ```

7. **时钟同步（无网络不搞）**

   ```
   yum install ntpdate
   ntpdate cn.pool.ntp.org
   ```

8. **安装jdk**

   **卸载openjdk（有就卸载，无则继续）**

   ```
   rpm -e --nodeps java-1.8.0-openjdk-1.8.0.65-3.b17.el7.x86_64
   rpm -e --nodeps java-1.8.0-openjdk-headless-1.8.0.65-3.b17.el7.x86_64
   ```

   (三台机器都要卸载)

   **将jdk的安装包放入虚拟机**

   ```
   cd /export/servers
   rz
   ```

   **解压jdk**

   ```
   cd /export/servers/
   tar -zxvf /export/servers/
   rm -rf jdk压缩包（删除其压缩包）
   ```

   **改名**

   ```
   mv /export/servers/jdk的压缩包名字 修改后的名字
   ```

   **配置环境变量**

   ```
   vi /etc/profile
   ```

   **在文件最后添加以下内容**

   ```
   export JAVA_HOME=/export/servers/jdk
   export PATH=$PATH:$JAVA_HOME/bin
   export CLASSPATH=.:$JAVA_HOME/lib/dt.jar:$JAVA_HOME/lib/tools.jar
   ```

   **刷新环境变量**

   ```
   source /etc/profile
   ```

   **将第一台机器的jdk和配置文件复制到另外两台机器**

   **在第一台机器执行**

   ```
   scp -r /export/servers/jdk root@slave1
   scp -r /export/servers/jdk root@slave2
   scp /etc/profile root@slave1:/etc
   scp /etc/profile root@slave2:/etc
   ```

   **另外两台机器都要刷新环境变量**

   ```
   source /etc/profile
   ```

   