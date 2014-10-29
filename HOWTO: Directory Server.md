## FreeIPA directory server using Symphony & CentOS6 base image

### Further reading
Redhat IdM: https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/6/html/Identity_Management_Guide/installing-ipa.html#Installing_the_IPA_Server_Packages
FreeIPA (Parent project): http://www.freeipa.org/page/Documentation


 
### Assumptions

* 1 IPA node
* Network consists of:
 - 1 management / build network, holding all bmc ips, infrastructure ips as well as used for primary management interface for each machine (eth1|10.78.0.0/16 on all vms in this example) 
 - 1 private ipa managed LAN
* 1..* client nodes
* 1..* compute nodes

### Pre-requisites

* Prepare VMs, in this example we use standard vm containers with 2 virtual interfaces (eth0,eth1)
* Add dns management for your private cluster LAN in cobbler by adding the domain tail to the relevant manage_forward_zones and manage_reverse_zones and then creating the zone templates.
* Enable symphony epel repository in hiera for target node

* Prepare the freeIPA puppet environment
 - On symphony-master. Eg:
```
mkdir -p /etc/puppet/environments/freeipa/{modules,manifests}
puppet module --environment freeip --modulepath=/etc/puppet/environments/freeipa/modules install huit-ipa

cat << EOF > /etc/puppet/environments/freeipa/manifests/site.pp
node 'directory1.prv.stevescluster.alces-software.com' {
  package { 'bind-dyndb-ldap':
    ensure  => 'installed'
  }
  class { 'ipa':
    master  => true, # Only one master per Puppet master
    domain  => 'prv.stevescluster.alces-software.com',
    realm   => 'PRV.STEVESCLUSTER.ALCES-SOFTWARE.COM',
    adminpw => 'A1ce\$\$0ftware',
    dspw    => 'A1ce\$\$0ftware',
    #dns     => 'true',
    #forwarders => ['10.78.254.1'],
  }
}
EOF
service httpd reload
```
### IPAnode

* Add the IPAnode to cobbler:
```
cobbler system add --name directory1 --hostname directory1.prv.stevescluster.alces-software.com --profile CentOS6.5 --name-servers-search prv.stevescluster.alces-software.com --name-servers=10.78.254.1
cobbler system edit --name directory1 --interface eth1 --dns-name=directory1.prv.cluster.local --ip-address=10.78.0.1 --mac='52:54:00:c4:a5:a9'
cobbler system edit --name directory1 --interface eth0 --dns-name=directory1.prv.stevescluster.alces-software.com --ip-address=10.10.0.1 --netmask=255.255.0.0 --static=true
cobbler system edit --name directory1 --netboot=1 --in-place --ksmeta="disklayout='default-tiny',disk1='vda',serial='ttyS0,115200n8'"
cobbler sync
```

* Ensure the hostname for machine is resolvable by the external dns, or add an entry to your hosts file, eg:

```
echo "`facter ipaddress_eth0`     directory1.prv.stevescluster.alces-software.com" >> /etc/hosts

hostname -f
# directory1.prv.stevescluster.alces-software.com
```

* Run puppet on built machine (twice)
```
puppet agent -t --environment freeipa
puppet agent -t --environment freeipa
```

# Installing using Redhat install scripts:

service firewalld off
yum install ipa-server bind bind-dyndb-ldap
