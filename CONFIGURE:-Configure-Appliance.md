# Configure Appliances

## Install

* Puppet run (on each appliance)
```
puppet agent -t --environment=symphony
```

## Configure

### Localize any repos [optional]

SYMPHONY REPO
```
TODO
/var/lib/symphony/repo/bin/import_repos
```

### Cobbler distro import
Create the cobbler references for the distro's you would like to use, For example

SYMPHONY_DIRECTOR
  * Centos 6 from the Alces Repo server
```
/var/lib/symphony/cobbler/bin/install_distro.sh centos6 alces
```
  * Centos 7 from the upstream source
```
/var/lib/symphony/cobbler/bin/install_distro.sh centos7 live
```
  * SL 6 from your local pulp repo (after having run import_repos for SL6)
```
/var/lib/symphony/cobbler/bin/install_distro.sh sl6 local
```