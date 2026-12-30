---
title: Cloudflare Tunnel vs Nginx
description: Trade-offs between Cloudflare Tunnel and Nginx for exposing a self-hosted service over HTTPS.
date: 2026-12-30
tags:
  - post
  - networking
layout: libdoc_page.liquid
permalink: "blog/cloudflare-tunnel-vs-nginx/index.html"
---

Both get a self-hosted service onto the internet over HTTPS — they solve the problem at different layers. **Tunnel = get online with zero network setup. Nginx = run the front door yourself.**

## Cloudflare Tunnel

An outbound-only connection from `cloudflared` to Cloudflare's edge. Nothing listens on the origin, so there is no port to open and no public IP required.

**Pros**

* **Super convenient, easy to set up** — install `cloudflared`, run `cloudflared tunnel run`, done. DNS and certificates are handled automatically.
* **No exposed ports** — the origin makes outbound connections only, so firewalls can stay closed and CGNAT / dynamic IP / no public IP at all is fine.
* **Automatic CDN, TLS and protection** — CDN caching, DDoS mitigation, WAF, bot protection
* Hides the origin IP entirely (no DNS history leak to chase down after the fact).

**Cons**

* **Slightly higher latency** — traffic takes an extra hop: user → Cloudflare edge → tunnel → origin.
* **All your traffic is transparent to Cloudflare** — TLS terminates at the edge, so Cloudflare sees plaintext. Fine for a blog, a consideration for sensitive data (mitigate with an end-to-end layer or Cloudflare's own policies).
* **Vendor lock-in & plan limits** — needs a domain on Cloudflare DNS, and you live with its rules (e.g. 100 MB upload cap on the free plan, no raw UDP, protocol restrictions).
* Debugging is harder — the failure is often in someone else's network.

## Nginx

A reverse proxy you install, configure and own. TLS via Let's Encrypt / certbot (or Caddy).

**Pros**

* **Reliable and predictable** — you can see and control every layer; logs, timeouts and headers are yours.
* **Open source, no lock-in** — runs anywhere: VPS, bare metal, home lab, Raspberry Pi.
* **Full control** — arbitrary protocols (TCP/UDP via `stream`), streaming, WebSockets, custom caching, rate limiting, auth, header rewriting, whatever you need.
* **Can opt in to a CDN too** — put it behind Cloudflare's proxy (orange cloud), Fastly, bunny.net, etc. Use the CDN only when you want it, not as a prerequisite.

**Cons**

* **Requires a public IP and open ports** — you need port 80/443 reachable (port forwarding, static IP or DDNS). Behind CGNAT it's a no-go without a relay.
* **The public IP is exposed** — unless hidden behind a CDN proxy. Direct scans, DDoS and bot noise hit your box; you add fail2ban, rate limits, keep it patched.
* **You do the ops work** — certificate renewal, security updates, config mistakes, monitoring.

## Side by side

|  | Cloudflare Tunnel | Nginx |
| --- | --- | --- |
| Setup effort | Very low | Moderate |
| Public IP needed | No | Yes |
| Open inbound ports | No | Yes (80/443) |
| Origin IP hidden | Yes | Only if behind a CDN proxy |
| CDN / DDoS / WAF | Built in | Opt-in (separate service) |
| TLS | Automatic | Certbot / Let's Encrypt |
| Who sees plaintext | Cloudflare edge | Only your server |
| Latency | Slightly higher (extra hop) | Lowest (direct) |
| Protocol freedom | HTTP(S), limited others | Anything |
| Lock-in | Cloudflare account + DNS | None |
| Ops burden | Low | Mid |

## Which to pick

* **Cloudflare Tunnel** — home lab, CGNAT, dynamic IP, many small services, "I just want it online tonight", or anything that should only be reachable through SSO.
* **Nginx** — VPS with a public IP, performance-sensitive or non-HTTP traffic, strict data residency / privacy, or you simply want no third party in the request path.

## Reference

* [Cloudflare Tunnel vs Reverse Proxy: Ways to Access Self-Hosted — Mustafa Erbay](https://mustafaerbay.com.tr/en/blog/tutorials/cloudflare-tunnel-vs-reverse-proxy-self-hosted-erisimin-yollari/)
