# Maciej Jasiewicz

**Backend Software Engineer · PHP / Laravel · Application Security & Infrastructure**

I build and maintain PHP/Laravel applications, REST APIs and integrations. My work includes PostgreSQL data modelling, Redis queues, authentication and authorization, deployment and production troubleshooting with Linux, Docker and CI/CD. I also take over existing systems, improve their reliability and document them for continued development.

Commercial PHP experience since around 2021; Laravel since 2022. Currently working as a Software Engineer / Web Systems Architect at [ONEXO.pl](https://www.onexo.pl/).

Based in Poland, open to remote backend and backend-focused full-stack roles, through employment or long-term contracts.

[Portfolio](https://jasiewicz.pro) · [LinkedIn](https://www.linkedin.com/in/jasiewicz) · [Email](mailto:maciej@jasiewicz.pro)

## Stack

- **Backend:** PHP 8, Laravel (7–9, 11–12), REST APIs, Eloquent, queues + Horizon
- **Auth / security:** sessions, access + refresh tokens, Laravel Policies, Sanctum, TOTP MFA, Authentik, Cloudflare WAF / rate limiting / Zero Trust, Linux hardening
- **Data:** PostgreSQL, MySQL / MariaDB, Redis
- **Infra and delivery:** Linux, Docker + Compose, GitHub Actions, GitLab CI, WireGuard, Cloudflare, Hetzner, AWS
- **Frontend / mobile:** TypeScript, React, Next.js, Ionic + Capacitor, Filament
- **Lab only, not commercial:** K3s, Helm, Ingress, Terraform, BGP, IPv6, MikroTik RouterOS

## What I've worked on

Almost all of it is private client code, so instead of links you get the problem, what I did and why.

### Device provisioning platform

The client needed hardware devices registered, given access and set up with VPN config the same way every time, instead of configuring each one by hand across separate tools. Architecture and backend were mine, and I agreed the technical requirements directly with the device manufacturer.

Laravel 11 on PostgreSQL, Redis queues (Horizon to see progress and failed jobs), Docker Compose. An admin enters serial numbers or ranges (a mixed, comma-separated list works too), the app deduplicates them into a list to approve, and queued jobs handle the WireGuard configs and access setup through Authentik, Nginx Proxy Manager and wg-portal. One batch is around 2,000–3,000 devices. Devices fetch their config from a REST API called by a Bash setup script. Admin access is behind Laravel Policies and TOTP MFA with recovery codes.

Each component does its own part, so device state isn't duplicated between them.

### DDoS on a production service

The service was behind Cloudflare, but tightening WAF and rate limits didn't reduce what reached the app, and Cloudflare's numbers didn't match the flooded container logs. Requests rotated countries, providers, user agents and paths, so there was nothing stable to block at the edge.

The real problem was the origin. Its IP was findable (checked with Censys and Shodan), Docker-published ports went around the UFW rules, and there was no reverse proxy in front of the container. The attack traffic simply skipped Cloudflare.

I changed and isolated the origin IP, closed direct access, tightened the WAF and rate-limiting rules (with help from [sefinek/Cloudflare-WAF-Expressions](https://github.com/sefinek/Cloudflare-WAF-Expressions)) and added DB, view and route caching in the app. After that, legitimate users had stable access again.

### Auth for an internal mobile app

Ionic/Capacitor app for a printing company. Warehouse staff tag paper rolls by type and brand, machine operators mark how much of a roll is left, and the backend tracks material usage and stock.

I built the mobile client and designed moving the API from session auth to access + refresh tokens. Tokens because the client is a mobile app. For first-party browser apps I usually stay with sessions and cookies.

### zeskanuj.com

Marketing platform for restaurants, two developers, Aug–Sep 2024. I was the tech lead: architecture, data model, Laravel 11 backend, Docker and GitHub Actions deploys to Hetzner. I also reviewed the React frontend against the architecture and product requirements.

Filament covers admin and CMS, so we didn't have to build a separate internal frontend. Development stopped when the funding ended.

### FrankenPHP → Swoole

In a couple of production apps on FrankenPHP, memory and CPU kept growing without a matching growth in traffic. I moved them to Swoole: slightly lower throughput, but lower memory overhead and more predictable behaviour. That fixed the symptom. I never proved the root cause, so I don't claim one.

## Outside client work

Non-commercial. This is where I go deeper into networking and platform stuff than client projects need.

- **DN42 autonomous system: [dn42-as4242422169](https://github.com/maciej-jasiewicz/dn42-as4242422169).** Running AS4242422169 since May 2026, IPv6-only, `fd14:e78e:db29::/48`. Three BGP peerings over WireGuard on MikroTik RouterOS. Export announces only my exact /48, import rejects bogons. The repo has the sanitized RouterOS config and notes.
- **K3s lab.** Three Ubuntu 24.04 VPS nodes: one control plane, two workers (so no HA control plane). Terraform provisions the core, the maintained baseline is K3s, Helm, Ingress and local storage. Cilium, cert-manager, Hetzner CSI, Argo CD, Flux and Ansible were tested separately and aren't part of it.
- **[itzg/mc-monitor#113](https://github.com/itzg/mc-monitor/issues/113).** Found why the Prometheus exporter didn't work with PROXY protocol (`UseProxy` wasn't passed to mc-pinger), reproduced it on K3s behind HAProxy and Velocity and reported it. The fix was merged from another contributor, my part was the diagnosis.
- **Minimal Linux.** Bootable CLI system built from the kernel and BusyBox, mostly to see how the pieces fit together.

## How I work

- **Diagnose before changing.** Code, deployment, logs and infra first, then changes. In the DDoS case that's what showed the exposed origin instead of "more WAF rules".
- **Deployment should be boring.** My first Laravel job deployed with `git pull` on the server, sometimes with merge conflicts fixed in production. Since then builds and deploys live in version-controlled pipelines, not in one person's head.
- **Design for the next engineer.** I document architecture, config, deployment and why decisions were made. When I had to leave a project at short notice, another developer took it over and finished it without me walking them through it.
- **Complexity only when it pays for itself.** Static Next.js instead of WordPress where no server runtime was needed, Filament instead of a custom admin panel, K3s instead of a full Kubernetes distro in the lab.

## Currently learning

- Testing in Laravel beyond the basics: feature and integration tests with Pest / PHPUnit
- OAuth 2.0 and OpenID Connect implementation, later SAML and LDAP
- Infrastructure as code and observability closer to production

---

Most of my commercial work lives in private repos. The public ones are for reproducible examples, infrastructure docs and selected independent projects.
