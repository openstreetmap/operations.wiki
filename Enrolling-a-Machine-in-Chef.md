Get ready:

* Choose hostname
* Create role in chef repository as `roles/<hostname>.rb`, e.g. `roles/nepomuk.rb`
  * If necessary, create the hosting provider as `roles/<hoster>.rb`, e.g. `roles/ovh.rb`
  * If necessary, create the hosting country as `roles/<tld>.rb`, e.g. `roles/fr.rb`

On the chef server:

* Create client with `knife client create <hostname>.openstreetmap.org`
* Save private key to `<hostname>.pem`
* Create node with `knife node create --user <hostname>.openstreetmap.org --key <hostname>.pem <hostname>.openstreetmap.org`
* When editor opens for node add `role[<hostname>]` to the run list

On the new machine:

* Check [chef client version](https://github.com/openstreetmap/chef/blob/master/cookbooks/chef/attributes/default.rb)
* Download [chef client](https://downloads.chef.io/chef#ubuntu), adjusting the url to match the right version. For example, for 14.14.29 on Ubuntu 18.04, you want https://packages.chef.io/files/stable/chef/14.14.29/ubuntu/18.04/chef_14.14.29-1_amd64.deb
* Install chef client with `dpkg`
* Create `/etc/chef` directory
* Create `/etc/chef/client.pem` containing private key from the server
* Set hostname with `hostnamectl set-hostname <hostname>.openstreetmap.org`
* Run chef with `chef-client -S https://chef.openstreetmap.org/`