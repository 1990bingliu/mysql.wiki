# mysql重置root密码步骤:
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