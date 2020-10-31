* Switch site to read-only on snap-01
* Stop chef on karm, katla, edie and snap-01
* Stop postgres on karm
* Switch karm and snap-01 roles in chef
* Run chef on snap-01
  * Check postgres is up and running as master on snap-01
* Run chef on karm
  * Check postgres is up and in sync on karm
* Run chef on katla and eddie
  * Check postgres is up and in sync on katla and eddie
* Rebuild critical indexes on snap-01
* Switch site back to online mode
* Rebuild remaining indexes
* Upgrade OS on karm, katla and eddie