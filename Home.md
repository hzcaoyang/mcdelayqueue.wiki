# 总体架构
![mcdelay_main_arch](https://github.com/hzcaoyang/mcdelayqueue/assets/8955450/b13babd3-9fe8-42db-ab37-a8db065a6c14)

# Broker，存储
Broker 集群配置. 如下, 配置2个 broker 集群:  
```
[
    {
        brokerClusterName: 'clusterA', brokers:['127.0.0.1:8989', '127.0.0.1:8990', '127.0.0.1:8991']
    },
    {
        brokerClusterName: 'clusterB', brokers:['127.0.0.1:8992', '127.0.0.1:8993', '127.0.0.1:8994']
    }
]
```
Topic 配置. 如下, 配置一个 TopicA, 有4个queue, Q0,Q1 位于 clusterA. Q2,Q3 位于 clusterB.  
```
[
    {
        topicName:'TopicA', 
        queueList:[
            {id:'Q0',cluster:'clusterA'},
            {id:'Q1',cluster:'clusterA'},
            {id:'Q2',cluster:'clusterB'}, 
            {id:'Q3',cluster:'clusterB'},
        ]
    }
]
```
## 数据流
## Checkpoint
## Consume Offset
# NameServer
## Broker 向 NameServer 汇报
# Producer
## Queue路由信息的Push和List
# Consumer
## 负载均衡
## 消息重试