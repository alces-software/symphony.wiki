# Alces Reference Ceph install (manual)

IDM - no support for wildcard domains so no bucket.monitor1.x.x

SYMPHONY-DIRECTOR:
scp /root/.ssh/id_symphony monitor1:/root/.ssh/.
scp /root/.ssh/config monitor1:/root/.ssh/.


All Ceph:
useradd ceph -M -N -u 505
echo "ceph ALL = (root) NOPASSWD:ALL" > /etc/sudoers.d/ceph
sudo chmod 0440 /etc/sudoers.d/ceph
sed -i -e "s/^Defaults *requiretty$/#Defaults    requiretty/g" /etc/sudoers

systemctl enable firewalld
systemctl start firewalld
echo 'ZONE=private' >> /etc/sysconfig/network-scripts/ifcfg-eth0
echo 'ZONE=private' >> /etc/sysconfig/network-scripts/ifcfg-eth1

firewall-cmd --new-zone private --permanent
firewall-cmd --add-interface eth0 --zone private --permanent
firewall-cmd --add-interface eth1 --zone private --permanent
firewall-cmd --add-service ssh --zone private --permanent
systemctl restart firewalld

MONITOR[1-x]:
yum -y install snappy leveldb gdisk python-argparse gperftools-libs ceph
yum -y install httpd mod_fastcgi
COPY_WITH_MODS /etc/httpd/conf/httpd.conf
systemctl restart httpd
yum -y install ceph-radosgw ceph radosgw-agent
yum -y install qemu-kvm qemu-kvm-tools qemu-img qemu-guest-agent qemu-guest-agent-win32 libvirt
yum -y install ceph-deploy

firewall-cmd --zone=private --add-port=6789/tcp --permanent
firewall-cmd --reload

FSID=`uuidgen`

COPY_WITH_MODS /etc/ceph/ceph.conf
ceph-authtool --create-keyring /tmp/ceph.mon.keyring --gen-key -n mon. --cap mon 'allow *'
ceph-authtool --create-keyring /etc/ceph/ceph.client.admin.keyring --gen-key -n client.admin --set-uid=0 --cap mon 'allow *' --cap osd 'allow *' --cap mds 'allow'
ceph-authtool /tmp/ceph.mon.keyring --import-keyring /etc/ceph/ceph.client.admin.keyring
monmaptool --create --add monitor1 10.10.3.11 --fsid $FSID /tmp/monmap
mkdir /var/lib/ceph/mon/ceph-monitor1
ceph-mon --mkfs -i monitor1 --monmap /tmp/monmap --keyring /tmp/ceph.mon.keyring
touch /var/lib/ceph/mon/ceph-monitor1/done
touch /var/lib/ceph/mon/ceph-monitor1/sysvinit
/etc/init.d/ceph start mon.monitor1
chkconfig ceph on
#Copy config to each block client
scp /etc/ceph/ceph.* block1:/etc/ceph/.

BLOCK[1-x]:
yum -y install snappy leveldb gdisk python-argparse gperftools-libs ceph
yum -y install qemu-kvm qemu-kvm-tools qemu-img qemu-guest-agent qemu-guest-agent-win32 libvirt
yum -y install ceph-deploy

firewall-cmd --zone=private --add-port=6800-7100/tcp --permanent
firewall-cmd --reload

#partition data drive
parted -a optimal /dev/vdb mklabel gpt
parted -a optimal /dev/vdb mkpart primary 0% 100%
mkfs -t ext4 /dev/vdb1

OSDUUID=`uuidgen`
OSDID=`ceph osd create $OSDUUID`
mkdir /var/lib/ceph/osd/ceph-$OSDID
mount -o user_xattr /dev/vdb1 /var/lib/ceph/osd/ceph-$OSDID
ceph-osd -i $OSDID --mkfs --mkkey --osd-uuid $OSDUUID
ceph auth add osd.$OSDID osd 'allow *' mon 'allow profile osd' -i /var/lib/ceph/osd/ceph-$OSDID/keyring
ceph osd crush add-bucket `hostname -s` host
ceph osd crush move `hostname -s` root=default

ceph osd crush add osd.$OSDID 1.0 host=`hostname -s`

touch /var/lib/ceph/osd/ceph-$OSDID/sysvinit
/etc/init.d/ceph start osd.$OSDID
chkconfig ceph on

