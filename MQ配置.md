## 说明
    MQ采用rabbitmq；

## virtual-host:/

## MQ服务地址

````
    ip             port      username      password
   项目部署地址      5672        dev           dev 
   
````

## 接受设备信息MQ

````
queues=topic.deviceInfoMessage

````

### 消息格式: json字符串
eg:
````
{"deviceId":"devi001","deviceName":"台灯","deviceType":"01","humidity":100,"intensity":100,"temperature":35}

````




## 发送指令MQ

````
queues=topic.deviceEventMessage

````

### 消息格式: json字符串
eg:
````
待接受者自定义
````