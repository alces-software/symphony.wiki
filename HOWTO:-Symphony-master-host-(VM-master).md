#Howto setup a symphony master host (VM master with HA)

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