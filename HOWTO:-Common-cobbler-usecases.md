# Common Cobbler Use-Cases

## System Creation

* Basic Machine with two interfaces (eth0=private eth1=management)
```
DOMAIN=prv.mycluster.alces-software.com
PROFILE=CentOS6
NAME=test1
IPTAIL=0.10
MAC='00:00:00:00:00:00'
cobbler system add --name $NAME --hostname $NAME.$DOMAIN --profile $PROFILE --name-servers-search $DOMAIN --name-servers=10.78.254.1
cobbler system edit --name $NAME --interface eth1 --dns-name=$NAME.mgt.symphony.local --ip-address=10.78.$IPTAIL --mac="$MAC"
cobbler system edit --name $NAME --interface eth0 --dns-name=$NAME.$DOMAIN --ip-address=10.10.$IPTAIL --netmask=255.255.0.0 --static=true
```
* Add External Interface
```
NAME=test1
DOMAIN=dmz.alces-software.com
IPTAIL=99.10
cobbler system edit --name $NAME --interface eth2 --dns-name=$NAME.$DOMAIN --ip-address=10.101.$IPTAIL --netmask=255.255.0.0 --static=true
```
* VM Typical edit
```
NAME=test1
cobbler system edit --name $NAME --netboot=1 --in-place --ksmeta="disklayout='default-tiny' disk1='vda' serial='ttyS0,115200n8'"
```
* Baremetal Typical edit
```
NAME=test1
cobbler system edit --name $NAME --netboot=1 --in-place --ksmeta="disklayout='default' disk1='sda' serial='ttyS1,115200n8'"
```
* Use Local IDM server for DNS management
```
NAME=test1
IDM=10.10.0.1
DOMAIN=prv.mycluster.alces-software.com
cobbler system edit --name $NAME --name-servers-search "$DOMAIN mgt.symphony.local" --name-servers=$IDM
```
* Enroll with IDM
```
NAME=nova1
DOMAIN=prv.mycluster.alces-software.com
REALM="PRV.MYCLUSTER.ALCES-SOFTWARE.COM"
IDM=directory1.$DOMAIN
IPAPASSWORD=moose
cobbler system edit --name $NAME --in-place --ksmeta="ipa_domain=$DOMAIN ipa_realm=$REALM ipa_server=$IDM ipa_password=$IPAPASSWORD"
```
* Add IPMI
```
NAME=test1
IPTAIL=0.10
IPMIUSER=admin
IPMIPASSWORD=password
cobbler system edit --name $NAME --power-type=ipmilan --power-address=10.78.$IPTAIL --power-user=$IPMIUSER --power-pass="$IPMIPASSWORD" 
cobbler system edit --name $NAME --interface bmc --dns-name=$NAME.bmc.mgt.symphony.local --ip-address=10.78.$IPTAIL
cobbler system edit --name $NAME --in-place --ksmeta "ipmiset=true ipminetmask='255.255.0.0' ipmigateway='10.78.254.1' ipmilanchannel=1 ipmiuserid=2"
```