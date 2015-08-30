### Configure Symphony Gateway (RDO Openstack)

This guide will walk through the process of the initial configuration after a base install of CentOS 7 provided by the scripts and guide from the Configure VM Host wiki page.

As with the other appliances, run stage 1 completely on all appliances before moving to stage2

## Assumptions

* Network
  - 1 network interface connected to symphony build network (eth0)
  - 1 network interface connected to symphony public (openstack user facing) network (eth1)
  - 1 network interface connected to the hardware private network (eth2)
  - 1 network interface connected to external network (auto dhcp) (eth3)

## (STAGE 1) Base Configuration

Base configuration will need to be performed directly on the host (virsh console is a useful tool for getting a console)

* Setup Hostname
```
echo "symphony-gateway.mgt.symphony.local" > /etc/hostname
```

* Disable Unused Services
```
systemctl stop NetworkManager
systemctl disable NetworkManager
```

* Enable Firewall
```
systemctl disable firewalld.service
yum install -y iptables-services iptables-utils
systemctl stop firewalld.service
systemctl enable iptables
cat << EOF > /etc/sysconfig/iptables
*filter
:INPUT ACCEPT [0:0]
:FORWARD ACCEPT [0:0]
:OUTPUT ACCEPT [0:0]
-A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT
-A INPUT -p icmp -j ACCEPT
-A INPUT -i lo -j ACCEPT
#vxlan
-A INPUT -p udp -i eth0 -m udp --dport 8472 -j ACCEPT
-A INPUT -p udp -i eth0 -m multiport --dports 4789 -j ACCEPT
#SSH
-A INPUT -m state --state NEW -m tcp -p tcp -i eth0 --dport 22 -j ACCEPT
#Neutron API
-A INPUT -i eth0 -p tcp -m multiport --dports 9696 -j ACCEPT
-A INPUT -j REJECT --reject-with icmp-host-prohibited
-A FORWARD -j REJECT --reject-with icmp-host-prohibited
COMMIT
EOF
systemctl stop iptables; systemctl start iptables
```

* eth0 = build network
```
cat << EOF > /etc/sysconfig/network-scripts/ifcfg-eth0
IPV6INIT=no
BOOTPROTO=none
DEVICE=eth0
ONBOOT=yes
IPADDR=10.78.254.11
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
IPADDR=10.77.254.11
NETMASK=255.255.0.0
ZONE=pub
NM_CONTROLLED=no
EOF
```

*eth2 hardware private network
```
cat << EOF > /etc/sysconfig/network-scripts/ifcfg-eth2
IPV6INIT=no
BOOTPROTO=none
DEVICE=eth2
ONBOOT=yes
IPADDR=10.110.254.11
NETMASK=255.255.0.0
ZONE=prv
NM_CONTROLLED=no
EOF
```

*eth3 public openstack user network
```
cat << EOF > /etc/sysconfig/network-scripts/ifcfg-eth3
IPV6INIT=no
BOOTPROTO=dhcp
DEVICE=eth3
ONBOOT=yes
PEERDNS=no
PEERROUTE=no
ZONE=ext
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


* Restart
```
shutdown -r now
```