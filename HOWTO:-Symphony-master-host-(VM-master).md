#Howto setup a symphony master host (VM master with HA)

* Setup bonding
* Setup bridges
  - one bridge for each cluster network:
     - prv
     - mgt
     - build
     - dmz
     - ext
* Configure shared disk array