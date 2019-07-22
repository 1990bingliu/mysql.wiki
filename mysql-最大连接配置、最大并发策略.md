# mysql到支持的最大并发量
网上有业内人士说mysql最大支持500~1000的并发量。


## 一、最大连接数

`Can not connect to MySQL server. Too many connections -mysql 1040错误`

### 如何查看当前mysql设置的最大连接数

`$ mysql > show variables like 'max_connections'` 查看当前最大连接

`$ mysql > set global max_connections=1000;`      设置当前最大连接，mysql重启后失效

### 如何查看响应的最大连接数呢
`$ mysql > show global 'Max_used_connections'`  查看响应的最大连接数，即实际生产环境下的历史最大连接数

### 设置的最大连接数是否合理呢
Max_used_connections / max_connections * 100% ≈ 85%

最大连接数占上限连接数的85%左右，如果发现比例在10%以下，MySQL服务器连接数上限设置的过高了，则应把max_connections调低。

### 如何修改配置文件，配置文档在哪里
`/etc/mysql/mysql.conf.d`
```
[mysqld]

interactive_timeout =60 // 交互连接（mysql-client）的过期时间。
wait_timeout =30 // 长连接的过期时间时间。 这个一定要改啊！默认是8个小时。 如果请求量大点，很快连接数就占满了。
max_connections = 100 //最大连接数，可以认为是连接池的大小
```


## 二、最大并发数
### 如何查看当前最大并发数
`$ mysql> show status like 'threads%';`
```
Variable_name         Value
Threads_cached        26   ## mysql管理的线程池中还有多少可以被复用的资源
Threads_connected     6    ## 打开的连接数
Threads_created       89   ## 表示创建过的线程数，如果发现Threads_created值过大的话，表明MySQL服务器一直在创建线程，
                           ## _这也是比较耗资源，可以适当增加配置文件中thread_cache_size值，查询服务器
Threads_running       1    ## 激活的连接数，这个数值一般远低于connected数值，准确的来说，Threads_running是代表当前并发数


show variables like 'thread_cache_size';  ## 查看线程池的数呢
Variable_name         Value
thread_cache_size     32   ## mysql管理的线程池设数，ubuntu下默认值为8
```


thread_cache_size = Threads_cached + Threads_connected

### 三、如何查看最大文件打开数

`mysql> show variables like '%open_files_limit%';` 查看当前设置的最大文件打开数
```
+------------------+-------+
| Variable_name    | Value |
+------------------+-------+
| open_files_limit | 65535 |
+------------------+-------+

mysql> show variables like 'innodb_open_files';
+-------------------+-------+
| Variable_name     | Value |
+-------------------+-------+
| innodb_open_files | 300   |
+-------------------+-------+
```

查看当前打开的文件描述(FD)符数
```
mysql> show status like 'open_files';
+---------------+-------+
| Variable_name | Value |
+---------------+-------+
| Open_files    | 24    |
+---------------+-------+
```

`mysql> show status like 'opened_files';` 查看历史文件打开数
```
+---------------+-------+
| Variable_name | Value |
+---------------+-------+
| Opened_files  | 51412 |
+---------------+-------+
```

这3个参数的关系可以总结如下,为保证性能，你应当设置为如下值：
max_connections*你的表数目 = table_open_cache <=open_files_limit< ulimit -n
innodb_open_files<ulimit -n


### 四、如何查看最大表的打开数
通过`$ status;`可以查看到当前的`open tables`,该值不是独立表的打开数，有可能多个线程打开同一个表，注意，打一个表需要两个文件描述符。

`mysql> show status like 'open_tables';` 查看当前打开的表数量
```
+---------------+-------+
| Variable_name | Value |
+---------------+-------+
| Open_tables   | 256   |
+---------------+-------+
```
`mysql> show variables like 'table_open_cache';` 查看可同时打开的缓存表最大值，表所有mysql线程一共能同时打开256个表。
```
+------------------+-------+
| Variable_name    | Value |
+------------------+-------+
| table_open_cache | 256   |
+------------------+-------+
```
**如何设置 table_open_cache的值呢：max_connections*你的表数目 = table_open_cache <=open_files_limit**

`mysql> show global status like 'opened_tables';`  查看，这个值一般比较大
```
+---------------+-------+
| Variable_name | Value |
+---------------+-------+
| Opened_tables | 10459 |
+---------------+-------+
```
其中open_tables表示当前打开的table总和，即所有connection打开的table总数。
opened_tables表示打开过的表的数量总和，只有show global status才能看到它的值。这是个计数器，Opened_tables/Uptime的值过大说明table_open_cache过小，导致一些table对象（即下文说的table对象）经常会刷出server层，需要的时候再创建，最终导致此计数过大。

`mysql> show variables like 'max_tmp_tables';` 查看单个客户端连接能打开的临时表的数目
```
+----------------+-------+
| Variable_name  | Value |
+----------------+-------+
| max_tmp_tables | 32    |
+----------------+-------+
```


## 总结
### 最大连接`max_connections`,`max_used_connections`
`max_used_connections`用来衡量 `max_connections` 是否设置合理，max_used_connections、max_connections*100%<85%

### 最大线程并发 `Threads_cached`,`Threads_connected`,`Threads_created`,`Threads_running`,`thread_cache_size`
`Threads_created`用来衡量`thread_cache_size`设置得是否合理，当`Threads_created`远远大于`thread_cache_size`，则表`thread_cache_size`经常不够用，经常在临时创建新的线程

### 最大文件打开数 `open_files_limit`,`Open_files`,`Opened_files`
max_connections*你的表数目 = table_open_cache <=open_files_limit< ulimit -n
innodb_open_files<ulimit -n

### 最大表打开数 `Open_tables`,`Opened_tables`,`table_open_cache`,`max_tmp_tables`
`Opened_tables`用来衡量`table_open_cache`设置得是否合理，当`Opened_tables`过大，则表`table_open_cache`不够用
