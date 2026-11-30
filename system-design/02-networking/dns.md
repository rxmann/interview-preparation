# System Design: DNS

> Part of the [System Design](../index.md) series.

---

## What DNS Does

DNS (Domain Name System) translates human-readable domain names (`example.com`) into IP addresses (`93.184.216.34`) that computers use to route traffic. It's the internet's distributed phone book — without DNS, you'd have to remember IP addresses for every site.

---

## DNS Record Types

| Record | Purpose | Example |
|---|---|---|
| **A** | Maps a domain to an IPv4 address | `example.com → 93.184.216.34` |
| **AAAA** | Maps a domain to an IPv6 address | `example.com → 2606:2800::1` |
| **CNAME** | Alias one domain to another (canonical name) | `www.example.com → example.com` |
| **NS** | Names the authoritative nameservers for a domain | `example.com → ns1.dns.com` |
| **MX** | Mail exchange — where email for a domain goes | `example.com → mail.example.com` |
| **TXT** | Arbitrary text, used for domain verification, SPF, DKIM | `v=spf1 include:...` |
| **SOA** | Start of authority — metadata about the zone (primary NS, email, serial) | |

**CNAME restriction:** a CNAME cannot coexist with other records at the same name. You can't have `example.com` as both a CNAME and an MX. This is why root domains (`example.com`) often use A records while subdomains (`www.example.com`) use CNAMEs. Many DNS providers offer "CNAME flattening" or ALIAS records to work around this.

---

## How DNS Resolution Works

```mermaid
sequenceDiagram
    participant B as Browser
    participant R as Recursive Resolver (ISP)
    participant Root as Root Nameserver
    participant TLD as TLD Nameserver (.com)
    participant Auth as Authoritative NS (example.com)

    B->>R: Where is example.com?
    R->>Root: Where is .com?
    Root-->>R: Ask TLD ns1.com
    R->>TLD: Where is example.com?
    TLD-->>R: Ask ns1.example.com
    R->>Auth: What is example.com?
    Auth-->>R: 93.184.216.34
    R-->>B: 93.184.216.34
```

1. **Browser cache** — checked first. If you visited recently and the TTL hasn't expired, done.
2. **OS cache / `/etc/hosts`** — next.
3. **Recursive resolver (ISP or 1.1.1.1 / 8.8.8.8)** — your configured DNS server. It does the work.
4. **Root nameservers** — 13 root server clusters worldwide. Know where to send queries for each TLD (`.com`, `.org`, `.io`).
5. **TLD nameserver** — knows the authoritative nameservers for each domain in that TLD.
6. **Authoritative nameserver** — the definitive source for a domain's records. Run by the domain owner or their DNS provider.

The resolver caches each response for its TTL — subsequent lookups for the same domain skip most of this.

---

## TTL

Every DNS record has a **TTL (time-to-live)** in seconds. Resolvers cache the answer for the TTL duration. After it expires, they fetch fresh data.

- **Short TTL (60–300s):** changes propagate quickly. Use when you plan to change IPs frequently or need fast failover.
- **Long TTL (3600–86400s):** reduces DNS query load, faster lookups from cache. Changes take longer to propagate.

**DNS propagation:** when you change a DNS record, the old answer is cached worldwide for up to the old TTL. Lower TTL before making changes if you need fast cutover.

---

## DNS for Load Balancing and Availability

**Multiple A records (round-robin DNS):** return several IPs for the same name. Clients typically pick the first. Crude load balancing — doesn't account for server health or load.

**GeoDNS:** return different IPs based on the client's geographic location. Users in Asia get the Singapore IP; users in Europe get the Frankfurt IP. Used by CDNs and global services to reduce latency.

**DNS failover:** health-check each IP and remove unhealthy ones from DNS responses. Slower than load balancer failover (bounded by TTL) but requires no additional infrastructure.

**Low TTL + health checks** is the common pattern for multi-region active-active setups: short TTL (60s) means failover happens within a minute if a region goes down.

---

## Gotchas

- DNS is **not** a load balancer — it doesn't track server health or connections. Use it for geographic routing, not fine-grained traffic shaping.
- Some clients (browsers, OS resolvers) ignore TTL and cache longer. You can't guarantee instant propagation even with TTL=0.
- DNS responses are typically UDP packets (port 53). Large responses fall back to TCP. DNSSEC adds size; keep records minimal.
- **DNS as a SPOF:** if your DNS provider goes down, your domain is unreachable globally. Use multiple DNS providers or a provider with a proven SLA.
