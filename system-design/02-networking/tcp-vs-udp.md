# System Design: TCP vs UDP

> Part of the [System Design](../index.md) series.

---

## TCP (Transmission Control Protocol)

TCP is a **connection-oriented** protocol. Before sending data, it establishes a connection. It guarantees delivery, order, and integrity.

### Three-Way Handshake (Connection Setup)

```
Client → Server: SYN          (I want to connect, my seq=100)
Server → Client: SYN-ACK      (OK, my seq=200, ack=101)
Client → Server: ACK          (got it, ack=201)
         ↓
     Connection established
```

**Why three steps?** Both sides need to synchronize their sequence numbers. SYN establishes the client's; SYN-ACK confirms it and establishes the server's; ACK confirms the server's.

### Four-Way Termination (Connection Close)

```
Client → Server: FIN
Server → Client: ACK
Server → Client: FIN
Client → Server: ACK
```

Each side independently closes its half of the connection. This allows the server to continue sending after the client signals it's done.

### What TCP Guarantees

**Reliable delivery** — every segment is acknowledged. If an ACK doesn't arrive, the sender retransmits. No packet is silently dropped.

**Ordered delivery** — segments are numbered by sequence number. The receiver reassembles them in order, even if packets arrive out of order.

**Flow control** — the receiver advertises a "window size" (how much data it can buffer). The sender slows down if the receiver is overwhelmed. Prevents a fast sender from flooding a slow receiver.

**Congestion control** — TCP detects network congestion (via packet loss or delay) and reduces its send rate. Prevents overwhelming the network itself (slow start, AIMD, CUBIC, BBR).

**Error detection** — each segment has a checksum. Corrupted packets are discarded and retransmitted.

### TCP Cost

- **Connection overhead:** a handshake before any data can flow (1.5 round trips).
- **Head-of-line blocking:** if one packet is lost, all packets behind it in the stream wait for the retransmit. This affects multiplexed streams over one TCP connection (HTTP/2's main limitation).
- **State:** both sides maintain connection state. Millions of concurrent connections need millions of state entries.

---

## UDP (User Datagram Protocol)

UDP is **connectionless**. It fires packets and forgets. No handshake, no ACK, no retransmit, no ordering.

**What you get:** raw speed and low latency. A UDP packet header is 8 bytes vs TCP's 20 bytes. No setup time, no waiting for acknowledgments.

**What you give up:** reliability, ordering, and flow control. Packets can be lost, duplicated, or arrive out of order. The application must handle this if it matters.

---

## When to Use Each

| | TCP | UDP |
|---|---|---|
| Delivery guarantee | Yes | No |
| Ordering | Yes | No |
| Connection required | Yes | No |
| Header overhead | 20 bytes | 8 bytes |
| Latency | Higher (handshake + ACKs) | Lower |
| Use case | Web (HTTP), SSH, email, file transfer | DNS, video/audio streaming, gaming, VoIP |

**TCP use cases:** anything where losing data is unacceptable — web pages, API calls, file downloads, database connections, SSH sessions, email.

**UDP use cases:** anything where speed > completeness —
- **DNS:** one-shot request/response, retries handled at the application level
- **Video/audio streaming:** a dropped frame is better than waiting; newer frames make old ones irrelevant
- **Online gaming:** stale position updates are useless; better to skip to current
- **VoIP:** a few milliseconds of silence beats buffering for a retransmit
- **HTTP/3 (QUIC):** UDP with reliability built into the application protocol, avoiding TCP's head-of-line blocking

---

## QUIC

QUIC is a transport protocol built on UDP that reimplements reliability, ordering, and congestion control at the application layer, with improvements over TCP:

- **0-RTT resumption:** no handshake latency for returning connections
- **Independent stream multiplexing:** packet loss on one stream doesn't block others (unlike TCP's HOL blocking)
- **Built-in TLS 1.3:** encryption is mandatory and baked in
- **Connection migration:** connection ID instead of IP+port, so a mobile client switching from WiFi to LTE doesn't disconnect

HTTP/3 runs on QUIC. This is why HTTP/3 uses UDP but is more reliable than naive UDP.
