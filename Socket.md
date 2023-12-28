## Reference
* Chapter 22. Reducing TCP performance spikes
  * https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux_for_real_time/8/html/optimizing_rhel_8_for_real_time_for_low_latency_operation/assembly_reducing-tcp-performance-spikes_optimizing-rhel8-for-real-time-for-low-latency-operation
* Chapter 26. Improving network latency using TCP_NODELAY
  * https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux_for_real_time/8/html/optimizing_rhel_8_for_real_time_for_low_latency_operation/assembly_improving-network-latency-using-tcp_nodelay_optimizing-rhel8-for-real-time-for-low-latency-operation
### TCP recv/send implementation
* glib/gio의 socket implementation
  * https://github.com/GNOME/glib/blob/30d6e911c4c7198f83cf50f1641e33ac34cc1d61/gio/gsocket.c#L3212
* GStreamer의 tcp recv 구현: while loop을 이용한 recv 구현
  * https://github.com/GStreamer/gstreamer/blob/737c32b9b6d0ff3a9a19803022a154f1d8c7cce1/subprojects/gst-plugins-base/tests/check/elements/multisocketsink.c#L129
* GStreamer의 tcv recv 구현: g_socket_get_available_bytes를 이용한 while loop없는 구현
  * https://github.com/GStreamer/gstreamer/blob/737c32b9b6d0ff3a9a19803022a154f1d8c7cce1/subprojects/gst-plugins-base/gst/tcp/gsttcpclientsrc.c#L276
  * glib/gio/gsocket.c
    * https://github.com/GNOME/glib/blob/30d6e911c4c7198f83cf50f1641e33ac34cc1d61/gio/gsocket.c#L3212
      * FINREAD를 이용한 g_socket_get_available_bytes for while loop 없는 recv
  * ioctl의 FIONREAD로 알아온 바이트 크기와 recv 
    * https://kldp.org/node/19360
* GStreamer의 tcp send
  * while loop를 이용한 send 구현: gsttcpclientsink.c
    * https://github.com/GStreamer/gstreamer/blob/737c32b9b6d0ff3a9a19803022a154f1d8c7cce1/subprojects/gst-plugins-base/gst/tcp/gsttcpclientsink.c#L176

* recv(.., flag=MSG_WAITALL)

### Articles
* Simplified Version
  * https://minimonk.net/677

* Linux에서는 TCP_NODELAY이 없나요?
  * https://kldp.org/node/165

* tcp close
  * 오류를 잡자 : TCP에는 우아한 종료라는 것은 없다
    * https://sunyzero.tistory.com/269
  * TCP의 TIME_WAIT를 없애는 법
    * https://sunyzero.tistory.com/198
  * TCP Socket Option SO_LINGER
    * https://velog.io/@jyongk/TCP-%EC%86%8C%EC%BC%93-%EC%98%B5%EC%85%98-SOLINGER
* SO_RCVTIMEO, SO_SNDTIMEO를 이용한 블록킹 소켓에서의 타임아웃 지정
  * https://yahon.tistory.com/154
### sysctl setting for TCP
* [Linux Speed, Responsiveness, and Latency Reduction with 'sysctl' Settings](https://notes.ponderworthy.com/linux-networking-speed-and-responsiveness)
  * https://notes.ponderworthy.com/linux-networking-speed-and-responsiveness

* [Low latency TCP settings on Ubuntu](https://serverfault.com/questions/623780/low-latency-tcp-settings-on-ubuntu)
  * https://serverfault.com/questions/623780/low-latency-tcp-settings-on-ubuntu

* TCP window scale option
  * https://en.wikipedia.org/wiki/TCP_window_scale_option
### UDP
* https://www.geeksforgeeks.org/udp-server-client-implementation-c/

## CPP
* build 
```
mkdir build
cd build
cmake ..
make
```
### TCP
```
# client
./tcp_client  -p 8000 -s 54.193.231.0 -b 8192
# server
./tcp_server  -p 8000 -b 8192
```
### UDP
```
# client
./udp_client  -p 8000 -s 54.193.231.0 -b 8192
# server
./udp_server  -p 8000 -b 8192
```