### Configure Symphony Gateway (RDO Openstack)

This guide will walk through the process of the initial configuration after a base install of CentOS 7 provided by the scripts and guide from the Configure VM Host wiki page.

As with the other appliances, run stage 1 completely on all appliances before moving to stage2

## Assumptions

* Network
  - 1 network interface connected to symphony build network (eth0)
  - 1 network interface for the build network bridge (eth1)
  - 1 network interface for the private network bridge (eth2)
  - 1 network interface for the public network bridge (eth3)
  - 1 network interface for the external (internet) network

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
*nat
:PREROUTING ACCEPT [0:0]
:POSTROUTING ACCEPT [0:0]
:OUTPUT ACCEPT [0:0]
-A POSTROUTING -o pub -j MASQUERADE
-A POSTROUTING -o ext -j MASQUERADE
COMMIT
*filter
:INPUT ACCEPT [0:0]
:FORWARD ACCEPT [0:0]
:OUTPUT ACCEPT [0:0]
-A FORWARD -i pub -o tun0 -m state --state RELATED,ESTABLISHED -j ACCEPT
-A FORWARD -i tun0 -o pub -j ACCEPT
-A FORWARD -i ext -o pub -m state --state RELATED,ESTABLISHED -j ACCEPT
-A FORWARD -i pub -o ext -j ACCEPT
-A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT
-A INPUT -p icmp -j ACCEPT
-A INPUT -i lo -j ACCEPT
#dns
-A INPUT -i pub -p tcp -m multiport --dports 53 -j ACCEPT
-A INPUT -i pub -p udp -m multiport --dports 53 -j ACCEPT
#vxlan
-A INPUT -p udp -i eth0 -m udp --dport 8472 -j ACCEPT
-A INPUT -p udp -i eth0 -m multiport --dports 4789 -j ACCEPT
#SSH
-A INPUT -m state --state NEW -m tcp -p tcp -i eth0 --dport 22 -j ACCEPT
#Neutron API
-A INPUT -i eth0 -p tcp -m multiport --dports 9696 -j ACCEPT
#VPN
-A INPUT -i ext -m state --state NEW -m tcp -p tcp --dport 1194 -j ACCEPT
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

*eth1 build bridge
```
cat << EOF > /etc/sysconfig/network-scripts/ifcfg-eth1
DEVICE=eth1
ONBOOT=yes
DEVICETYPE=ovs
TYPE=OVSPort
OVS_BRIDGE=br-build
BOOTPROTO=none
HOTPLUG=no
EOF
```

*eth2 private bridge
```
cat << EOF > /etc/sysconfig/network-scripts/ifcfg-eth2
DEVICE=eth2
ONBOOT=yes
DEVICETYPE=ovs
TYPE=OVSPort
OVS_BRIDGE=br-build
BOOTPROTO=none
HOTPLUG=no
EOF
```

*eth3 public bridge
```
cat << EOF > /etc/sysconfig/network-scripts/ifcfg-eth3
DEVICE=eth3
ONBOOT=yes
DEVICETYPE=ovs
TYPE=OVSPort
OVS_BRIDGE=br-pub
BOOTPROTO=none
HOTPLUG=no
EOF
```

*eth4 external bridge
```
cat << EOF > /etc/sysconfig/network-scripts/ifcfg-eth4
DEVICE=eth4
ONBOOT=yes
DEVICETYPE=ovs
TYPE=OVSPort
OVS_BRIDGE=br-ext
BOOTPROTO=none
HOTPLUG=no
EOF
```

* create bridges
```
cat > /etc/sysconfig/network-scripts/ifcfg-br-int << EOF
DEVICE=br-int
DEVICETYPE=ovs
TYPE=OVSBridge
ONBOOT=yes
BOOTPROTO=none
EOF

cat << EOF > /etc/sysconfig/network-scripts/ifcfg-br-build
DEVICE=br-build
DEVICETYPE=ovs
TYPE=OVSBridge
ONBOOT=yes
BOOTPROTO=none
EOF

cat << EOF > /etc/sysconfig/network-scripts/ifcfg-br-prv
DEVICE=br-prv
DEVICETYPE=ovs
TYPE=OVSBridge
ONBOOT=yes
BOOTPROTO=none
EOF

cat << EOF > /etc/sysconfig/network-scripts/ifcfg-br-pub
DEVICE=br-pub
DEVICETYPE=ovs
TYPE=OVSBridge
ONBOOT=yes
BOOTPROTO=none
EOF

cat << EOF > /etc/sysconfig/network-scripts/ifcfg-br-ext
DEVICE=br-ext
DEVICETYPE=ovs
TYPE=OVSBridge
ONBOOT=yes
BOOTPROTO=none
EOF

```

* public interface
```
cat << EOF > /etc/sysconfig/network-scripts/ifcfg-pub
BOOTPROTO=none
DEVICE=pub
DEVICETYPE=ovs
TYPE=OVSIntPort
OVS_BRIDGE=br-pub
ONBOOT=yes
IPADDR=10.77.254.1
NETMASK=255.255.0.0
NETWORK=10.77.0.0
NM_CONTROLLED=no
EOF
```

* external interface
```
cat << EOF > /etc/sysconfig/network-scripts/ifcfg-ext
BOOTPROTO=none
DEVICE=ext
DEVICETYPE=ovs
TYPE=OVSIntPort
OVS_BRIDGE=br-ext
ONBOOT=yes
IPADDR=<external IP>
NETMASK=<external Netmask>
NM_CONTROLLED=no
EOF
```

* Update 
```
yum -y --config=http://repo.alces-software.com/configs/centos/7/yum.conf update
```

* packages:
```
yum -y --config=http://repo.alces-software.com/configs/centos/7/yum.conf install vim wget yum-utils emacs rsync git traceroute nmap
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

* Install openvswitch
```
yum -y install openvswitch
systemctl start openvswitch
systemctl enable openvswitch
ovs-vsctl add-br br-int
ovs-vsctl add-port br-prv prv -- set Interface prv type=internal
ovs-vsctl add-port br-pub pub -- set Interface pub type=internal
```

* Clone Symphony home
```
scp -pr symphony-director:/var/lib/symphony /var/lib/.
cd /var/lib/symphony && git pull
```

* Firewall


## (STAGE 3) Puppet Run

* Install puppet client

```
/var/lib/symphony/puppet/bin/install_client.sh
#Follow instructions (sign cert) 
puppet agent -t --environment=symphony
```

## (STAGE 4) Configure

### OpenVPN

* Install Repos and Packages Required
```
yum -y --enablerepo=epel install openvpn easy-rsa facter
```

* Prepare SSL
```
DOMAIN=`hostname -d`
HOSTNAME=`hostname -s`
CN="${HOSTNAME}.${DOMAIN}"
mkdir /etc/openvpn/easyrsa
cp -pav /usr/share/easy-rsa/2.0/* /etc/openvpn/easyrsa/
sed -i /etc/openvpn/easyrsa/vars \
 -e 's|KEY_COUNTRY=.*$|KEY_COUNTRY=\"GB\"|g' \
 -e 's|KEY_PROVINCE=.*|KEY_PROVINCE=\"Oxfordshire"|g' \
 -e 's|KEY_CITY=.*|KEY_CITY=\"Bicester\"|g' \
 -e 's|KEY_ORG=.*|KEY_ORG=\"Alces Software Ltd\"|g' \
 -e 's|KEY_EMAIL=.*|KEY_EMAIL=\"ssl@alces-software.com\"|g' \
 -e 's|KEY_NAME=.*|KEY_NAME=\"server\"|g' \
 -e 's|KEY_OU=.*|KEY_OU=\"server\"|g' \
 -e "s|KEY_CN=.*|KEY_CN=\"${CN}\"|g"
cd /etc/openvpn/easyrsa/
source ./vars
./clean-all
./pkitool --initca
./pkitool --server server
./build-dh
```

* Configure Public VPN
```
VPN_NETWORK=10.90.0.0
VPN_NETMASK=255.255.255.0
EXTERNAL_IP=router.`hostname -d | sed -e 's/prv.//g'`

cat << EOF > /etc/openvpn/public.conf
port 1194
proto tcp
dev tun0
ca /etc/openvpn/easyrsa/keys/ca.crt
cert /etc/openvpn/easyrsa/keys/server.crt
key /etc/openvpn/easyrsa/keys/server.key
dh /etc/openvpn/easyrsa/keys/dh2048.pem
server $VPN_NETWORK $VPN_NETMASK
ifconfig-pool-persist ipp.txt
push "route 10.200.0.0 255.255.0.0"
duplicate-cn
keepalive 10 120
comp-lzo
persist-key
persist-tun
status openvpn-status.log
log         /var/log/openvpn.log
log-append  /var/log/openvpn.log
verb 3
client-cert-not-required
username-as-common-name
plugin /usr/lib64/openvpn/plugins/openvpn-plugin-auth-pam.so openvpn-public
EOF

cat << EOF > /etc/openvpn/public.client.conf
client
dev tun
proto tcp
remote $EXTERNAL_IP 1194
resolv-retry infinite
nobind
persist-key
persist-tun
ca ca.crt
auth-user-pass
ns-cert-type server
comp-lzo
verb 3
EOF

cat << EOF > /etc/openvpn/public.users
vpn
EOF

#Only allow specific users
sed -e "/^account    required     pam_nologin.so$/iauth       required     pam_listfile.so onerr=fail item=group sense=allow file=/etc/openvpn/public.users" /etc/pam.d/login  > /etc/pam.d/openvpn-public

systemctl enable openvpn@public.service
systemctl start openvpn@public.service

#Create vpn user
useradd vpn
passwd vpn
usermod vpn -s /sbin/nologin

cat << EOF > /etc/openvpn/manage.conf
port 1194
proto tcp
dev tun3
ca /etc/openvpn/easyrsa/keys/ca.crt
cert /etc/openvpn/easyrsa/keys/server.crt
key /etc/openvpn/easyrsa/keys/server.key
dh /etc/openvpn/easyrsa/keys/dh2048.pem
server 10.80.0.0 255.255.255.0
ifconfig-pool-persist ipp.txt
push "route 10.78.0.0 255.255.0.0"
push "route 10.110.0.0 255.255.0.0"
push "route 10.111.0.0 255.255.0.0"
duplicate-cn
keepalive 10 120
comp-lzo
persist-key
persist-tun
status openvpn-status.log
log         /var/log/openvpn.log
log-append  /var/log/openvpn.log
verb 3
client-cert-not-required
username-as-common-name
plugin /usr/lib64/openvpn/plugins/openvpn-plugin-auth-pam.so openvpn-manage
EOF

FQDN='symphony-gateway.mgt.symphony.cluster'
cat << EOF > /etc/openvpn/manage.client.conf
client
dev tun
proto tcp
remote $FQDN 1195
resolv-retry infinite
nobind
persist-key
persist-tun
ca ca.crt
auth-user-pass
ns-cert-type server
comp-lzo
verb 3
EOF

cat << EOF > /etc/openvpn/manage.users
alces
EOF

#Only allow specific users
sed -e "/^account    required     pam_nologin.so$/iauth       required     pam_listfile.so onerr=fail item=group sense=allow file=/etc/openvpn/manage.users" /etc/pam.d/login  > /etc/pam.d/openvpn-manage

systemctl enable openvpn@manage.service
systemctl start openvpn@manage.service

#Create vpn user
useradd alces
passwd alces

```




#neutron

```
#Packages
yum install -y openstack-neutron openstack-neutron-openvswitch openstack-neutron-ml2

scp symphony-controller:/var/lib/symphony/openstack/kilo/bin/vars /var/lib/symphony/openstack/kilo/bin/vars 

. /var/lib/symphony/openstack/kilo/bin/vars

/var/lib/symphony/openstack/kilo/bin/install.sh network/etc/neutron/neutron.conf /etc/neutron/neutron.conf
ln -s /etc/neutron/plugins/ml2/ml2_conf.ini /etc/neutron/plugin.ini
/var/lib/symphony/openstack/kilo/bin/install.sh network/etc/neutron/plugins/ml2/ml2_conf.ini /etc/neutron/plugins/ml2/ml2_conf.ini

neutron-db-manage --config-file /usr/share/neutron/neutron-dist.conf    --config-file /etc/neutron/neutron.conf --config-file /etc/neutron/plugin.ini upgrade head
systemctl enable neutron-server
systemctl start neutron-server

/var/lib/symphony/openstack/kilo/bin/install.sh network/etc/neutron/dhcp_agent.ini /etc/neutron/dhcp_agent.ini
/var/lib/symphony/openstack/kilo/bin/install.sh network/etc/neutron/dnsmasq-neutron.conf /etc/neutron/dnsmasq-neutron.conf

systemctl enable neutron-dhcp-agent
systemctl start neutron-dhcp-agent
/var/lib/symphony/openstack/kilo/bin/install.sh network/etc/neutron/metadata_agent.ini /etc/neutron/metadata_agent.ini

systemctl start neutron-metadata-agent 
systemctl enable neutron-metadata-agent

/var/lib/symphony/openstack/kilo/bin/install.sh network/etc/neutron/plugins/openvswitch/ovs_neutron_plugin.ini /etc/neutron/plugins/openvswitch/ovs_neutron_plugin.ini

cat << EOF >> /etc/sysctl.conf
net.ipv4.ip_forward=1
net.ipv4.conf.all.rp_filter=0
net.ipv4.conf.default.rp_filter=0
EOF

sysctl -p

/var/lib/symphony/openstack/kilo/bin/install.sh network/etc/neutron/l3_agent.ini /etc/neutron/l3_agent.ini

systemctl enable neutron-l3-agent
systemctl start neutron-l3-agent
systemctl enable neutron-openvswitch-agent
systemctl start neutron-openvswitch-agent
systemctl enable neutron-ovs-cleanup
systemctl start neutron-ovs-cleanup
systemctl enable dnsmasq
systemctl start dnsmasq

```

* Restart
```
shutdown -r now
```