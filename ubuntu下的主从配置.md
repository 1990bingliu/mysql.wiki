
### step.3 创建从机的同步复制帐户

```
mysql -uroot -p
mysql> grant replication slave on *.* to 'repl'@'10.0.2.%' identified by '123';
mysql> flush privileges;

```

### step.4 