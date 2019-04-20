### mysql中直接查询json字段的指定key的值

实例：
```
SELECT param->'$.user_name' as user_info FROM user_table;
```

param为user_table表的一个字段，当中存的是JSON字符串，user_name是该JSON字符串中的一个key值

### 方法2
SELECT json_extract(字段名,'$.json结构') FROM 表名;



### 注意1
如果json里有双引号，那这样取出来的数据也带双引号，要去掉就使用REPLACE函数
```
SELECT REPLACE(param->'$.user_name','"','') as user_info FROM user_table;
```

### 注意2
只有MySQL5.7及以上版本才支持json数据的操作