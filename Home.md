Welcome to the network_performance wiki!
## Important Points
### TCP
* Routers는 tcp packet을 재구성해서 보낸다. router의 mss 대로 재 편집한다.
* write시에 packet이 발행된다. 작으면 작은대로 보낸다.
* 반대편에서 write가 일어나면 그 packet에 Ack가 실려 온다. 
* write시에 packet이 mss보다 크면 쪼개서 보내는데 이때 ack를 위해서 zero sized packet이 반대편에서 날아올수 있다.
* 되도록 packet은 최소 mss만큼 보내자
## Baseline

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