# Maciej Jasiewicz

**Backend Software Engineer · PHP & Laravel · application security, Linux and deployment**

I build backend systems a business can rely on: modelled on its real rules, secure by design and kept stable in production. I have worked commercially with PHP and Laravel since 2022. At [ONEXO.pl](https://www.onexo.pl/) I am a Software Engineer (Full-Stack, Web Systems) and the code owner of the company's repositories: I review and merge the team's changes, approve releases and deploy them to production.

Gliwice, Poland · remote, or hybrid within Silesia
[jasiewicz.pro](https://jasiewicz.pro) · [LinkedIn](https://www.linkedin.com/in/jasiewicz) · [maciej@jasiewicz.pro](mailto:maciej@jasiewicz.pro)

---

## Public work you can check

- **[dn42-as4242422169](https://github.com/maciej-jasiewicz/dn42-as4242422169)**, personal and non-commercial. I operate AS4242422169 on the DN42 overlay network: three eBGP peerings over WireGuard with one DN42 operator, on MikroTik RouterOS 7. It announces only its own /48 (`fd14:e78e:db29::/48`) and accepts only prefixes from the DN42 range, which also keeps out a default route and public prefixes. The repo holds sanitized RouterOS configuration and notes.
- **[itzg/mc-monitor#113](https://github.com/itzg/mc-monitor/issues/113)**: diagnosed why the Prometheus exporter did not work behind the PROXY protocol (`UseProxy` was not passed to mc-pinger) and reproduced it with Velocity, HAProxy and K3s. The fix was merged later from another contributor; my part was the diagnosis and the report.
- **[nestjs/throttler#1709](https://github.com/nestjs/throttler/pull/1709)**: merged README correction.
- **[codeigniter4/translations#3](https://github.com/codeigniter4/translations/pull/3)**: added the Polish translation (21 files); listed as the Polish locale maintainer.
- **Courses:** introductory badges on [Credly](https://www.credly.com/users/jasiewicz/badges) (Isovalent Cilium and eBPF, Cisco) and [SymfonyCasts](https://symfonycasts.com/certificates/A557166AC155).

Earlier I also ran a three-node K3s lab (one control plane, two workers) provisioned with Terraform, with Helm, Ingress and local storage as the baseline and experiments kept separate. It no longer runs, and it was never commercial work.

## Stack

- **Backend:** PHP 8, Laravel (5.8 and 8–13), Eloquent, queues, batches and Horizon, Octane (FrankenPHP, Swoole), Sanctum, Fortify, Cashier, Policies, FilamentPHP 3 and 5, Saloon, REST APIs
- **Security:** session and token authentication, TOTP 2FA with recovery codes, record-level access, GDPR features, audit logging, rate limiting, Authentik integration, Cloudflare WAF and Zero Trust Access, Linux hardening
- **Data:** PostgreSQL, MySQL / MariaDB, Redis
- **Infrastructure and delivery:** Linux (Ubuntu, Debian), Docker and Compose, Nginx, PM2, Supervisor, CloudPanel, Coolify, Cloudflare, Hetzner, WireGuard, GitHub Actions, GitLab CI, Trivy, Sentry
- **Frontend and mobile:** TypeScript, React, Next.js, Inertia, Tailwind CSS, Ionic / Capacitor
- **Personal labs only:** K3s, Helm, Ingress, Terraform, BGP, IPv6, MikroTik RouterOS

## Where I am growing

- **Automated testing.** My projects use Pest, with tests mostly AI-generated, plus manual regression after changes. Next: designing feature and integration tests myself and running them in CI.
- **Identity.** OAuth 2.0 and OpenID Connect implementation, then SAML and LDAP.
- **Infrastructure as code and observability** closer to production.

## Open to

Roles where my strongest experience counts: backend engineering in PHP and Laravel, and work where application code, security and infrastructure meet. Recommendations from my manager at ONEXO, a teammate and a client are on [LinkedIn](https://www.linkedin.com/in/jasiewicz).
