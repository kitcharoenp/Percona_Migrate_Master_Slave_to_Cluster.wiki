for more information read [Bootstrapping the First Node](https://www.percona.com/doc/percona-xtradb-cluster/LATEST/bootstrap.html#bootstrap) from Percona

### Restarting a bootstrapped node with systemd is weird:

1. start the first node using the following command:
```
ubuntu@compute01:~$ sudo /etc/init.d/mysql bootstrap-pxc
```

2. Find out MySQL Is Running Or Not.
```
ubuntu@compute01:~$ sudo systemctl status mysql.service
[sudo] password for ubuntu: 
● mysql.service - LSB: Start and stop the mysql (Percona XtraDB Cluster) daemon
   Loaded: loaded (/etc/init.d/mysql; bad; vendor preset: enabled)
   Active: failed (Result: exit-code) since Mon 2017-04-17 07:08:31 ICT; 6h ago
     Docs: man:systemd-sysv-generator(8)
  Process: 31694 ExecStop=/etc/init.d/mysql stop (code=exited, status=0/SUCCESS)
  Process: 29791 ExecStart=/etc/init.d/mysql start (code=exited, status=1/FAILURE)

```
service loaded failed (but we cloud connect mysql server)

3. Connecting to the MySQL Server
```
ubuntu@compute01:~$ mysql -u root -p
Enter password: 
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 4998
Server version: 5.7.17-11-57 Percona XtraDB Cluster (GPL), Release rel11, Revision e2a7fdd, WSREP version 27.20, wsrep_27.20
```


### Identify the cluster has been initialized:

```
mysql@compute01> show status like 'wsrep%';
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
```
