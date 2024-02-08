### References
* print-absolute-tcp-sequence-number
  * https://nanxiao.github.io/tcpdump-little-book/posts/print-absolute-tcp-sequence-number.html
### TCP Flags
Each TCP packet record that you look at in tcpdump has a section called Flags that appears right after the address and port information. It has one or more letters or dots inside square brackets:

19:51:58.304117 IP 10.20.27.153.59328 > 93.184.216.34.80: Flags [S], seq 2574797435, win 26883, options [mss 8961,sackOK,TS val 689168793 ecr 0,nop,wscale 7], length 0
Take a look at your tcpdump data again. You'll see different packets having flags such as [S], [S.], [.], [P.], and [F.].

The Flags field in tcpdump tells you which flags, or control bits, are set on each TCP packet.

### What is a flag?
In low-level computer languages, a flag is a Boolean value — a true or false value — that is stored in memory as a single bit. If a flag bit is 1, we say the flag is set. If the flag bit is 0, the flag is cleared (or unset).

Usually, flags come in groups, each of which can be set or cleared.

### The six basic TCP flags
The original TCP packet format has six flags. Two more optional flags have since been standardized, but they are much less important to the basic functioning of TCP. For each packet, tcpdump will show you which flags are set on that packet.

SYN (synchronize) [S] — This packet is opening a new TCP session and contains a new initial sequence number.
FIN (finish) [F] — This packet is used to close a TCP session normally. The sender is saying that they are finished sending, but they can still receive data from the other endpoint.
PSH (push) [P] — This packet is the end of a chunk of application data, such as an HTTP request.
RST (reset) [R] — This packet is a TCP error message; the sender has a problem and wants to reset (abandon) the session.
ACK (acknowledge) [.] — This packet acknowledges that its sender has received data from the other endpoint. Almost every packet except the first SYN will have the ACK flag set.
URG (urgent) [U] — This packet contains data that needs to be delivered to the application out-of-order. Not used in HTTP or most other current applications.
### Three-way handshake
The first packet sent to initiate a TCP session always has the SYN flag set. This initial SYN packet is what a client sends to a server to start opening a TCP connection. This is the first packet you see in the sample tcpdump data, with Flags [S]. This packet also contains a new, randomized sequence number (seq in tcpdump output).

If the server accepts the connection, it sends a packet back that has the SYN and ACK flags, and acknowledges the initial SYN. This is the second packet in the sample data, with Flags [S.]. This contains a different initial sequence number.

(If the server doesn't want to accept the connection, it may not send anything at all. Or it may send a packet with the RST flag.)

Finally, the client acknowledges receiving the SYN|ACK packet by sending an ACK packet of its own.

This exchange of three packets is usually called the TCP three-way handshake. In addition to sequence numbers, the two endpoints also exchange other information used to set up the connection.

### Four-way teardown
When either endpoint is done sending data into the connection, it can send a FIN packet to indicate that it is finished. The other endpoint will send an ACK to indicate that it has received the FIN.

In the example HTTP data, the client sends its FIN first, as soon as it is done sending the HTTP request. This is the first packet containing Flags [F.].

Eventually the other endpoint will be done sending as well, and will send a FIN of its own. Then the first endpoint will send an ACK.

### In between
In a long-running connection, there will be many packets exchanged back and forth. Some of them will contain application data; others may be only acknowledgments with no data (length 0). However, all TCP packets in a connection except the initial SYN will contain an acknowledgment of all the data that the sender has received so far. Therefore, they will all have the ACK flag set. (This is why tcpdump depicts the ACK flag with just a dot: it's really common.)

### ICMP and UDP don't have TCP flags
If you look at tcpdump data for pings or basic DNS lookups, you will not see flags. This is because ping uses ICMP, and basic DNS lookups use UDP. These protocols do not have TCP flags or sequence numbers.


## Examples
### tcp_client/tcp_server example
```
./tcp_client  -p 8000 -s 54.193.231.0 -b 8000
./tcp_server  -p 8000 -b 8000
```
* tcpdump on client  with the router (221.150.237.133)
```
wom@wom:~$ sudo tcpdump -S tcp port 8000
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on wlp4s0, link-type EN10MB (Ethernet), snapshot length 262144 bytes
11:19:12.598308 IP wom.60970 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [S], seq 2777225231, win 64240, options [mss 1460,sackOK,TS val 4164632140 ecr 0,nop,wscale 7], length 0
11:19:12.729929 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.60970: Flags [S.], seq 3756598424, ack 2777225232, win 62643, options [mss 1460,sackOK,TS val 1891242618 ecr 4164632140,nop,wscale 7], length 0
11:19:12.730039 IP wom.60970 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [.], ack 3756598425, win 502, options [nop,nop,TS val 4164632271 ecr 1891242618], length 0
11:19:12.730375 IP wom.60970 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [.], seq 2777225232:2777226680, ack 3756598425, win 502, options [nop,nop,TS val 4164632272 ecr 1891242618], length 1448
11:19:12.730397 IP wom.60970 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [P.], seq 2777226680:2777228128, ack 3756598425, win 502, options [nop,nop,TS val 4164632272 ecr 1891242618], length 1448
11:19:12.755249 IP wom.60970 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [.], seq 2777228128:2777229576, ack 3756598425, win 502, options [nop,nop,TS val 4164632297 ecr 1891242618], length 1448
11:19:12.755269 IP wom.60970 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [P.], seq 2777229576:2777231024, ack 3756598425, win 502, options [nop,nop,TS val 4164632297 ecr 1891242618], length 1448
11:19:12.756871 IP wom.60970 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [.], seq 2777231024:2777232472, ack 3756598425, win 502, options [nop,nop,TS val 4164632298 ecr 1891242618], length 1448
11:19:12.756891 IP wom.60970 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [P.], seq 2777232472:2777233232, ack 3756598425, win 502, options [nop,nop,TS val 4164632298 ecr 1891242618], length 760
11:19:12.885524 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.60970: Flags [.], ack 2777228128, win 467, options [nop,nop,TS val 1891242773 ecr 4164632272], length 0
11:19:12.886769 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.60970: Flags [.], ack 2777231024, win 445, options [nop,nop,TS val 1891242775 ecr 4164632297], length 0
11:19:12.886770 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.60970: Flags [.], ack 2777233232, win 442, options [nop,nop,TS val 1891242775 ecr 4164632298], length 0
11:19:12.887276 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.60970: Flags [P.], seq 3756598425:3756601321, ack 2777233232, win 442, options [nop,nop,TS val 1891242775 ecr 4164632298], length 2896
11:19:12.887277 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.60970: Flags [P.], seq 3756601321:3756604217, ack 2777233232, win 442, options [nop,nop,TS val 1891242775 ecr 4164632298], length 2896
11:19:12.887277 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.60970: Flags [P.], seq 3756604217:3756606425, ack 2777233232, win 442, options [nop,nop,TS val 1891242775 ecr 4164632298], length 2208
11:19:12.887335 IP wom.60970 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [.], ack 3756601321, win 492, options [nop,nop,TS val 4164632429 ecr 1891242775], length 0
11:19:12.887379 IP wom.60970 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [.], ack 3756604217, win 472, options [nop,nop,TS val 4164632429 ecr 1891242775], length 0
11:19:12.887397 IP wom.60970 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [.], ack 3756606425, win 455, options [nop,nop,TS val 4164632429 ecr 1891242775], length 0
11:19:12.887553 IP wom.60970 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [.], seq 2777233232:2777234680, ack 3756606425, win 501, options [nop,nop,TS val 4164632429 ecr 1891242775], length 1448
11:19:12.887568 IP wom.60970 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [P.], seq 2777234680:2777236128, ack 3756606425, win 501, options [nop,nop,TS val 4164632429 ecr 1891242775], length 1448
11:19:12.889083 IP wom.60970 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [.], seq 2777236128:2777237576, ack 3756606425, win 501, options [nop,nop,TS val 4164632430 ecr 1891242775], length 1448
11:19:12.889113 IP wom.60970 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [P.], seq 2777237576:2777239024, ack 3756606425, win 501, options [nop,nop,TS val 4164632430 ecr 1891242775], length 1448
11:19:12.890874 IP wom.60970 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [.], seq 2777239024:2777240472, ack 3756606425, win 501, options [nop,nop,TS val 4164632432 ecr 1891242775], length 1448
11:19:12.890898 IP wom.60970 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [P.], seq 2777240472:2777241232, ack 3756606425, win 501, options [nop,nop,TS val 4164632432 ecr 1891242775], length 760

...

11:19:15.731168 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.60970: Flags [.], ack 2777340128, win 442, options [nop,nop,TS val 1891245547 ecr 4164635068], length 0
11:19:15.731168 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.60970: Flags [.], ack 2777343024, win 442, options [nop,nop,TS val 1891245548 ecr 4164635070], length 0
11:19:15.731320 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.60970: Flags [.], ack 2777345232, win 442, options [nop,nop,TS val 1891245550 ecr 4164635073], length 0
11:19:15.731320 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.60970: Flags [P.], seq 3756710425:3756713321, ack 2777345232, win 442, options [nop,nop,TS val 1891245550 ecr 4164635073], length 2896
11:19:15.731320 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.60970: Flags [P.], seq 3756713321:3756716217, ack 2777345232, win 442, options [nop,nop,TS val 1891245550 ecr 4164635073], length 2896
11:19:15.731320 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.60970: Flags [P.], seq 3756716217:3756718425, ack 2777345232, win 442, options [nop,nop,TS val 1891245550 ecr 4164635073], length 2208
11:19:15.731380 IP wom.60970 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [.], ack 3756713321, win 1171, options [nop,nop,TS val 4164635273 ecr 1891245550], length 0
11:19:15.731435 IP wom.60970 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [.], ack 3756716217, win 1217, options [nop,nop,TS val 4164635273 ecr 1891245550], length 0
11:19:15.731457 IP wom.60970 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [.], ack 3756718425, win 1251, options [nop,nop,TS val 4164635273 ecr 1891245550], length 0
11:19:15.731563 IP wom.60970 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [.], seq 2777345232:2777346680, ack 3756718425, win 1251, options [nop,nop,TS val 4164635273 ecr 1891245550], length 1448
11:19:15.731589 IP wom.60970 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [P.], seq 2777346680:2777348128, ack 3756718425, win 1251, options [nop,nop,TS val 4164635273 ecr 1891245550], length 1448
11:19:15.733050 IP wom.60970 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [.], seq 2777348128:2777349576, ack 3756718425, win 1251, options [nop,nop,TS val 4164635274 ecr 1891245550], length 1448
11:19:15.733072 IP wom.60970 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [P.], seq 2777349576:2777351024, ack 3756718425, win 1251, options [nop,nop,TS val 4164635274 ecr 1891245550], length 1448
11:19:15.734831 IP wom.60970 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [.], seq 2777351024:2777352472, ack 3756718425, win 1251, options [nop,nop,TS val 4164635276 ecr 1891245550], length 1448
11:19:15.734861 IP wom.60970 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [P.], seq 2777352472:2777353232, ack 3756718425, win 1251, options [nop,nop,TS val 4164635276 ecr 1891245550], length 760
11:19:15.897585 IP wom.60970 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [F.], seq 2777353232, ack 3756718425, win 1251, options [nop,nop,TS val 4164635439 ecr 1891245550], length 0
11:19:15.899925 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.60970: Flags [.], ack 2777348128, win 442, options [nop,nop,TS val 1891245751 ecr 4164635273], length 0
11:19:15.899925 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.60970: Flags [.], ack 2777351024, win 442, options [nop,nop,TS val 1891245752 ecr 4164635274], length 0
11:19:15.899965 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.60970: Flags [.], ack 2777353232, win 442, options [nop,nop,TS val 1891245756 ecr 4164635276], length 0
11:19:15.899965 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.60970: Flags [P.], seq 3756718425:3756721321, ack 2777353232, win 442, options [nop,nop,TS val 1891245756 ecr 4164635276], length 2896
11:19:15.899965 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.60970: Flags [P.], seq 3756721321:3756724217, ack 2777353232, win 442, options [nop,nop,TS val 1891245756 ecr 4164635276], length 2896
11:19:15.899965 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.60970: Flags [P.], seq 3756724217:3756726425, ack 2777353232, win 442, options [nop,nop,TS val 1891245756 ecr 4164635276], length 2208
11:19:15.899983 IP wom.60970 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [R], seq 2777353232, win 0, length 0
11:19:15.899992 IP wom.60970 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [R], seq 2777353232, win 0, length 0
11:19:15.900000 IP wom.60970 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [R], seq 2777353232, win 0, length 0
11:19:16.037836 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.60970: Flags [F.], seq 3756726425, ack 2777353233, win 442, options [nop,nop,TS val 1891245917 ecr 4164635439], length 0
11:19:16.037929 IP wom.60970 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [R], seq 2777353233, win 0, length 0
^C
234 packets captured
234 packets received by filter
0 packets dropped by kernel
```
* tcpdump on server 54.193.231.0
```
ubuntu@ip-172-31-13-19:~$ sudo tcpdump -S port 8000
tcpdump: verbose output suppressed, use -v or -vv for full protocol decode
listening on eth0, link-type EN10MB (Ethernet), capture size 262144 bytes
02:19:12.676716 IP 221.150.237.133.60970 > ip-172-31-13-19.us-west-1.compute.internal.8000: Flags [S], seq 2777225231, win 64240, options [mss 1460,sackOK,TS val 4164632140 ecr 0,nop,wscale 7], length 0
02:19:12.676772 IP ip-172-31-13-19.us-west-1.compute.internal.8000 > 221.150.237.133.60970: Flags [S.], seq 3756598424, ack 2777225232, win 62643, options [mss 8961,sackOK,TS val 1891242618 ecr 4164632140,nop,wscale 7], length 0
02:19:12.831416 IP 221.150.237.133.60970 > ip-172-31-13-19.us-west-1.compute.internal.8000: Flags [.], ack 3756598425, win 502, options [nop,nop,TS val 4164632271 ecr 1891242618], length 0
02:19:12.831645 IP 221.150.237.133.60970 > ip-172-31-13-19.us-west-1.compute.internal.8000: Flags [P.], seq 2777225232:2777228128, ack 3756598425, win 502, options [nop,nop,TS val 4164632272 ecr 1891242618], length 2896
02:19:12.831658 IP ip-172-31-13-19.us-west-1.compute.internal.8000 > 221.150.237.133.60970: Flags [.], ack 2777228128, win 467, options [nop,nop,TS val 1891242773 ecr 4164632272], length 0
02:19:12.833445 IP 221.150.237.133.60970 > ip-172-31-13-19.us-west-1.compute.internal.8000: Flags [P.], seq 2777228128:2777231024, ack 3756598425, win 502, options [nop,nop,TS val 4164632297 ecr 1891242618], length 2896
02:19:12.833455 IP ip-172-31-13-19.us-west-1.compute.internal.8000 > 221.150.237.133.60970: Flags [.], ack 2777231024, win 445, options [nop,nop,TS val 1891242775 ecr 4164632297], length 0
02:19:12.833703 IP 221.150.237.133.60970 > ip-172-31-13-19.us-west-1.compute.internal.8000: Flags [P.], seq 2777231024:2777233232, ack 3756598425, win 502, options [nop,nop,TS val 4164632298 ecr 1891242618], length 2208
02:19:12.833712 IP ip-172-31-13-19.us-west-1.compute.internal.8000 > 221.150.237.133.60970: Flags [.], ack 2777233232, win 442, options [nop,nop,TS val 1891242775 ecr 4164632298], length 0
02:19:12.833746 IP ip-172-31-13-19.us-west-1.compute.internal.8000 > 221.150.237.133.60970: Flags [P.], seq 3756598425:3756601321, ack 2777233232, win 442, options [nop,nop,TS val 1891242775 ecr 4164632298], length 2896
02:19:12.833751 IP ip-172-31-13-19.us-west-1.compute.internal.8000 > 221.150.237.133.60970: Flags [P.], seq 3756601321:3756604217, ack 2777233232, win 442, options [nop,nop,TS val 1891242775 ecr 4164632298], length 2896
02:19:12.833844 IP ip-172-31-13-19.us-west-1.compute.internal.8000 > 221.150.237.133.60970: Flags [P.], seq 3756604217:3756606425, ack 2777233232, win 442, options [nop,nop,TS val 1891242775 ecr 4164632298], length 2208
02:19:12.965270 IP 221.150.237.133.60970 > ip-172-31-13-19.us-west-1.compute.internal.8000: Flags [P.], seq 2777233232:2777236128, ack 3756606425, win 501, options [nop,nop,TS val 4164632429 ecr 1891242775], length 2896
02:19:12.965271 IP 221.150.237.133.60970 > ip-172-31-13-19.us-west-1.compute.internal.8000: Flags [.], ack 3756601321, win 492, options [nop,nop,TS val 4164632429 ecr 1891242775], length 0
02:19:12.965271 IP 221.150.237.133.60970 > ip-172-31-13-19.us-west-1.compute.internal.8000: Flags [.], ack 3756604217, win 472, options [nop,nop,TS val 4164632429 ecr 1891242775], length 0
02:19:12.965271 IP 221.150.237.133.60970 > ip-172-31-13-19.us-west-1.compute.internal.8000: Flags [.], ack 3756606425, win 455, options [nop,nop,TS val 4164632429 ecr 1891242775], length 0
02:19:12.965306 IP ip-172-31-13-19.us-west-1.compute.internal.8000 > 221.150.237.133.60970: Flags [.], ack 2777236128, win 442, options [nop,nop,TS val 1891242907 ecr 4164632429], length 0
02:19:12.965319 IP ip-172-31-13-19.us-west-1.compute.internal.8000 > 221.150.237.133.60970: Flags [.], ack 2777236128, win 442, options [nop,nop,TS val 1891242907 ecr 4164632429], length 0
02:19:12.966975 IP 221.150.237.133.60970 > ip-172-31-13-19.us-west-1.compute.internal.8000: Flags [P.], seq 2777236128:2777239024, ack 3756606425, win 501, options [nop,nop,TS val 4164632430 ecr 1891242775], length 2896
02:19:12.966990 IP ip-172-31-13-19.us-west-1.compute.internal.8000 > 221.150.237.133.60970: Flags [.], ack 2777239024, win 442, options [nop,nop,TS val 1891242908 ecr 4164632430], length 0
02:19:12.968765 IP 221.150.237.133.60970 > ip-172-31-13-19.us-west-1.compute.internal.8000: Flags [P.], seq 2777239024:2777241232, ack 3756606425, win 501, options [nop,nop,TS val 4164632432 ecr 1891242775], length 2208
02:19:12.968777 IP ip-172-31-13-19.us-west-1.compute.internal.8000 > 221.150.237.133.60970: Flags [.], ack 2777241232, win 442, options [nop,nop,TS val 1891242910 ecr 4164632432], length 0
02:19:12.968814 IP ip-172-31-13-19.us-west-1.compute.internal.8000 > 221.150.237.133.60970: Flags [P.], seq 3756606425:3756609321, ack 2777241232, win 442, options [nop,nop,TS val 1891242910 ecr 4164632432], length 2896
02:19:12.968819 IP ip-172-31-13-19.us-west-1.compute.internal.8000 > 221.150.237.133.60970: Flags [P.], seq 3756609321:3756612217, ack 2777241232, win 442, options [nop,nop,TS val 1891242910 ecr 4164632432], length 2896
02:19:12.968908 IP ip-172-31-13-19.us-west-1.compute.internal.8000 > 221.150.237.133.60970: Flags [P.], seq 3756612217:3756614425, ack 2777241232, win 442, options [nop,nop,TS val 1891242910 ecr 4164632432], length 2208
...

02:19:15.605202 IP 221.150.237.133.60970 > ip-172-31-13-19.us-west-1.compute.internal.8000: Flags [P.], seq 2777337232:2777340128, ack 3756710425, win 1126, options [nop,nop,TS val 4164635068 ecr 1891245346], length 2896
02:19:15.605216 IP ip-172-31-13-19.us-west-1.compute.internal.8000 > 221.150.237.133.60970: Flags [.], ack 2777340128, win 442, options [nop,nop,TS val 1891245547 ecr 4164635068], length 0
02:19:15.606985 IP 221.150.237.133.60970 > ip-172-31-13-19.us-west-1.compute.internal.8000: Flags [P.], seq 2777340128:2777343024, ack 3756710425, win 1126, options [nop,nop,TS val 4164635070 ecr 1891245346], length 2896
02:19:15.607000 IP ip-172-31-13-19.us-west-1.compute.internal.8000 > 221.150.237.133.60970: Flags [.], ack 2777343024, win 442, options [nop,nop,TS val 1891245548 ecr 4164635070], length 0
02:19:15.608771 IP 221.150.237.133.60970 > ip-172-31-13-19.us-west-1.compute.internal.8000: Flags [P.], seq 2777343024:2777345232, ack 3756710425, win 1126, options [nop,nop,TS val 4164635073 ecr 1891245346], length 2208
02:19:15.608784 IP ip-172-31-13-19.us-west-1.compute.internal.8000 > 221.150.237.133.60970: Flags [.], ack 2777345232, win 442, options [nop,nop,TS val 1891245550 ecr 4164635073], length 0
02:19:15.608823 IP ip-172-31-13-19.us-west-1.compute.internal.8000 > 221.150.237.133.60970: Flags [P.], seq 3756710425:3756713321, ack 2777345232, win 442, options [nop,nop,TS val 1891245550 ecr 4164635073], length 2896
02:19:15.608828 IP ip-172-31-13-19.us-west-1.compute.internal.8000 > 221.150.237.133.60970: Flags [P.], seq 3756713321:3756716217, ack 2777345232, win 442, options [nop,nop,TS val 1891245550 ecr 4164635073], length 2896
02:19:15.608886 IP ip-172-31-13-19.us-west-1.compute.internal.8000 > 221.150.237.133.60970: Flags [P.], seq 3756716217:3756718425, ack 2777345232, win 442, options [nop,nop,TS val 1891245550 ecr 4164635073], length 2208
02:19:15.809052 IP 221.150.237.133.60970 > ip-172-31-13-19.us-west-1.compute.internal.8000: Flags [.], ack 3756713321, win 1171, options [nop,nop,TS val 4164635273 ecr 1891245550], length 0
02:19:15.809052 IP 221.150.237.133.60970 > ip-172-31-13-19.us-west-1.compute.internal.8000: Flags [.], ack 3756716217, win 1217, options [nop,nop,TS val 4164635273 ecr 1891245550], length 0
02:19:15.809052 IP 221.150.237.133.60970 > ip-172-31-13-19.us-west-1.compute.internal.8000: Flags [.], ack 3756718425, win 1251, options [nop,nop,TS val 4164635273 ecr 1891245550], length 0
02:19:15.809119 IP 221.150.237.133.60970 > ip-172-31-13-19.us-west-1.compute.internal.8000: Flags [.], seq 2777345232:2777346680, ack 3756718425, win 1251, options [nop,nop,TS val 4164635273 ecr 1891245550], length 1448
02:19:15.809164 IP 221.150.237.133.60970 > ip-172-31-13-19.us-west-1.compute.internal.8000: Flags [P.], seq 2777346680:2777348128, ack 3756718425, win 1251, options [nop,nop,TS val 4164635273 ecr 1891245550], length 1448
02:19:15.809178 IP ip-172-31-13-19.us-west-1.compute.internal.8000 > 221.150.237.133.60970: Flags [.], ack 2777348128, win 442, options [nop,nop,TS val 1891245751 ecr 4164635273], length 0
02:19:15.811001 IP 221.150.237.133.60970 > ip-172-31-13-19.us-west-1.compute.internal.8000: Flags [P.], seq 2777348128:2777351024, ack 3756718425, win 1251, options [nop,nop,TS val 4164635274 ecr 1891245550], length 2896
02:19:15.811014 IP ip-172-31-13-19.us-west-1.compute.internal.8000 > 221.150.237.133.60970: Flags [.], ack 2777351024, win 442, options [nop,nop,TS val 1891245752 ecr 4164635274], length 0
02:19:15.814322 IP 221.150.237.133.60970 > ip-172-31-13-19.us-west-1.compute.internal.8000: Flags [P.], seq 2777351024:2777353232, ack 3756718425, win 1251, options [nop,nop,TS val 4164635276 ecr 1891245550], length 2208
02:19:15.814336 IP ip-172-31-13-19.us-west-1.compute.internal.8000 > 221.150.237.133.60970: Flags [.], ack 2777353232, win 442, options [nop,nop,TS val 1891245756 ecr 4164635276], length 0
02:19:15.814378 IP ip-172-31-13-19.us-west-1.compute.internal.8000 > 221.150.237.133.60970: Flags [P.], seq 3756718425:3756721321, ack 2777353232, win 442, options [nop,nop,TS val 1891245756 ecr 4164635276], length 2896
02:19:15.814383 IP ip-172-31-13-19.us-west-1.compute.internal.8000 > 221.150.237.133.60970: Flags [P.], seq 3756721321:3756724217, ack 2777353232, win 442, options [nop,nop,TS val 1891245756 ecr 4164635276], length 2896
02:19:15.814452 IP ip-172-31-13-19.us-west-1.compute.internal.8000 > 221.150.237.133.60970: Flags [P.], seq 3756724217:3756726425, ack 2777353232, win 442, options [nop,nop,TS val 1891245756 ecr 4164635276], length 2208
02:19:15.975653 IP 221.150.237.133.60970 > ip-172-31-13-19.us-west-1.compute.internal.8000: Flags [F.], seq 2777353232, ack 3756718425, win 1251, options [nop,nop,TS val 4164635439 ecr 1891245550], length 0
02:19:15.975885 IP ip-172-31-13-19.us-west-1.compute.internal.8000 > 221.150.237.133.60970: Flags [F.], seq 3756726425, ack 2777353233, win 442, options [nop,nop,TS val 1891245917 ecr 4164635439], length 0
02:19:15.980457 IP 221.150.237.133.60970 > ip-172-31-13-19.us-west-1.compute.internal.8000: Flags [R], seq 2777353232, win 0, length 0
02:19:15.980457 IP 221.150.237.133.60970 > ip-172-31-13-19.us-west-1.compute.internal.8000: Flags [R], seq 2777353232, win 0, length 0
02:19:15.980457 IP 221.150.237.133.60970 > ip-172-31-13-19.us-west-1.compute.internal.8000: Flags [R], seq 2777353232, win 0, length 0
02:19:16.114631 IP 221.150.237.133.60970 > ip-172-31-13-19.us-west-1.compute.internal.8000: Flags [R], seq 2777353233, win 0, length 0
^C
190 packets captured
190 packets received by filter
0 packets dropped by kernel

```

### tcp_client/tcp_server example
```
./tcp_client  -p 8000 -s 54.193.231.0 -b 80
./tcp_server  -p 8000 -b 80
```
* tcpdump on client
```
wom@wom:~$ sudo tcpdump -S tcp port 8000
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on wlp4s0, link-type EN10MB (Ethernet), snapshot length 262144 bytes
12:11:53.451580 IP wom.39798 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [S], seq 1193859522, win 64240, options [mss 1460,sackOK,TS val 4167792993 ecr 0,nop,wscale 7], length 0
12:11:53.584980 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.39798: Flags [S.], seq 2253110357, ack 1193859523, win 62643, options [mss 1460,sackOK,TS val 1894403470 ecr 4167792993,nop,wscale 7], length 0
12:11:53.585021 IP wom.39798 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [.], ack 2253110358, win 502, options [nop,nop,TS val 4167793126 ecr 1894403470], length 0
12:11:53.585135 IP wom.39798 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [P.], seq 1193859523:1193859603, ack 2253110358, win 502, options [nop,nop,TS val 4167793126 ecr 1894403470], length 80
12:11:53.771642 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.39798: Flags [.], ack 1193859603, win 489, options [nop,nop,TS val 1894403600 ecr 4167793126], length 0
12:11:53.771642 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.39798: Flags [P.], seq 2253110358:2253110438, ack 1193859603, win 489, options [nop,nop,TS val 1894403601 ecr 4167793126], length 80
12:11:53.771870 IP wom.39798 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [.], ack 2253110438, win 502, options [nop,nop,TS val 4167793313 ecr 1894403601], length 0
12:11:53.771996 IP wom.39798 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [P.], seq 1193859603:1193859683, ack 2253110438, win 502, options [nop,nop,TS val 4167793313 ecr 1894403601], length 80
12:11:53.976335 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.39798: Flags [P.], seq 2253110438:2253110518, ack 1193859683, win 489, options [nop,nop,TS val 1894403788 ecr 4167793313], length 80
12:11:53.976652 IP wom.39798 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [P.], seq 1193859683:1193859763, ack 2253110518, win 502, options [nop,nop,TS val 4167793518 ecr 1894403788], length 80
12:11:54.181125 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.39798: Flags [P.], seq 2253110518:2253110598, ack 1193859763, win 489, options [nop,nop,TS val 1894403992 ecr 4167793518], length 80
12:11:54.181282 IP wom.39798 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [P.], seq 1193859763:1193859843, ack 2253110598, win 502, options [nop,nop,TS val 4167793723 ecr 1894403992], length 80
12:11:54.385934 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.39798: Flags [P.], seq 2253110598:2253110678, ack 1193859843, win 489, options [nop,nop,TS val 1894404197 ecr 4167793723], length 80
12:11:54.386170 IP wom.39798 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [P.], seq 1193859843:1193859923, ack 2253110678, win 502, options [nop,nop,TS val 4167793927 ecr 1894404197], length 80
12:11:54.590747 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.39798: Flags [P.], seq 2253110678:2253110758, ack 1193859923, win 489, options [nop,nop,TS val 1894404401 ecr 4167793927], length 80
12:11:54.590994 IP wom.39798 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [P.], seq 1193859923:1193860003, ack 2253110758, win 502, options [nop,nop,TS val 4167794132 ecr 1894404401], length 80
12:11:54.795486 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.39798: Flags [P.], seq 2253110758:2253110838, ack 1193860003, win 489, options [nop,nop,TS val 1894404606 ecr 4167794132], length 80
12:11:54.795712 IP wom.39798 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [P.], seq 1193860003:1193860083, ack 2253110838, win 502, options [nop,nop,TS val 4167794337 ecr 1894404606], length 80
12:11:55.000256 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.39798: Flags [P.], seq 2253110838:2253110918, ack 1193860083, win 489, options [nop,nop,TS val 1894404810 ecr 4167794337], length 80
12:11:55.000492 IP wom.39798 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [P.], seq 1193860083:1193860163, ack 2253110918, win 502, options [nop,nop,TS val 4167794542 ecr 1894404810], length 80
12:11:55.204928 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.39798: Flags [P.], seq 2253110918:2253110998, ack 1193860163, win 489, options [nop,nop,TS val 1894405020 ecr 4167794542], length 80
12:11:55.205132 IP wom.39798 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [P.], seq 1193860163:1193860243, ack 2253110998, win 502, options [nop,nop,TS val 4167794746 ecr 1894405020], length 80
12:11:55.409663 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.39798: Flags [P.], seq 2253110998:2253111078, ack 1193860243, win 489, options [nop,nop,TS val 1894405223 ecr 4167794746], length 80
12:11:55.409868 IP wom.39798 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [P.], seq 1193860243:1193860323, ack 2253111078, win 502, options [nop,nop,TS val 4167794951 ecr 1894405223], length 80
12:11:55.614660 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.39798: Flags [P.], seq 2253111078:2253111158, ack 1193860323, win 489, options [nop,nop,TS val 1894405425 ecr 4167794951], length 80
12:11:55.614894 IP wom.39798 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [P.], seq 1193860323:1193860403, ack 2253111158, win 502, options [nop,nop,TS val 4167795156 ecr 1894405425], length 80
12:11:55.819424 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.39798: Flags [P.], seq 2253111158:2253111238, ack 1193860403, win 489, options [nop,nop,TS val 1894405639 ecr 4167795156], length 80
12:11:55.819668 IP wom.39798 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [P.], seq 1193860403:1193860483, ack 2253111238, win 502, options [nop,nop,TS val 4167795361 ecr 1894405639], length 80
12:11:55.868565 IP wom.39798 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [F.], seq 1193860483, ack 2253111238, win 502, options [nop,nop,TS val 4167795410 ecr 1894405639], length 0
12:11:55.948996 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.39798: Flags [P.], seq 2253111238:2253111318, ack 1193860483, win 489, options [nop,nop,TS val 1894405835 ecr 4167795361], length 80
12:11:55.949016 IP wom.39798 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [R], seq 1193860483, win 0, length 0
12:11:56.001531 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.39798: Flags [F.], seq 2253111318, ack 1193860484, win 489, options [nop,nop,TS val 1894405887 ecr 4167795410], length 0
12:11:56.001556 IP wom.39798 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [R], seq 1193860484, win 0, length 0
```
* tcpdump on server
```
ubuntu@ip-172-31-13-19:~$ sudo tcpdump -S port 8000
tcpdump: verbose output suppressed, use -v or -vv for full protocol decode
listening on eth0, link-type EN10MB (Ethernet), capture size 262144 bytes
03:11:53.528651 IP 221.150.237.133.39798 > ip-172-31-13-19.us-west-1.compute.internal.8000: Flags [S], seq 1193859522, win 64240, options [mss 1460,sackOK,TS val 4167792993 ecr 0,nop,wscale 7], length 0
03:11:53.528708 IP ip-172-31-13-19.us-west-1.compute.internal.8000 > 221.150.237.133.39798: Flags [S.], seq 2253110357, ack 1193859523, win 62643, options [mss 8961,sackOK,TS val 1894403470 ecr 4167792993,nop,wscale 7], length 0
03:11:53.658988 IP 221.150.237.133.39798 > ip-172-31-13-19.us-west-1.compute.internal.8000: Flags [.], ack 2253110358, win 502, options [nop,nop,TS val 4167793126 ecr 1894403470], length 0
03:11:53.658989 IP 221.150.237.133.39798 > ip-172-31-13-19.us-west-1.compute.internal.8000: Flags [P.], seq 1193859523:1193859603, ack 2253110358, win 502, options [nop,nop,TS val 4167793126 ecr 1894403470], length 80
03:11:53.659055 IP ip-172-31-13-19.us-west-1.compute.internal.8000 > 221.150.237.133.39798: Flags [.], ack 1193859603, win 489, options [nop,nop,TS val 1894403600 ecr 4167793126], length 0
03:11:53.659419 IP ip-172-31-13-19.us-west-1.compute.internal.8000 > 221.150.237.133.39798: Flags [P.], seq 2253110358:2253110438, ack 1193859603, win 489, options [nop,nop,TS val 1894403601 ecr 4167793126], length 80
03:11:53.846887 IP 221.150.237.133.39798 > ip-172-31-13-19.us-west-1.compute.internal.8000: Flags [.], ack 2253110438, win 502, options [nop,nop,TS val 4167793313 ecr 1894403601], length 0
03:11:53.846887 IP 221.150.237.133.39798 > ip-172-31-13-19.us-west-1.compute.internal.8000: Flags [P.], seq 1193859603:1193859683, ack 2253110438, win 502, options [nop,nop,TS val 4167793313 ecr 1894403601], length 80
03:11:53.846971 IP ip-172-31-13-19.us-west-1.compute.internal.8000 > 221.150.237.133.39798: Flags [P.], seq 2253110438:2253110518, ack 1193859683, win 489, options [nop,nop,TS val 1894403788 ecr 4167793313], length 80
03:11:54.050220 IP 221.150.237.133.39798 > ip-172-31-13-19.us-west-1.compute.internal.8000: Flags [P.], seq 1193859683:1193859763, ack 2253110518, win 502, options [nop,nop,TS val 4167793518 ecr 1894403788], length 80
03:11:54.050304 IP ip-172-31-13-19.us-west-1.compute.internal.8000 > 221.150.237.133.39798: Flags [P.], seq 2253110518:2253110598, ack 1193859763, win 489, options [nop,nop,TS val 1894403992 ecr 4167793518], length 80
03:11:54.255246 IP 221.150.237.133.39798 > ip-172-31-13-19.us-west-1.compute.internal.8000: Flags [P.], seq 1193859763:1193859843, ack 2253110598, win 502, options [nop,nop,TS val 4167793723 ecr 1894403992], length 80
03:11:54.255333 IP ip-172-31-13-19.us-west-1.compute.internal.8000 > 221.150.237.133.39798: Flags [P.], seq 2253110598:2253110678, ack 1193859843, win 489, options [nop,nop,TS val 1894404197 ecr 4167793723], length 80
03:11:54.459129 IP 221.150.237.133.39798 > ip-172-31-13-19.us-west-1.compute.internal.8000: Flags [P.], seq 1193859843:1193859923, ack 2253110678, win 502, options [nop,nop,TS val 4167793927 ecr 1894404197], length 80
03:11:54.459204 IP ip-172-31-13-19.us-west-1.compute.internal.8000 > 221.150.237.133.39798: Flags [P.], seq 2253110678:2253110758, ack 1193859923, win 489, options [nop,nop,TS val 1894404401 ecr 4167793927], length 80
03:11:54.664516 IP 221.150.237.133.39798 > ip-172-31-13-19.us-west-1.compute.internal.8000: Flags [P.], seq 1193859923:1193860003, ack 2253110758, win 502, options [nop,nop,TS val 4167794132 ecr 1894404401], length 80
03:11:54.664590 IP ip-172-31-13-19.us-west-1.compute.internal.8000 > 221.150.237.133.39798: Flags [P.], seq 2253110758:2253110838, ack 1193860003, win 489, options [nop,nop,TS val 1894404606 ecr 4167794132], length 80
03:11:54.868689 IP 221.150.237.133.39798 > ip-172-31-13-19.us-west-1.compute.internal.8000: Flags [P.], seq 1193860003:1193860083, ack 2253110838, win 502, options [nop,nop,TS val 4167794337 ecr 1894404606], length 80
03:11:54.868759 IP ip-172-31-13-19.us-west-1.compute.internal.8000 > 221.150.237.133.39798: Flags [P.], seq 2253110838:2253110918, ack 1193860083, win 489, options [nop,nop,TS val 1894404810 ecr 4167794337], length 80
03:11:55.078785 IP 221.150.237.133.39798 > ip-172-31-13-19.us-west-1.compute.internal.8000: Flags [P.], seq 1193860083:1193860163, ack 2253110918, win 502, options [nop,nop,TS val 4167794542 ecr 1894404810], length 80
03:11:55.078867 IP ip-172-31-13-19.us-west-1.compute.internal.8000 > 221.150.237.133.39798: Flags [P.], seq 2253110918:2253110998, ack 1193860163, win 489, options [nop,nop,TS val 1894405020 ecr 4167794542], length 80
03:11:55.281383 IP 221.150.237.133.39798 > ip-172-31-13-19.us-west-1.compute.internal.8000: Flags [P.], seq 1193860163:1193860243, ack 2253110998, win 502, options [nop,nop,TS val 4167794746 ecr 1894405020], length 80
03:11:55.281470 IP ip-172-31-13-19.us-west-1.compute.internal.8000 > 221.150.237.133.39798: Flags [P.], seq 2253110998:2253111078, ack 1193860243, win 489, options [nop,nop,TS val 1894405223 ecr 4167794746], length 80
03:11:55.484049 IP 221.150.237.133.39798 > ip-172-31-13-19.us-west-1.compute.internal.8000: Flags [P.], seq 1193860243:1193860323, ack 2253111078, win 502, options [nop,nop,TS val 4167794951 ecr 1894405223], length 80
03:11:55.484142 IP ip-172-31-13-19.us-west-1.compute.internal.8000 > 221.150.237.133.39798: Flags [P.], seq 2253111078:2253111158, ack 1193860323, win 489, options [nop,nop,TS val 1894405425 ecr 4167794951], length 80
03:11:55.697173 IP 221.150.237.133.39798 > ip-172-31-13-19.us-west-1.compute.internal.8000: Flags [P.], seq 1193860323:1193860403, ack 2253111158, win 502, options [nop,nop,TS val 4167795156 ecr 1894405425], length 80
03:11:55.697257 IP ip-172-31-13-19.us-west-1.compute.internal.8000 > 221.150.237.133.39798: Flags [P.], seq 2253111158:2253111238, ack 1193860403, win 489, options [nop,nop,TS val 1894405639 ecr 4167795156], length 80
03:11:55.893722 IP 221.150.237.133.39798 > ip-172-31-13-19.us-west-1.compute.internal.8000: Flags [P.], seq 1193860403:1193860483, ack 2253111238, win 502, options [nop,nop,TS val 4167795361 ecr 1894405639], length 80
03:11:55.893797 IP ip-172-31-13-19.us-west-1.compute.internal.8000 > 221.150.237.133.39798: Flags [P.], seq 2253111238:2253111318, ack 1193860483, win 489, options [nop,nop,TS val 1894405835 ecr 4167795361], length 80
03:11:55.945417 IP 221.150.237.133.39798 > ip-172-31-13-19.us-west-1.compute.internal.8000: Flags [F.], seq 1193860483, ack 2253111238, win 502, options [nop,nop,TS val 4167795410 ecr 1894405639], length 0
03:11:55.945620 IP ip-172-31-13-19.us-west-1.compute.internal.8000 > 221.150.237.133.39798: Flags [F.], seq 2253111318, ack 1193860484, win 489, options [nop,nop,TS val 1894405887 ecr 4167795410], length 0
03:11:56.023139 IP 221.150.237.133.39798 > ip-172-31-13-19.us-west-1.compute.internal.8000: Flags [R], seq 1193860483, win 0, length 0
03:11:56.076802 IP 221.150.237.133.39798 > ip-172-31-13-19.us-west-1.compute.internal.8000: Flags [R], seq 1193860484, win 0, length 0

```

```
15:17:08.072419 IP wom.50544 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [S], seq 1614918228, win 64240, options [mss 1460,sackOK,TS val 4092507614 ecr 0,nop,wscale 7], length 0
15:17:08.308724 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.50544: Flags [S.], seq 1591013398, ack 1614918229, win 62643, options [mss 1460,sackOK,TS val 1819118104 ecr 4092507614,nop,wscale 7], length 0
15:17:08.308808 IP wom.50544 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [.], ack 1, win 502, options [nop,nop,TS val 4092507850 ecr 1819118104], length 0
15:17:08.309069 IP wom.50544 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [P.], seq 1:81, ack 1, win 502, options [nop,nop,TS val 4092507850 ecr 1819118104], length 80
15:17:08.511763 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.50544: Flags [.], ack 81, win 489, options [nop,nop,TS val 1819118340 ecr 4092507850], length 0
15:17:08.511763 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.50544: Flags [P.], seq 1:81, ack 81, win 489, options [nop,nop,TS val 1819118340 ecr 4092507850], length 80
15:17:08.511860 IP wom.50544 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [.], ack 81, win 502, options [nop,nop,TS val 4092508053 ecr 1819118340], length 0
15:17:08.512026 IP wom.50544 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [P.], seq 81:161, ack 81, win 502, options [nop,nop,TS val 4092508053 ecr 1819118340], length 80
15:17:08.920922 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.50544: Flags [P.], seq 81:161, ack 161, win 489, options [nop,nop,TS val 1819118544 ecr 4092508053], length 80
15:17:08.921112 IP wom.50544 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [P.], seq 161:241, ack 161, win 502, options [nop,nop,TS val 4092508462 ecr 1819118544], length 80
15:17:09.073439 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.50544: Flags [P.], seq 161:241, ack 241, win 489, options [nop,nop,TS val 1819118953 ecr 4092508462], length 80
15:17:09.073589 IP wom.50544 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [P.], seq 241:321, ack 241, win 502, options [nop,nop,TS val 4092508615 ecr 1819118953], length 80

...

15:23:36.735663 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.50544: Flags [P.], seq 154641:154721, ack 154721, win 489, options [nop,nop,TS val 1819506543 ecr 4092896072], length 80
15:23:36.735857 IP wom.50544 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [P.], seq 154721:154801, ack 154721, win 502, options [nop,nop,TS val 4092896277 ecr 1819506543], length 80
15:23:36.938231 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.50544: Flags [P.], seq 154721:154801, ack 154801, win 489, options [nop,nop,TS val 1819506749 ecr 4092896277], length 80
15:23:36.938412 IP wom.50544 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [P.], seq 154801:154881, ack 154801, win 502, options [nop,nop,TS val 4092896480 ecr 1819506749], length 80
15:23:37.345849 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.50544: Flags [P.], seq 154721:154801, ack 154801, win 489, options [nop,nop,TS val 1819507177 ecr 4092896277], length 80
15:23:37.345849 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.50544: Flags [P.], seq 154801:154881, ack 154881, win 489, options [nop,nop,TS val 1819507202 ecr 4092896480], length 80
15:23:37.345920 IP wom.50544 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [.], ack 154801, win 502, options [nop,nop,TS val 4092896887 ecr 1819507177,nop,nop,sack 1 {154721:154801}], length 0
15:23:37.345972 IP wom.50544 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [.], ack 154881, win 502, options [nop,nop,TS val 4092896887 ecr 1819507202], length 0
15:23:37.346106 IP wom.50544 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [P.], seq 154881:154961, ack 154881, win 502, options [nop,nop,TS val 4092896887 ecr 1819507202], length 80
15:23:37.550684 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.50544: Flags [P.], seq 154881:154961, ack 154961, win 489, options [nop,nop,TS val 1819507359 ecr 4092896887], length 80
15:23:37.550877 IP wom.50544 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [P.], seq 154961:155041, ack 154961, win 502, options [nop,nop,TS val 4092897092 ecr 1819507359], length 80


...

15:30:43.436636 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.50544: Flags [P.], seq 326961:327041, ack 327041, win 489, options [nop,nop,TS val 1819933244 ecr 4093322773], length 80
15:30:43.436831 IP wom.50544 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [P.], seq 327041:327121, ack 327041, win 502, options [nop,nop,TS val 4093322978 ecr 1819933244], length 80
15:30:43.588518 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.50544: Flags [P.], seq 327041:327121, ack 327121, win 489, options [nop,nop,TS val 1819933447 ecr 4093322978], length 80
15:30:43.588619 IP wom.50544 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [P.], seq 327121:327201, ack 327121, win 502, options [nop,nop,TS val 4093323130 ecr 1819933447], length 80
15:30:43.753439 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.50544: Flags [P.], seq 327121:327201, ack 327201, win 489, options [nop,nop,TS val 1819933612 ecr 4093323130], length 80
15:30:43.753620 IP wom.50544 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [P.], seq 327201:327281, ack 327201, win 502, options [nop,nop,TS val 4093323295 ecr 1819933612], length 80
15:30:43.796282 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.50544: Flags [F.], seq 327201, ack 327201, win 489, options [nop,nop,TS val 1819933655 ecr 4093323130], length 0
15:30:43.796529 IP wom.50544 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [F.], seq 327281, ack 327202, win 502, options [nop,nop,TS val 4093323338 ecr 1819933655], length 0
15:30:43.907163 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.50544: Flags [R], seq 1591340599, win 0, length 0
15:30:43.955925 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.50544: Flags [R], seq 1591340600, win 0, length 0


```
