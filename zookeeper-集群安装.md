
#快速搭建zookeeper 集群
1. 去zk 官网下载最稳定的zookeeper 安装包。（一定不要下载beta 版本的测试包）重要的的事情做三遍！！！ 附上下载链接[zookeeper 国内镜像地 
   址链接](http://mirrors.hust.edu.cn/apache/zookeeper/)。
2.  上传至liunx 服务器 解压  tar -zxvf filename.tar.gz , 解压到指定的文件夹 tar -zxvf filename.tar.gz   /opt/app/zookeeper/
3. 解压之后将zoo_sample.cfg 换成 zoo.cfg 文件才能正确的运行zk,zoo_sample.cfg 文件在zookeeper/conf/zoo_sample.cfg zoo.cfg
目录下。
4.集群配置文件如下：
  
 # 服务器之间或客户端与服务器之间维持心跳的时间间隔
 # tickTime以毫秒为单位。
 tickTime=2000
 # 集群中的follower服务器(F)与leader服务器(L)之间的初始连接心跳数
 initLimit=10
 # 集群中的follower服务器与leader服务器之间请求和应答之间能容忍的最多心跳数
 syncLimit=5
 # 快照保存目录
 # 不要设置为/tmp，该目录重新启动后会被自动清除
 dataDir=/home/hadoop/data/zookeeper/data
 # 日志保存目录
 dataLogDir=/home/hadoop/data/zookeeper/logs
 # 客户端连接端口
 clientPort=2181
 # 客户端最大连接数。
 # 根据自己实际情况设置，默认为60个
 # maxClientCnxns=60
 # 三个接点配置，格式为：
 #     server.服务编号=服务地址、LF通信端口、选举端口
 server.1=192.168.100.1:2888:3888
 server.2=192.168.100.2:2888:3888
 server.3=192.168.100.3:2888:3888
 创建myid 文件 创建方式（echo 1 > myid  或者vim myid  1 ） 即可

 在三台机器dataDir目录（ /home/hadoop/data/zookeeper/data 目录）下，分别生成一个myid文件，其内容分别为1，2，3。然后分别在这三台机器上启动zk进程，这样我们便将zk集群启动了起来。

启动 zk 命令 ./zkServer.sh start   // ./zkServer.sh start-foreground  查看日志方式启动
查看zk 状态命令 ././zkServer.sh status
关闭zk 命令 sudo netstat -atunlp | grep 2181
最后别忘了 开启 liunx 端口
iptables -I INPUT -p tcp --dport 2181 -j ACCEPT
iptables -I INPUT -p tcp --dport 2888 -j ACCEPT
iptables -I INPUT -p tcp --dport 3888 -j ACCEPT
保存端口
service iptables save  
停止防火墙
systemctl stop firewalld
启动防火墙
systemctl start firewalld

可以使用下面命令 链接一个zk 集群
bin/./zkCli.sh -server 192.168.229.160:2181,192.168.229.161:2181,192.168.229.162:2181，单机测试  bin/zkCli.sh -server 192.168.0.1:2181












