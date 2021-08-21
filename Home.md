
## 概述
* [概述](https://github.com/vectordb-io/vectordb/wiki/%E6%A6%82%E8%BF%B0)

## 整体架构
* [单机架构](https://github.com/vectordb-io/vectordb/wiki/%E5%8D%95%E6%9C%BA%E6%9E%B6%E6%9E%84)
* [集群架构](https://github.com/vectordb-io/vectordb/wiki/%E9%9B%86%E7%BE%A4%E6%9E%B6%E6%9E%84)
* [类图](https://github.com/vectordb-io/vectordb/wiki/%E7%B1%BB%E5%9B%BE)

## 分布式
* [元信息](https://github.com/vectordb-io/vectordb/wiki/%E5%85%83%E4%BF%A1%E6%81%AF)
* 分片
* 扩容
* 缩容
* 负载均衡
* 数据恢复

## 引擎
* 引擎结构
* 插件式索引
* 无感索引
* annoy索引源码分析

## 接口
* [接口形式](https://github.com/vectordb-io/vectordb/wiki/%E6%8E%A5%E5%8F%A3%E5%BD%A2%E5%BC%8F)
* 表操作类
    * [建表 create table](https://github.com/vectordb-io/vectordb/wiki/create_table)
    * [删表 drop table](https://github.com/vectordb-io/vectordb/wiki/drop_table)
* 索引操作类
    * [建立索引 build index](https://github.com/vectordb-io/vectordb/wiki/build_index)
    * 删除索引 
        * [drop index](https://github.com/vectordb-io/vectordb/wiki/drop_index)
        * [leave index](https://github.com/vectordb-io/vectordb/wiki/leave_index)
* 数据操作类
    * [插入向量 put](https://github.com/vectordb-io/vectordb/wiki/put_vector)
    * [查询向量 get](https://github.com/vectordb-io/vectordb/wiki/get_vector)
    * 删除向量 del
    * [相似度检索 getknn](https://github.com/vectordb-io/vectordb/wiki/getknn)
    * [获取key列表 keys](https://github.com/vectordb-io/vectordb/wiki/keys)
    * 计算向量之间的距离
        * [distance key](https://github.com/vectordb-io/vectordb/wiki/distance_key)
        * [distance vector](https://github.com/vectordb-io/vectordb/wiki/distance_vector)
* 其他
    * [help](https://github.com/vectordb-io/vectordb/wiki/help)
    * [ping](https://github.com/vectordb-io/vectordb/wiki/ping)
    * [info](https://github.com/vectordb-io/vectordb/wiki/info)
    * [desc](https://github.com/vectordb-io/vectordb/wiki/describe)
    * [show_tables](https://github.com/vectordb-io/vectordb/wiki/show-tables)
    * version
    * exit
    * quit

## SDK Demo
* [C++](https://github.com/vectordb-io/vectordb/wiki/CPP-Develop-Demo)
* Java
* Python
