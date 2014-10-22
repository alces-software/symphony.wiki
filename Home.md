# Symphony Deployment Platform

# ALL IMAGES

_base image = (centos 7 minimal)_

* General setup
```
systemctl disable NetworkManager

```

* Setup network as hostname as per instructions in specific symphony-x

* Setup firewall
```
systemctl enable firewalld
systemctl start firewalld
```

* Checkout symphony home
```
yum install git
cd /var/lib
git clone https://github.com/ste78/symphony.git
```

* Puppet Client - everything but symphony
```
if [ `hostname -s` != "symphony-director" ]; then
  /var/lib/symphony/puppet/bin/install_client.sh
fi
#Follow instructions about signing certificates
puppet agent -t --environment=symphony
```

* packages:
```
yum -y install vim yum-utils 
```


#SYMPHONY-REPO
_(centos 7 minimal vm with large data disk (60g+) mounted on /var/lib/pulp/content/)_
 + large data disk (30g+) mounted /var/lib/mongodb/

* Configure hostname + networking:
```
echo symphony-repo.prv.cluster.local > /etc/hostname 
```

* eth0 = primary network
```
cat << EOF > /etc/sysconfig/network-scripts/ifcfg-eth0
IPV6INIT=no
BOOTPROTO=none
DEVICE=eth0
ONBOOT=yes
IPADDR=10.78.254.3
NETMASK=255.255.0.0
NETWORK=10.78.0.0
GATEWAY=10.78.254.1
DNS=10.78.254.1
ZONE=private
NM_CONTROLLED=no
EOF
```

* Firewall
```
firewall-cmd --new-zone private --permanent
firewall-cmd --add-service http --zone private --permanent
firewall-cmd --add-service https --zone private --permanent
firewall-cmd --add-service ssh --zone private --permanent
#qpidd inbound non-https
firewall-cmd --add-port 5672/tcp --zone private --permanent
```

* Install repos:
```
curl https://repos.fedorapeople.org/repos/pulp/pulp/rhel-pulp.repo > /etc/yum.repos.d/pulp.repo
#TODO fix 7 != 7server bug in pulp repos
sed -i -e 's/$releasever/7Server/g' /etc/yum.repos.d/pulp.repo
```
```
yum -y install https://anorien.csc.warwick.ac.uk/mirrors/epel/7/x86_64/e/epel-release-7-2.noarch.rpm
```
## Pulp
* Install database
```
yum -y install mongodb-server
systemctl enable mongod
systemctl start mongod
```
* Install message broker
```
yum -y install qpid-cpp-server qpid-cpp-server-store
#TODO Fix bug for augeas with qpidd
yum -y install augeas
ln -snf /etc/qpid/qpidd.conf /etc/qpidd.conf
augtool -s set /files/etc/qpidd.conf/auth no
systemctl enable qpidd
systemctl start qpidd
```

* Install pulp
```
yum groupinstall pulp-server-qpid
```

* Edit /etc/pulp/server.conf

TODO use SSL

* If you mount up /var/lib/pulp/content from external disk ensure dir is owned by apache:apache

mkdir -p /var/lib/pulp/content
mkfs.xfs /dev/vdb 
mount -t /dev/vdb /var/lib/pulp/content
chown apache:apache /var/lib/pulp/content


* Init pulp DB:
```
sudo -u apache pulp-manage-db
```

* start services
```
systemctl enable httpd
systemctl start httpd

systemctl enable pulp_workers
systemctl start pulp_workers

systemctl enable pulp_celerybeat
systemctl start pulp_celerybeat

systemctl enable pulp_resource_manager
systemctl start pulp_resource_manager
```
## Pulp Admin Client

* Packages 
```
yum groupinstall pulp-admin
```

edit /etc/pulp/admin/admin.conf:
server=symphony-repo.prv.cluster.local
verify_ssl=false
Add symphony-repo.prv.cluster.local to /etc/hosts

TODO enable proper ssl

* Setup Admin user
```
pulp-admin login -u admin -p admin
pulp-admin auth user update --login admin --password 'A1ce$'
#TODO set site password
```

##Import Repos

###Centos 7
```bash
/var/lib/symphony/repo/bin/import_pulp.sh centos7.0
/var/lib/symphony/repo/bin/import_pulp.sh el7other
/var/lib/symphony/repo/bin/import_pulp.sh el7symphony
```

#SYMPHONY-MONITOR
_(centos 7 minimal)_

* Configure hostname + networking:
```
echo symphony-monitor.prv.cluster.local > /etc/hostname 
```

* eth0 = primary network
```
cat << EOF > /etc/sysconfig/network-scripts/ifcfg-eth0
IPV6INIT=no
BOOTPROTO=none
DEVICE=eth0
ONBOOT=yes
IPADDR=10.78.254.4
NETMASK=255.255.0.0
NETWORK=10.78.0.0
GATEWAY=10.78.254.1
DNS=10.78.254.1
ZONE=private
NM_CONTROLLED=no
EOF
```

=== Firewall

```
firewall-cmd --new-zone private --permanent
firewall-cmd --add-interface eth0 --zone private --permanent
firewall-cmd --add-port 8659/tcp --zone private --permanent
firewall-cmd --add-port 8649/udp --zone private --permanent
firewall-cmd --add-service http --zone private --permanent
firewall-cmd --reload
```

=== Ganglia

* Install packages
```
yum-config-manager --enable epel
```

=== Nagios

* Set Password
```
htpasswd /etc/nagios/passwd nagiosadmin
```