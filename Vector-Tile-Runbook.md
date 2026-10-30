## Reloading the database for spirit updates
### Pre-reload prep
1. Comment out the vector backend from opentofu-fastly
1. Push a commit and deploy the new config
1. Update chef for the server role to set the `[:vectortile][:replication][:enabled]`, `[:vectortile][:replication][:tileupdate]`, and `node[:vectortile][:ocean][:tileupdate]` attributes to `false`, as well as updating the version of spirit and/or themepark.
### Reload
Via SSH
1. Start a `screen` session to protect against disconnections
1. Stop tilekiln with `sudo service tilekiln stop`
1. Remove any monitoring connections and drop the database with `sudo -u postgres psql -d postgres -c "select pg_terminate_backend(pid) from pg_stat_activity where datname = 'spirit'" && sudo -u postgres dropdb spirit`
1. *Update columns or drop tiles DB if schema columns have changed, e.g. `psql -d tiles -c 'DROP SCHEMA tilekiln CASCADE';`*
1. Download the latest planet to your home directory
1. Check that chef has recreated the `spirit` database with `psql -l` and that the version of street spirit is correct
1. Import the planet file with `sudo -u tileupdate import-planet --cache 60000 <planet file pbf>`. Adjust the `--cache` parameter if needed.
1. Set `[:vectortile][:replication][:enabled]` to `true` for the node and wait for chef to update
1. Wait for replication to catch up
1. *OPTIONAL* Delete existing tiles with `sudo -u tileupdate /opt/tilekiln/bin/tilekiln storage delete --config /srv/vector.openstreetmap.org/spirit/shortbread.yaml --storage-dbname tiles`. See not yet written section for more options
1. Run ocean-update timer
1. Set `[:vectortile][:replication][:tileupdate]` and `[:vectortile][:ocean][:tileupdate]` to `true`
1. Run daily low-zoom re-render