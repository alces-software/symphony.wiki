# Alces Reference Ceph install (manual)

IDM - no support for wildcard domains so no bucket.monitor1.x.x

# ssh key login
* Create a cephmaster root key on a monitor and copy to all members of the ceph cluster:
```
ssh-keygen
ssh-copy-id <all ceph members>

scp .ssh/id_rsa* <all ceph monitors>:/root/.ssh/.
```

##All Ceph:
```
useradd ceph -M -N -u 505
echo "ceph ALL = (root) NOPASSWD:ALL" > /etc/sudoers.d/ceph
chmod 0440 /etc/sudoers.d/ceph
sed -i -e "s/^Defaults *requiretty$/#Defaults    requiretty/g" /etc/sudoers

PRV_INT=bond0.2
BUILD_INT=bond0
DMZ_INT=

systemctl enable firewalld
systemctl start firewalld
echo 'ZONE=prv' >> /etc/sysconfig/network-scripts/ifcfg-$PRV_INT
echo 'ZONE=build' >> /etc/sysconfig/network-scripts/ifcfg-$BUILD_INT
if ! [ -z "$DMZ_INT" ]; then
  echo 'ZONE=dmz' >>  /etc/sysconfig/network-scripts/ifcfg-$DMZ_INT
  firewall-cmd --add-interface $DMZ_INT --zone dmz --permanent
  firewall-cmd --add-interface $DMZ_INT --zone dmz
fi
firewall-cmd --new-zone prv --permanent
firewall-cmd --new-zone build --permanent
firewall-cmd --add-interface $PRV_INT --zone prv --permanent
firewall-cmd --add-interface $BUILD_INT --zone build --permanent
firewall-cmd --add-interface $PRV_INT --zone prv
firewall-cmd --add-interface $BUILD_INT --zone build
firewall-cmd --add-service ssh --zone prv --permanent
firewall-cmd --add-service ssh --zone build --permanent
firewall-cmd --reload

(required for now (march15))# echo 'check_obsoletes=1' >> /etc/yum/pluginconf.d/priorities.conf
yum -y install snappy leveldb gdisk python-argparse gperftools-libs ceph

```

##MONITOR[1-x]:
```
firewall-cmd --zone=prv --add-port=6789/tcp --permanent
firewall-cmd --reload
FSID=`uuidgen`

COPY_WITH_MODS /etc/ceph/ceph.conf
ceph-authtool --create-keyring /etc/ceph/ceph.mon.keyring --gen-key -n mon. --cap mon 'allow *'
ceph-authtool --create-keyring /etc/ceph/ceph.client.admin.keyring --gen-key -n client.admin --set-uid=0 --cap mon 'allow *' --cap osd 'allow *' --cap mds 'allow'
ceph-authtool /etc/ceph/ceph.mon.keyring --import-keyring /etc/ceph/ceph.client.admin.keyring

#COPY KEYS TO OTHER MONITORS
#Reboot monitors to enable firewall

#CREATE MONITOR MAP
FSID=`cat /etc/ceph/ceph.conf | grep fsid | awk ' { print $3 } '`
monmaptool --create --add `hostname -s` `hostname -i` --fsid $FSID /etc/ceph/monmap
monmaptool --add <hostname> <ip> --fsid $FSID /etc/ceph/monmap

#CREATE MONITOR FS
mkdir /var/lib/ceph/mon/ceph-`hostname -s`
ceph-mon --mkfs -i `hostname -s` --monmap /etc/ceph/monmap --keyring /etc/ceph/ceph.mon.keyring
touch /var/lib/ceph/mon/ceph-`hostname -s`/done
touch /var/lib/ceph/mon/ceph-`hostname -s`/sysvinit
/etc/init.d/ceph start mon.`hostname -s`
chkconfig ceph on


#Copy config to each block client
scp /etc/ceph/ceph.conf block1:/etc/ceph/.
```

##GW[1-x]:
```
yum -y install httpd mod_fastcgi
COPY_WITH_MODS /etc/httpd/conf/httpd.conf (ServerName)
systemctl restart httpd
yum -y install ceph-radosgw ceph radosgw-agent

```

##BLOCK[1-x]:
```
firewall-cmd --zone=prv --add-port=6800-7100/tcp --permanent
firewall-cmd --reload

#pre formatted fstab mountpoint, mounting fs up correctly
for EXISTING_MP in /mnt/osd1 /mnt/osd2 /mnt/osd3 ; do
echo $EXISTING_MP
OSDUUID=`uuidgen`
OSDID=`ceph osd create $OSDUUID`
mkdir /var/lib/ceph/osd/ceph-$OSDID
umount $EXISTING_MP
sed -i -e "s|$EXISTING_MP|/var/lib/ceph/osd/ceph-$OSDID|g" /etc/fstab
mount /var/lib/ceph/osd/ceph-$OSDID
if ( mount | grep -q /var/lib/ceph/osd/ceph-$OSDID ); then
  ceph-osd -i $OSDID --mkfs --mkkey --osd-uuid $OSDUUID
  ceph auth add osd.$OSDID osd 'allow *' mon 'allow profile osd' -i /var/lib/ceph/osd/ceph-$OSDID/keyring
  ceph osd crush add-bucket `hostname -s` host
  ceph osd crush move `hostname -s` root=default
  ceph osd crush add osd.$OSDID 1.0 host=`hostname -s`

  touch /var/lib/ceph/osd/ceph-$OSDID/sysvinit
  /etc/init.d/ceph start osd.$OSDID
fi
done
chkconfig ceph on

