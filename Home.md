Welcome to the network_performance wiki!

## References
* TCP/IP 네트워크 스택 이해하기
  * https://d2.naver.com/helloworld/47667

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