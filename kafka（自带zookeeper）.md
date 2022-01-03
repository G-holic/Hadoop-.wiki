# kafka搭建（自带zookeeper）

1. **环境准备**

   | kafka版本：kafka_2.11-1.0.0.tgz |
   | ------------------------------- |

2. **安装部署**

   - **kafka安裝**

     ```
     cd /export/servers/
     tar -zxvf kafka安装包 #解压
     rm -rf kafka安装包
     mv kafka解压后的包名 kafka
     ```

     ------

     - **自定义目录：**

     | 首先新建kafka的日志目录和zookeeper数据目录，因为这两项默认放在tmp目录，而tmp目录中内容会随重启而丢失,所以我们自定义以下目录: |
     | ------------------------------------------------------------ |

     ```
     mkdir /export/servers/kafka/zookeeper	#创建zookeeper数据目录
     mkdir /export/servers/kafka/log			#创建日志目录
     mkdir /export/servers/kafka/log/zookeeper	#创建zookeeper日志目录
     //mkdir /export/servers/kafka/kafka		#创建kafka日志目录
     mkdir /export/servers/kafka/log/kafka
     ```

   - **zookeeper配置**

     | 进入config目录下，修改关键配置如下，3台服务器的zookeeper.properties配置文件都一样 |
     | ------------------------------------------------------------ |

     ```
     #修改为⾃定义的zookeeper数据⽬录
     dataDir=/export/servers/kafka/zookeeper
     #修改为⾃定义的zookeeper⽇志⽬录
     dataLogDir=/export/servers/kafka/log/zookeeper
     # 端⼝
     clientPort=2181
     maxClientCnxns=0
     #Leader-Follower初始通信时限 tickTime*10
     initLimit=10
     #Leader-Follower同步通信时限 tickTime*5
     syncLimit=5
     #设置broker Id的服务地址
     server.0=master:2888:3888
     server.1=slave1:2888:3888
     server.2=slave2:2888:3888
     ```

     | 在各台服务器的zookeeper数据目录(/export/servers/kafka/zookeeper）添加myid文件 |
     | ------------------------------------------------------------ |

     ```
     cd /export/servers/kafka/zookeeper
     vi myid
     0		#zookeeper.properties中的broker  id 对于主机的内容。例如server.0,就是myid添加内容0，以此类推
     ```

   - **kafka配置**

     | 进入config目录下，修改server.properties文件              |
     | -------------------------------------------------------- |
     | 注意：3台服务器都要配置，其中broker.id不一样，其他都一样 |

     ```
     cd /export/servers/kafka/config
     vi server.properties
     # broker 的全局唯⼀编号，不能重复 每台机器独⽴⼀个
     broker.id=0
     # 配置三台服务zookeeper连接地址
     zookeeper.connect=master:2181,slave1:2181,slave2:2181
     #每台都要改：1.master:9092	2.slave1:9092	3.slave2:9092
     # The address the socket server listens on. It will get the value returned from 
     # java.net.InetAddress.getCanonicalHostName() if not configured.
     #   FORMAT:
     #     listeners = listener_name://host_name:port
     #   EXAMPLE:
     #     listeners = PLAINTEXT://your.host.name:9092
     listeners=PLAINTEXT://master:9092
     #port=9092
     # Hostname and port the broker will advertise to producers and consumers. If not set, 
     # it uses the value for "listeners" if configured.  Otherwise, it will use the value
     ```

   - **添加环境变量**

     ```
     vi /etc/profile
     #最后面添加
     export KAFKA_HOME=/export/servers/kafka
     export PATH=$PATH:$KAFKA_HOME/bin
     ```

   - **分发相关kafka和环境变量到其它两台机器上**

     ```
     scp -r /export/servers/kafka root@slave1:/export/servers
     scp -r /export/servers/kafka root@slave2:/export/servers
     scp /etc/profile root@slave1:/etc
     scp /etc/profile root@slave2:/etc
     ```

   - **slave1和slave2的修改**

     ```
     #slave1
     cd /export/servers/kafka/zookeeper
     vi myid
     1
     #slave2
     cd /export/servers/kafka/zookeeper
     vi myid
     2
     ```

     ```
     #修改 slave1 slave2机器中的中的 server.properties
     #slave1
     cd /export/servers/kafka/config
     vi server.properties
     broker.id=1
     #slave2
     cd /export/servers/kafka/config
     vi server.properties
     broker.id=2
     ```

3. **启动zookeeper**

   | 注意：第一台和第二台服务器启动的时候，会报Connection refused，等三台都启动了就不报错了 |
   | ------------------------------------------------------------ |

   ```
   cd /export/servers/kafka
   nohup bin/zookeeper-server-start.sh config/zookeeper.properties >log/zookeeper/zookeeper.log 2>1 &		#报错写入日志文件
   
   ```
   
4. **启动kafka**

   ```
   cd /export/servers/kafka
   nohup bin/kafka-server-start.sh config/server.properties >log/kafka/kafka.log 2>1 &
   ```
   
5. **kafka测试验证**

   | 前提：分别启动三台机器的zookeeper，三台机器的zookeeper都启动成功后，再分别启动三台机器的kafka |
   | ------------------------------------------------------------ |

   - 进入kafka的根目录

     ```
     cd /export/servers/kafka
     ```

   - 在某一台机器创建topic，命名为test（可自定义）

     ```
     cd bin/
     kafka-topics.sh --create --zookeeper master:2181 -topic test --partitions 3 --replication-factor 3
     ```

     ```
     命令解析： 
     --create：　　　　　　　　　 #指定创建topic动作 
     
     --topic：　　　　　　　　　　#指定新建topic的名称 
     
     --zookeeper： 　　　　　　　#指定kafka连接zk的连接url，该值和server.properties文件中的配置项{zookeeper.connect}一样
     --partitions 3　　　　　　 #指定当前创建的kafka分区数量，默认为1个
     --replication-factor 3　　#指定每个分区的副本集数量，不能大于 broker 节点数量，多了也没用，1个节点放>=2个副本挂了都完蛋。
     ```

   - 查看topic，确认topic创建成功

     ```
     kafka-topics.sh --zookeeper master:2181 --list
     ```

   - 查看topic，详细信息

     ```
     kafka-topics.sh --describe --zookeeper master:2181 --topic test
     ```

     可以描述为：`Topic分区数/副本数/副本Leader/副本ISR`等信息： 

     ![](C:\Users\hadoop\Desktop\2.png)

     ```
     “leader”：该节点负责该分区的所有的读和写，每个节点的leader都是随机选择的。
     　　“replicas”：备份的节点列表，无论该节点是否是leader或者目前是否还活着，只是显示。
     	“isr”：同步备份”的节点列表，也就是活着的节点并且正在同步leader					其中Replicas和Isr中的1,2,0就对应着3个broker他们的broker.id属性！
     ```

   - **在机器上创建生产者**

     ```
     cd /export/servers/kafka/bin
     kafka-console-producer.sh --broker-list slave1:9092 --topic test
     
     ```

   - **在另一台机器上创建消费者**

     ```
     cd /export/servers/kafka/bin
     kafka-console-consumer.sh --bootstrap-server master:9092   --topic test
     ```

     

