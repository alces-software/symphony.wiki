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
* Add dns management for your private cluster LAN in cobbler by adding the domain tail to the relevant manage_forward_zones and manage_reverse_zones and then creating the zone templates.
* Add dns management for any supplementary LANS in cobbler, eg ib.mycluster.local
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
cobbler system add --name headnode1 --hostname headnode1.$DOMAIN --profile CentOS6.5 --name-servers-search $DOMAIN --name-servers=10.78.254.1
cobbler system edit --name headnode1 --interface eth1 --dns-name=headnode1.mgt.symphony.local --ip-address=10.78.0.11 --mac='52:54:00:54:37:FF'
cobbler system edit --name headnode1 --interface eth0 --dns-name=headnode1.$DOMAIN --ip-address=10.10.0.11 --netmask=255.255.0.0 --static=true
cobbler system edit --name headnode1 --netboot=1 --in-place --ksmeta="alceshpcmachine=headnodemachine disklayout='default-tiny' disk1='vda' serial='ttyS1,115200n8'"

# if using IPA Directory Server
cobbler system edit --name headnode1 --name-servers=10.10.0.1

# bmc
cobbler system edit --name headnode1 --power-type=ipmilan --power-address=10.78.1.11 --power-user=admin --power-pass='BiGlynt5' 
cobbler system edit --name headnode1 --interface bmc --dns-name=headnode1.bmc.mgt.symphony.local --ip-address=10.78.1.11
cobbler system edit --name headnode1 --in-place --ksmeta "ipmiset=true ipminetmask='255.255.0.0' ipmigateway='10.78.254.1'"

# infiniband adapter?
IBDOMAIN=ib.mycluster.alces-software.com
cobbler system edit --name headnode1 --interface ib0 --dns-name=headnode1.$DOMAIN --ip-address=10.12.0.11 --netmask=255.255.0.0 --static=true --name-servers-search="$DOMAIN $IBDOMAIN"



cobbler sync


```

### Compute node
```
cobbler system add --name node01 --hostname node01.prv.stevescluster.alces-software.com --profile CentOS6.5 --name-servers-search prv.stevescluster.alces-software.com --name-servers=10.78.254.1
cobbler system edit --name node01 --interface eth1 --dns-name=node01.prv.cluster.local --ip-address=10.78.0.101 --mac="52:54:00:54:32:ff"  
cobbler system edit --name node01 --interface eth0 --dns-name=node01.prv.stevescluster.alces-software.com --ip-address=10.10.0.101 --netmask=255.255.0.0 --static=true
cobbler system edit --name node01 --netboot=1 --in-place --ksmeta="alceshpcmachine=computemachine disklayout='default-tiny' disk1='vda' serial='ttyS0,115200n8'"
```