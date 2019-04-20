### mysql中直接查询json字段的指定key的值

实例：
```
SELECT param->'$.user_name' as user_info FROM user_table;
```

param为user_table表的一个字段，当中存的是JSON字符串，user_name是该JSON字符串中的一个key值