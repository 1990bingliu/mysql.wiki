### 使用REPLACE函数，可替换查询结果的内容

select REPLACE(user_name,'a','c') as new_name from table

查询user_name字段，把内容中包含有'a'，的替换成'c'