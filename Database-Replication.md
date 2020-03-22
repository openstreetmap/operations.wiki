Create a base backup:
```
sudo -u postgres pg_basebackup --host=karm.ams.openstreetmap.org --username=replication --password --pgdata=/var/lib/postgresql/9.5/main --progress --verbose
```