### 如何查看当前mysql设置的最大连接数

`$ mysql > show variables like 'max_connections'` 查看当前最大连接

`$ mysql > set global max_connections=1000;`      设置当前最大连接，mysql重启后失效


### 如何修改配置文件，配置文档在哪里
`/etc/mysql/mysql.conf.d`