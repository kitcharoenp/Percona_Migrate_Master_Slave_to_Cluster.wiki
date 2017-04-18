```
# Tunning parameter
character-set-server=utf8
collation-server=utf8_unicode_ci
default-storage-engine=INNODB

innodb_buffer_pool_size=10G
innodb_log_file_size=1G
innodb_buffer_pool_instances = 10

max_sp_recursion_depth=100
optimizer-search-depth = 0
sql_mode= "NO_AUTO_CREATE_USER,NO_ENGINE_SUBSTITUTIO"
log-bin-trust-function-creators = 1

query_cache_type = 1
query_cache_limit	= 1M
query_cache_size        = 128M
key_buffer_size		= 16M
max_allowed_packet	= 20M
thread_stack		= 512K
```