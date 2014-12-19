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

BLOCK[1-x]:
yum -y install snappy leveldb gdisk python-argparse gperftools-libs ceph
yum -y install qemu-kvm qemu-kvm-tools qemu-img qemu-guest-agent qemu-guest-agent-win32 libvirt
yum -y install ceph-deploy

firewall-cmd --zone=private --add-port=6800-7100/tcp --permanent
firewall-cmd --reload