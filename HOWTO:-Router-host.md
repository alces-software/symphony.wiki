# Router setup

## Server

#OpenVPN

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
INTERNAL_NETWORK=10.10.0.0
INTERNAL_NETMASK=255.255.0.0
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
push "route $INTERNAL_NETWORK $INTERNAL_NETMASK"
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
```

* Open Firewall
```
PRV=eth0
BUILD=eth1
DMZ=eth2
EXT=eth3
VPN=tun0

systemctl enable firewalld
systemctl start firewalld
firewall-cmd --new-zone prv --permanent
firewall-cmd --new-zone vpn --permanent
firewall-cmd --set-target 'ACCEPT' --zone vpn --permanent

firewall-cmd --new-zone build --permanent
firewall-cmd --new-zone dmz --permanent
firewall-cmd --add-service ssh --zone prv --permanent
firewall-cmd --add-service ssh --zone build --permanent
firewall-cmd --zone prv --add-interface $PRV --permanent
firewall-cmd --zone build --add-interface $BUILD --permanent
firewall-cmd --zone dmz --add-interface $DMZ --permanent
firewall-cmd --zone external --add-interface $EXT --permanent
echo 'ZONE=prv' >> /etc/sysconfig/network-scripts/ifcfg-$PRV
echo 'ZONE=build' >> /etc/sysconfig/network-scripts/ifcfg-$BUILD
echo 'ZONE=dmz' >> /etc/sysconfig/network-scripts/ifcfg-$DMZ
echo 'ZONE=external' >> /etc/sysconfig/network-scripts/ifcfg-$EXT

#Masquerade for internal network EG:
firewall-cmd --add-rich-rule 'rule family="ipv4" source address="10.110.0.0/16" masquerade' --zone prv --permanent
firewall-cmd --add-rich-rule 'rule family="ipv4" source address="10.90.0.0/24" masquerade' --zone dmz --permanent

#Allow incoming 1194 on external network EG:
firewall-cmd --add-port 1194/tcp --zone external --permanent

firewall-cmd --reload
```

#Install Openstack clients
```
yum install -y python-cinderclient python-keystoneclient python-novaclient python-neutronclient python-glanceclient
```

#Enable dns
```
systemctl enable dnsmasq
firewall-cmd --add-service dns --zone dmz --permanent
firewall-cmd --reload
```

# Install detector endpoint

```
curl -L https://raw.githubusercontent.com/alces-software/symphony-detector-endpoint/master/scripts/install | /bin/bash
```
