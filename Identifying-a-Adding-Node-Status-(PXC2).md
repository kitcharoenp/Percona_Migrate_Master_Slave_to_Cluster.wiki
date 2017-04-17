* Checking `/var/log/mysql/error.log`
```
ubuntu@pxc2:~$ sudo tail -n 100 /var/log/mysql/error.log
2017-04-17T07:27:13.439390Z 0 [Note] Beginning of list of non-natively partitioned tables
2017-04-17T07:27:13.439975Z 0 [Note] WSREP: 0.0 (pxc2): State transfer from 1.0 (pxc1) complete.
2017-04-17T07:27:13.440000Z 0 [Note] WSREP: Shifting JOINER -> JOINED (TO: 470017)
2017-04-17T07:27:13.471773Z 0 [Note] End of list of non-natively partitioned tables
2017-04-17T07:27:13.472327Z 0 [Note] /usr/sbin/mysqld: ready for connections.
Version: '5.7.17-11-57'  socket: '/var/run/mysqld/mysqld.sock'  port: 3306  Percona XtraDB Cluster (GPL), Release rel11, Revision e2a7fdd, WSREP version 27.20, wsrep_27.20
2017-04-17T07:27:14.202426Z 0 [Note] WSREP: Member 0.0 (pxc2) synced with group.
2017-04-17T07:27:14.202457Z 0 [Note] WSREP: Shifting JOINED -> SYNCED (TO: 470017)
2017-04-17T07:27:14.202553Z 2 [Note] WSREP: Synchronized with group, ready for connections
```

* Checking `innobackup.prepare.log`
```
ubuntu@pxc2:~$ sudo tail -n 100 /var/lib/mysql/innobackup.prepare.log
InnoDB: 5.7.13 started; log sequence number 164489440789
xtrabackup: starting shutdown with innodb_fast_shutdown = 1
InnoDB: FTS optimize thread exiting.
InnoDB: Starting shutdown...
InnoDB: Shutdown completed; log sequence number 164489440808
170417 14:27:12 completed OK!
```

* Restart mysql service
```
ubuntu@pxc2:~$ sudo systemctl restart mysql.service
ubuntu@compute02:~$ sudo systemctl status mysql.service
● mysql.service - LSB: Start and stop the mysql (Percona XtraDB Cluster) daemon
...
   Active: active (running) since Mon 2017-04-17 15:30:59 ICT; 2min 26s ago
...
Apr 17 15:30:59 compute02 systemd[1]: Starting LSB: Start and stop the mysql (Percona XtraDB Cluster) daemon...
Apr 17 15:30:59 compute02 mysql[25671]:  * Starting MySQL (Percona XtraDB Cluster) database server mysqld
Apr 17 15:30:59 compute02 mysql[25671]:    ...done.
Apr 17 15:30:59 compute02 systemd[1]: Started LSB: Start and stop the mysql (Percona XtraDB Cluster) daemon.
```


* Checking Cluster status
```
ubuntu@compute02:~$ mysql -u root -p
Enter password: 
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 7
Server version: 5.7.17-11-57 Percona XtraDB Cluster (GPL)
...
mysql@pxc2> show status like 'wsrep%';
+------------------------------+--------------------------------------+
| Variable_name                | Value                                |
+------------------------------+--------------------------------------+
...
| wsrep_local_state            | 4                                    |
| wsrep_local_state_comment    | Synced                               |
...
| wsrep_incoming_addresses     | 10.10.10.22:3306,10.10.10.21:3306    |
| wsrep_desync_count           | 0                                    |
...
| wsrep_cluster_size           | 2                                    |
| wsrep_cluster_state_uuid     | cab08e2a-2301-11e7-a0cb-1fefe8051524 |
| wsrep_cluster_status         | Primary                              |
| wsrep_connected              | ON                                   |
...
| wsrep_ready                  | ON                                   |
+------------------------------+--------------------------------------+
60 rows in set (0.01 sec)
```