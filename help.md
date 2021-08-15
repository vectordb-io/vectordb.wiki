# <center>help</center>

* 控制台命令演示

```
(vector-cli) 127.0.0.1:38000> help
 -----------------------------------------------------------------------------------------
 console command example:

 1. simple commands:
 help
 info
 ping
 exit
 quit
 version
 show tables

 2. complex commands:

 2.1 create table

 * whole parameters
 create table {"table_name":"test_table_dim10", "dim":10, "partition_num":8, "replica_num":1}

 * use default parameters, partition_num = 1, replica_num = 1
 create table {"table_name":"test_table_dim10", "dim":10}

 2.2 desc

 * desc table_name
 desc test_table_dim10

 * desc partition_name
 desc test_table_dim10#partition_0

 * desc replica_name
 desc test_table_dim10#partition_0#replica_0

 2.3 put

 * whole parameters
 put {"table_name":"test_table_dim10", "key":"key0_test", "vector":[1.13, 2.25, 3.73, 4.99, 3.28, 4.22, 6.21, 9.44, 8.12, 5.23], "attach_value1":"attach_value1", "attach_value2":"attach_value2", "attach_value3":"attach_value3"}

 * use default parameters, attach_value1="", attach_value2="", attach_value3=""
 put {"table_name":"test_table_dim10", "key":"key0_test", "vector":[1.13, 2.25, 3.73, 4.99, 3.28, 4.22, 6.21, 9.44, 8.12, 5.23]}

 2.4 build index

 * whole parameters
 build index {"table_name":"test_table_dim10", "index_type":"annoy", "distance_type":"cosine"}
 build index {"table_name":"test_table_dim10", "index_type":"annoy", "distance_type":"inner_product"}
 build index {"table_name":"test_table_dim10", "index_type":"annoy", "distance_type":"euclidean"}

 * notice: the "knn_graph" is just for test accuracy, don't use it on line!!!
 build index {"table_name":"test_table_dim10", "index_type":"knn_graph", "k":20}

 * use default parameters, index_type = annoy, distance_type = cosine
 build index test_table_dim10

 2.5 keys
 * whole parameters
 keys {"table_name":"test_table_dim10", "begin":0, "limit":20}

 * use default parameters, begin = 0, limit = 20
 keys test_table_dim10

 2.6 get

 * whole parameters
 get {"table_name":"test_table_dim10", "key":"key0_test"}

 2.7 getknn

 * whole parameters
 getknn {"table_name":"test_table_dim10", "key":"key0_test", "limit":20, "index_name":"test_table_dim10#annoy#timestamp"}

 * use default parameters, use the newest index
 getknn {"table_name":"test_table_dim10", "key":"key0_test", "limit":20}

 2.8 distance key, calculate the distance between the vector of key1 and the vector of key2 in one table

 * whole parameters
 distance key {"table_name":"test_table_dim10", "key1":"key0_test", "key2":"key1_test", "distance_type":"cosine"}
 distance key {"table_name":"test_table_dim10", "key1":"key0_test", "key2":"key1_test", "distance_type":"inner_product"}
 distance key {"table_name":"test_table_dim10", "key1":"key0_test", "key2":"key1_test", "distance_type":"euclidean"}

 * use default parameters, distance_type = cosine
 distance key {"table_name":"test_table_dim10", "key1":"key0_test", "key2":"key1_test"}

 * simple format, distance key table_name key1 key2 distance_type
 distance key test_table_dim10 key0_test key1_test cosine
 distance key test_table_dim10 key0_test key1_test inner_product
 distance key test_table_dim10 key0_test key1_test euclidean

 * simple command, use default parameters, distance_type = cosine
 distance key test_table_dim10 key0_test key1_test

 2.9 distance vector, calculate the distance between vector1 and vector2

 * whole parameters
 distance vector {"vector1":[1.13, 2.25, 3.73, 4.99, 3.28, 4.22, 6.21, 9.44, 8.12, 5.23], "vector2":[28.63, 22.45, 3.93, 7.93, 4.21, 8.42, 7.29, 32.44, 44.12, 12.23], "distance_type":"cosine"}
 distance vector {"vector1":[1.13, 2.25, 3.73, 4.99, 3.28, 4.22, 6.21, 9.44, 8.12, 5.23], "vector2":[28.63, 22.45, 3.93, 7.93, 4.21, 8.42, 7.29, 32.44, 44.12, 12.23], "distance_type":"inner_product"}
 distance vector {"vector1":[1.13, 2.25, 3.73, 4.99, 3.28, 4.22, 6.21, 9.44, 8.12, 5.23], "vector2":[28.63, 22.45, 3.93, 7.93, 4.21, 8.42, 7.29, 32.44, 44.12, 12.23], "distance_type":"euclidean"}

 * use default parameters, distance_type = cosine
 distance vector {"vector1":[1.13, 2.25, 3.73, 4.99, 3.28, 4.22, 6.21, 9.44, 8.12, 5.23], "vector2":[28.63, 22.45, 3.93, 7.93, 4.21, 8.42, 7.29, 32.44, 44.12, 12.23]}

 2.10 drop table
 drop table test_table_dim10

 2.11 drop index

 * whole parameters
 drop index {"index_names":["test_table_dim10#annoy#1628842057", "test_table_dim10#annoy#1628840769"]}

 * drop one index
 drop index test_table_dim10#annoy#timestamp

 2.12 leave index

 * leave the newest count indexes of the table, drop the others
 leave index test_table_dim10 3

 -----------------------------------------------------------------------------------------

```
