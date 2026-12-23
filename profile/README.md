# Glitter Node

Open-source engineering organization focused on self-hosted infrastructure,
AI services, and the GnuBoard ecosystem.

We design and maintain production-ready software and infrastructure with an
emphasis on verifiable security, direct operational control, and long-term
maintainability.

---

## Core Projects

| Project | Description |
|---------|-------------|
| Autonomous Security Infrastructure | Self-hosted security architecture with DNSSEC, DANE, MTA-STS and explicit trust verification |
| GlitterProjectHub | Collaboration, workspace and knowledge platform |
| Glitter Community Intelligence | Community analytics and operational decision support for GnuBoard |
| Glitter Analytics | Privacy-focused analytics and dashboard services |
| GnuBoard Modules | Reservation, economy, community and platform extensions |

---

## G7 Extension Package Signing

Glitter G7 extensions may include detached Ed25519 signatures.
Trust registration is an administrator decision.

- [Official Signing Key](https://glitter.kr/g7-signing-key)
- [Public Key JSON](https://glitter.kr/.well-known/g7-signing-key.json)
- [Signing Key Registration Guide](../G7_SIGNING_KEY.md)

---

## Technology Stack

**Backend**

- PHP
- Laravel
- Python
- FastAPI

**Frontend**

- TypeScript
- JavaScript
- Blade

**Infrastructure**

- Nginx
- MariaDB
- PostgreSQL
- Redis
- BIND9
- Postfix

**Security**

- DNSSEC
- DANE / TLSA
- DKIM
- DMARC
- MTA-STS
- HSTS

---

## Engineering Principles

- Self-hosted by design
- Open-source first
- Direct operational control
- Minimal external dependency
- Verifiable security
- Long-term maintainability

---

## Topology

```text
Internet
    │
    ▼
Nginx (TLS)
    │
    ▼
FastAPI / Laravel (loopback)
    │
    ├── DNS
    ├── Mail
    ├── Captcha
    ├── API
    ├── Cache
    └── Database
```

All internal services are loopback-bound and never externally routable.

---

## Architecture Overview

| Layer | Model | Exposure |
|------|------|---------|
| Edge | Direct TLS, strict security headers | 80 / 443 |
| DNS | Authoritative BIND, DNSSEC, DANE | 53 TCP / UDP |
| Mail | Postfix, DKIM, DMARC, MTA-STS, DANE | 25 / 587 / 993 |
| Application | FastAPI & Laravel, systemd sandbox | loopback |
| Data | MariaDB / PostgreSQL / Redis | loopback |

---

## Internal Verification

- HMAC-SHA256 request tokens
- 120-second verification TTL
- Rate limiting
- No third-party authentication dependency
- Explicit trust boundaries

---

## Exposure Model

Public interfaces are intentionally minimal and explicit.

Internal application, database, cache and messaging services are never
directly reachable from external networks.

Trust is established through DNSSEC, DANE and cryptographic verification
rather than CDN proxy delegation.

---

## Infrastructure Discipline

- Automated DNSSEC resigning
- Automated certificate renewal
- Centralized logging
- Service isolation
- Loopback-only internal architecture
- Minimal open-port policy
- Infrastructure as code where applicable

---

## Constraints

- No CDN-based DDoS absorption
- No global Anycast edge
- Capacity bound to physical infrastructure
- No external trust delegation

---

## Philosophy

Security begins with ownership.

Every externally exposed service is intentionally designed, continuously
verified and directly controlled.

Delegation is minimized whenever direct verification is possible.

---

## Verification Commands

### DNSSEC

```bash
dig -4 +dnssec +multi glitter.kr SOA
dig -4 +dnssec +multi glitter.kr DNSKEY
dig -4 +dnssec +multi glitter.kr DS
delv -4 +vtrace A glitter.kr
```

### DANE / TLSA

```bash
dig -4 +dnssec +multi _587._tcp.mail.glitter.kr TLSA
dig -4 +dnssec +multi _443._tcp.captcha.glitter.kr TLSA
```

### SMTP / MTA-STS

```bash
dig -4 +dnssec +multi _mta-sts.glitter.kr TXT

curl -s \
https://mta-sts.glitter.kr/.well-known/mta-sts.txt

openssl s_client \
-starttls smtp \
-connect smtp.glitter.kr:587 \
-servername smtp.glitter.kr \
-brief < /dev/null
```

---

## License

Unless otherwise specified, projects within this organization are released
under their respective repository licenses.

Copyright © Glitter Node
