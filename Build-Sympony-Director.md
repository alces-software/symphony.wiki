#Build Symphony Director
This guide will walk through the process of the initial configuration after a base install of CentOS 7.0 provided by the scripts and guide from the Configure VM Host wiki page.

* Setup Hostname
```
echo "symphony-director.prv.cluster.local" > /etc/hostname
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
```

* Configure Firewall Zones
```
firewall-cmd --zone=external --add-masquerade --permanent
firewall-cmd --new-zone private --permanent
firewall-cmd --reload
```

* Configure Network Interfaces

Configure eth0 (Private Network) `/etc/sysconfig/network-scripts/ifcfg-eth0`
```
IPV6INIT=no
BOOTPROTO=none
DEVICE=eth0
ONBOOT=yes
IPADDR=10.78.254.1
NETMASK=255.255.0.0
NETWORK=10.78.0.0
ZONE=private
NM_CONTROLLED=no
```

Configure eth1 (Public Network - assumed DHCP) `/etc/sysconfig/network-scripts/ifcfg-eth1`
```
IPV6INIT=no
BOOTPROTO=dhcp
DEVICE=eth1
ONBOOT=yes
PEERDNS=no
ZONE=external
NM_CONTROLLED=no
```
