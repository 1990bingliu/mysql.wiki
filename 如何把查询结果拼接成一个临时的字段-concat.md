### 通过concat函数，把结果拼接成一个字段
mysql 的concat函数可以实现数据库中字段的自由拼接 并且保存成临时字段

'''
select id,username,concat( id, '-' , username) as truename from pri_admins;
'''