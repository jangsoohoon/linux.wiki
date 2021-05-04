### add ip to pg_hba.conf
```
find / -name pg_hba.conf
# add IP to pg_hba.conf
# login su
sudo su postgres
# find pg_ctl in my case this is located in "/usr/pgsql-11/bin"
# check if  PGDATA are empty if yes add below
export PGDATA='/pgsql/data'
./pg_ctl reload

```

ssh -i "dan_key_pair.pem" centos@ec2-34-240-75-195.eu-west-1.compute.amazonaws.com -L35432:localhost:5432

### pg_dump
```
sudo -u postgres -i

```

