full instruction red [this](https://github.com/percona/xtradb-cluster-tutorial/blob/master/instructions/01-Migrate%20Master%20Slave%20to%20Cluster.rst#success-at-last)

* Checking mysql error log on bootstraped node (pxc1)
```
ubuntu@compute01:~$ sudo tail /var/log/mysql/error.log 
WSREP_SST: [INFO] Total time on donor: 0 seconds (20170417 14:24:14.774)
WSREP_SST: [INFO] Cleaning up temporary directories (20170417 14:24:14.780)
2017-04-17T07:24:14.785651Z 0 [Note] WSREP: 1.0 (pxc1): State transfer to 0.0 (pxc2) complete.
2017-04-17T07:24:14.785685Z 0 [Note] WSREP: Shifting DONOR/DESYNCED -> JOINED (TO: 470017)
2017-04-17T07:24:14.801583Z 0 [Note] WSREP: Member 1.0 (pxc1) synced with group.
2017-04-17T07:24:14.801608Z 0 [Note] WSREP: Shifting JOINED -> SYNCED (TO: 470017)
2017-04-17T07:24:14.801678Z 2 [Note] WSREP: Synchronized with group, ready for connections
2017-04-17T07:24:14.801721Z 2 [Note] WSREP: wsrep_notify_cmd is not defined, skipping notification.
2017-04-17T07:27:13.530899Z 0 [Note] WSREP: 0.0 (pxc2): State transfer from 1.0 (pxc1) complete.
2017-04-17T07:27:14.293399Z 0 [Note] WSREP: Member 0.0 (pxc2) synced with group.

``` 

* Checking cluster status on bootstraped node (pxc1) 
```
mysql@pxc1> show status like 'wsrep%';
+------------------------------+--------------------------------------+
| Variable_name                | Value                                |
+------------------------------+--------------------------------------+
| ***                          | ***                                  |
| wsrep_local_state            | 4                                    |
| wsrep_local_state_comment    | Synced                               |
| ***                          | ***                                  |
| wsrep_incoming_addresses     | 10.10.10.22:3306,10.10.10.21:3306    |
| ***                          | ***                                  |
| wsrep_cluster_size           | 2                                    |
| ***                          | ***                                  |
| wsrep_cluster_status         | Primary                              |
| wsrep_connected              | ON                                   |
| wsrep_local_bf_aborts        | 0                                    |
| ***                          | ***                                  |
| wsrep_ready                  | ON                                   |
+------------------------------+--------------------------------------+
60 rows in set (0.00 sec)

```

* Checking mysql error log on adding node (pxc2) 
```
```