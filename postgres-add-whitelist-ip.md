### add ip to pg_hba.conf
```
find / -name pg_hba.conf
# add IP to pg_hba.conf
# find pg_ctl in my case this is located in "/usr/pgsql-11/bin"
# check if  PGDATA are empty if yes add below
export PGDATA='/pgsql/data'
./pg_ctl reload

```


