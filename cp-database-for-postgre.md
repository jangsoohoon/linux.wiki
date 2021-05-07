### copy on linux of EC2
/usr/pgsql-11/bin/pg_dump -U scalars bp_dev_new > test.sql
### copy on window
pg_dump --no-owner -h "34.244.46.147" -p "5432" -U "scalars" "bp_dev_new" > file.sql