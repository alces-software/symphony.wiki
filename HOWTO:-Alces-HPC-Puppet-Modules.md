# Build a simple HPC cluster with GridEngine using Alces Symphony Deployment suite and the Alces HPC puppet module

### Assumptions

* 1 headnode
* Network consists of:
 - 1 management / build network, holding all bmc ips, infrastructure ips as well as used for primary management interface for each machine (eth1|10.78.0.0/16 on all vms in this example)
 - 1 private cluster LAN for cluster storage / MPI traffic (eth0|10.10.0.0/16 in this example)
* 1..* login nodes
* 1..* compute nodes

### Pre-requisites

* Prepare VMs, in this example we use standard vm containers with 2 virtual interfaces (eth0,eth1)
* Add dns management for your private cluster LAN in cobbler by adding the domain tail to the relevant manage_forward_zones and manage_reverse_zones in cobblers `/etc/cobbler/settings` file, generate the zone templates and place them in `/etc/cobbler/zone_templates` - you can use the original files in the folder, or there is `/etc/cobbler/zone.template` which you can also use as a template.
* Add dns management for any supplementary LANS in `/etc/cobbler/settings` eg ib.mycluster.local and place file in zone_templates
* Prepare the alces-hpc puppet environment
```
mkdir -p /etc/puppet/environments/alceshpc/; cd /etc/puppet/environments/alceshpc/
curl https://raw.githubusercontent.com/ste78/puppet-alcesbase/symphony/autoclone > autoclone
/bin/bash autoclone
```
* Import additional alces hpc repos and modify symphony hiera conf to enable those repos at installation for all intended machines
```
#On symphony repo
/var/lib/symphony/repo/bin/import_pulp.sh el6alceshpc
```

### Headnode

* Add a headnode to cobbler:
```
DOMAIN=prv.mycluster.alces-software.com
PROFILE=CentOS6.5
IBDOMAIN=ib.mycluster.alces-software.com

cobbler system add --name headnode1 --hostname headnode1.$DOMAIN --profile $PROFILE --name-servers-search $DOMAIN --name-servers=10.78.254.1
cobbler system edit --name headnode1 --interface eth1 --dns-name=headnode1.mgt.symphony.local --ip-address=10.78.0.11 --mac='52:54:00:54:37:FF'
cobbler system edit --name headnode1 --interface eth0 --dns-name=headnode1.$DOMAIN --ip-address=10.10.0.11 --netmask=255.255.0.0 --static=true
cobbler system edit --name headnode1 --netboot=1 --in-place --ksmeta="alceshpcmachine=headnodemachine disklayout='headnode' disk1='sda' serial='ttyS1,115200n8'"

# if using IPA Directory Server
cobbler system edit --name headnode1 --name-servers=10.10.0.1

# bmc
cobbler system edit --name headnode1 --power-type=ipmilan --power-address=10.78.1.11 --power-user=admin --power-pass='BiGlynt5' 
cobbler system edit --name headnode1 --interface bmc --dns-name=headnode1.bmc.mgt.symphony.local --ip-address=10.78.1.11
cobbler system edit --name headnode1 --in-place --ksmeta "ipmiset=true ipminetmask='255.255.0.0' ipmigateway='10.78.254.1'"

# infiniband adapter?
cobbler system edit --name headnode1 --interface ib0 --dns-name=headnode1.$IBDOMAIN --ip-address=10.12.0.11 --netmask=255.255.0.0 --static=true --name-servers-search="$DOMAIN $IBDOMAIN"



cobbler sync


```

## Configure Headnode

Perform all following commands on the newly install headnode

* Run puppet

```
puppet agent -t --environment alceshpc
/var/lib/alces/bin/init-gridscheduler.sh
```

* Reboot the headnode

* Re-run the gridscheduler install script
```
service qmaster.alces-gridscheduler start
/var/lib/alces/bin/init-gridscheduler.sh
```

* Install the symphony client tools
```
curl -L "https://raw.githubusercontent.com/alces-software/clusterware/master/scripts/bootstrap" | /bin/bash
bash -l
alces facility install stack https://github.com/alces-software/clusterware-stack
```

* Configure a /etc/genders file

### Compute node
```
DOMAIN=prv.mycluster.alces-software.com
IBDOMAIN=ib.mycluster.alces-software.com
PROFILE=CentOS6
HOSTNAME=node01
IPMGT=10.78.0.101
IPBMC=10.11.0.101
IPPRV=10.10.0.101
IPIB=10.12.0.101

cobbler system add --name $HOSTNAME --hostname $HOSTNAME.$DOMAIN --profile $PROFILE --name-servers-search $DOMAIN --name-servers=10.78.254.1
cobbler system edit --name $HOSTNAME --interface eth1 --dns-name=$HOSTNAME.mgt.symphony.local --ip-address=$IPMGT
cobbler system edit --name $HOSTNAME --interface eth0 --dns-name=$HOSTNAME.$DOMAIN --ip-address=$IPPRV --netmask=255.255.0.0 --static=true
cobbler system edit --name $HOSTNAME --netboot=1 --in-place --ksmeta="alceshpcmachine=computemachine disklayout='compute' disk1='sda' serial='ttyS1,115200n8'"

# if using IPA Directory Server
cobbler system edit --name $HOSTNAME --name-servers=10.10.0.1 --name-servers-search="$DOMAIN $IBDOMAIN mgt.symphony.local"

# bmc
cobbler system edit --name $HOSTNAME --power-type=ipmilan --power-address=$IPBMC --power-user=admin --power-pass='BiGlynt5' 
cobbler system edit --name $HOSTNAME --interface bmc --dns-name=$HOSTNAME.bmc.mgt.symphony.local --ip-address=$IPBMC
cobbler system edit --name $HOSTNAME --in-place --ksmeta "ipmiset=true ipminetmask='255.255.0.0' ipmigateway='10.11.0.1'"

# infiniband adapter?
cobbler system edit --name $HOSTNAME --interface ib0 --dns-name=$HOSTNAME.$IBDOMAIN --ip-address=$IPIB --netmask=255.255.0.0 --static=true

```

