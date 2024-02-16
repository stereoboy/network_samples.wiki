
## Ethernet Cable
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