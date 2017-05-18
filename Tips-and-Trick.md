# Conflict Avoidance
```
 Error_code: 1032; handler error HA_ERR_KEY_NOT_FOUND;
 Error_code: 1062; handler error HA_ERR_FOUND_DUPP_KEY;
```

The problem is duplicate key error is one of the few errors statement based replication will raise. deletes and updates resulting in different data will just happen silently in most cases.

If we use row based replication it can be configured to be more or less picky. In default, slave_exec_mode=STRICT mode replication will stop if row to be updated or deleted is not found in addition to duplicate key errors, if you set `slave_exec_mode=IDEMPOTENT` both duplicate key error and row not found errors will be ignored. [read more](https://www.percona.com/blog/2011/01/12/conflict-avoidance-with-auto_increment_incremen-and-auto_increment_offset/)