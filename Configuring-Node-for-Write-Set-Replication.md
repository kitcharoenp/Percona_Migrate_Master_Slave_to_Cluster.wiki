read this for more information about [Configuring Nodes for Write-Set Replication](https://www.percona.com/doc/percona-xtradb-cluster/LATEST/install/apt.html#apt)

### Crate a SST user and privileges on **Master** and **Slave**
[They are set at a system level and only apply to system users](https://www.percona.com/doc/percona-xtrabackup/2.4/using_xtrabackup/privileges.html)
1. Create a user for [State Snapshot Transfer](https://www.percona.com/doc/percona-xtradb-cluster/5.7/manual/state_snapshot_transfer.html) on master and provide necessary privileges for it
```
mysql@master> CREATE USER 'sstuser'@'localhost' IDENTIFIED BY 'passw0rd@state_trf';
mysql@master> GRANT RELOAD, LOCK TABLES, PROCESS, REPLICATION CLIENT ON *.* TO
  'sstuser'@'localhost';
mysql@master> FLUSH PRIVILEGES;
```

2. Create a user for SST on slave and provide necessary privileges for it
```
mysql@compute01> CREATE USER 'sstuser'@'localhost' IDENTIFIED BY 'passw0rd@state_trf';
mysql@compute01> GRANT RELOAD, LOCK TABLES, PROCESS, REPLICATION CLIENT ON *.* TO
  'sstuser'@'localhost';
mysql@compute01> FLUSH PRIVILEGES;
```

3. Identify replication slave lag that seconds_behind_master value is 0
```
mysql@compute01> show slave status \G
*************************** 1. row ***************************
               Slave_IO_State: 
                  ...        : ...
                  Master_Port: 3306
              Master_Log_File: 0.000769
          Read_Master_Log_Pos: 25529942
               Relay_Log_File: compute01-relay-bin.000008
                Relay_Log_Pos: 40583
        Relay_Master_Log_File: 0.000769
             Slave_IO_Running: No
            Slave_SQL_Running: No
                  ...        : ...
        Seconds_Behind_Master: 0
                  ...        : ...
```


### Configuring Slave Node for Write-Set Replication.
1. Stop the mysql service:
```
ubuntu@compute01:~$ sudo systemctl stop mysql.service 
```

2. Add the following configuration variables to /etc/mysql/my.cnf on the first slave node:

```
[mysqld]
#
server-id             = 21
#
# Allow incoming standard MySQL replication events be replicated 
# to throughout the cluster
log_slave_updates
#
# 
# Configuring Nodes for Write-Set Replication
#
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
innodb_locks_unsafe_for_binlog  = ON

```