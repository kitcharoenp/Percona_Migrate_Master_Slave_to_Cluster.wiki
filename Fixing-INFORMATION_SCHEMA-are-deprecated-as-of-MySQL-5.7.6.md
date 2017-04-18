The **INFORMATION_SCHEMA** has tables that contain system and status variable information. The Performance Schema also contains system and status variable tables. The **Performance Schema** tables are intended to replace the **INFORMATION_SCHEMA** tables, which are deprecated as of MySQL 5.7.6 and will be removed in a future MySQL release. [read more](https://dev.mysql.com/doc/refman/5.7/en/performance-schema-variable-table-migration.html)

* ERROR 3167 (HY000): The 'INFORMATION_SCHEMA.GLOBAL_VARIABLES' feature is disabled
```
mysql> select * from information_schema.global_variables;
ERROR 3167 (HY000): The 'INFORMATION_SCHEMA.GLOBAL_VARIABLES' feature is disabled; 
see the documentation for 'show_compatibility_56'
```

When show_compatibility_56 is ON, compatibility with MySQL 5.6 is enabled.
Applications should run as is, with no code changes, and should see the same 
variable names and values as in MySQL 5.6.

* show show_compatibility_56 value
```
mysql> USE INFORMATION_SCHEMA;
mysql> SHOW VARIABLES LIKE '%compatibility%';
+-----------------------+-------+
| Variable_name         | Value |
+-----------------------+-------+
| show_compatibility_56 | OFF   |
+-----------------------+-------+
1 row in set (0.00 sec)
```
* set show_compatibility_56 = ON
```
mysql> SET GLOBAL show_compatibility_56 = ON;
```

* show information_schema.global_variables
```
mysql> select * from information_schema.global_variables;
*************************** 1. row ***************************
 VARIABLE_NAME: BASEDIR
VARIABLE_VALUE: /usr/
*************************** 2. row ***************************
...
*************************** 541. row ***************************
VARIABLE_NAME: TRANSACTION_PREALLOC_SIZE
VARIABLE_VALUE: 4096
541 rows in set, 1 warning (0.00 sec)
```


```
mysql> SELECT @@GLOBAL.sql_mode global, @@SESSION.sql_mode session;
+------------------------------------------+------------------------------------------+
| global                                   | session                                  |
+------------------------------------------+------------------------------------------+
| STRICT_ALL_TABLES,NO_ENGINE_SUBSTITUTION | STRICT_ALL_TABLES,NO_ENGINE_SUBSTITUTION |
+------------------------------------------+------------------------------------------+
1 row in set (0.00 sec)

mysql> SET GLOBAL sql_mode = '';
Query OK, 0 rows affected (0.00 sec)

```