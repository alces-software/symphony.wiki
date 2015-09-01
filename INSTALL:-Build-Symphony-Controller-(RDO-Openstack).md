### Configure Symphony Controller (RDO Openstack)

This guide will walk through the process of the initial configuration after a base install of CentOS 7 provided by the scripts and guide from the Configure VM Host wiki page.

As with the other appliances, run stage 1 completely on all appliances before moving to stage2

## Assumptions

* Network
  - 1 network interface connected to symphony build network (eth0)
  - 1 network interface connected to symphony public (openstack user facing) network (eth1)

## (STAGE 1) Base Configuration

Base configuration will need to be performed directly on the host (virsh console is a useful tool for getting a console)

* Setup Hostname
```
echo "symphony-controller.mgt.symphony.local" > /etc/hostname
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
firewall-cmd --new-zone pub --permanent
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
IPADDR=10.78.254.10
NETMASK=255.255.0.0
NETWORK=10.78.0.0
GATEWAY=10.78.254.1
ZONE=build
NM_CONTROLLED=no
EOF
```

*eth1 public openstack user network
```
cat << EOF > /etc/sysconfig/network-scripts/ifcfg-eth1
IPV6INIT=no
BOOTPROTO=none
DEVICE=eth1
ONBOOT=yes
IPADDR=10.77.254.10
NETMASK=255.255.0.0
ZONE=pub
NM_CONTROLLED=no
EOF
```

* Update 
```
yum -y --config=http://repo.alces-software.com/configs/centos/7/yum.conf update
```

* packages:
```
yum -y --config=http://repo.alces-software.com/configs/centos/7/yum.conf install vim wget yum-utils emacs rsync git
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

* NGINX
```
yum -y install nginx

/opt/admin/alces/junoconfigs/bin/install.sh controller/etc/nginx/nginx.conf /etc/nginx/nginx.conf
mkdir /etc/certs
cp -pav <cert>.crt.pem /etc/certs/nova_crt.pem
cp -pav <key>.key.pem /etc/certs/nova_key.pem
cp -pav <ca>.crt.pem /etc/certs/ca_crt
cp /etc/certs/nova_crt.pem /etc/certs/apache_crt.pem
cp /etc/certs/nova_crt.pem /etc/certs/nginx_crt.pem
cat /etc/certs/ca_crt >> /etc/certs/apache_crt.pem
cat /etc/certs/ca_crt >> /etc/certs/nginx_crt.pem
cp -pav /etc/certs/nova_key.pem /etc/certs/apache_key.pem
cp -pav /etc/certs/nova_key.pem /etc/certs/nginx_key.pem
chown nginx:nginx /etc/certs/nginx*
chmod 600 /etc/certs/*

systemctl enable nginx
systemctl start nginx
firewall-cmd --add-port 8080/tcp --zone dmz --permanent
firewall-cmd --add-service https --zone dmz --permanent
firewall-cmd --reload
```

* Restart
```
shutdown -r now
```