# Howto setup bonding


* Create bonding modprobe conf

- mode1 = failover bond

```
BOND=bond0
MODE=1
PRIMARY=em4
cat << EOF >> /etc/modprobe.d/symphony-bonding.conf
alias $BOND bonding
options $BOND mode=$MODE miimon=80 primary=$PRIMARY
EOF
```

- copy the primary interface /etc/sysconfig/network-script/ifcfg-$INTERFACE file to /etc/sysconfig/network-script/ifcfg-$BOND, edit and configure bond name

- edit the member interface, set to BOOTPROTO=none and add:
```
SLAVE=yes
MASTER=$BOND
```