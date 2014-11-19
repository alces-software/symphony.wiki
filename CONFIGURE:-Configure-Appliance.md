# Configure Appliances

## Install

* Puppet run (on each appliance)
```
puppet agent -t --environment=symphony
```

## Configure

* Localize any repos [optional]

SYMPHONY REPO
```
TODO
/var/lib/symphony/repo/bin/import_repos
```

* Cobbler distro import

Create the cobbler references for the distro's you would like to use. 
```
TODO
```