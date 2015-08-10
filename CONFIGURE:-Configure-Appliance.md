# Configure Appliances

## Initial tweaks to cloned image

* Fix puppet (generate initial ssl certs)
```
service httpd stop; rm -rf /var/lib/puppet/ssl/*; service puppetmaster start; sleep 20; service puppetmaster stop; service httpd start
```

* Regenerate keys + puppet config
```
/var/lib/symphony/director/bin/install_keys.sh
```

```
/var/lib/symphony/puppet/bin/prepare_modules.sh
sh /var/lib/symphony/director/bin/reset_openvpn_keys.sh
```

## Install

* Configure site.yaml then Puppet run (on each appliance - clean certs first)
```
puppet agent -t --environment=symphony
```

## Configure

### Localize any repos [optional]

SYMPHONY REPO
```
service mongod restart
sudo -u apache pulp-manage-db
service httpd restart
service pulp_workers restart
service pulp_resource_manager restart
/var/lib/symphony/repo/bin/import_pulp.sh sl6
```

### Cobbler distro import

  * Prepare cobbler templates
```
/var/lib/symphony/cobbler/bin/install_all.sh
```

## Customize

### Symphony Director
* Configure /var/lib/symphony/etc/symphony.cfg and run
```
/var/lib/symphony/etc/director/bin/customize.sh
```

### Symphony Directory
* Configure /var/lib/symphony/etc/symphony.cfg and run
```
/var/lib/symphony/etc/directory/bin/customize.sh
```

* Set the default new build root password
```
PASS=`openssl passwd -1` ; sed -i /etc/cobbler/settings -e "s|^default_password_crypted.*|default_password_crypted: \"$PASS\"|g"
```
* Create the cobbler references for the distro's you would like to use, For example

SYMPHONY_DIRECTOR
  * Centos 6 from the Alces Repo server
```
/var/lib/symphony/cobbler/bin/install_distro.sh centos6 alces
```
  * Centos 7 from the upstream source
```
/var/lib/symphony/cobbler/bin/install_distro.sh centos7 live
```
  * SL 6 from your local pulp repo (after having run import_repos for SL6)
```
/var/lib/symphony/cobbler/bin/install_distro.sh sl6 local
```

  * Modify /opt/symphony-management-dashboard/htdocs/index.html to replace "unconfigured" with the name of the cluster.

SYMPHONY_MONITOR

nagios password:
```
htpasswd /etc/nagios/passwd nagiosadmin
htpasswd /etc/nagios/passwd admin
```

cobbler password:
```
htdigest /etc/cobbler/users.digest 'Cobbler' admin
```
