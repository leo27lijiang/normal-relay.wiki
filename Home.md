## 概述
Databus是LinkedIn开源的一款分布式数据库同步系统(a source-agnostic distributed change data capture system)，设计的时候是支持多数据库的，目前支持MySql/Oracle数据库作为源，数据导入的目的数据库类型不受限制。

## Databus结构
Databus主要有3种节点:Relay，Client和Bootstrap，这里简单介绍下，详细的说明请参考官方的说明。
 1. Relay
   relay是Databus很重要的部分，relay是直接与源数据库打交道的部分，负责从源数据库获取变更的数据，可以由多个relay分别对应不同的数据库。
 1. Client
   client是变更数据的消费方，client从relay获取变更的数据(DatabusEvent)，导入到目标数据库。
 1. Bootstrap
   Bootstrap是一种特殊的client，它同样从relay获取变更的数据，同时存储在一直Mysql库中，方便client追溯久远的数据。

## Mysql数据抓取
Mysql的数据抓取比较简单
 1. 创建一个slave的帐号，因为binlog日志分析是基于主从复制的模式来实现的
 1. 开启Mysql的binlog日志，设置日志名称，这个名称是后面需要用到的，默认mysql-bin，注意，binlog日志默认是不开启的，开启后需要重启mysql服务
 1. 设置binlog日志格式为ROW，默认是STATEMENT。binlog_format  = ROW ，只有ROW模式才会记录受影响的行数，Databus默认只获取影响行数的事件
 1. 配置数据源(relay)，如下:
  ```
{
    "name" : "boss",
    "id"  : 1,
    "uri" : "mysql://repl%2F123456@localhost:3306/1/mysql-bin",
    "slowSourceQueryThreshold" : 2000,
    "sources" :
    [
        {
        "id" : 40,
        "name" : "com.lefu.boss.goods",
        "uri": "boss.GOODS",
        "partitionFunction" : "constant:1"
         }
    ]
}
  ```
  uri的格式为：mysql://用户%2F密码@host:port/serverID/binlog文件名称
  另外需要注意sources里对应数据源的uri，必需带上数据库名称，格式为 db.table 
 1. 准备relay的数据表序列化描述文件，放置在relay的schemas_registry目录，一个文件代表一个数据库表的序列化描述
 1. 对于Mysql的数据抓取，很多数据类型在Avro序列化时会被转换为string

