# Flink搭建

1. **安装**

   ```
   cd /export/servers
   rz   #将flink安装包放入
   tar -zxvf flink安装包
   rm -rf flink安装包
   mv flink安装后的名字 flink
   ```

   | 如果出现权限问题，需要修改权限 |
   | ------------------------------ |

   ```
   chown -R root:root /export/servers/flink
   ```

2. **测试**

   - 准备文件/root/words.txt

     ```
     vi /root/words.txt
     #添加以下内容
     hello me you her
     hello me you
     hello me
     hello
     ```

   - 启动Flink本地“集群”

     ```
     cd /export/servers
     bin/start-cluster.sh
     ```

   - 使用jps可以查看到下面两个进程

     ```
     - TaskManagerRunner
     
     - StandaloneSessionClusterEntrypoint
     ```

   - 访问Flink的Web UI(浏览器打开)

     ```
     master的ip:8081
     ```

     | slot在Flink里面可以认为是资源组，Flink是通过将任务分成子任务并且将这些子任务分配到slot来并行执行程序。 |
     | ------------------------------------------------------------ |

   - 执行官方示例

     ```
     cd /export/servers/flink
     bin/flink run /export/servers/flink/examples/batch/WordCount.jar --input /root/words.txt --output /root/out
     ```

   - 停止Flink

     ```
     cd /export/servers/flink
     bin/stop-cluster.sh
     ```
   
   - 启动scala
   
     ```
     yum install git
     git clone https://github.com/apache/flink.git
     mvn clean package -DskipTests
     cd /export/servers/flink
     bin/start-scala-shell.sh local
     #退出scala交互页面
     :quit
     ```
   
     
   
     
   
     



