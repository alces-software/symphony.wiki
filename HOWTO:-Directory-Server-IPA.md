## FreeIPA directory server using Symphony & CentOS7 base image

### Further reading
- Redhat IdM: https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/html/Linux_Domain_Identity_Authentication_and_Policy_Guide/installing-ipa.html
- FreeIPA (Parent project): http://www.freeipa.org/page/Documentation


 
### Assumptions

* 1 IPA node
* Network consists of:
 - 1 management / build network, holding all bmc ips, infrastructure ips as well as used for primary management interface for each machine (eth1|10.78.0.0/16 on all vms in this example) 
 - 1 private ipa managed LAN
* 1..* client nodes

### Pre-requisites

* Prepare VMs, in this example we use standard vm containers with 2 virtual interfaces (eth0,eth1)
```
name=$1
if [ -z $name ]; then
  echo "Please specify tail" >&2
  exit 1
fi

if [ -f /opt/vm/directory1.$name.qcow2 ]; then
  echo "$name already exists" >&2
  exit 1
fi

qemu-img create -f qcow2 /opt/vm/directory1.$name.qcow2 32G

virsh pool-refresh local


virt-install --connect qemu:///system \
    --virt-type kvm \
    --pxe \
    --network bridge=build.sfn2 \
    --network bridge=build.sfn \
    --os-variant rhel6 \
    --name directory1.$name \
    --disk vol=local/directory1.$name.qcow2,format=qcow2 \
    --ram 4096 \
    --vcpus=2 \
    --check-cpu \
    --hvm \
    --graphics=vnc,keymap=en-gb \
    --accelerate
```
* Add dns management for your private cluster LAN in cobbler by adding the domain tail to the relevant manage_forward_zones and manage_reverse_zones and then creating the zone templates.
* Enable symphony epel repository in hiera for target node

### IPAnode

* Add the IPAnode to cobbler:
```
DOMAIN=prv.mycluster.alces-software.com
cobbler system add --name directory1 --hostname directory1.$DOMAIN --profile CentOS7 --name-servers-search $DOMAIN --name-servers=10.78.254.1
cobbler system edit --name directory1 --interface eth1 --dns-name=directory1.mgt.symphony.local --ip-address=10.78.0.1 --mac='52:54:00:c4:a5:a9'
cobbler system edit --name directory1 --interface eth0 --dns-name=directory1.$DOMAIN --ip-address=10.110.0.1 --netmask=255.255.0.0 --static=true
cobbler system edit --name directory1 --netboot=1 --in-place --ksmeta="disklayout='default-tiny' disk1='vda' serial='ttyS0,115200n8'"
cobbler sync
```

* Ensure the hostname for machine is resolvable by the external dns, or add an entry to your hosts file, eg:

```
hostname -f
# directory1.prv.stevescluster.alces-software.com
```

# Installing using Redhat install scripts

* Install and configure the master services
```
DOMAIN=mycluster.compute.estate
REALM=`echo $DOMAIN | sed -e 's/\(.*\)/\U\1/'`
echo -n "New Password:" 
read PASSWORD

yum -y update
yum -y install ipa-server bind bind-dyndb-ldap
ipa-server-install -a "$PASSWORD" --hostname directory1.prv.$DOMAIN  -r "$REALM" -p "$PASSWORD" -n "$DOMAIN" --no-ntp  --setup-dns --forwarder='10.78.254.1' --reverse-zone='10.in-addr.arpa.' --ssh-trust-dns --unattended

```

* Setup External DNS
 - Add entries to your site DNS
   - directory.$DOMAIN 10.110.0.1
   - directory.prv.$DOMAIN 10.110.0.1
   - directory1.$DOMAIN 10.110.0.1
   - directory1.prv.$DOMAIN 10.110.0.1

* Setup Firewall
 -  EL6
```
service iptables stop
cat << EOF > /etc/sysconfig/iptables
*filter
:INPUT ACCEPT [0:0]
:FORWARD ACCEPT [0:0]
:OUTPUT ACCEPT [1152:258444]
-A INPUT -m state --state RELATED,ESTABLISHED -j ACCEPT
-A INPUT -p icmp -j ACCEPT
-A INPUT -i lo -j ACCEPT
-A INPUT -i eth1 -j ACCEPT
-A INPUT -p tcp -m state --state NEW -m tcp --dport 22 -j ACCEPT
-A INPUT -i eth0 -p tcp -m multiport --dports 80,443,389,636,88,464,53 -j ACCEPT
-A INPUT -i eth0 -p udp -m multiport --dports 88,464,53 -j ACCEPT
-A INPUT -j REJECT --reject-with icmp-host-prohibited
-A FORWARD -j REJECT --reject-with icmp-host-prohibited
COMMIT
EOF
service iptables start
```

- EL7
```
systemctl enable firewalld
systemctl start firewalld
echo 'ZONE=prv' >> /etc/sysconfig/network-scripts/ifcfg-eth0
echo 'ZONE=build' >> /etc/sysconfig/network-scripts/ifcfg-eth1
firewall-cmd --new-zone build --permanent
firewall-cmd --new-zone prv --permanent
firewall-cmd --add-interface eth0 --zone prv --permanent
firewall-cmd --add-interface eth1 --zone build --permanent
firewall-cmd --add-service ssh --zone prv --permanent
firewall-cmd --add-service ssh --zone build --permanent
firewall-cmd --add-service http --zone prv --permanent
firewall-cmd --add-service https --zone prv --permanent
firewall-cmd --add-service ldap --zone prv --permanent
firewall-cmd --add-service ldaps --zone prv --permanent
firewall-cmd --add-service kerberos --zone prv --permanent
firewall-cmd --add-service kpasswd --zone prv --permanent
firewall-cmd --add-service dns --zone prv --permanent
firewall-cmd --reload
```


* Configure IdM

```
domain=mycluster.compute.estate
kinit admin
#pre 7.1
#ipa dnszone-mod --forwarder=10.78.254.1 10.in-addr.arpa.
#ipa dnszone-mod --forwarder=10.78.254.1 prv.$domain
#ipa dnszone-mod --forwarder=10.78.254.1 $domain
#ipa dnszone-mod prv.$domain --forward-policy=first

ipa dnszone-add prv.$domain --name-server directory1.prv.$domain.
ipa dnsforwardzone-add mgt.$domain. --forwarder 10.78.254.1 --forward-policy=only
ipa dnsforwardzone-add ib.$domain. --forwarder 10.78.254.1 --forward-policy=only
ipa dnsrecord-add $domain. prv --ns-rec=directory1.prv.$domain.
ipa dnsrecord-add $domain symphony-director --a-ip-address=10.78.254.1
ipa dnsrecord-add $domain. ib --ns-rec=symphony-director
ipa dnsrecord-add $domain. mgt --ns-rec=symphony-director





ipa config-mod --defaultshell /bin/bash
ipa config-mod --homedirectory /users
ipa group-add ClusterUsers --desc="Generic Cluster Users"
ipa group-add AdminUsers --desc="Admin Cluster Users"
ipa config-mod --defaultgroup ClusterUsers
ipa pwpolicy-mod --maxlife=999

ipa user-add alces-cluster --first Alces --last Software --random
ipa group-add-member AdminUsers --users alces-cluster

ipa hbacrule-disable allow_all
ipa hostgroup-add usernodes --desc "All nodes allowing standard user access"
ipa hostgroup-add adminnodes --desc "All nodes allowing only admin user access"

ipa hostgroup-add-member adminnodes --hosts "headnode1"

ipa hostgroup-add-member usernodes --hosts "login1"

ipa hbacrule-add adminaccess --desc "Allow admin access to admin hosts"
ipa hbacrule-add useraccess --desc "Allow user access to user hosts"
ipa hbacrule-add-service adminaccess --hbacsvcs sshd
ipa hbacrule-add-service useraccess --hbacsvcs sshd

ipa hbacrule-add-user adminaccess --groups AdminUsers
ipa hbacrule-add-user useraccess --groups ClusterUsers

ipa hbacrule-add-host adminaccess --hostgroups adminnodes
ipa hbacrule-add-host useraccess --hostgroups usernodes

ipa sudorule-add --cmdcat=all All
ipa sudorule-add-user --groups=adminusers All
ipa sudorule-mod All --hostcat='all'
ipa sudorule-add-option All --sudooption '!authenticate'

```

## Enrollment
```
yum -y -e0 install ipa-client ipa-admintools
PASSWORD="PAssW0rd"
if ! ( grep -q 10.110.0.2 /etc/resolv.conf ); then
  sed "s/^nameserver.*$/nameserver 10.110.0.2/g" /etc/resolv.conf
fi
ipa-client-install --no-ntp --mkhomedir --ssh-trust-dns --force-join
```
## Auto enrollment

* Add Headnode host to Ipa server

```
DOMAIN=`hostname -d`
PASSWORD="PAssW0rd"
ipa host-add headnode1.$DOMAIN --password="$PASSWORD" --ip-address 10.110.0.11
ipa dnsrecord-add $DOMAIN headnode --cname-hostname headnode1
```

* Sign up client

```
yum -y -e0 install ipa-client ipa-admintools
PASSWORD="PAssW0rd"
if ! ( grep -q 10.110.0.2 /etc/resolv.conf ); then
  sed "s/^nameserver.*$/nameserver 10.10.0.2/g" /etc/resolv.conf
fi
ipa-client-install --no-ntp --mkhomedir -w "$PASSWORD" --unattended --ssh-trust-dns
```