Welcome to the Percona_Migrate_Master_Slave_to_Cluste wiki!
# Migrate Master Slave to Cluster
## 1. Update one slave to PXC

### Remove Percona Server
1. Stop the mysql service:
```
ubuntu@compute02:~$ sudo systemctl stop mysql.service 
```
2. Remove the Percona server package:
```
ubuntu@compute02:~$ sudo apt-get remove remove percona-server-client-5.7 \
percona-server-common-5.7 percona-server-server-5.7
```
3. If you previously had MySQL installed on the server, there might be an AppArmor profile which will prevent Percona XtraDB Cluster nodes from communicating with each other. The best solution is to remove the apparmor package entirely:
```
ubuntu@compute02:~$ sudo apt-get remove apparmor
```
3. Install the Percona XtraDB Cluster server package:
```
ubuntu@compute02:~$ sudo apt-get install percona-xtradb-cluster-57
```
4. Start the mysql service:
```
ubuntu@compute02:~$ sudo systemctl start mysql
Failed to start mysql.service: Unit mysql.service is masked.
ubuntu@compute02:~$ sudo systemctl unmask mysql.service 
Removed symlink /etc/systemd/system/mysql.service.
ubuntu@compute02:~$ sudo systemctl start mysql
ubuntu@compute02:~$ sudo systemctl status mysql
● mysql.service - LSB: Start and stop the mysql (Percona XtraDB Cluster) daemon
   Loaded: loaded (/etc/init.d/mysql; bad; vendor preset: enabled)
   Active: active (running) since Thu 2017-04-13 21:22:10 ICT; 5s ago
```
5. Verify the slave still works properly:
```
ubuntu@compute02:/etc/mysql$ mysql -u root -p 
Enter password:
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 6
Server version: 5.7.17-11-57 Percona XtraDB Cluster (GPL), Release rel11, Revision e2a7fdd, WSREP version 27.20, wsrep_27.20
...
mysql> show slave status \G
...
*************************** 1. row ***************************
               Slave_IO_State: Waiting for master to send event
                  Master_Host: 172.20.20.201
                  Master_User: oamp00
                  Master_Port: 3306
                Connect_Retry: 60
              Master_Log_File: 0.000769
          Read_Master_Log_Pos: 25332923
               Relay_Log_File: compute02-relay-bin.000012
                Relay_Log_Pos: 4952
        Relay_Master_Log_File: 0.000769
             Slave_IO_Running: Yes
            Slave_SQL_Running: Yes

```