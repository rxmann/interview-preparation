# System Design: Anycast

> Part of the [System Design](../index.md) series.

---

## What Anycast Is

Anycast is a network addressing and routing method where the same IP address is announced from multiple physical locations. When a client sends a packet to an anycast IP, the internet's routing infrastructure (BGP) automatically directs it to the **nearest** announcing location — nearest in routing terms (fewest BGP hops), which usually correlates with physical proximity.

Compare to **unicast** (one IP → one destination), **broadcast** (one IP → all hosts), and **multicast** (one IP → a group). Anycast is "one of many" — the packet reaches one instance, the topologically closest one.

---

## How It Works

Anycast relies on **BGP (Border Gateway Protocol)** — the routing protocol that connects internet backbone networks (autonomous systems). Each anycast location advertises the same IP prefix. BGP's route selection naturally converges traffic toward the closest node.

```
Client in Tokyo          → Anycast 1.1.1.1 → Tokyo PoP (Cloudflare)
Client in Frankfurt      → Anycast 1.1.1.1 → Frankfurt PoP (Cloudflare)
Client in São Paulo      → Anycast 1.1.1.1 → São Paulo PoP (Cloudflare)
```

All three resolve to the same IP. All three reach a different physical server.

---

## Who Uses Anycast

**DNS resolvers** — Cloudflare `1.1.1.1`, Google `8.8.8.8`, OpenDNS `208.67.222.222` are all anycast. The DNS root nameservers (13 IP addresses, hundreds of physical servers) are anycast. Without anycast, every DNS query from Asia would route to servers in the US.

**CDNs** — Cloudflare, Akamai, Fastly route HTTP traffic to the nearest edge PoP using anycast for the CDN's IP range.

**DDoS mitigation** — distribute attack traffic across many PoPs instead of overwhelming one origin. A 2 Tbps DDoS attack spread across 200 PoPs is 10 Gbps per PoP — survivable.

---

## Anycast vs GeoDNS

Both achieve geographic routing, but they work at different layers:

| | Anycast | GeoDNS |
|---|---|---|
| Mechanism | BGP routing (network layer) | DNS response (application layer) |
| Switching speed | Near-instant (BGP reconvergence) | Bounded by DNS TTL |
| Client caching bypass | Yes — routing is transparent | No — clients cache DNS responses |
| Latency detection | Routing topology | IP geolocation approximation |
| Failover | Automatic (BGP withdraws route) | Requires TTL expiry |
| Complexity | Requires BGP peering | Simpler (DNS provider feature) |

**Anycast failover is faster:** if a PoP fails, it withdraws its BGP announcement and traffic reroutes within seconds — no waiting for DNS TTLs. GeoDNS failover can take minutes (the old TTL).

**Anycast latency is more accurate:** BGP reflects actual network topology. GeoDNS maps IP to geography, which can be wrong (VPNs, corporate proxies, ISP routing oddities).

---

## Limitations

**TCP sessions don't survive route changes.** If BGP reconvergence shifts a client to a different PoP mid-session (rare but possible), the TCP connection breaks. For short-lived UDP (DNS), this is fine. For HTTP, the client reconnects. For long-lived WebSocket sessions, it's disruptive — this is one reason HTTP/3 (QUIC) uses connection IDs instead of IP+port.

**Requires BGP peering.** You can't just assign an anycast IP — you need to announce it from each location via BGP, which means peering with ISPs or using a provider (Cloudflare, AWS Global Accelerator) that handles this for you.

**Not useful inside a single datacenter.** Anycast is about global routing. Inside a datacenter, use load balancers.

---

## Interview Note

Anycast comes up most often in:
- "How does Cloudflare route traffic?" — anycast + BGP
- "How do you design a globally distributed DNS system?" — anycast for the DNS resolver tier
- "How do you absorb a large DDoS?" — anycast distributes the attack across many PoPs
- "How is 1.1.1.1 fast everywhere?" — anycast puts a resolver near every major internet exchange
