Outline process for decommission of retired servers.

1. Wipe disks. eg: `dd` in server recovery mode. Alternative is PXE boot shredos. Remember hotspares.
2. Remove Chef config
3. Remove from [DHCP in Chef](https://github.com/openstreetmap/chef/blob/master/cookbooks/dhcpd/templates/default/dhcpd.conf.erb)
4. Remove [DNS from dnscontrol](https://github.com/openstreetmap/dns/) (forward and PTR)
5. Remove from [Wiki Rack documentation](https://github.com/openstreetmap/operations/wiki/)
6. Remove from PDU config
7. De-rack
8. Recover any desired spares
9. Dispose