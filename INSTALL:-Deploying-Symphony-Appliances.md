#Deploying Symphony Appliances
Guide for deploying pre-built Symphony virtual machine appliances. 

#Prerequisites
##Setup networks
We recommend several default settings when designing and configuring a network used with the Alces Symphony appliances. 

###VLANs
We recommend configuring all appropriate switches in the environment with the following VLANs:

VLAN ID | VLAN name | Purpose | Traffic
:---: | :---: | --- | ---
`1` | `hwmgt` / `default` | Hardware management | BMC, switch interface etc.
`2` | `private` | Private network | Private cluster network
`3` | `swmgt` | Software management/build network | PXE boot, Ganglia, Nagios
`4` | `dmz` | DMZ network | DMZ network traffic e.g. cluster VPN access, OpenStack instance access
`5` | `external` | External site network | Inbound/outbound site network access

###Internal networks
We recommend the following internal network setups when using the Alces Symphony appliances: 

Network name | VLAN | Network | Netmask
:---: | :---: | :---: | :---:
`mgt` | 1 | 10.111.0.0 | 255.255.0.0
`prv` | `2` | 10.110.0.0 | 255.255.0.0
`build` | `3` | 10.78.0.0 | 255.255.0.0
`dmz` | `4` | 10.200.0.0 | 255.255.0.0
`external` | `5` | `site specific` | `site specific`

#Prepare symphony VM master
Once a suitable VM master has been prepared, we can begin configuring the VM ready to deploy the Symphony appliances. 

##Prepare networks

On the VM master, insert the interface names used on the master host, e.g. `em` or `eth` and save as variables. 

```bash
INTERFACE=em
MGTINT=em1
```

Begin configuring the VM master network interfaces:

`# cd /etc/sysconfig/network-scripts/`

`# cp ifcfg-$MGTINT ifcfg-build`

`# cp ifcfg-$MGTINT.1 ifcfg-mgt`

`# cp ifcfg-$MGTINT.2 ifcfg-prv`

`# cp ifcfg-$MGTINT.1 ifcfg-$MGTINT.4`

`# cp ifcfg-$MGTINT.4 ifcfg-dmz`

`# cp ifcfg-$MGTINT.1 ifcfg-$MGTINT.5`

`# cp ifcfg-$MGTINT.5 ifcfg-ext`

Remove `TYPE`, `STP` and `VLAN` lines from each of the newly created bridges: `build`, `mgt`, `prv`, `dmz`, `ext`

Remove `IPADDR`, `GATEWAY` and `DNS` lines from each of the `ifcfg-em.X` configuration files. 

Remove `IPADDR`, `GATEWAY` and `DNS` lines from `ifcfg-dmz` and set `BOOTPROTO=none`

Remove `IPADDR`, `GATEWAY` and `DNS` lines from `ifcfg-ext` and set `BOOTPROTO=dhcp`

Set up the network bridges: 

`# echo "BRIDGE=build" >> ifcfg-$MGTINT`

`# echo "BRIDGE=mgt" >> ifcfg-$MGTINT.1`

`# echo "BRIDGE=prv" >> ifcfg-$MGTINT.2`

`# echo "BRIDGE=dmz" >> ifcfg-$MGTINT.4`

`# echo "BRIDGE=ext" >> ifcfg-$MGTINT.5`

Set up firewalld: 

`# systemctl enable firewalld && systemctl start firewalld`

`# for zone in build prv mgt ib ext dmz; do firewall-cmd --new-zone $zone --permanent; done`

`# for zone in build prv mgt ext dmz; do firewall-cmd --add-service ssh --zone $zone --permanent; done`

Reload firewalld: 

`# firewall-cmd --reload`

Further bridge configuration: 

```bash
cat << 'EOF' >> /etc/rc.local
for br in prv mgt build dmz ext stg; do
echo 0 > /sys/class/net/$br/bridge/multicast_snooping
echo 1 > /sys/class/net/$br/bridge/multicast_querier
done
EOF
```

`# chmod +x /etc/rc.local`

##Prepare libvirt host
We will use the Libvirt virtualization API to host the containers, set up the master host as a Libvirt host: 

`# yum groupinstall -y virtualization-platform virtualization-tools`

`# yum install -y virt-viewer` 

Start libvirt: 

`# systemctl enable libvirtd && systemctl start libvirtd`

Define VM pools: 

`# POOL=/opt/vm #specify an area on the master host to use as VM pool, preferably with large storage area`

`# virsh pool-define-as local dir - - - - \"$POOL\"`

`# virsh pool-build local`

`# virsh pool-start local`

`# virsh pool-autostart local`

#Obtain Symphony appliances


#Boot Symphony appliances
Once the appliance configuration files have been set, boot the installed appliances, e.g.: 

`# virsh start symphony-director`

Boot all required appliances. 

#Appliance customisation
The following configurations must be performed in the order specified. 

##Symphony-director
Remove the existing certificates and generate a new set for Puppet

Update Symphony repository

`# pdsh -g symphony 'cd /var/lib/symphony; git pull'`

`# service httpd stop; rm -rf /var/lib/puppet/ssl/*; service puppetmaster start; sleep 20; service puppetmaster stop; service httpd start`

Remove the existing keys and generate new SSH keys: 

`# /var/lib/symphony/director/bin/install_keys.sh`

Prepare the Symphony Puppet environment modules: 

`# /var/lib/symphony/puppet/bin/prepare_modules.sh`

Remove the existing keys and generate new OpenVPN keys: 

`# sh /var/lib/symphony/director/bin/reset_openvpn_keys.sh`

Update symphony checkout:
```
cd /var/lib/symphony; git pull
```

Open and edit the `/etc/puppet/environments/symphony/hieradata/site.yaml` configuration file to begin customising the environment. 

Set the cluster name: 

```yaml
symphonydirector::clientname: clustername
```

Run Puppet on the symphony-director appliance to apply customisations: 

`# puppet agent -t --environment=symphony`

Set the preferred root password with the `passwd` command.

Install Alces Cobbler snippets to the environment: 

`# /var/lib/symphony/cobbler/bin/install_all.sh`

#All other installed appliances
For each of the installed appliances, remove the existing Puppet certificates and sign up for a new certificate from symphony-director. Open a session on both symphony-director and the appliance to sign up. 

Update symphony checkout:
```
cd /var/lib/symphony; git pull
```

Remove the Alces symphony repo: 

`# rm -fv /etc/yum.repos.d/symphony.repo`

On each of the appliances to generate new certificates for: 

`# rm -rf /var/lib/puppet/ssl`

Insert a suitable wait time. Whilst the pause is in place - you will need to perform a task on the symphony-director VM.

`# puppet agent -t --environment=symphony --waitforcert 5`

On symphony-director: 

`# puppet cert sign symphony-app`

***NOTE***: If puppet fails to run on the client, run `puppet cert clean symphony-app` on from director, then from your chosen client re-run: 

`# rm -rf /var/lib/puppet/ssl`

`# puppet agent -t --environment=symphony --waitforcert 5`

Set the root password with `passwd`.

Repeat for each installed appliance. 

##Symphony-repo
Begin by updating the Pulp databases and restart Pulp: 

`# service mongod restart`

`# sudo -u apache pulp-manage-db`

`# service httpd restart`

`# service pulp_workers restart`

`# service pulp_resource_manager restart`

`# shutdown -r now`

Once rebooted - edit the `/var/lib/symphony/repo/etc/yum-sources.conf` file and ensure each setting is set to `alces`

Write the configuration changes: 

`# /var/lib/symphony/repo/bin/write_configs.sh`

##Symphony-director
On the symphony-director machine, edit the `/var/lib/symphony/etc/symphony.cfg` configuration file with the required customisations.

Copy the configuration file to other appliances for later use: 

```bash
for app in directory controller gateway; do
scp /var/lib/symphony/etc/symphony.cfg symphony-$app:/var/lib/symphony/etc/symphony.cfg;
done
```

Run the customisation script: 

`# /var/lib/symphony/director/bin/customize.sh`

##Symphony-directory
Ensure the previously copied configuration file with appropriate modifications is available at `/var/lib/symphony/etc/symphony.cfg`

Run the customization script - note, dependent on entropy - the IPA installation can take a long time to complete. 

`# /var/lib/symphony/directory/bin/customize.sh`

##Symphony-director
Customise Metalware for site preferences in `/opt/metalware/etc/ipmi.conf` - set IPMI username and password

Set the default root password for all machines deployed with Cobbler: 

```bash
$ PASS=`openssl passwd -1` ; sed -i /etc/cobbler/settings -e "s|^default_password_crypted.*|default_password_crypted: \"$PASS\"|g"; service cobblerd restart
```

Import some basic Cobbler repositories and information

`# /var/lib/symphony/cobbler/bin/install_distro.sh centos7 alces`

Modify the Alces management dashboard to display the cluster name (line 43), located at `/opt/symphony-management-dashboard/htdocs/index.html`

Configure Cobbler site specifics: 

Modify `/var/lib/symphony/cobbler/bin/cobbler_helpers/config/site` with appropriate customisations

Set the preferred Cobbler password:

`# htdigest /etc/cobbler/users.digest 'Cobbler' admin`

Update repositories: 

`# /var/lib/symphony/puppet/bin/update_modules.sh`

`# pdsh -g symphony rm -v /etc/yum.repos.d/symphony.repo`

`# pdsh -g symphony puppet agent -t --environment=symphony`

##Symphony-monitor
Set the preferred Nagios password: 

`# htpasswd /etc/nagios/passwd nagiosadmin`

`# htpasswd /etc/nagios/passwd admin`

#Optional: OpenStack deployments

##Symphony-directory

Add OpenStack hosts and user entries to IPA

`# /var/lib/symphony/directory/bin/openstack.sh`

##Symphony-controller

Run the IPA enrol script: 

`# /var/lib/symphony/controller/bin/customize.sh`

##Symphony-gateway

Run the IPA enrol script:

`# /var/lib/symphony/gateway/bin/customize.sh`

##Symphony-controller

Generate certificates and add DNS entries for `openstack.<mycluster>.compute.estate`, place in `/etc/certs/`

Copy <clientname>.crt.pem to /etc/certs/nova_crt.pem

Copy <clientname>.key.pem to /etc/certs/nova_key.pem

Customize `/var/lib/symphony/openstack/kilo/bin/vars/`:

`CLUSTER=`: insert the cluster name used (shortname only)

`GLANCEUUID=`: generate a new Glance unique id with `uuid -v4`

`KEYSTONEADMINTOKEN=`: generate a new Keystone admin token with `openssl rand -hex 10`

Run `/var/lib/symphony/openstack/kilo/bin/controller-config.sh` once all above steps are complete

Copy `/var/lib/symphony/openstack/kilo/bin/vars` to both `symphony-gateway` and `symphony-storage` appliances

Restart machine when complete

##Symphony-gateway

Run `/var/lib/symphony/openstack/kilo/bin/gateway-config.sh`

Restart machine when complete

##Symphony-storage

Run `var/lib/symphony/openstack/kilo/bin/storage-config.sh`

Restart machine when complete


