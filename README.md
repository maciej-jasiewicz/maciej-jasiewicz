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
