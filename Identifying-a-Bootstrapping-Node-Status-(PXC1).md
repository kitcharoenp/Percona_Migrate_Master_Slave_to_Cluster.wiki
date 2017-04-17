## Identifying a bootstrapping node status after it perform *State Snapshot Transfer* to adding node 
Full instruction read [this](https://github.com/percona/xtradb-cluster-tutorial/blob/master/instructions/01-Migrate%20Master%20Slave%20to%20Cluster.rst#success-at-last)

* Checking mysql error log on `/var/log/mysql/error.log`
```
ubuntu@pxc1:~$ sudo tail /var/log/mysql/error.log 
...
2017-04-17T07:24:14.785651Z 0 [Note] WSREP: 1.0 (pxc1): State transfer to 0.0 (pxc2) complete.
2017-04-17T07:24:14.785685Z 0 [Note] WSREP: Shifting DONOR/DESYNCED -> JOINED (TO: 470017)
...
2017-04-17T07:24:14.801608Z 0 [Note] WSREP: Shifting JOINED -> SYNCED (TO: 470017)
2017-04-17T07:24:14.801678Z 2 [Note] WSREP: Synchronized with group, ready for connections
...
2017-04-17T07:27:13.530899Z 0 [Note] WSREP: 0.0 (pxc2): State transfer from 1.0 (pxc1) complete.
2017-04-17T07:27:14.293399Z 0 [Note] WSREP: Member 0.0 (pxc2) synced with group.
``` 

* Checking cluster status
```
mysql@pxc1> show status like 'wsrep%';
+------------------------------+--------------------------------------+
| Variable_name                | Value                                |
+------------------------------+--------------------------------------+
| ...                          | ...                                  |
| wsrep_local_state            | 4                                    |
| wsrep_local_state_comment    | Synced                               |
| ...                          | ...                                  |
| wsrep_incoming_addresses     | 10.10.10.22:3306,10.10.10.21:3306    |
| ...                          | ...                                  |
| wsrep_cluster_size           | 2                                    |
| ...                          | ...                                  |
| wsrep_cluster_status         | Primary                              |
| wsrep_connected              | ON                                   |
| wsrep_local_bf_aborts        | 0                                    |
| ...                          | ...                                  |
| wsrep_ready                  | ON                                   |
+------------------------------+--------------------------------------+
60 rows in set (0.00 sec)

```

* Checking replication slave
```
mysql@pxc1> show slave status \G
*************************** 1. row ***************************
               Slave_IO_State: Waiting for master to send event
                  Master_Host: 172.20.20.201
                  Master_User: oamp00
                  Master_Port: 3306
                Connect_Retry: 60
              Master_Log_File: 0.000775
          Read_Master_Log_Pos: 497047670
               Relay_Log_File: compute01-relay-bin.000016
                Relay_Log_Pos: 168217019
        Relay_Master_Log_File: 0.000775
             Slave_IO_Running: Yes
            Slave_SQL_Running: Yes
```