## Reloading the database for spirit updates

1. Remove a server from the active backends in the Fastly management console
2. Update chef for the server role to set the `[:vectortile][:replication][:enabled]` and `[:vectortile][:replication][:tileupdate]` attributes to `false`, as well as updating the version of spirit and/or themepark.
3. SSH into the server and
    1. Start a `screen` session to protect against disconnections
    1. Stop tilekiln with `sudo service tilekiln stop`
    2. Remove any monitoring connections and drop the database with `sudo -u postgres psql -d postgres -c "select pg_terminate_backend(pid) from pg_stat_activity where datname = 'spirit'" && sudo -u postgres dropdb spirit`
    3. Download the latest planet to your home directory
    4. Check that chef has recreated the `spirit` database with `psql -l`
    5. Import the planet file with `sudo -u tileupdate import-planet --cache 60000 <planet file pbf>`. Adjust the `--cache` parameter if needed.