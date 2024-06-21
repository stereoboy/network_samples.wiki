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