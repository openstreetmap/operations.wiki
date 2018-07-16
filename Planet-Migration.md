# In advance

* Do initial rsync of `/store/planet` [can repeat as needed]

# On the day

* Stop chef on old server
* Remove `/etc/cron.d/replication` on old server
* Remove `/var/spool/incron/www-data` on old server
* Ensure all replication and planetdump tasks have stopped
* Do final rsync of `/store/planet`
* Switch DNS for `planet` and `backup` to new server
* Do rsync of `/var/lib/replication`
* Disable replication for old server in chef
* Enable replication for new server in chef
* Move `planetdump` role to new server in chef
* Run chef on new server
* Run chef on old server