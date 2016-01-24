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
yum -y --config=http://repo.alces-software.com/configs/centos/7/yum.conf install vim wget yum-utils emacs rsync git syslinux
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

# security
```
echo "AllowUsers root" >> /etc/ssh/sshd_config
```

# NGINX
```
yum -y install nginx

/var/lib/symphony/openstack/kilo/bin/install.sh controller/etc/nginx/nginx.conf /etc/nginx/nginx.conf
mkdir /etc/certs
cp -pav <cert>.crt.pem /etc/certs/nova_crt.pem
cp -pav <key>.key.pem /etc/certs/nova_key.pem
cp -pav <compute.estate CA.crt> /etc/certs/ca_crt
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
firewall-cmd --add-port 8080/tcp --zone pub --permanent
firewall-cmd --add-service https --zone pub --permanent
firewall-cmd --add-service http --zone pub --permanent
firewall-cmd --reload
```

# MySQL [controller1]
```
yum install -y mariadb-galera-server
systemctl start mariadb.service
systemctl enable mariadb.service
mysqladmin -u root password
firewall-cmd --add-service mysql --zone build --permanent
firewall-cmd --reload
mysql -u root -p
GRANT ALL ON *.* TO 'openstack'@'%' IDENTIFIED BY '<PASSWORD>';
GRANT ALL ON *.* TO 'openstack'@'localhost' IDENTIFIED BY '<PASSWORD>';
FLUSH PRIVILEGES;
quit
```

# RabbitMQ [controller1]
```
yum install -y rabbitmq-server
echo "rabbitmq        -       nofile  102400" >> /etc/security/limits.conf
cat << EOF > /etc/rabbitmq/rabbitmq-env.conf
ulimit -S -n 102400
EOF
chown rabbitmq:rabbitmq /etc/rabbitmq/rabbitmq-env.conf
systemctl enable rabbitmq-server
systemctl start rabbitmq-server
firewall-cmd --add-port 5672/tcp --zone build --permanent
firewall-cmd --reload
rabbitmqctl change_password guest '<PASSWORD>'

rabbitmqctl add_user openstackservices '<PASSWORD>'

rabbitmqctl set_permissions openstackservices ".*" ".*" ".*"
```

# KeyStone [controller1]

```
openssl rand -hex 10
add the new service token to /var/lib/symphony/openstack/kilo/bin/vars

#Install packages
yum install -y openstack-keystone openstack-utils python-openstackclient httpd mod_wsgimemcached python-memcached

systemctl enable memcached.service
systemctl start memcached.service

#Copy in configs
/var/lib/symphony/openstack/kilo/bin/install.sh controller/etc/keystone/keystone.conf /etc/keystone/keystone.conf

echo "CREATE DATABASE keystone" | mysql -u root -p 

#Configure service token
. /var/lib/symphony/openstack/kilo/bin/vars
export OS_TOKEN=$KEYSTONEADMINTOKEN
export OS_URL="http://`hostname -f`:35357/v2.0"

#Allow firewall
firewall-cmd --add-port 5000/tcp --zone build --permanent
firewall-cmd --add-port 35357/tcp --zone build --permanent
firewall-cmd --reload
#Populate DB
su keystone -s /bin/sh -c "keystone-manage db_sync"

#Add keystone pam auth
cat <<EOF > /usr/lib/python2.7/site-packages/keystone/identity/backends/custom.py
from __future__ import absolute_import
import pam
from . import sql
class Identity(sql.Identity):
  def _check_password(self, password, user_ref):
    username = user_ref.get('name')
    #try builtin first
    if (super(Identity, self)._check_password(password, user_ref)):
      return True
    return pam.authenticate(username, password)
EOF
yum install -y python-pam

cat << 'EOF' > /etc/httpd/conf.d/wsgi-keystone.conf
Listen 5000
Listen 35357

<VirtualHost *:5000>
    WSGIDaemonProcess keystone-public processes=5 threads=1 user=keystone group=keystone display-name=%{GROUP}
    WSGIProcessGroup keystone-public
    WSGIScriptAlias / /var/www/cgi-bin/keystone/main
    WSGIApplicationGroup %{GLOBAL}
    WSGIPassAuthorization On
    LogLevel info
    ErrorLogFormat "%{cu}t %M"
    ErrorLog /var/log/httpd/keystone-error.log
    CustomLog /var/log/httpd/keystone-access.log combined
</VirtualHost>

<VirtualHost *:35357>
    WSGIDaemonProcess keystone-admin processes=5 threads=1 user=keystone group=keystone display-name=%{GROUP}
    WSGIProcessGroup keystone-admin
    WSGIScriptAlias / /var/www/cgi-bin/keystone/admin
    WSGIApplicationGroup %{GLOBAL}
    WSGIPassAuthorization On
    LogLevel info
    ErrorLogFormat "%{cu}t %M"
    ErrorLog /var/log/httpd/keystone-error.log
    CustomLog /var/log/httpd/keystone-access.log combined
</VirtualHost>
EOF

sed -i.bak -e 's/^#ServerName www.example.com:80$/ServerName symphony-controller/g' /etc/httpd/conf/httpd.conf
mkdir -p /var/www/cgi-bin/keystone

cat << 'EOF' > /var/www/cgi-bin/keystone/admin
# Copyright 2013 OpenStack Foundation
#
#    Licensed under the Apache License, Version 2.0 (the "License"); you may
#    not use this file except in compliance with the License. You may obtain
#    a copy of the License at
#
#         http://www.apache.org/licenses/LICENSE-2.0
#
#    Unless required by applicable law or agreed to in writing, software
#    distributed under the License is distributed on an "AS IS" BASIS, WITHOUT
#    WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. See the
#    License for the specific language governing permissions and limitations
#    under the License.

import os

from keystone.server import wsgi as wsgi_server


name = os.path.basename(__file__)

# NOTE(ldbragst): 'application' is required in this context by WSGI spec.
# The following is a reference to Python Paste Deploy documentation
# http://pythonpaste.org/deploy/
application = wsgi_server.initialize_application(name)
EOF

cat << 'EOF' > /var/www/cgi-bin/keystone/main
# Copyright 2013 OpenStack Foundation
#
#    Licensed under the Apache License, Version 2.0 (the "License"); you may
#    not use this file except in compliance with the License. You may obtain
#    a copy of the License at
#
#         http://www.apache.org/licenses/LICENSE-2.0
#
#    Unless required by applicable law or agreed to in writing, software
#    distributed under the License is distributed on an "AS IS" BASIS, WITHOUT
#    WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. See the
#    License for the specific language governing permissions and limitations
#    under the License.

import os

from keystone.server import wsgi as wsgi_server


name = os.path.basename(__file__)

# NOTE(ldbragst): 'application' is required in this context by WSGI spec.
# The following is a reference to Python Paste Deploy documentation
# http://pythonpaste.org/deploy/
application = wsgi_server.initialize_application(name)
EOF
chown -R keystone:keystone /var/www/cgi-bin/keystone
chmod 755 /var/www/cgi-bin/keystone/*

systemctl enable httpd.service
systemctl start httpd.service

#Configure Service endpoint

openstack service create --name=keystone --description="Keystone Identity service" identity
openstack endpoint create \
        --publicurl "https://$FQDN:8080/keystone/v2.0" \
        --adminurl "http://$CONTROLLER_IP:35357/v2.0" \
        --internalurl "http://$CONTROLLER_IP:5000/v2.0" \
        keystone

openstack project create --description "Admin Tenant" admin
openstack user create stackadmin --password "$ADMINPASS"
openstack role create admin
openstack role create user
openstack role add --user stackadmin --project admin admin

cat << EOF > ~/keystonerc_stackadmin
export OS_USERNAME=stackadmin
export OS_TENANT_NAME=admin
export OS_PASSWORD="$ADMINPASS"
export OS_AUTH_URL=http://localhost:35357/v2.0/
export PS1="[\$OS_USERNAME] \$PS1"
EOF
openstack project create services --description "Services Tenant"
#### NB AT THIS POINT UPDATE VARS TO INCLUDE THE SERVICE TENANT ID!!!
#Re-source vars
. /var/lib/symphony/openstack/kilo/bin/vars

openstack project create primary --description "Primary Tenant"
openstack project create private --description "Private Network Tenant"
openstack user create prvadmin --password "$ADMINPASS"
openstack role add --user prvadmin --project private admin
openstack user create alcesstack --password "$ADMINPASS"
openstack role add --user alcesstack --project primary user
openstack role add --user stackadmin --project primary admin

openstack user create openstackservices --password "$ADMINPASS"
openstack role add --user openstackservices --project services admin

```

# Glance [controller1]
```
#Database
echo "CREATE DATABASE glance" | mysql -u root -p

openstack service create --name glance --description "Glance Image Service" image
openstack endpoint create \
        --publicurl "https://$FQDN:8080/glance/" \
        --adminurl "http://$STORAGE_IP:9292" \
        --internalurl "http://$STORAGE_IP:9292" glance

#### NB AT THIS POINT UPDATE VARS TO INCLUDE THE GLANCE UUID ID!!!
uuidgen -> GLANCEUUID
#Re-source vars
. /var/lib/symphony/openstack/kilo/bin/vars
```

# Cinder
```
#Database
echo "CREATE DATABASE cinder" | mysql -u root -p

openstack service create --name cinder \
        volume \
        --description "Cinder Volume Service"
openstack service create --name cinderv2 \
        volumev2 \
        --description "Cinder Volume Service"
openstack endpoint create \
        cinder \
        --publicurl "https://$FQDN:8080/cinder/v1/%(tenant_id)s" \
        --adminurl "http://$STORAGE_IP:8776/v1/%(tenant_id)s" \
        --internalurl "http://$STORAGE_IP:8776/v1/%(tenant_id)s"
openstack endpoint create \
        cinderv2 \
        --publicurl "https://$FQDN:8080/cinder/v2/%(tenant_id)s" \
        --adminurl "http://$STORAGE_IP:8776/v2/%(tenant_id)s" \
        --internalurl "http://$STORAGE_IP:8776/v2/%(tenant_id)s"

openstack volume type create NFS
openstack volume type set --property volume_backend_name=NFS NFS
```

#Neutron
```
echo "CREATE DATABASE neutron_ml2 character set utf8;" | mysql -u root -p

openstack service create --name neutron \
         network \
         --description "OpenStack Networking Service"
openstack endpoint create \
         network \
         --publicurl "https://$FQDN:8080/neutron" \
         --adminurl "http://$GATEWAY_IP:9696" \
         --internalurl "http://$GATEWAY_IP:9696"

```

#Nova
```
#Packages
yum install -y openstack-nova-novncproxy openstack-nova-console
yum install -y openstack-nova-api \
   openstack-nova-conductor openstack-nova-scheduler \
   python-cinderclient openstack-nova-cert

#Firewall
firewall-cmd --add-port 6080/tcp --zone build --permanent
firewall-cmd --add-port 6080/tcp --zone pub --permanent
firewall-cmd --add-port 8774/tcp --zone build --permanent
firewall-cmd --add-port 8775/tcp --zone build --permanent
firewall-cmd --reload

#Config
/var/lib/symphony/openstack/kilo/bin/install.sh controller/etc/nova/nova.conf /etc/nova/nova.conf

#Services
systemctl start openstack-nova-consoleauth
systemctl enable openstack-nova-consoleauth
systemctl start openstack-nova-novncproxy
systemctl enable openstack-nova-novncproxy
#Database
echo "CREATE DATABASE nova;" | mysql -u root -p

#keystone
openstack service create --name compute \
        compute \
        --description "OpenStack Compute Service"
openstack endpoint create \
  compute \
  --publicurl https://$FQDN:8080/nova/v2/%\(tenant_id\)s \
  --internalurl http://$CONTROLLER_IP:8774/nova/v2/%\(tenant_id\)s \
  --adminurl http://$CONTROLLER_IP:8774/nova/v2/%\(tenant_id\)s

systemctl enable openstack-nova-api
systemctl start openstack-nova-api
su -s /bin/sh -c "nova-manage db sync" nova

systemctl enable openstack-nova-cert
systemctl start openstack-nova-cert

systemctl enable openstack-nova-scheduler
systemctl start openstack-nova-scheduler

systemctl enable openstack-nova-conductor
systemctl start openstack-nova-conductor

yum -y install httpd
chown apache:apache /etc/certs/apache_*
chown nova:nova /etc/certs/nova_*
chown nginx:nginx /etc/certs/nginx_*
```
#Heat
```
CLUSTER=fabian
echo "CREATE DATABASE heat" | mysql -u root -p 

. keystonerc_stackadmin
openstack role create heat_stack_owner
openstack role add --project private --user prvadmin heat_stack_owner
openstack role create heat_stack_user
openstack role add --project private --user stackadmin heat_stack_owner
openstack service create --name heat   --description "Orchestration" orchestration
openstack service create --name heat-cfn   --description "Orchestration"  cloudformation
openstack endpoint create --publicurl https://openstack.$CLUSTER.compute.estate:8080/heat/v1/%\(tenant_id\)s --internalurl http://10.78.254.10:8004/v1/%\(tenant_id\)s --adminurl http://10.78.254.10:8004/v1/%\(tenant_id\)s orchestration
openstack endpoint create --publicurl https://openstack.$CLUSTER.compute.estate:8080/heat/v1/%\(tenant_id\)s --internalurl http://10.78.254.10:8004/v1/%\(tenant_id\)s --adminurl http://10.78.254.10:8004/v1/%\(tenant_id\)s orchestration
openstack endpoint create --publicurl https://openstack.$CLUSTER.compute.estate:8080/cloudformation/v1 --internalurl http://10.78.254.10:8000/v1 --adminurl http://10.78.254.10:8000/v1 cloudformation

bin/install.sh controller/etc/nginx/nginx.conf /etc/nginx/nginx.conf
service nginx restart

firewall-cmd --add-port 8000/tcp --zone build --permanent
firewall-cmd --add-port 8000/tcp --zone build
firewall-cmd --add-port 8004/tcp --zone build --permanent
firewall-cmd --add-port 8004/tcp --zone build
firewall-cmd --add-port 8003/tcp --zone build
firewall-cmd --add-port 8003/tcp --zone build  --permanent

yum install -y openstack-heat-api openstack-heat-api-cfn openstack-heat-engine   python-heatclient

bin/install.sh controller/etc/heat/heat.conf /etc/heat/heat.conf

openstack user create --password-prompt heat
openstack role add --project services --user heat admin
openstack role add --project primary --user heat admin


su -s /bin/sh -c "heat-manage db_sync" heat
systemctl enable openstack-heat-api.service openstack-heat-api-cfn.service   openstack-heat-engine.service
systemctl start openstack-heat-api.service openstack-heat-api-cfn.service   openstack-heat-engine.service

heat-keystone-setup-domain   --stack-user-domain-name heat_user_domain   --stack-domain-admin heat_domain_admin   --stack-domain-admin-password <admin password>

edit heat.conf and do what above says

cat << EOF > /etc/httpd/conf.d/15-horizon_vhost.conf
Alias /static "/usr/share/openstack-dashboard/static"
EOF

```


#Horizon
```

yum -y install openstack-dashboard httpd mod_wsgi memcached python-memcached mod_ssl

/var/lib/symphony/openstack/kilo/bin/install.sh controller/etc/openstack-dashboard/local_settings /etc/openstack-dashboard/local_settings

/var/lib/symphony/openstack/kilo/bin/install.sh controller/etc/httpd/conf.d/ssl.conf /etc/httpd/conf.d/ssl.conf 

/var/lib/symphony/openstack/kilo/bin/install.sh controller/etc/httpd/conf.d/openstack-dashboard.conf /etc/httpd/conf.d/openstack-dashboard.conf 

/var/lib/symphony/openstack/kilo/bin/install.sh controller/etc/httpd/conf.d/redirect-to-https.conf /etc/httpd/conf.d/redirect.conf

systemctl enable httpd.service memcached.service
systemctl start httpd.service memcached.service

chown -R apache:apache /usr/share/openstack-dashboard/static

firewall-cmd --add-service http --zone dmz --permanent
firewall-cmd --reload

cd /tmp
wget https://s3-eu-west-1.amazonaws.com/packages.alces-software.com/openstack/kilo/alces-horizon-theme.tgz
tar -C / -xzf /tmp/alces-horizon-theme.tgz
rm alces-horizon-theme.tgz
```

#Neutron (after symphony-gateway is configured)
```
export OS_TENANT_NAME=admin
neutron net-create public -- --router:external=true \
  --provider:network_type=flat \
  --provider:physical_network=physnet2
neutron subnet-create public 10.77.0.0/16 --disable-dhcp --allocation-pool start=10.77.0.1,end=10.77.250.254 --gateway=10.77.254.1 --dns=10.77.254.1

export OS_TENANT_NAME=primary
neutron net-create internal
neutron subnet-create internal 192.168.150.0/24 --enable-dhcp --allocation-pool start=192.168.150.2,end=192.168.150.254 --name internal --dns 10.77.254.1
neutron router-create internal2external
neutron router-gateway-set internal2external public
neutron router-interface-add internal2external internal

export OS_TENANT_NAME=private
export OS_USERNAME=prvadmin
neutron net-create prv -- \
  --provider:network_type=flat \
  --provider:physical_network=physnet1
neutron subnet-create --enable-dhcp prv 10.110.0.0/16 --allocation-pool start=10.110.100.1,end=10.110.100.254 --gateway 10.110.254.1 --dns=10.110.0.1 --host-route destination=169.254.169.254/32,nexthop=10.110.100.0 --name prv
neutron router-create prv
neutron port-create --fixed-ip subnet=private,ip_address=10.110.100.0 --name prvrouter prv
neutron router-interface-add prv port=prvrouter
export OS_TENANT_NAME=private
neutron net-create build -- \
  --provider:network_type=flat \
  --provider:physical_network=physnet3
neutron subnet-create --enable-dhcp build 10.78.0.0/16 --allocation-pool start=10.78.100.1,end=10.78.100.254 --name build
neutron router-create build
neutron port-create --fixed-ip subnet=build,ip_address=10.78.100.0 --name buildrouter build
neutron router-interface-add build port=buildrouter

```

* Restart
```
shutdown -r now
```

* Package for image
```
#Delete testing stuff from DB
mysql -u root -p
use nova;
SELECT id, created_at, updated_at, hypervisor_hostname FROM compute_nodes;
delete from compute_nodes;
delete from services where topic='compute';
use neutron_ml2;
delete from ml2_vxlan_endpoints where ip_address='10.78.10.1';
```