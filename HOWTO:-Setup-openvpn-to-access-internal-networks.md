#Howto setup openvpn to access Internal Networks

## Server

*Install Repos and Packages Required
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

### Configure Public VPN
```
VPN_NETWORK=10.90.0.0
VPN_NETMASK=255.255.255.0
INTERNAL_NETWORK=10.10.0.0
INTERNAL_NETMASK=255.255.0.0
EXTERNAL_IP='<PUBLIC DNS/IP OF HOST>'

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

cat << EOF > /etc/openvpn/manage.client.conf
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

cat << EOF > /etc/openvpn/manage.users
admin
EOF

#Only allow specific users
sed -e "/^account    required     pam_nologin.so$/iauth       required     pam_listfile.so onerr=fail item=group sense=allow file=/etc/openvpn/manage.users" /etc/pam.d/login  > /etc/pam.d/openvpn-manage

systemctl enable openvpn@manage.service
systemctl start openvpn@manage.service

#Create management vpn user
useradd admin
passwd admin

firewall-cmd --zone trusted --add-interface tun0 --permanent
firewall-cmd --add-port 1194/tcp --zone external --permanent
firewall-cmd --reload
```

