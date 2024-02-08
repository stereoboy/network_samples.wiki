Welcome to the network_performance wiki!
## Important Points
### TCP
* Routers는 tcp packet을 재구성해서 보낸다. router의 mss 대로 재 편집한다.
* write시에 packet이 발행된다. 작으면 작은대로 보낸다.
* 반대편에서 write가 일어나면 그 packet에 Ack가 실려 온다. 
* write시에 packet이 mss보다 크면 쪼개서 보내는데 이때 ack를 위해서 zero sized packet이 반대편에서 날아올수 있다.
* 되도록 packet은 최소 mss만큼 보내자
## Baseline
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
## Install
### WebSocket
```
$ pip3 uninstall python-socketio
$ pip3 install -I websocket websocket-client
```
### Python-SocketIO `v4.6.1`(latest v4)
```
$ pip3 uninstall websocket websocket-client
$ pip3 install -I python-socketio==4.6.1
```
### Python-SocketIO `v5.10.0`
```
$ pip3 install eventlet
$ pip3 uninstall websocket websocket-client
$ pip3 install -I python-socketio==5.10.0
```
* client
```
python3 ./client.py -H "http://192.168.0.13"
```
* server
```
python3 ./server.py
```
## Performance of transferring np.zeros((640, 480, 4), dtype=np.uint8)
 
| Name | On the Same Machine | Within The Local Network|
| ---- | ------------------- | ------------------------|
| tcp socket|2500+ hz (AF_INET), 2100+ hz (AF_UNIX) |  11 ~ 15 hz             |
| rospy|     117 ~ 119 hz    |        0.6 ~ 0.8 hz     |
|socketio==4.6.1|  200 ~ 230 hz       |   10 - 11 hz             |
|socketio==5.10.0|  70 ~ 75 hz       |    6 ~ 7 hz             |
| websocket|  146 ~ 160 hz   |    13 ~ 14 hz           |