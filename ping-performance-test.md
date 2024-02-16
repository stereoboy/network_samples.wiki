
# Ethernet Cable
### Test setup
<details>
  <summary> show me </summary>



* Machine #1
  ```
  uname -a
  Linux wom 5.15.0-94-generic #104-Ubuntu SMP Tue Jan 9 15:25:40 UTC 2024 x86_64 x86_64 x86_64 GNU/Linux
  ```
  ```
  lsb_release -a
  LSB Version:	core-11.1.0ubuntu4-noarch:security-11.1.0ubuntu4-noarch
  Distributor ID:	Ubuntu
  Description:	Ubuntu 22.04.2 LTS
  Release:	22.04
  Codename:	jammy
  ```
  * `ifconfig enp6s0`
    ```
    enp6s0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
            inet 192.168.1.2  netmask 255.255.255.0  broadcast 192.168.1.255
            inet6 fe80::3356:710e:8b50:e566  prefixlen 64  scopeid 0x20<link>
            ether d8:9e:f3:98:c1:76  txqueuelen 1000  (Ethernet)
            RX packets 648  bytes 68020 (68.0 KB)
            RX errors 0  dropped 522  overruns 0  frame 0
            TX packets 128  bytes 21868 (21.8 KB)
            TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
            device interrupt 19

    ```
  * `sudo lshw -class network`
    ```
      *-network
          description: Ethernet interface
          product: Killer E2500 Gigabit Ethernet Controller
          vendor: Qualcomm Atheros
          physical id: 0
          bus info: pci@0000:06:00.0
          logical name: enp6s0
          version: 10
          serial: d8:9e:f3:98:c1:76
          size: 1Gbit/s
          capacity: 1Gbit/s
          width: 64 bits
          clock: 33MHz
          capabilities: pm pciexpress msi msix bus_master cap_list ethernet physical tp 10bt 10bt-fd 100bt 100bt-fd 1000bt-fd autonegotiation
          configuration: autonegotiation=on broadcast=yes driver=alx driverversion=5.15.0-94-generic duplex=full ip=192.168.1.2 latency=0 link=yes multicast=yes port=twisted pair speed=1Gbit/s
          resources: irq:19 memory:ec400000-ec43ffff ioport:d000(size=128)

    ```

* Machine #2 (Orin)
  ```
  uname -a
  Linux nesfr7-01 5.10.104-tegra #1 SMP PREEMPT Wed Aug 10 20:17:07 PDT 2022 aarch64 aarch64 aarch64 GNU/Linux
  ```
  ```
  lsb_release -a
  No LSB modules are available.
  Distributor ID: Ubuntu
  Description:    Ubuntu 20.04.4 LTS
  Release:        20.04
  Codename:       focal
  ```
  * `ifconfig`
    ```
    eth0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1466
            inet 192.168.1.2  netmask 255.255.255.0  broadcast 192.168.1.255
            inet6 fe80::856:5412:f110:5eb5  prefixlen 64  scopeid 0x20<link>
            ether 48:b0:2d:a4:f7:f0  txqueuelen 1000  (Ethernet)
            RX packets 126  bytes 14689 (14.6 KB)
            RX errors 0  dropped 87  overruns 0  frame 0
            TX packets 46  bytes 7034 (7.0 KB)
            TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
    ```
  * `lshw -class network`
    ```
      *-network:1
          description: Ethernet interface
          physical id: 2
          logical name: eth0
          serial: 48:b0:2d:a4:f7:f0
          size: 1Gbit/s
          capacity: 10Gbit/s
          capabilities: ethernet physical 100bt 100bt-fd 1000bt-fd 10000bt-fd autonegotiation
          configuration: autonegotiation=on broadcast=yes driver=nvethernet driverversion=5.10.104-tegra duplex=full ip=192.168.1.2 link=yes multicast=yes port=twisted pair speed=1Gbit/s

    ```
</details>

### Direct Ethernet Cable Wired without Switch
```
wom@wom:~$ ping -c100 192.168.1.2
PING 192.168.1.2 (192.168.1.2) 56(84) bytes of data.
64 bytes from 192.168.1.2: icmp_seq=1 ttl=64 time=1.15 ms
64 bytes from 192.168.1.2: icmp_seq=2 ttl=64 time=0.995 ms
64 bytes from 192.168.1.2: icmp_seq=3 ttl=64 time=1.08 ms
64 bytes from 192.168.1.2: icmp_seq=4 ttl=64 time=1.11 ms
64 bytes from 192.168.1.2: icmp_seq=5 ttl=64 time=0.766 ms
64 bytes from 192.168.1.2: icmp_seq=6 ttl=64 time=0.882 ms
64 bytes from 192.168.1.2: icmp_seq=7 ttl=64 time=0.837 ms
64 bytes from 192.168.1.2: icmp_seq=8 ttl=64 time=1.09 ms
64 bytes from 192.168.1.2: icmp_seq=9 ttl=64 time=1.12 ms
64 bytes from 192.168.1.2: icmp_seq=10 ttl=64 time=0.987 ms
...
64 bytes from 192.168.1.2: icmp_seq=99 ttl=64 time=0.905 ms
64 bytes from 192.168.1.2: icmp_seq=100 ttl=64 time=1.10 ms

--- 192.168.1.2 ping statistics ---
100 packets transmitted, 100 received, 0% packet loss, time 99223ms
rtt min/avg/max/mdev = 0.493/1.024/1.245/0.126 ms
```
```
--- 192.168.1.2 ping statistics ---
100 packets transmitted, 100 received, 0% packet loss, time 99756ms
rtt min/avg/max/mdev = 0.229/0.943/1.198/0.150 ms
```
```
--- 192.168.1.2 ping statistics ---
100 packets transmitted, 100 received, 0% packet loss, time 99860ms
rtt min/avg/max/mdev = 0.300/0.945/1.228/0.143 ms
```
### Ethernet Cable Wired with Switch
```
--- 192.168.1.2 ping statistics ---
100 packets transmitted, 100 received, 0% packet loss, time 99179ms
rtt min/avg/max/mdev = 0.225/1.042/1.832/0.166 ms
```
```
--- 192.168.1.2 ping statistics ---
100 packets transmitted, 100 received, 0% packet loss, time 99303ms
rtt min/avg/max/mdev = 0.634/1.031/1.276/0.125 ms
```
```
--- 192.168.1.2 ping statistics ---
100 packets transmitted, 100 received, 0% packet loss, time 99726ms
rtt min/avg/max/mdev = 0.234/0.931/1.156/0.134 ms
```
```
--- 192.168.1.2 ping statistics ---
100 packets transmitted, 100 received, 0% packet loss, time 99544ms
rtt min/avg/max/mdev = 0.258/0.967/1.278/0.156 ms
```