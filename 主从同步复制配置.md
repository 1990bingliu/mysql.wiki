## 主从复制机制原理

Mysql服务器之间的主从同步是基于二进制日志机制，主服务器使用二进制日志来记录数据库的变动情况，从服务器通过读取和执行该日志文件
 
来保持和主服务器的数据一致。在使用二进制日志时，主服务器的所有操作都会被记录下来，然后从服务器会接收到该日志的一个副本。从服务器可
 
以指定执行该日志中的哪一类事件（譬如只插入数据或者只更新数据），默认会执行日志中的所有语句。每一个从服务器会记录关于二进制日志的信
 
息：文件名和已经处理过的语句，这样意味着不同的从服务器可以分别执行同一个二进制日志的不同部分，并且从服务器可以随时连接或者中断和服
 
务器的连接。主服务器和每一个从服务器都必须配置一个唯一的ID号（在my.cnf文件的[mysqld]模块下有一个server-id配置项），另外，每一个从
 
服务器还需要通过CHANGEMASTERTO语句来配置它要连接的主服务器的ip地址，日志文件名称和该日志里面的位置（这些信息存储在主服务器的数据库里）


## 主从配置步骤
### step.1 备份数据库
```
$ mysqldump -uroot -pmysql --all-databases --lock-all-tables > ~/master_db.sql
```

```
mysqldump 参数含义如下：
--all-databases ：导出所有数据库
--lock-all-tables ：执行操作时锁住所有表，防止操作时有数据修改
~/master_db.sql :导出的备份数据（sql 文件）位置，可自己指定
```


### step.2 配置master的my.cnf

`$sudo gedit /etc/mysql/mysql.conf.d/mysqld.cnf`

`mysql.cnf`配置如下：
```
[mysqld]

server-id = 2                    # 服务器唯一标识
log-bin = mysql-bin              # 日志文件名
log-bin-index = master-bin.index
binlog-do-db = mytest1           # 需要同步的数据库1
binlog-do-db = mytest2           # 需要同步的数据库2
binlog-ignore_db = mysql         # 不需要同步
binlog-ignore_db = sys           # 不需要同步
       

```
### step.3 创建从机的同步复制帐户

```
mysql -uroot -p
mysql> grant replication slave on *.* to 'repl'@'10.0.2.%' identified by '123';
mysql> flush privileges;

```

### step.4 重启mysql服务器
`$ sudo stemsysctl restart mysql.server`

查看master的状态
```
mysql -uroot -p

mysql> show master status;
+------------------+----------+-----------------+------------------+-------------------+
| File             | Position | Binlog_Do_DB    | Binlog_Ignore_DB | Executed_Gtid_Set |
+------------------+----------+-----------------+------------------+-------------------+
| mysql-bin.000002 |      154 | mytest1,mytest2 | mysql,sys        |                   |
+------------------+----------+-----------------+------------------+-------------------+

```

注意：File为使用的日志文件名字，Position为使用的文件位置，`mysql-bin.000002` 与 `154` 需要记录下来，从服务器上需要用上

### step.5 配置从服务器`mysqld.cnf`

```
relay-log = slave-relay-bin              #从主库中读取的log-bin到这里，slave靠执行这里的数据实现复制
relay-log-index = slave-relay-bin.index
#===============================
#master-host = 10.0.2.8
#master-user = repl
#master-password = 123
#master-port = 3306
#===============================
replicate-do-db = mytest1
replicate-ignore-db = mysql
```
**relay-log ：由IO thread线程从主库读取的二进制日志事件组成，该日志被Slave上的SQL thread线程执行，从而实现数据的复制。**

### step.6 启动同步复制
```
stop start;
change master to master_host='10.0.2.8',master_user='repl',master_password='123',master_log_file='mysql-bin.000002',master_log_pos=154;
start slave;
```

### step.7 查看从服务器启动情况
```
mysql> show processlist;
+----+-------------+-----------+------+---------+------+--------------------------------------------------------+------------------+
| Id | User        | Host      | db   | Command | Time | State                                                  | Info             |
+----+-------------+-----------+------+---------+------+--------------------------------------------------------+------------------+
|  3 | root        | localhost | NULL | Query   |    0 | starting                                               | show processlist |
| 54 | system user |           | NULL | Connect |   11 | Waiting for master to send event                       | NULL             |
| 55 | system user |           | NULL | Connect |  195 | Slave has read all relay log; waiting for more updates | NULL             |
+----+-------------+-----------+------+---------+------+--------------------------------------------------------+------------------+

```
使用`show slave status \G` 查看slave配置及状态详细信息 (`\G` 这个很有用，用来按一个字端一行来显示)
```
mysql> show slave status\G
*************************** 1. row ***************************
               Slave_IO_State: Waiting for master to send event
                  Master_Host: 10.0.2.8
                  Master_User: repl
                  Master_Port: 3306
                Connect_Retry: 60
              Master_Log_File: my-bin.000001
          Read_Master_Log_Pos: 369
               Relay_Log_File: slave-relay-bin.000002
                Relay_Log_Pos: 532
        Relay_Master_Log_File: my-bin.000001
             Slave_IO_Running: Yes
            Slave_SQL_Running: Yes
              Replicate_Do_DB: mytest1
          Replicate_Ignore_DB: mysql
           Replicate_Do_Table: 
       Replicate_Ignore_Table: 
      Replicate_Wild_Do_Table: 
  Replicate_Wild_Ignore_Table: 
                   Last_Errno: 0
                   Last_Error: 
                 Skip_Counter: 0
          Exec_Master_Log_Pos: 369
              Relay_Log_Space: 739
              Until_Condition: None
               Until_Log_File: 
                Until_Log_Pos: 0
           Master_SSL_Allowed: No
           Master_SSL_CA_File: 
           Master_SSL_CA_Path: 
              Master_SSL_Cert: 
            Master_SSL_Cipher: 
               Master_SSL_Key: 
        Seconds_Behind_Master: 0
Master_SSL_Verify_Server_Cert: No
                Last_IO_Errno: 0
                Last_IO_Error: 
               Last_SQL_Errno: 0
               Last_SQL_Error: 
  Replicate_Ignore_Server_Ids: 
             Master_Server_Id: 1
                  Master_UUID: 3009e63c-b012-11e8-bcc8-0800274d6ec9
             Master_Info_File: /var/lib/mysql/master.info
                    SQL_Delay: 0
          SQL_Remaining_Delay: NULL
      Slave_SQL_Running_State: Slave has read all relay log; waiting for more updates
           Master_Retry_Count: 86400
                  Master_Bind: 
      Last_IO_Error_Timestamp: 
     Last_SQL_Error_Timestamp: 
               Master_SSL_Crl: 
           Master_SSL_Crlpath: 
           Retrieved_Gtid_Set: 
            Executed_Gtid_Set: 
                Auto_Position: 0
         Replicate_Rewrite_DB: 
                 Channel_Name: 
           Master_TLS_Version: 
```

如status的以下几个状态是这样则表同步成功

* Slave_IO_State: Waiting for master to send event
* Slave_SQL_Running_State: Slave has read all relay log; waiting for more updates
* Slave_IO_Running: Yes
* Slave_SQL_Running: Yes



## 配置过程中的坑
1. 配置文件地址

一开始以为是 `/etc/mysql/conf.d/mysql.cnf` 发现里面只有 `[mysql]` 这一项，于是在后面加配置。后来发现，mysql无法远程登录，于是想到 `bind address` 这一项需要注释掉，想想这个配置文件是空，去哪里注释呢，这不科学啊。开始觉得应该还有一个默认的配置文件，即`/etc/mysql/mysql.conf.d/mysqld.cnf` ，打开一看 配置信息都在这。

2. 配置从服务器后，无法正常同步

  1） `Slave_IO_Running：No` ：表 获取到主机的log-bin线程有问题，可能是网络问题、可能是与该线程相关的文件读取问题

  2） `Slave_SQL_Running:No` ：表 SQL执行线程有问题,需要解决SQL执行冲突


