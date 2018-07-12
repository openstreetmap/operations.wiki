* Switch site to read only mode using new master
* Update DNS to point at new site
* Stop chef on all database servers
* Stop postgres on the master database
* Switch roles for old and new master in chef
* Run chef on new master and wait for run to complete
  * Check postgres is up in master mode
* Run chef on other database servers and wait for run to complete
  * Check postgres is up and connected to master
* Switch site to read/write mode