[palulukon](https://hardware.openstreetmap.org/servers/palulukon.openstreetmap.org/) has been powered down to keep within our AWS credit budget for 2026. The server can be powered up if needed and takes ~1 hour to start up, recover ephemeral storage from S3 backup and start serving tiles.

OpenStreetMap Ops team are able to start the system with the following command at any stage:
```sh
aws --profile osm-render --region us-east-2 ec2  start-instances --instance-ids i-06f4de99d878e37cf
```

## How does the system restore the ephemeral storage on boot?
The system has a custom service called `osm-store-prepare.service` which restores the ephemeral storage md0 and filesystem from S3. The service config is kept in `/etc/default/osm-store-prepare`.

The postgresql service has `/etc/systemd/system/postgresql@18-main.service.d/20-store.conf`:
```
[Unit]
RequiresMountsFor=/store
```

The apache2 service service has `/etc/systemd/system/apache2.service.d/20-renderd.conf`:
```
[Unit]
Requires=renderd.service
After=renderd.service
```

The fstab entry for `/store` has the following extra option:
```
noauto,x-systemd.device-timeout=0,x-systemd.requires=osm-store-prepare.service
```

## Creating a new ephemeral storage snapshot?

To create a new filesystem snapshot for restoring on boot run the following command with all services shutdown and `/store` unmounted:
```sh
sudo e2image -ra /dev/md0 - | zstd -T0 -11 --long -v | pv -brt -N compressed | /opt/awscli/v2/current/bin/aws s3 cp - "s3://osm-raster-render-backup-us-east-2-23502c/md0-$(date -u +%Y%m%dT%H%M%SZ).img.zst" --region us-east-2 --expected-size 2500000000000  --only-show-errors
aws s3 ls s3://osm-raster-render-backup-us-east-2-23502c/
# update S3_KEY in /etc/default/osm-store-prepare
```

## EC2 Setup
The instance is granted access to the S3 bucket via a dedicated EC2 instance role. The role has locked down permission and is managed via `opentofu-aws` (private repo)

The EC2 VPC has an S3 endpoint for optimal performance.