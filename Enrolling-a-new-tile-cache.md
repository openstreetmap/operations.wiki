_If this is your first time, please do all git actions through pull requests on github so that they can be reviewed._

- [ ] Pick a dragon name. It can be an imaginary or a real dragon - we will use that as the hostname.
- [ ] Get Ubuntu 18.04 installed
- [ ] Avoid creating an user if you can. If you must, create user 'grant'.
- [ ] Write down login details
- [ ] Run `apt update` and `apt upgrade`.
- [ ] Get rid of any clever customisations, e.g. the hoster's own networking/hostname/ntp/dns/automation/locking '/srv' stuff.
- [ ] Add the new server's dns records to [the dns config](https://git.openstreetmap.org/dns.git). See [this example PR](https://github.com/openstreetmap/dns/pull/2).
- [ ] Follow https://github.com/openstreetmap/operations/wiki/Enrolling-a-Machine-in-Chef.
> [See this example chef PR for a new role](https://github.com/openstreetmap/chef/pull/293).
> 
> Most of your time will be spent on the machine role. You can pick one with the same amount of ram as a template (`shm_size`).
> 
> If there's no matching template, adjust `shm_size` and set `cache_mem` to the total RAM minus 4 GB.
> 
> There are two versions of the `cache_dir` directive in existing tile cache roles. If you are very short on disk space (<150G), use the smaller one (see e.g. `toothless.rb`).
> 
> `tile_parent` needs to match the name of the tile CDN node - normally the name of the city but sometimes the country if it's a multi-node cache.

- [ ] Add the new server to https://app.statuscake.com/. Clone an existing tile test for both HTTP and HTTPS.
- [ ] Add the new server to the tile dns records on https://git.openstreetmap.org/dns.git in `src/tile.openstreetmap.yml`. Set `bandwidth` to something small, and don't add any country restrictions to begin with, unless the hoster has requested that we don't send traffic to some countries. [See this example PR](https://github.com/openstreetmap/dns/pull/3).
- [ ] Set the passwords for 'tomh' and 'grant' so that they can sudo. Message the passwords to them.

If this is your first time, please do all git actions through pull requests on github so that they can be reviewed.

- [ ] Pick a dragon name
- [ ] Get Ubuntu 18.04 installed
- [ ] Avoid creating an user if you can. If you must, create user 'grant'.
- [ ] Write down login details
- [ ] Run `apt update` and `apt upgrade`.
- [ ] Get rid of any clever customisations, e.g. the hoster's own networking/hostname/ntp/dns/automation/locking '/srv' stuff.
- [ ] Add the new server's dns records to [the dns config](https://git.openstreetmap.org/dns.git). See [this example PR](https://github.com/openstreetmap/dns/pull/2).
- [ ] Follow https://github.com/openstreetmap/operations/wiki/Enrolling-a-Machine-in-Chef.

[Example chef PR for a new role](https://github.com/openstreetmap/chef/pull/293).

Most of your time will be spent on the machine role. You can pick one with the same amount of ram as a template (`shm_size`).

If there's no matching template, adjust `shm_size` and set `cache_mem` to the total RAM minus 4 GB.

There are two versions of the `cache_dir` directive in existing tile cache roles. If you are very short on disk space (<150G), use the smaller one (see e.g. `toothless.rb`).

`tile_parent` needs to match the name of the tile CDN node - normally the name of the city but sometimes the country if it's a multi-node cache.

- [ ] Add the new server to https://app.statuscake.com/. Clone an existing tile test for both HTTP and HTTPS.
- [ ] Add the new server to the tile dns records on https://git.openstreetmap.org/dns.git in `src/tile.openstreetmap.yml`. Set `bandwidth` to something small, and don't add any country restrictions to begin with, unless the hoster has requested that we don't send traffic to some countries. [See this example PR](https://github.com/openstreetmap/dns/pull/3).
- [ ] Set the passwords for 'tomh' and 'grant' so that they can sudo. Message the passwords to them.