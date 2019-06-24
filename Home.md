Welcome to the yavijava wiki!
Rabbitmq对网路分区非常的敏感，当发生网络分区时，往往需要对Rabbitmq进行重启操作。下面描述分区处理的方式。

### 重启Rabbitmq

处理rabbitmq分区最简单的方法是重启rabbitmq， 一般通过以下的命令进行：
- 先确认网络相关的服务在ocf脚本中没有对rabbitmq的连接有依赖（主线上已经更新）
- $ pcs resource disable ksc-os-rabbitmq-clone
- 确保rabbitmq服务已经停止后， 再启动rabbitmq服务： $  pcs resource enable ksc-os-rabbitmq-clone
- 通过以下的命令确保rabbitmq集群服务正常： $ rabbitmqctl cluster_status
- 通过各个组件的service-list命令查看openstack服务状态， 有些服务可能需要重启。


### 重建Rabbitmq

有些情况下，rabbitmq并不能正常的启动，我们可以通过重建的方式重新启动， 步骤如下，以下操作在三个控制节点都执行：

- 备份各个节点的rabbitmq数据目录：$ cp -r /var/lib/rabbitmq /var/lib/rabbitmq.bak2019
- 清空rabbitmq数据目录： $ rm -rf /var/lib/rabbitmq/*
- 确保各个节点的 /var/lib/rabbitmq/.erlang.cookie 值都是一致的。
- 接下来在controller1上执行： $  startRabbitmq --all
- 接下来一次在剩下控制节点上执行： $ startRabbitmq --join
- 通过以下命令确保集群服务正常： $ rabbitmqctl cluster_status

### 不影响业务重建RabbitMQ

先在分区节点执行，修复分区问题，再在异常节点执行，修复异常问题
```sh
pcs resource ban ksc-os-rabbitmq-clone controller3.ksc
rabbitmqctl forget_cluster_node rabbit@controller3
rm -rf /var/lib/rabbitmq/*
startRabbitmq --join
rabbitmqctl cluster_status
```
