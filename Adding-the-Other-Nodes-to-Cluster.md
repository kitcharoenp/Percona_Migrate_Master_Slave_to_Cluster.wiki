read [Adding Nodes to Cluster](https://www.percona.com/doc/percona-xtradb-cluster/LATEST/add-node.html#add-node) from Percona for more information

1. Install the Percona XtraDB Cluster server
```
ubuntu@compute02:~$ sudo apt-get install percona-xtradb-cluster-57
```

2. Configuring Adding Node (compute02-pxc2) for Write Set Replication
```
[mysqld]
#
server-id             = 22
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

wsrep_node_name=pxc2
wsrep_node_address=10.10.10.22

wsrep_sst_method=xtrabackup-v2
wsrep_sst_auth=sstuser:passw0rd@state_trf

pxc_strict_mode=ENFORCING

binlog_format=ROW
default_storage_engine=InnoDB
innodb_autoinc_lock_mode=2
innodb_locks_unsafe_for_binlog  = ON
```

3. Start mysql service (Failed)
```
ubuntu@compute02:~$ sudo systemctl start mysql.service
Job for mysql.service failed because a timeout was exceeded. See "systemctl status mysql.service" and "journalctl -xe" for details.
```

4. Checking mysql service on adding node (had wsrep_sst_xtrabackup-v2 script run in blackgroud)
```
ubuntu@compute02:~$ sudo systemctl status mysql.service
[sudo] password for ubuntu: 
● mysql.service - LSB: Start and stop the mysql (Percona XtraDB Cluster) daemon
   Loaded: loaded (/etc/init.d/mysql; bad; vendor preset: enabled)
   Active: failed (Result: timeout) since Mon 2017-04-17 12:58:31 ICT; 42min ago
     Docs: man:systemd-sysv-generator(8)
  Process: 24416 ExecStart=/etc/init.d/mysql start (code=killed, signal=TERM)
    Tasks: 14
   Memory: 593.0M
      CPU: 10min 30.844s
   CGroup: /system.slice/mysql.service
           ├─24455 /bin/sh /usr/bin/mysqld_safe
           ├─24930 /usr/sbin/mysqld --basedir=/usr --datadir=/var/lib/mysql --plugin-dir=/usr/lib/mysql/plugin --user=mysql --wsrep-p
           ├─24938 sh -c wsrep_sst_xtrabackup-v2 --role 'joiner' --address '10.10.10.22' --datadir '/var/lib/mysql/' --defaults-file 
           ├─24939 /bin/bash -ue /usr/bin/wsrep_sst_xtrabackup-v2 --role joiner --address 10.10.10.22 --datadir /var/lib/mysql/ --def
           ├─25291 /bin/bash -ue /usr/bin/wsrep_sst_xtrabackup-v2 --role joiner --address 10.10.10.22 --datadir /var/lib/mysql/ --def
           ├─25301 socat -u TCP-LISTEN:4444,reuseaddr stdio
           └─25302 xbstream -x
```

5. Check bootstrapped node (compute01-pxc1) being prepard xtrabackup. 
show process  
```
ubuntu@compute01:~$ top
 PID USER      PR  NI    VIRT    RES    SHR S  %CPU %MEM     TIME+ COMMAND
12390 mysql     20   0  530376  59336  13116 S  11.6  0.4   1:52.19 xtrabackup                                                       
12391 mysql     20   0   24364   3080   2704 S   6.0  0.0   1:03.37 socat                                                            
30636 mysql     20   0 2464704 623112 154888 S   2.0  3.8   9:51.24 mysqld 
```

6. Identify the cluster
```
mysql> show status like 'wsrep%';
+------------------------------+------------------------------------------------+
| Variable_name                | Value                                          |
+------------------------------+------------------------------------------------+
| ***                          | ***                                            |
| wsrep_local_state            | 2                                              |
| wsrep_local_state_comment    | Donor/Desynced                                 |
| ***                          | ***                                            |
| wsrep_incoming_addresses     | 10.10.10.22:3306,10.10.10.21:3306              |
| wsrep_desync_count           | 1                                              |
| wsrep_cluster_size           | 2                                              |
| wsrep_cluster_state_uuid     | cab08e2a-2301-11e7-a0cb-1fefe8051524           |
| wsrep_cluster_status         | Primary                                        |
| wsrep_connected              | ON                                             |
| wsrep_local_bf_aborts        | 0                                              |
| ***                          | ***                                            |
| wsrep_ready                  | ON                                             |
+------------------------------+------------------------------------------------+
60 rows in set (0.00 sec)
```

7. check `innobackup.backup.log` on bootstrapped node --> completed OK! 
if not wait until completed OK!
```
ubuntu@compute01:~$ sudo tail /var/lib/mysql/innobackup.backup.log 
[sudo] password for ubuntu: 
170417 14:24:14 All tables unlocked
170417 14:24:14 [00] Streaming ib_buffer_pool to <STDOUT>
170417 14:24:14 [00]        ...done
170417 14:24:14 Backup created in directory '/tmp/tmp.6AKQItoZbh/'
170417 14:24:14 [00] Streaming backup-my.cnf
170417 14:24:14 [00]        ...done
170417 14:24:14 [00] Streaming xtrabackup_info
170417 14:24:14 [00]        ...done
xtrabackup: Transaction log of lsn (164261922096) to (164489427238) was copied.
170417 14:24:14 completed OK!
```