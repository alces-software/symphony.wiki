#Howto setup a symphony master host (VM master with HA)

* Pre-req
 - ensure all members can freely login to themselves and other members with no password
 - shared disk

## Stage1

* Setup bonding
* Setup bridges
  - one bridge for each cluster network:
     - prv
     - mgt
     - build
     - dmz
     - ext
* Configure shared disk array

* Configure base
```
MASTER1=master1
IPMASTER1=10.110.0.11
MASTER2=master2
IPMASTER2=10.110.0.12
STGALIAS=storage
IPSTGALIAS=10.110.0.15
DOMAIN=prv.mycluster.compute.estate


cat << EOF >> /etc/hosts
$IPMASTER1     $MASTER1.$DOMAIN $MASTER1
$IPMASTER2     $MASTER2.$DOMAIN $MASTER2
$IPSTGALIAS     $STGALIAS.$DOMAIN $STGALIAS
EOF

#Configure firewalls
firewall-cmd --new-zone build --permanent
firewall-cmd --new-zone prv --permanent
firewall-cmd --new-zone mgt --permanent
firewall-cmd --new-zone ib --permanent
firewall-cmd --new-zone ext --permanent
firewall-cmd --new-zone dmz --permanent

firewall-cmd --add-service ssh --zone prv --permanent
firewall-cmd --add-service ssh --zone mgt --permanent
firewall-cmd --add-service ssh --zone ext --permanent
firewall-cmd --add-service ssh --zone dmz --permanent
firewall-cmd --add-service ssh --zone build --permanent

PRV=prv
MGT=mgt
IB=ib0
EXT=ext
DMZ=dmz
BUILD=build

firewall-cmd --add-interface $PRV --zone prv --permanent
firewall-cmd --add-interface $MGT --zone mgt --permanent
firewall-cmd --add-interface $IB --zone ib --permanent
firewall-cmd --add-interface $EXT --zone ext --permanent
firewall-cmd --add-interface $DMZ --zone dmz --permanent
firewall-cmd --add-interface $BUILD --zone build --permanent

firewall-cmd --set-target 'ACCEPT' --zone ib --permanent

echo 'ZONE=ext' >>  /etc/sysconfig/network-scripts/ifcfg-$EXT
echo 'ZONE=ib' >>  /etc/sysconfig/network-scripts/ifcfg-$IB
echo 'ZONE=prv' >>  /etc/sysconfig/network-scripts/ifcfg-$PRV
echo 'ZONE=mgt' >>  /etc/sysconfig/network-scripts/ifcfg-$MGT
echo 'ZONE=dmz' >>  /etc/sysconfig/network-scripts/ifcfg-$DMZ
echo 'ZONE=build' >>  /etc/sysconfig/network-scripts/ifcfg-$BUILD


cat << 'EOF' >> /etc/rc.local
for br in prv mgt build dmz ext stg; do
  echo 0 > /sys/class/net/$br/bridge/multicast_snooping
  echo 1 > /sys/class/net/$br/bridge/multicast_querier
done
EOF
chmod +x /etc/rc.local

#PACKAGES
yum install -y pcs fence-agents-all
firewall-cmd --add-service=high-availability --zone prv --permanent
firewall-cmd --add-service=high-availability --zone mgt --permanent
firewall-cmd --reload

```

* Set hacluster password (secure admin)
```
passwd hacluster
```

* Start pcsd
```
systemctl start pcsd.service
systemctl enable pcsd.service
```

## STAGE 2 (after stage 1 is completed on all member nodes)

* Setup pcs on one of the 2 hosts
```
MASTER1=master1
IPMASTER1=10.110.0.11
IPMASTER1BMC=10.111.0.11
MASTER2=master2
IPMASTER2=10.110.0.12
STGALIAS=storage
IPSTGALIAS=10.110.0.15
IPMASTER2BMC=10.111.0.12
DOMAIN=prv.mycluster.compute.estate
CLUSTER=myclusterMASTERS

BMCPASSWORD=letmein
```


* Authenticate user (enter hacluster:password when prompted)
```
pcs cluster auth $MASTER1.$DOMAIN  $MASTER2.$DOMAIN
```

* Start the cluster
```
pcs cluster setup --start --name $CLUSTER $MASTER1.$DOMAIN  $MASTER2.$DOMAIN
```

* Create the stonith devices
```
pcs stonith create ipmi_master1 fence_ipmilan params ipaddr="$IPMASTER1BMC" login="admin" passwd="$BMCPASSWORD" power_wait="10" lanplus="1" method="cycle" pcmk_host_list="$MASTER1.$DOMAIN" cipher=1 pcmk_host_check="static-list"
pcs stonith create ipmi_master2 fence_ipmilan params ipaddr="$IPMASTER2BMC" login="admin" passwd="$BMCPASSWORD" power_wait="10" lanplus="1" method="cycle" pcmk_host_list="$MASTER2.$DOMAIN"  cipher=1 pcmk_host_check="static-list"

pcs constraint location ipmi_master1 prefers $MASTER2.$DOMAIN
pcs constraint location ipmi_master2 prefers $MASTER1.$DOMAIN
pcs resource defaults resource-stikiness=100
```

* Install packages for shared storage on both hosts
```
yum -y install gfs2-utils dlm lvm2-cluster
```

* Enable and configure LVM on both hosts
```
lvmconf --enable-cluster
```
 - edit lvm.conf, set auto_acivation_volume_list = [ "system" ] (only activate volumes here)

* Create dlm spaces
```
pcs resource create dlm ocf:pacemaker:controld op monitor interval=30s on-fail=fence clone interleave=true ordered=true
pcs resource create clvmd ocf:heartbeat:clvm op monitor interval=30s on-fail=fence clone interleave=true ordered=true
pcs constraint order start dlm-clone then clvmd-clone
pcs constraint colocation add clvmd-clone with dlm-clone
```

* Configure logical volumes as required
```
pvcreate /dev/mapper/ha
pvcreate /dev/mapper/shared

vgcreate -c y  ha /dev/mapper/ha
vgcreate -c y  sharedVG /dev/mapper/shared

```

* lvcreate required volumes
 - ha
 - users?
 - apps?

* Create required resources
```
pcs resource create sharedVG LVM volgrpname=sharedVG exclusive=true --group=storage
pcs resource create haVG LVM volgrpname=ha exclusive=false  clone interleave=true ordered=true
pcs property set no-quorum-policy=freeze
```

* Format ha volume
```
mkfs.gfs2 -p lock_dlm -t $CLUSTER:ha -j 4 /dev/ha/ha
mkdir /opt/ha
pcs resource create haFS Filesystem device="/dev/ha/ha" directory="/opt/ha" fstype="gfs2" "options=noatime,nodiratime" op monitor interval=10s on-fail=fence clone interleave=true
pcs constraint order start haVG-clone then haFS-clone
pcs constraint colocation add haFS-clone with haVG-clone
pcs constraint order start clvmd-clone then haVG-clone
```

* Format SharedVG volumes
```
mkfs.ext4 -L users /dev/sharedVG/users
pcs resource create usersFS Filesystem device="/dev/sharedVG/users" directory="/users" fstype="ext4" "options=defaults" op monitor interval=30s on-fail=fence --group='storage'
pcs resource create appsFS Filesystem device="/dev/sharedVG/apps" directory="/opt/apps" fstype="ext4" "options=defaults" op monitor interval=30s on-fail=fence --group='storage'
pcs resource create NFS Nfsserver nfs_ip='$IPSTGALIAS' nfsd_args="32" --group='storage'
pcs resource create exportUsers exportfs options="rw,no_root_squash,no_subtree_check,sync" clientspec="10.110.0.0/255.255.0.0" directory="/users" fsid="10" unlock_on_stop="true" wait_for_leasetime_on_stop="true" --group='storage'
pcs resource create exportApps exportfs options="rw,no_root_squash,no_subtree_check,sync" clientspec="10.110.0.0/255.255.0.0" directory="/opt/apps" fsid="11" unlock_on_stop="true" wait_for_leasetime_on_stop="true" --group='storage'
pcs resource create storageIP IPaddr ip=$IPSTGALIAS cidr_netmask=24 --group storage
pcs resource create NFSnotify nfsnotify source_host='$IPSTGALIAS' --group 'storage'
pcs constraint location storage prefers $MASTER2.$DOMAIN
pcs constraint order start clvmd-clone then storage
```

* Open firewall for nfs (both machines)
```
firewall-cmd --add-service nfs --zone prv --permanent
firewall-cmd --add-service nfs --zone prv
``` 

# Enable for VM

* Install packages
```
yum groupinstall -y virtualization-platform virtualization-tools 
yum install -y python-virtinst virt-viewer
systemctl start libvirtd
systemctl enable libvirtd
```

* Define libvirt pools
```
virsh pool-define-as local dir - - - - "/opt/ha/vm/"
virsh pool-build local
virsh pool-start local
virsh pool-autostart local
```

* Open firewall for libvirt coms
```
firewall-cmd --add-port 49152-49215/tcp --zone prv --permanent
firewall-cmd --add-port 49152-49215/tcp --zone prv
sed -i -e 's/^#listen_tcp.*$/listen_tcp=1/g' /etc/libvirt/libvirtd.conf
service libvirtd restart
```

* Add Virtual Domains
```
CLUSTER=mycluster
pcs resource create symphony-director VirtualDomain config=/opt/ha/vmconfigs/symphony-director-v1.0.3-$CLUSTER.xml migration_transport="ssh" hypervisor=qemu:///system
pcs resource meta symphony-director allow-migrate=true
pcs constraint colocation add symphony-director with haFS-clone
pcs constraint order start haFS-clone then symphony-director

pcs resource create symphony-repo VirtualDomain config=/opt/ha/vmconfigs/symphony-repo-v1.0.3-$CLUSTER.xml migration_transport="ssh" hypervisor=qemu:///system
pcs resource meta symphony-repo allow-migrate=true
pcs constraint colocation add symphony-repo with haFS-clone
pcs constraint order start haFS-clone then symphony-repo

pcs resource create symphony-monitor VirtualDomain config=/opt/ha/vmconfigs/symphony-monitor-v1.0.3-$CLUSTER.xml migration_transport="ssh" hypervisor=qemu:///system
pcs resource meta symphony-monitor allow-migrate=true
pcs constraint colocation add symphony-monitor with haFS-clone
pcs constraint order start haFS-clone then symphony-monitor

pcs resource create directory1 VirtualDomain config=/opt/ha/vmconfigs/directory1.$CLUSTER.xml migration_transport="ssh" hypervisor=qemu:///system
pcs resource meta directory1 allow-migrate=true
pcs constraint colocation add directory1 with haFS-clone
pcs constraint order start haFS-clone then directory1

pcs resource create symphony-app VirtualDomain config=/opt/ha/vmconfigs/symphony-app-v1.0.3-$CLUSTER.xml migration_transport="ssh" hypervisor=qemu:///system
pcs resource meta symphony-app allow-migrate=true
pcs constraint colocation add symphony-app with haFS-clone
pcs constraint order start haFS-clone then symphony-app

MACHINE=headnode1
pcs resource create $MACHINE VirtualDomain config=/opt/ha/vmconfigs/$MACHINE.$CLUSTER.xml migration_transport="ssh" hypervisor=qemu:///system
pcs resource meta $MACHINE allow-migrate=true
pcs constraint colocation add $MACHINE with haFS-clone
pcs constraint order start haFS-clone then $MACHINE

```

