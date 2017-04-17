for more information read [Bootstrapping the First Node](https://www.percona.com/doc/percona-xtradb-cluster/LATEST/bootstrap.html#bootstrap) from Percona

### Restarting a bootstrapped node with systemd is weird:
```
ubuntu@compute01:~$ sudo /etc/init.d/mysql bootstrap-pxc
```

## To make sure that the cluster has been initialized, run the following:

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

### Are cluster replication events being generated?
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
