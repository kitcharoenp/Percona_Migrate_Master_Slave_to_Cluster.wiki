###  INFORMATION_SCHEMA
```
mysql> USE INFORMATION_SCHEMA;
mysql> SELECT * FROM GLOBAL_VARIABLES;
mysql> SET GLOBAL show_compatibility_56 = ON;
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