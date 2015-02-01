## NIS directory server using Symphony & CentOS7 base image

### Further reading


 
### Assumptions

* 1 NIS node
* Network consists of:
 - 1 management / build network, holding all bmc ips, infrastructure ips as well as used for primary management interface for each machine (eth1|10.78.0.0/16 on all vms in this example) 
 - 1 private nis LAN
* 1..* client nodes
* Secure, ie admin only root access network (NIS is *not* secure on public networks - use ipa)

### Pre-requisites

* Prepare VMs, in this example we use standard vm containers with 2 virtual interfaces (eth0,eth1)

### IPAnode

* Add the node to cobbler:
```
DOMAIN=prv.mycluster.alces-software.com
cobbler system add --name directory1 --hostname directory2.$DOMAIN --profile CentOS7 --name-servers-search $DOMAIN --name-servers=10.78.254.1
cobbler system edit --name directory1 --interface eth1 --dns-name=directory1.mgt.symphony.local --ip-address=10.78.0.2 --mac='52:54:00:c4:a5:a9'
cobbler system edit --name directory1 --interface eth0 --dns-name=directory1.$DOMAIN --ip-address=10.10.0.2 --netmask=255.255.0.0 --static=true
cobbler system edit --name directory1 --netboot=1 --in-place --ksmeta="disklayout='default-tiny' disk1='vda' serial='ttyS0,115200n8'"
cobbler sync
```