### Configure Symphony Storage (RDO Openstack)

This guide will walk through the process of the initial configuration after a base install of CentOS 7 provided by the scripts and guide from the Configure VM Host wiki page.

As with the other appliances, run stage 1 completely on all appliances before moving to stage2

## Assumptions

* Network
  - 1 network interface connected to symphony build network (eth0)

## (STAGE 1) Base Configuration

Base configuration will need to be performed directly on the host (virsh console is a useful tool for getting a console)

* Setup Hostname
```
echo "symphony-storage.mgt.symphony.local" > /etc/hostname
```

* Disable Unused Services
```
systemctl stop NetworkManager
systemctl disable NetworkManager
```

* Enable Firewall
```
systemctl enable firewalld
systemctl start firewalld
firewall-cmd --new-zone build --permanent
firewall-cmd --add-service ssh --zone build --permanent
firewall-cmd --reload
```

* eth0 = build network
```
cat << EOF > /etc/sysconfig/network-scripts/ifcfg-eth0
IPV6INIT=no
BOOTPROTO=none
DEVICE=eth0
ONBOOT=yes
IPADDR=10.78.254.12
NETMASK=255.255.0.0
NETWORK=10.78.0.0
GATEWAY=10.78.254.1
ZONE=build
NM_CONTROLLED=no
EOF
```

* Update 
```
yum -y --config=http://repo.alces-software.com/configs/centos/7/yum.conf update
```

* packages:
```
yum -y --config=http://repo.alces-software.com/configs/centos/7/yum.conf install vim wget yum-utils emacs rsync git syslinux
```

* Reboot _(Will remove from network)_
 - reboot the machine, now is also the time to configure the host VM to sit on the correct bridge

## (STAGE 2) Configure

* Delete temp entries from host file
```
cat << EOF > /etc/hosts
127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4
::1         localhost localhost.localdomain localhost6 localhost6.localdomain6
EOF
cat << EOF > /etc/resolv.conf
search mgt.symphony.local. symphony.local.
nameserver 10.78.254.1
EOF
```

* Clone Symphony home
```
scp -pr symphony-director:/var/lib/symphony /var/lib/.
cd /var/lib/symphony && git pull
```

* Firewall

```
firewall-cmd --reload
```

## (STAGE 3) Puppet Run

* Install puppet client

```
/var/lib/symphony/puppet/bin/install_client.sh
#Follow instructions (sign cert) 
puppet agent -t --environment=symphony
```

## (STAGE 4) Configure

#Glance
```
Glance [storage1]
#Packages
yum install -y openstack-glance

scp symphony-controller:/var/lib/symphony/openstack/kilo/bin/vars /var/lib/symphony/openstack/kilo/bin/vars 

/var/lib/symphony/openstack/kilo/bin/install.sh storage/etc/glance/glance-api.conf /etc/glance/glance-api.conf
/var/lib/symphony/openstack/kilo/bin/install.sh storage/etc/glance/glance-registry.conf /etc/glance/glance-registry.conf
chown root:glance /etc/glance/glance-registry.conf
chown root:glance /etc/glance/glance-api.conf
firewall-cmd --add-port 9292/tcp --zone build --permanent
firewall-cmd --reload
sudo -u glance glance-manage db_sync
mkdir -p /var/lib/glance/images
chown glance:glance /var/lib/glance/images/
. /var/lib/symphony/openstack/kilo/bin/vars
cat << EOF > /var/lib/glance/images/store_metadata.json
{
"id": "$GLANCEUUID",
"mountpoint": "/var/lib/glance/images"
}
EOF
cat << EOF >> /etc/exports
/var/lib/glance/images 10.78.0.0/255.255.0.0(rw,no_root_squash,no_subtree_check,async)
EOF

systemctl enable nfs-server
systemctl start nfs-server
firewall-cmd --add-service nfs --zone build --permanent
firewall-cmd --reload

systemctl enable openstack-glance-registry
systemctl start openstack-glance-registry

systemctl start openstack-glance-api
systemctl enable openstack-glance-api
```

#Cinder
```
yum install -y openstack-cinder targetcli
/var/lib/symphony/openstack/kilo/bin/install.sh storage/etc/cinder/cinder.conf /etc/cinder/cinder.conf
cat << EOF > /etc/cinder/nfsshares
$STORAGE_IP:/cinder
EOF
mkdir /cinder
chown cinder:cinder /cinder
cat << EOF >> /etc/exports
/cinder 10.78.0.0/255.255.0.0(rw,no_root_squash,no_subtree_check,async)
EOF
exportfs -av

firewall-cmd --add-port 3260/tcp --zone build --permanent
firewall-cmd --add-port 8776/tcp --zone build --permanent
firewall-cmd --reload
sudo -u cinder cinder-manage db sync

systemctl start target
systemctl enable target
systemctl start openstack-cinder-api
systemctl enable openstack-cinder-api
systemctl start openstack-cinder-scheduler
systemctl enable openstack-cinder-scheduler
systemctl start openstack-cinder-volume
systemctl enable openstack-cinder-volume
```



* Restart
```
shutdown -r now
```