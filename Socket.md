## CPP
* build 
```
mkdir build
cd build
cmake ..
make
```
* client
```
./tcp_client  -p 8000 -s 54.193.231.0 -b 8192
```
* server
```
./tcp_server  -p 8000 -b 8192
```