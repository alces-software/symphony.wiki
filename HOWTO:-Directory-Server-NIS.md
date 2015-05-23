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

### NIS node

* Add the node to cobbler:
```
DOMAIN=prv.mycluster.alces-software.com
cobbler system add --name directory1 --hostname directory2.$DOMAIN --profile CentOS7 --name-servers-search $DOMAIN --name-servers=10.78.254.1
cobbler system edit --name directory1 --interface eth1 --dns-name=directory1.mgt.symphony.local --ip-address=10.78.0.2 --mac='52:54:00:c4:a5:a9'
cobbler system edit --name directory1 --interface eth0 --dns-name=directory1.$DOMAIN --ip-address=10.10.0.2 --netmask=255.255.0.0 --static=true
cobbler system edit --name directory1 --netboot=1 --in-place --ksmeta="disklayout='default-tiny' disk1='vda' serial='ttyS0,115200n8'"
cobbler sync
```

* Install packages

```
yum install -y ypserv yp-tools
```

* Use shared home directory for newly created users by default
```
sed -e 's/^HOME.*$/HOME=\/users/g' -i  /etc/default/useradd
mkdir -m 755 /users
```

* Configure yp
```
NISDOMAIN='cluster'
echo "domain $NISDOMAIN server 127.0.0.1" >> /etc/yp.conf
nisdomainname $NISDOMAIN
echo "NISDOMAIN=$NISDOMAIN" >> /etc/sysconfig/network
PRVNETMASK='255.255.0.0'
PRVNETWORK='10.10.0.0'
cat << EOF > /var/yp/securenets
host 127.0.0.1
$PRVNETMASK $PRVNETWORK
EOF
#Enable shadow passwords
sed -e 's/^all.*$/all:  passwd group hosts rpc services netid protocols mail shadow \\/g' -e 's/^MERGE_PASSWD.*$/MERGE_PASSWD=false/g' -i /var/yp/Makefile
echo -e "shadow\t\tshadow.byname" >> /var/yp/nicknames
systemctl enable ypserv
systemctl enable yppasswdd
systemctl start ypserv
systemctl start yppasswdd
```

* Firewall
```
systemctl enable firewalld
systemctl start firewalld
echo 'ZONE=private' >> /etc/sysconfig/network-scripts/ifcfg-eth0
echo 'ZONE=trusted' >> /etc/sysconfig/network-scripts/ifcfg-eth1
firewall-cmd --new-zone private --permanent
firewall-cmd --add-interface eth0 --zone trusted --permanent
firewall-cmd --add-interface eth1 --zone private --permanent
firewall-cmd --add-service ssh --zone private --permanent
firewall-cmd --reload
```

* Client
```
yum -y install ypbind
NISDOMAIN='cluster'
NISMASTER='10.110.0.11'
echo "domain $NISDOMAIN server $NISMASTER" >> /etc/yp.conf
nisdomainname $NISDOMAIN
echo "NISDOMAIN=$NISDOMAIN" >> /etc/sysconfig/network
sed -i -e 's/^passwd:.*/passwd:     files nis/g' \
-e 's/^shadow:.*/shadow:     files nis/g' \
-e 's/^group.*/group:      files nis/g' /etc/nsswitch.conf
chkconfig ypbind on
service ypbind start
```

## Enabling a secondary NIS slave
```
on master:
create /var/yp/ypservers file naming slaves (one per line)
edit /var/yp/Makefile
 - set NOPUSH=false
 - change the maps to be built to the minimum set you need;
    e.g. change the line that says

all: passwd group hosts rpc services netid protocols mail shadow netgroup

to say

all:  passwd group hosts shadow

 - start ypxfrd and yppasswdd services, and chkconfig them on
 - restart ypserv
 - cd /var/yp; make

on slave:
 - install ypbind ypserv yp-tools
 - set nis domain name "nisdomainname mydomain"
 - configure NIS domain on reboot; add "NISDOMAIN=mydomain" to /etc/sysconfig/network
 - Add to /etc/yp.conf
domain <nisdomainname> server localhost
 - run /usr/lib64/yp/ypinit -s <NIS master hostname>
 - look for errors; fix if necessary
 - restart ypserv and ypbind processes in that order
 - test
   - ypwhich should return localhost
   - ypcat passwd should return contents of master NIS service


on clients:
 - edit the /etc/yp.conf file
 - add one line at the top for the NIS master, and one line underneath for each nis slave, e.g.

   domain mydomain server 10.10.0.11
   domain mydomain server 10.10.0.12
```


# Cobbler setup

```
#Install NIS if available
if ! [ -z "$nis_master" ] && ! [ -z "$nis_domain" ]; then
  yum -e 0 -y --config http://symphony-repo.mgt.symphony.local/configs/$tree/yum.conf --enablerepo epel install ypbind
  echo "domain $nis_domain server $nis_master" >> /etc/yp.conf
  if ! [ -z "$nis_slave" ]; then
    echo "domain $nis_domain server $nis_slave" >> /etc/yp.conf
  fi
  nisdomainname $nis_domain
  echo "NISDOMAIN=$nis_domain" >> /etc/sysconfig/network
  sed -i -e 's/^passwd:.*/passwd:     files nis/g' \
    -e 's/^shadow:.*/shadow:     files nis/g' \
    -e 's/^group.*/group:      files nis/g' /etc/nsswitch.conf
  chkconfig ypbind on
fi

cobbler system edit --name $n --in-place --ksmeta="nis_domain=<name>"
cobbler system edit --name $n --in-place --ksmeta="nis_master=<ip1>"
cobbler system edit --name $n --in-place --ksmeta="nis_slave=<ip2>"

```
