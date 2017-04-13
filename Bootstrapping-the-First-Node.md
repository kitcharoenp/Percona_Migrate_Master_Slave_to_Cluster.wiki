# Bootstrapping the First Node
[Bootstrapping the First Node](https://www.percona.com/doc/percona-xtradb-cluster/LATEST/bootstrap.html#bootstrap)

```
mysql@pxc1> CREATE USER 'sstuser'@'localhost' IDENTIFIED BY 'passw0rd';
mysql@pxc1> GRANT RELOAD, LOCK TABLES, PROCESS, REPLICATION CLIENT ON *.* TO
  'sstuser'@'localhost';
mysql@pxc1> FLUSH PRIVILEGES;
```