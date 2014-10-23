## FreeIPA directory server using Symphony & CentOS6 base image

* Configure clean build via symphony cobbler
 - eth0: symphony management network (dhcp)
 - eth1: ipa managed internal domain network (pref nodhcp)
 - important cobbler system values
    - dns and gateway to that of the internal domain network (via eth1)
    - hostname to FQDN on internal domain network 
* Ensure the hostname for machine is resolvable by the external dns, or add an entry to your hosts file, eg:

```
echo "`facter ipaddress_eth1`     directory0.stevescluster.alces-software.com" >> /etc/hosts

hostname -f
# directory0.stevescluster.alces-software.com
```

* Setup puppet
 - On symphony-master. Eg:
```
mkdir -p /etc/puppet/environments/freeipa/{modules,manifests}
puppet module --environment freeip --modulepath=/etc/puppet/environments/freeipa/modules install huit-ipa

cat << EOF > /etc/puppet/environments/freeipa/manifests/site.pp
node 'directory0.stevescluster.alces-software.com' {
  package { 'bind-dyndb-ldap':
    ensure  => 'installed'
  }
  class { 'ipa':
    master  => true, # Only one master per Puppet master
    domain  => 'stevescluster.alces-software.com',
    realm   => 'STEVESCLUSTER.ALCES-SOFTWARE.COM',
    adminpw => 'A1ce\$\$0ftware',
    dspw    => 'A1ce\$\$0ftware',
    dns     => 'true',
    forwarders => ['10.101.0.1'],
  }
}
EOF
service httpd reload
```

* Run puppet on built machine (twice)
```
puppet agent -t --environment freeipa
puppet agent -t --environment freeipa
```