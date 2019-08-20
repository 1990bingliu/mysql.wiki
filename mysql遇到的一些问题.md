## 数据库导入时，存在表则删除时报错（删除不成功）
```
存在外键关系时，必须先解除外键关系再删除，解决办法
1、修改数据库结构，删除所有外键
```

## 数据库导入时,SQLSTATE[HY000]: General error: 1366 Incorrect integer value
```
数据库配置问题，不允许插入空值（如整型的插入了""），解决办法：
1、修改配置mysql my.ini（sql-mode="NO_AUTO_CREATE_USER,NO_ENGINE_SUBSTITUTION"）
2、数据表结构修改，把相关字段设置成不为null默认值
```

## 导入数据时，未报错，只执行导入了一部份
```
php脚本执行超时，修改PHP执行时间限制，解决方案
1、修改php.ini配置 max_execution_time = 120;
2、ini_set("max_execution_time", "120");
3、set_time_limit(120);
```

## 使用php_zip.dll模块，php.ini开启后无反映
```
php_zip.dll下载的版本不对，或着,修改到了别的php.ini
1、用phpinfo(),差看一下Thread Safety，enable则为多线程安全,则应下载ts版的*.dll
2、在phpinfo()，看一下Configuration File (php.ini) Path  C:\WINDOWS
3、在phpinfo()，看一下 extension_dir 路径
```