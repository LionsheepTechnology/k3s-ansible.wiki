# Networking
We need a shared network interface name across all nodes to be used by flannel.

**1. Get the MAC address of the network interface to use**
```bash
ip link
```

<details>
  <summary>Sample output</summary>

```bash
lab@k3s-control-plane-2:~$ ip link
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN mode DEFAULT group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
2: eno2: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP mode DEFAULT group default qlen 1000
    link/ether 6c:2b:59:f8:e0:8c brd ff:ff:ff:ff:ff:ff
    altname enp0s31f6
3: wlo1: <BROADCAST,MULTICAST> mtu 1500 qdisc noop state DOWN mode DEFAULT group default qlen 1000
    link/ether 3c:f0:11:ba:cc:f0 brd ff:ff:ff:ff:ff:ff
    altname wlp0s20f3
```
</details>

**2. Edit the default netplan**

The default cloud-init netplan will have the kernel-named interface already populated.
Add a match condition on using the MAC address identified earlier and use `set-name` to define our own interface name.
 
```bash
sudo vi /etc/netplan/50-cloud-init.yaml
```

```diff
network:
    ethernets:
        eno2:
            dhcp4: true
+           match:
+               macaddress: 6c:2b:59:f8:e0:8c
+           set-name: eth0
    version: 2
    wifis: {}
```

**3. Apply the netplan**

```bash
sudo netplan apply
```

```bash
lab@k3s-control-plane-1:~$ ip link
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN mode DEFAULT group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP mode DEFAULT group default qlen 1000
    link/ether e4:54:e8:4f:0c:4a brd ff:ff:ff:ff:ff:ff
    altname enp0s31f6
3: wlo1: <BROADCAST,MULTICAST> mtu 1500 qdisc noop state DOWN mode DEFAULT group default qlen 1000
    link/ether 3c:f0:11:6c:9f:71 brd ff:ff:ff:ff:ff:ff
    altname wlp0s20f3
```