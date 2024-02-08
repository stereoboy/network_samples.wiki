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
```
$ sudo tcpdump -S tcp port 8000
[sudo] password for wom: 
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on wlp4s0, link-type EN10MB (Ethernet), snapshot length 262144 bytes
10:55:18.420750 IP wom.50634 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [S], seq 484451762, win 64240, options [mss 1460,sackOK,TS val 4163197962 ecr 0,nop,wscale 7], length 0
10:55:18.552417 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.50634: Flags [S.], seq 1953675746, ack 484451763, win 62643, options [mss 1460,sackOK,TS val 1889808454 ecr 4163197962,nop,wscale 7], length 0
10:55:18.552503 IP wom.50634 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [.], ack 1953675747, win 502, options [nop,nop,TS val 4163198094 ecr 1889808454], length 0
10:55:18.552800 IP wom.50634 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [.], seq 484451763:484453211, ack 1953675747, win 502, options [nop,nop,TS val 4163198094 ecr 1889808454], length 1448
10:55:18.552826 IP wom.50634 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [P.], seq 484453211:484454659, ack 1953675747, win 502, options [nop,nop,TS val 4163198094 ecr 1889808454], length 1448
10:55:18.554143 IP wom.50634 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [.], seq 484454659:484456107, ack 1953675747, win 502, options [nop,nop,TS val 4163198095 ecr 1889808454], length 1448
10:55:18.554166 IP wom.50634 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [P.], seq 484456107:484457555, ack 1953675747, win 502, options [nop,nop,TS val 4163198095 ecr 1889808454], length 1448
10:55:18.555904 IP wom.50634 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [.], seq 484457555:484459003, ack 1953675747, win 502, options [nop,nop,TS val 4163198097 ecr 1889808454], length 1448
10:55:18.555934 IP wom.50634 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [P.], seq 484459003:484459763, ack 1953675747, win 502, options [nop,nop,TS val 4163198097 ecr 1889808454], length 760
10:55:18.727722 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.50634: Flags [.], ack 484454659, win 467, options [nop,nop,TS val 1889808585 ecr 4163198094], length 0
10:55:18.727723 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.50634: Flags [.], ack 484457555, win 445, options [nop,nop,TS val 1889808587 ecr 4163198095], length 0
10:55:18.727723 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.50634: Flags [.], ack 484459763, win 442, options [nop,nop,TS val 1889808589 ecr 4163198097], length 0
10:55:18.727938 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.50634: Flags [P.], seq 1953675747:1953678643, ack 484459763, win 442, options [nop,nop,TS val 1889808589 ecr 4163198097], length 2896
10:55:18.727938 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.50634: Flags [P.], seq 1953678643:1953681539, ack 484459763, win 442, options [nop,nop,TS val 1889808589 ecr 4163198097], length 2896
10:55:18.727938 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.50634: Flags [P.], seq 1953681539:1953683747, ack 484459763, win 442, options [nop,nop,TS val 1889808589 ecr 4163198097], length 2208
10:55:18.727970 IP wom.50634 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [.], ack 1953678643, win 492, options [nop,nop,TS val 4163198269 ecr 1889808589], length 0
10:55:18.727996 IP wom.50634 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [.], ack 1953681539, win 472, options [nop,nop,TS val 4163198269 ecr 1889808589], length 0
10:55:18.728017 IP wom.50634 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [.], ack 1953683747, win 455, options [nop,nop,TS val 4163198269 ecr 1889808589], length 0
10:55:18.728183 IP wom.50634 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [.], seq 484459763:484461211, ack 1953683747, win 501, options [nop,nop,TS val 4163198270 ecr 1889808589], length 1448
10:55:18.728212 IP wom.50634 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [P.], seq 484461211:484462659, ack 1953683747, win 501, options [nop,nop,TS val 4163198270 ecr 1889808589], length 1448
10:55:18.729370 IP wom.50634 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [.], seq 484462659:484464107, ack 1953683747, win 501, options [nop,nop,TS val 4163198271 ecr 1889808589], length 1448
10:55:18.729392 IP wom.50634 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [P.], seq 484464107:484465555, ack 1953683747, win 501, options [nop,nop,TS val 4163198271 ecr 1889808589], length 1448
10:55:18.732556 IP wom.50634 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [.], seq 484465555:484467003, ack 1953683747, win 501, options [nop,nop,TS val 4163198274 ecr 1889808589], length 1448
10:55:18.732586 IP wom.50634 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [P.], seq 484467003:484467763, ack 1953683747, win 501, options [nop,nop,TS val 4163198274 ecr 1889808589], length 760
10:55:18.931303 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.50634: Flags [.], ack 484462659, win 442, options [nop,nop,TS val 1889808763 ecr 4163198270], length 0
10:55:18.931303 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.50634: Flags [.], ack 484462659, win 442, options [nop,nop,TS val 1889808763 ecr 4163198270], length 0
10:55:18.931303 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.50634: Flags [.], ack 484465555, win 442, options [nop,nop,TS val 1889808764 ecr 4163198271], length 0
10:55:18.931303 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.50634: Flags [.], ack 484467763, win 442, options [nop,nop,TS val 1889808766 ecr 4163198274], length 0
10:55:18.932637 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.50634: Flags [P.], seq 1953683747:1953686643, ack 484467763, win 442, options [nop,nop,TS val 1889808766 ecr 4163198274], length 2896
10:55:18.932638 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.50634: Flags [P.], seq 1953686643:1953689539, ack 484467763, win 442, options [nop,nop,TS val 1889808766 ecr 4163198274], length 2896
10:55:18.932638 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.50634: Flags [P.], seq 1953689539:1953691747, ack 484467763, win 442, options [nop,nop,TS val 1889808766 ecr 4163198274], length 2208
10:55:18.932788 IP wom.50634 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [.], ack 1953691747, win 501, options [nop,nop,TS val 4163198474 ecr 1889808766], length 0
10:55:18.932882 IP wom.50634 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [.], seq 484467763:484469211, ack 1953691747, win 501, options [nop,nop,TS val 4163198474 ecr 1889808766], length 1448
10:55:18.932894 IP wom.50634 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [P.], seq 484469211:484470659, ack 1953691747, win 501, options [nop,nop,TS val 4163198474 ecr 1889808766], length 1448
10:55:18.934404 IP wom.50634 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [.], seq 484470659:484472107, ack 1953691747, win 501, options [nop,nop,TS val 4163198476 ecr 1889808766], length 1448
10:55:18.934425 IP wom.50634 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [P.], seq 484472107:484473555, ack 1953691747, win 501, options [nop,nop,TS val 4163198476 ecr 1889808766], length 1448
10:55:18.937467 IP wom.50634 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [.], seq 484473555:484475003, ack 1953691747, win 501, options [nop,nop,TS val 4163198479 ecr 1889808766], length 1448
10:55:18.937497 IP wom.50634 > ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000: Flags [P.], seq 484475003:484475763, ack 1953691747, win 501, options [nop,nop,TS val 4163198479 ecr 1889808766], length 760
10:55:19.137214 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.50634: Flags [.], ack 484470659, win 442, options [nop,nop,TS val 1889808967 ecr 4163198474], length 0
10:55:19.137214 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.50634: Flags [.], ack 484473555, win 442, options [nop,nop,TS val 1889808969 ecr 4163198476], length 0
10:55:19.137214 IP ec2-54-193-231-0.us-west-1.compute.amazonaws.com.8000 > wom.50634: Flags [.], ack 484475763, win 442, options [nop,nop,TS val 1889808971 ecr 4163198479], length 0

...

```

### tcp_client/tcp_server example
```
./tcp_client  -p 8000 -s 54.193.231.0 -b 80
./tcp_server  -p 8000 -b 80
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
