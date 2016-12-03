### /etc/mysql/my.cnf

`[mysqld]` section:
```diff
+ character_set_server=utf8mb4
+ collation-server=utf8mb4_unicode_ci
```
`[mysql]` section:
```diff
+ default-character-set=utf8mb4
```