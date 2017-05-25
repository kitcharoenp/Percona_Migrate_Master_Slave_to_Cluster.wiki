[read more](http://www.proxysql.com/blog/configure-read-write-split) from ProxySQL blog

### Find the top 5 queries based on total execution time:
```
mysql> SELECT digest,SUBSTR(digest_text,0,25),count_star,sum_time FROM stats_mysql_query_digest WHERE digest_text LIKE 'SELECT%' ORDER BY sum_time DESC LIMIT 5;
+--------------------+--------------------------+------------+-------------+
| digest             | SUBSTR(digest_text,0,25) | count_star | sum_time    |
+--------------------+--------------------------+------------+-------------+
| 0x98E2861B0C28793F | select get_securableitem | 116522     | 97370546908 |
| 0x3574D29F59BCEA90 | select id from permissio | 1026259    | 22418764547 |
| 0xCD135403E429330F | SELECT * FROM `customfie | 11072683   | 11189014783 |
| 0x77845D920877E661 | SELECT * FROM `basecusto | 9364011    | 8484192927  |
| 0x49ED076ADC1D7E11 | SELECT * FROM `item` WHE | 6946860    | 6636429718  |
+--------------------+--------------------------+------------+-------------+
5 rows in set (0.05 sec)

```

### Find the top 5 queries based on count:
```
mysql> SELECT digest,SUBSTR(digest_text,0,25),count_star,sum_time FROM stats_mysql_query_digest WHERE digest_text LIKE 'SELECT%' ORDER BY count_star DESC LIMIT 5;
+--------------------+--------------------------+------------+-------------+
| digest             | SUBSTR(digest_text,0,25) | count_star | sum_time    |
+--------------------+--------------------------+------------+-------------+
| 0xCD135403E429330F | SELECT * FROM `customfie | 11072781   | 11189071186 |
| 0x77845D920877E661 | SELECT * FROM `basecusto | 9364069    | 8484225239  |
| 0x49ED076ADC1D7E11 | SELECT * FROM `item` WHE | 6946935    | 6636473637  |
| 0x330A35B3452B241F | SELECT * FROM `person` W | 3866985    | 4118484221  |
| 0x8A8E9CC6CD37878D | SELECT * FROM `securable | 3738114    | 3354319347  |
+--------------------+--------------------------+------------+-------------+
5 rows in set (0.04 sec)
```

### Find the top 5 queries ordered by total execution time, with an average execution time of at least 15 milliseconds. Also show the percentage of the total execution time:
```
mysql> SELECT digest,SUBSTR(digest_text,0,25),count_star,sum_time,sum_time/count_star avg_time, ROUND(sum_time*100.00/(SELECT SUM(sum_time) FROM stats_mysql_query_digest WHERE digest_text LIKE 'SELECT%'),3) pct FROM stats_mysql_query_digest WHERE digest_text LIKE 'SELECT%' AND sum_time/count_star > 15000 ORDER BY sum_time DESC LIMIT 5;
+--------------------+--------------------------+------------+-------------+----------+--------+
| digest             | SUBSTR(digest_text,0,25) | count_star | sum_time    | avg_time | pct    |
+--------------------+--------------------------+------------+-------------+----------+--------+
| 0x98E2861B0C28793F | select get_securableitem | 117131     | 97427802697 | 831784   | 40.646 |
| 0x3574D29F59BCEA90 | select id from permissio | 1029226    | 22482613862 | 21844    | 9.379  |
| 0xE41F0213154CBD3C | select `warehousemanagem | 40203      | 4754956450  | 118273   | 1.984  |
| 0x21881D9EAE51F646 | select `warehousemanagem | 38650      | 4076274502  | 105466   | 1.701  |
| 0xD9C1D1FB5842BC5C | select `warehousemanagem | 29900      | 3509804702  | 117384   | 1.464  |
+--------------------+--------------------------+------------+-------------+----------+--------+
5 rows in set (0.05 sec)
```

### All the queries with digest `0x98E2861B0C28793F` can go hostgroup 500
```
mysql> INSERT INTO mysql_query_rules 
(rule_id, active, username, schemaname, digest, destination_hostgroup, apply, comment) 
VALUES 
(101, 1, 'username', 'schemaname', '0x98E2861B0C28793F', 500, 1, 'select get_securableitem');
```

### All the queries with digest `0xCD135403E429330F` can go hostgroup 501
```
mysql> INSERT INTO mysql_query_rules 
(rule_id, active, username, schemaname, digest, destination_hostgroup, apply, comment) 
VALUES
(102, 1, 'username', 'schemaname', '0xCD135403E429330F', 501, 1, 'SELECT * FROM `customfie');
```

### All the queries with digest `0x77845D920877E661` can go hostgroup 501
```
mysql> INSERT INTO mysql_query_rules 
(rule_id, active, username, schemaname, digest, destination_hostgroup, apply, comment) 
VALUES
(103, 1, 'username', 'schemaname', '0x77845D920877E661', 501, 1, 'SELECT * FROM `basecusto');
```

### LOAD MYSQL QUERY RULES:
```
mysql> LOAD MYSQL QUERY RULES TO RUNTIME;
mysql> SAVE MYSQL QUERY RULES TO DISK; # if you want this change to be permanent
```
### insert MySQL server to  hostgroup 501
```
mysql> INSERT INTO mysql_servers 
(hostgroup_id,hostname,port,weight,comment) 
VALUES 
(501,'10.10.10.12','3306',1000000000,'READ'),
(501,'10.10.10.22','3306',1000000000,'READ');
```

### insert MySQL server to  hostgroup 500
```
mysql> INSERT INTO mysql_servers 
(hostgroup_id,hostname,port,weight,comment) 
VALUES 
(500,'10.10.10.12','3306',1000000,'WRITE when read_only=ON'),
(500,'10.10.10.22','3306',1000,'WRITE when read_only=ON');
```

### load MYSQL SERVERS to runtime:
```
mysql> LOAD MYSQL SERVERS TO RUNTIME;
mysql> SAVE MYSQL SERVERS TO DISK; # if you want this change to be permanent
```