## Rereferences
* SCTP(Stream Control Transmission Protocol)란 무엇일까
  * https://velog.io/@yooniverseis/16.-SCTPStream-Control-Transmission-Protocol%EB%9E%80-%EB%AC%B4%EC%97%87%EC%9D%BC%EA%B9%8C


## SCTP
### Why was SCTP Selected for WebRTC’s Data Channel?
* https://bloggeek.me/sctp-data-channel/
### Chat GPT 3.5 answer for question: what is  better protocol in tcp, udp, sctp for ultra low latency

Choosing the "better" protocol among TCP, UDP, and SCTP (Stream Control Transmission Protocol) for ultra-low latency depends on various factors and the specific requirements of your application. Each protocol has its strengths and weaknesses, and the suitability of a protocol depends on the nature of the data transfer, reliability requirements, and the network conditions. Here's a brief overview:

UDP (User Datagram Protocol):

Pros:

Low overhead: UDP has less protocol overhead compared to TCP, making it potentially faster for simple, lightweight communication.
No handshaking: UDP doesn't involve the connection setup and teardown process, which can contribute to lower latency.
Cons:

Unreliable: UDP does not guarantee delivery or order of packets, and applications need to handle these aspects themselves.
No congestion control: UDP does not include congestion control mechanisms, so applications need to manage this independently.
Use Cases:

Real-time multimedia applications (e.g., video streaming, online gaming) where low latency is critical, and some packet loss is acceptable.
TCP (Transmission Control Protocol):

Pros:

Reliable: TCP ensures reliable and in-order delivery of data, making it suitable for applications where data integrity is crucial.
Congestion control: TCP includes mechanisms to handle network congestion, which can be beneficial in high-bandwidth scenarios.
Cons:

Higher overhead: TCP has more protocol overhead due to features like connection establishment, acknowledgment, and flow control.
Slower reaction to packet loss: TCP may experience delays in adapting to network conditions when packet loss occurs.
Use Cases:

Applications that require reliable, ordered data delivery (e.g., file transfers, web browsing).
SCTP (Stream Control Transmission Protocol):

Pros:

Message-oriented: SCTP supports message-oriented communication, making it well-suited for applications with distinct message boundaries.
Multi-streaming: SCTP supports multiple, independent streams within a single connection, providing flexibility.
Cons:

Limited adoption: SCTP is less widely adopted than TCP and UDP, which can be a consideration depending on the ecosystem and platform support.
Complexity: SCTP is more complex than UDP and can be overkill for simple communication scenarios.
Use Cases:

Applications that benefit from message-oriented communication and require support for multiple concurrent streams.
For ultra-low latency requirements, UDP is often preferred due to its minimal overhead and lack of connection setup. However, it's essential to consider the specific needs of your application and how well the chosen protocol aligns with those requirements. Additionally, optimizations within the application layer, such as protocol tuning, can significantly impact performance. Testing and profiling in the specific deployment environment are crucial for making an informed decision.
