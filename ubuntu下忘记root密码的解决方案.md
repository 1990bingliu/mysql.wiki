### 方案一：使用mysql自带帐号登录修改root密码

先介绍一个文件/etc/mysql/debian.cnf.其主要内容如下：

里面有一个debian-sys-maint用户，这个用户只有Debian或Ubuntu服务器才有，所以如果您的服务器是Debain或Ubuntu，debian-sys-maint是个Mysql安装之后自带的用户，具体作用是重启及运行mysql服务。所以如果忘了root密码，可以通过这个用户来重设密码。下面介绍具体操作：


操作步骤

* 1.进入/etc/mysql/目录，并用root权限打开debian.cnf文件
```
> cd /etc/mysql

> sudo vim debian.cnf
```

* 2.使用这个文件中的用户名和密码进入mysql
```
> mysql -u debian-sys-maint -p


然后输入文件中的password值，即可进入mysql。
```

*3.选择mysql数据库（用户名和密码均存储在此数据库的user表中）
```
> use mysql;
```

*4.显示user表中的列
```
> show fields from user;  或者（describe user;）

authentication_string这列就是密码（注：以前的版本这个字段是password,如果是password下面的操作将authentication_string替换成password即可）
```
 

* 5.修改密码（修改密码为：123456）
```
> update mysql.user set authentication_string=password('123456') where user='root'
```

* 6. 退出
```
> exit
```
 

* 7. 重启mysql
```
$ service mysql restart

//或则exit mysql前，执行flush privileges，则可不用重启;
```

### 方案二：mysql重置root密码步骤:
* 管理员身份 打开cmd，关闭mysql
```
net stop mysql
```
* 打开一个cmd窗口输入，设置跳过mysql密码登录验证，注意这个cmd命令窗口不要关闭
```
mysqld --skip-grant-tables
```
* 重新登录mysql(此时，不需要密码登录了)
```
mysql -uroot
```
* 修改密码(修改为123456)
```
use mysql;
mysql> update user set authentication_string=password('123456') where user='root';
```
* 使之生效
```
flush privileges;
```
* 重启动mysql后，用root，123456登录