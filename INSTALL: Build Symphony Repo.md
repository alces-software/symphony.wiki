### Configure Symphony Repo
This guide will walk through the process of the initial configuration after a base install of CentOS 7.0 provided by the scripts and guide from the Configure VM Host wiki page.

## Assumptions

* Network
  - 1 network interface connected to symphony management network
  - 3 internal disks (1 for system, 1 for pulp repos, 1 for mongodb)

### Base configuration

Base configuration will need to be performed directly on the host (virsh console is a useful tool for getting a console)

* Setup Hostname
```
echo "symphony-repo.mgt.symphony.local" > /etc/hostname
```

* Disable Unused Services
```
systemctl stop NetworkManager
systemctl disable NetworkManager
```

* Configure Temporary Hosts File
```
cat << EOF >> /etc/hosts
10.78.254.1  symphony-director.mgt.symphony.local symphony-director
10.78.254.2  symphony-repo.mgt.symphony.local symphony-repo
10.78.254.2  symphony-monitor.mgt.symphony.local symphony-monitor
EOF
```

* Enable Firewall
```
systemctl enable firewalld
systemctl start firewalld
```

* Configure Firewall Zones
```
firewall-cmd --new-zone private --permanent
firewall-cmd --add-service ssh --zone private --permanent
firewall-cmd --reload

```

* Configure Network Interfaces

Configure eth0 (Private Network):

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

* Install Repos
```
curl https://repos.fedorapeople.org/repos/pulp/pulp/rhel-pulp.repo > /etc/yum.repos.d/pulp.repo
#TODO fix 7 != 7server bug in pulp repos
sed -i -e 's/$releasever/7Server/g' /etc/yum.repos.d/pulp.repo
yum -y install https://anorien.csc.warwick.ac.uk/mirrors/epel/7/x86_64/e/epel-release-7-2.noarch.rpm
```

### Pulp
* Configure Repo & Database Storage
```
mkdir -p /var/lib/pulp/content
mkdir -p /var/lib/mongodb
mkfs.xfs /dev/vdb 
mkfs.xfs /dev/vdc
cat << EOF > /etc/fstab
/dev/vdb                /var/lib/pulp/content   xfs     defaults        0 0
/dev/vdc                /var/lib/mongodb        xfs     defaults        0 0
EOF

chown apache:apache /var/lib/pulp/content
```

* Install Database Server
```
yum -y install mongodb-server
systemctl enable mongod
systemctl start mongod
```
* Install Message Broker
```
yum -y install qpid-cpp-server qpid-cpp-server-store
yum -y install augeas
ln -snf /etc/qpid/qpidd.conf /etc/qpidd.conf
augtool -s set /files/etc/qpidd.conf/auth no
systemctl enable qpidd
systemctl start qpidd
```

* Install Pulp
`yum groupinstall pulp-server-qpid`

* Initialize Pulp Database
`sudo -u apache pulp-manage-db`

* Configure Firewall Rules
```
firewall-cmd --add-service http --zone private --permanent
firewall-cmd --add-service https --zone private --permanent
firewall-cmd --add-service ssh --zone private --permanent
firewall-cmd --add-port 5672/tcp --zone private --permanent
```

* Enable and Start Pulp Services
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
### Pulp Admin

* Install Pulp Admin client
`yum groupinstall pulp-admin`

* Edit Pulp Admin Configuration file` /etc/pulp/admin/admin.conf`
```
server=symphony-repo.prv.cluster.local
verify_ssl=false
```
* Setup Admin user
```
pulp-admin login -u admin -p admin
pulp-admin auth user update --login admin --password 'A1ce$'
#TODO set site password
```

* Import Repos
```bash
/var/lib/symphony/repo/bin/import_pulp.sh centos7.0
/var/lib/symphony/repo/bin/import_pulp.sh el7other
/var/lib/symphony/repo/bin/import_pulp.sh el7symphony
```
