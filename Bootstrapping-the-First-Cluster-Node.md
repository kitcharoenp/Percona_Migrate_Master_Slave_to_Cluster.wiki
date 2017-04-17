for more information read [Bootstrapping the First Node](https://www.percona.com/doc/percona-xtradb-cluster/LATEST/bootstrap.html#bootstrap) from Percona

### Create a user for [State Snapshot Transfer](https://www.percona.com/doc/percona-xtradb-cluster/5.7/manual/state_snapshot_transfer.html) and provide necessary privileges for it
```
mysql@pxc1> CREATE USER 'sstuser'@'localhost' IDENTIFIED BY 'passw0rd@state_trf';
mysql@pxc1> GRANT RELOAD, LOCK TABLES, PROCESS, REPLICATION CLIENT ON *.* TO
  'sstuser'@'localhost';
mysql@pxc1> FLUSH PRIVILEGES;
```

To make sure that the cluster has been initialized, run the following:

```
mysql> show status like 'wsrep%';
+------------------------------+--------------------------------------+
| Variable_name                | Value                                |
+------------------------------+--------------------------------------+
| wsrep_local_state_uuid       | 439caad5-205e-11e7-a4f9-6aefd20136d3 |
| ...                          | ...                                  |
| wsrep_local_state            | 4                                    |
| wsrep_local_state_comment    | Synced                               |
| ...                          | ...                                  |
| wsrep_incoming_addresses     | 10.10.10.21:3306                     |
| ...                          | ...                                  |
| wsrep_cluster_size           | 1                                    |
| wsrep_cluster_state_uuid     | 439caad5-205e-11e7-a4f9-6aefd20136d3 |
| wsrep_cluster_status         | Primary                              |
| wsrep_connected              | ON                                   |
| ...                          | ...                                  |
| wsrep_ready                  | ON                                   |
+------------------------------+--------------------------------------+
60 rows in set (0.01 sec)
```

Are cluster replication events being generated?
```
mysql> show slave status \G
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
```

Stop the mysql service:
```
ubuntu@compute01:~$ sudo systemctl stop mysql.service
```

Allow incoming standard MySQL replication events be replicated to throughout the cluster 
Add `log-slave-updates` to compute01's my.cnf
```
#
server-id             = 21
#
# Allow incoming standard MySQL replication events be replicated 
# to throughout the cluster
log_slave_updates
#
#
```

Restarting a bootstrapped node with systemd is weird:
```
ubuntu@compute01:~$ sudo /etc/init.d/mysql bootstrap-pxc
```

Check cluster replication events being generated
```
mysql> show slave status \G
*************************** 1. row ***************************
               Slave_IO_State: Waiting for master to send event
                  Master_Host: 172.20.20.201
                  Master_Port: 3306
                Connect_Retry: 60
              Master_Log_File: 0.000769
          Read_Master_Log_Pos: 25707454
               Relay_Log_File: compute01-relay-bin.000011
                Relay_Log_Pos: 177824
        Relay_Master_Log_File: 0.000769
             Slave_IO_Running: Yes
            Slave_SQL_Running: Yes
```