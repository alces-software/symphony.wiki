#Howto setup Lustre HA

* Pre-req
 - shared disk

## Stage1

* Configure shared disk array

* Install Lustre
```
yum -y  update
yum -y install lustre kernel lustre-osd-ldiskfs lustre-modules e2fsprogs e2fsprogs-devel
cat << EOF >> /etc/modprobe.d/symphony-lustre.conf
#LIMIT MDS LOAD
options mdt mds_num_threads=96
#LIMIT OSS LOAD
options ost oss_num_threads=96
EOF
cat << EOF >> /etc/modprobe.d/symphony-lustre.conf
options lnet networks=tcp0(em1)
EOF

```

* Configure base
```
MASTER1=meta1
IPMASTER1=192.168.254.1
MASTER2=meta2
IPMASTER2=192.168.254.2
DOMAIN=ha


cat << EOF >> /etc/hosts
$IPMASTER1     $MASTER1.$DOMAIN
$IPMASTER2     $MASTER2.$DOMAIN
EOF

#PACKAGES
yum install -y pcs fence-agents-all
yum -y install pacemaker-libs pacemaker-cluster-libs pacemaker-cli pacemaker-libs corosync corosynclib pacemaker
yum -y groupinstall "High Availability"

#Create users
groupadd -g 189 haclient
useradd -u 189 -s /sbin/nologin -c "cluster user" -N -g 189 hacluster
```

* Set hacluster password (secure admin)
```
passwd hacluster
```

* Start pcsd
```
service pcsd start
chkconfig pcsd on
```

## STAGE 2 (after stage 1 is completed on all member nodes)

* Setup pcs on one of the 2 hosts
```
MASTER1=meta1
IPMASTER1=192.168.254.1
IPMASTER1BMC=10.111.0.21
MASTER2=meta2
IPMASTER2=192.168.254.2
IPMASTER2BMC=10.111.0.22
DOMAIN=ha
CLUSTER=myclusterMETA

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

* Create the resources
```
pcs resource create mdt1 lustrefs device="/dev/mapper/mdt" mountpoint="/mnt/lustre/mdt" force_fsck="0" force_unmount="1" self_fence="1" op monitor interval=30s on-fail=fence
pcs constraint location mdt1 prefers $MASTER1.$DOMAIN
```