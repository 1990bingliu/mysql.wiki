### 自己写的脚本执行 `mysqldump`备份mysql时，总是报错提示如下信息

自己写的脚本mysqldump如下：
```
mysqldump –uroot –p${mysqlRootPwd} ${dbName} > ${bakFolder}/${dbName}_i_bak_${tmpTime}.sql
```

报错信息如下
```
mysqldump: Got error: 1045: Access denied for user 'root'@'localhost' (using password: NO) when trying to connect
```

网上找了很多关于`mysql:Got error 1045` 的原因，都是帐号密码的问题，然而，我使用上面的帐号密码登录完成没有问题啊，查了很久完全没找到原因，于是一个个变量检查，发现变量都没问题。

然而，通过键盘手动敲击指令，发现确可以备份成功，什么原因？？？

最后对比脚本的指令与在终端敲入的指令，终于发现了魔鬼
```
mysqldump –uroot –p${mysqlRootPwd} ${dbName} > ${bakFolder}/${dbName}_i_bak_${tmpTime}.sql
mysqldump -uroot -p${mysqlRootPwd} ${dbName} > ${bakFolder}/${dbName}_i_bak_${tmpTime}.sql
```

就是那个'-'符号出了大问题，脚本的指令，是从网上复制过来修改的，`-`这个符号的编码格式不对，导致帐号密码一直提示不对

### 执行mysqldump 时报1449错
```
mysqldump: Got error: 1449: The user specified as a definer ('kungfu'@'%') does not exist when using LOCK TABLES
```