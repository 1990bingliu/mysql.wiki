### 如何查看当前mysql设置的最大连接数

`$ mysql > show variables like 'max_connections'` 查看当前最大连接

`$ mysql > set global max_connections=1000;`      设置当前最大连接，mysql重启后失效


### 如何修改配置文件，配置文档在哪里
`/etc/mysql/mysql.conf.d`

```
[mysqld]

interactive_timeout =60 // 交互连接（mysql-client）的过期时间。
wait_timeout =30 // 长连接的过期时间时间。 这个一定要改啊！默认是8个小时。 如果请求量大点，很快连接数就占满了。
max_connections = 100 //最大连接数，可以认为是连接池的大小
```

3. php.ini 修改：
```
[MySql]
mysql.allow_persistent = On
mysql.max_persistent = 99 // 要小于mysql配置的最大连接数
mysql.max_links = 99 
```