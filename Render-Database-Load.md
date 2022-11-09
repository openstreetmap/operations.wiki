* Chef up server using the tile role if necessary
* Download planet.pbf
* Stop chef-client, apache2, renderd and replicate services
* Ensure postgresql is allowing enough connections
* Load planet with `sudo -u tile osm2pgsql --slim --database=gis --cache=0 --flat-nodes=/store/database/nodes --number-processes=N --multi-geometry --hstore --style=/srv/tile.openstreetmap.org/styles/default/openstreetmap-carto.style --tag-transform-script=/srv/tile.openstreetmap.org/styles/default/openstreetmap-carto.lua planet-latest.osm.pbf`
* Create additional indexes using `/srv/tile.openstreetmap.org/styles/default/indexes.sql`
* Initialise replication - place `sequence.txt` from before planet in `/var/lib/replicate` and start the replicate service and let the replication catch up
* Start renderd
* Render low zoom tiles with `sudo -u tile render_list --all --force --tile-dir=/srv/tile.openstreetmap.org/tiles --socket=/var/run/renderd/renderd.sock --num-threads=N --max-load=70 --min-zoom=0 --max-zoom=12`
* Start apache2 and chef-client
