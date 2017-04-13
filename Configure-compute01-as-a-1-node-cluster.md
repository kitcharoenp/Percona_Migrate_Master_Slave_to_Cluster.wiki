# [Configuring Nodes for Write-Set Replication](https://www.percona.com/doc/percona-xtradb-cluster/LATEST/install/apt.html#apt)

If you are running Debian or Ubuntu, add the following configuration variables to /etc/mysql/my.cnf on the first node:

```
wsrep_provider=/usr/lib/libgalera_smm.so

wsrep_cluster_name=pxc-cluster
wsrep_cluster_address=gcomm://10.10.10.21,10.10.10.22,10.10.10.20

wsrep_node_name=pxc1
wsrep_node_address=10.10.10.21

wsrep_sst_method=xtrabackup-v2
wsrep_sst_auth=sstuser:passw0rd@state_trf

pxc_strict_mode=ENFORCING

binlog_format=ROW
default_storage_engine=InnoDB
innodb_autoinc_lock_mode=2
```