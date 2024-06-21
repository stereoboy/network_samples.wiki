#### STUN Server
* Coturn
  * https://github.com/coturn/coturn
* STUNTMAN
  * https://www.stunprotocol.org/
  * Git Repository
    * https://github.com/jselbie/stunserver
* TURN Server Test Page
  * https://webrtc.github.io/samples/src/content/peerconnection/trickle-ice/

* Public STUN Server List
  * https://gist.github.com/mondain/b0ec1cf5f60ae726202e

```
pip install pystun3
```
```
import stun
nat_type, external_ip, external_port = stun.get_ip_info(stun_host="stun.l.google.com", stun_port=19302, source_port=8080)


print(nat_type)
print(external_ip)
print(external_port)
```
```
Traceback (most recent call last):
  File "/home/wom/jylee/gstreamer_samples/remote/./use_stun2.py", line 6, in <module>
    nat_type, external_ip, external_port = stun.get_ip_info(stun_host="stun.l.google.com", stun_port=19302, source_port=443)
  File "/home/wom/.local/lib/python3.10/site-packages/stun/__init__.py", line 249, in get_ip_info
    s.bind((source_ip, source_port))
PermissionError: [Errno 13] Permission denied
wom@wom:~/jylee/gstreamer_samples/remote (main)$ fg
vim ./use_stun2.py

[1]+  Stopped                 vim ./use_stun2.py
wom@wom:~/jylee/gstreamer_samples/remote (main)$ python3 ./use_stun2.py 
Full Cone
221.150.237.133

```

* STUN and netcat Demo
  * https://stackoverflow.com/questions/40286563/send-udp-to-client-behind-a-nat-using-stun
  * https://unix.stackexchange.com/questions/592086/netcat-nc-getnameinfo-temporary-failure-in-name-resolution
```
wom@wom:~$ nc -u -p 22948 54.193.231.0 5009
XXXXXtest
test
test
test
test
------------------------------------------------
ubuntu@ip-172-31-13-19:~/gstreamer_samples/remote/relay$ nc -v -u  -p 5009 221.150.237.133 22948                                                                                                               
Connection to 221.150.237.133 22948 port [udp/*] succeeded!
test
test
test
test
test


```

* stun-client on ubuntu
  * https://manpages.ubuntu.com/manpages/jammy/man1/stun.1.html
  * https://stackoverflow.com/questions/69501464/python3-getting-external-port-from-stun-server
```
sudo apt-get install stun-client
...
stun stun.l.google.com:19302  0 -v
STUN client version 0.97
running test number 0
Opened port 28039 with fd 3
Opened port 28040 with fd 4
Encoding stun message: 
Encoding ChangeRequest: 0

About to send msg of len 28 to 172.217.213.127:19302
Encoding stun message: 
Encoding ChangeRequest: 4

About to send msg of len 28 to 172.217.213.127:19302
Encoding stun message: 
Encoding ChangeRequest: 2

About to send msg of len 28 to 172.217.213.127:19302
Received stun message: 32 bytes
MappedAddress = 211.210.70.216:28039
Received message of type 257  id=1
Encoding stun message: 
Encoding ChangeRequest: 4

About to send msg of len 28 to 172.217.213.127:19302
Encoding stun message: 
Encoding ChangeRequest: 2

About to send msg of len 28 to 172.217.213.127:19302
Encoding stun message: 
Encoding ChangeRequest: 0

About to send msg of len 28 to 211.210.70.216:28039
Received stun message: 32 bytes
MappedAddress = 211.210.70.216:28040
Received message of type 257  id=2
Received stun message: 32 bytes
MappedAddress = 211.210.70.216:28040
Received message of type 257  id=3
Received stun message: 32 bytes
MappedAddress = 211.210.70.216:28040
Received message of type 257  id=2
Received stun message: 32 bytes
MappedAddress = 211.210.70.216:28040
Received message of type 257  id=3
Encoding stun message: 
Encoding ChangeRequest: 0

About to send msg of len 28 to 211.210.70.216:28039
Encoding stun message: 
Encoding ChangeRequest: 0

About to send msg of len 28 to 211.210.70.216:28039
Encoding stun message: 
Encoding ChangeRequest: 0

About to send msg of len 28 to 211.210.70.216:28039
Encoding stun message: 
Encoding ChangeRequest: 0

About to send msg of len 28 to 211.210.70.216:28039
Encoding stun message: 
Encoding ChangeRequest: 0

About to send msg of len 28 to 211.210.70.216:28039
Encoding stun message: 
Encoding ChangeRequest: 0

About to send msg of len 28 to 211.210.70.216:28039
test I = 1
test II = 1
test III = 1
test I(2) = 0
is nat  = 1
mapped IP same = 1
hairpin = 0
preserver port = 1
Primary: Independent Mapping, Independent Filter, preserves ports, no hairpin	
Return value is 0x000013

```

## Hole Punching
*
* python-nat-hole-punching
  * https://github.com/dwoz/python-nat-hole-punching/tree/master
  ```
  python3 ./udp_server.py 0.0.0.0 5008
  2023-09-14 04:35:43,876 - connection from: ('221.150.237.133', 36956)
  2023-09-14 04:35:45,430 - connection from: ('221.150.237.133', 49954)
  2023-09-14 04:35:45,431 - server - send client info to: ('221.150.237.133', 36956)
  2023-09-14 04:35:45,431 - server - send client info to: ('221.150.237.133', 49954)
  ----------------------------------------------------
  python3 ./udp_client.py 54.193.231.0 5008
  client received: ('54.193.231.0', 5008) b'221.150.237.133:36956'
  ----------------------------------------------------
  python3 ./udp_client.py 54.193.231.0 5008
  client received: ('54.193.231.0', 5008) b'221.150.237.133:49954' 
  ```

* KLDP Hole Punching 관련글
  * https://kldp.org/node/140106

* https://stackoverflow.com/questions/75153152/stun-use-external-ip-and-port-to-ping-client

```
from socket import *
import time
s0 = socket(AF_INET, SOCK_DGRAM)
s0.setsockopt(SOL_SOCKET, SO_BROADCAST, 1)
s0.bind(("0.0.0.0", 5008))
s1 = socket(AF_INET, SOCK_DGRAM)
s1.setsockopt(SOL_SOCKET, SO_BROADCAST, 1)
s1.bind(("0.0.0.0", 5009))
PEER_00_ADDR=('221.150.237.133',5000)
PEER_01_ADDR=('221.150.237.133',5001)
while True:
    print(s0.recvfrom(4096))
    s0.sendto(b"server", PEER_00_ADDR)
    print(s1.recvfrom(4096))
    s1.sendto(b"server", PEER_01_ADDR)
    time.sleep(0.2)

```
```
import socket
from stun import get_nat_type
import time

# Creating the socket
s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
s.settimeout(1)
s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
s.bind(("0.0.0.0",5000))

# Querying a STUN server to get IP address and port
nat_type, nat = get_nat_type(s, source_ip="0.0.0.0", source_port=5000, stun_host="stun.l.google.com", stun_port=19302)
external_ip = nat['ExternalIP']
external_port = nat['ExternalPort']

print(nat_type)
print(nat)
# Displaying STUN data and listening for client B  to send data
print("Punch hole: ('{0}',{1})".format(external_ip, external_port))
print("listening port for incoming data")
while True:
    try:
        print("connection to server")
        s.sendto(b"peer0", ('54.193.231.0',5008))
        print(s.recvfrom(4096))
        print("sending to peer01")
        s.sendto(b"hey!", ('221.150.237.133',5001))
        time.sleep(0.2)
#    print(s.recvfrom(4096))
    except Exception as e:
        print(e)
```
```
import socket
from stun import get_nat_type
import time

# Creating the socket
s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
s.settimeout(1)
s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
s.bind(("0.0.0.0",5001))

# Querying a STUN server to get IP address and port
nat_type, nat = get_nat_type(s, source_ip="0.0.0.0", source_port=5001, stun_host="stun.l.google.com", stun_port=19302)
external_ip = nat['ExternalIP']
external_port = nat['ExternalPort']

print(nat_type)
print(nat)

# Displaying STUN data and listening for client B  to send data
print("Punch hole: ('{0}',{1})".format(external_ip, external_port))
print("listening port for incoming data")

while True:
    try:
        print("connection to server")
        s.sendto(b"peer1", ('54.193.231.0',5009))
        print(s.recvfrom(4096))
        time.sleep(0.2)
        print(s.recvfrom(4096))
    #    s.sendto(b"hey!", ('221.150.237.133',5000))
    except Exception as e:
        print(e)
```