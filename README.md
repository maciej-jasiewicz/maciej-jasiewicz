# Maciej Jasiewicz

**Software Engineer / Web Systems Architect**  
PHP & Laravel backend · application security · Linux infrastructure

Most of my work is PHP/Laravel backend development, but I also care about what happens after the code is written: authentication and access control, deployment, the Linux servers everything runs on, and production incidents when they happen. A fair number of my client projects start with a system someone else left unfinished or unstable, so taking over an existing codebase is a normal part of the job for me.

I've worked with PHP commercially since around 2021 and with Laravel since 2022. Currently I'm Tech Lead & Web Systems Architect at [ONEXO.pl](https://www.onexo.pl/), working hands-on from requirements and architecture through implementation and code review to deployment and maintenance.

[jasiewicz.pro](https://jasiewicz.pro) · [LinkedIn](https://www.linkedin.com/in/jasiewicz) · Gliwice, Poland

## Stack

- **Backend:** PHP 8.x, Laravel 7–9 and 11–12, REST APIs, Eloquent, queues and Horizon
- **Auth and security:** Laravel Policies, sessions, access and refresh tokens, Sanctum, TOTP MFA, Authentik, Cloudflare WAF, rate limiting and Zero Trust, Linux hardening
- **Data:** PostgreSQL, MySQL, MariaDB, Redis
- **Infrastructure and delivery:** Linux, Docker and Compose, GitHub Actions, GitLab CI, WireGuard, Cloudflare, Hetzner, AWS
- **Frontend and mobile:** TypeScript, React, Next.js, Ionic and Capacitor, Filament
- **Lab, not commercial:** K3s, Helm, Ingress, Terraform, BGP, IPv6, MikroTik RouterOS

## Selected work

Almost all of this is private client work, so instead of linking code I describe the problem, what I was responsible for and the decisions behind it.

### Device provisioning platform

The client needed hardware devices to be registered, given access and provisioned with VPN configuration in a consistent way. I was responsible for the architecture, backend, device lifecycle, integrations, authentication and authorization, the API and the VPN configuration side, and I coordinated technical requirements with the device manufacturer.

The core is a Laravel 11 application (PostgreSQL, Redis queues with Horizon, Docker Compose) that coordinates the whole workflow. Devices are registered by serial number or by range (mixed, comma-separated input works too) and deduplicated into a list that an administrator approves. A registration batch is roughly 2,000–3,000 devices. Access is protected with Laravel Policies and TOTP MFA with recovery codes.

For identity and VPN, the application integrates Authentik, Nginx Proxy Manager and wg-portal and generates WireGuard configurations from there. A REST API is the single automation interface for the Bash-based device setup scripts, which fetch and apply those configurations. I kept each component responsible for its own part, so device state isn't duplicated between them.

### Production DDoS incident

A production service was behind Cloudflare, but tightening the WAF and rate-limiting rules didn't reduce the traffic reaching the application, and Cloudflare's numbers didn't match what I saw in the flooded container logs. The requests rotated countries, providers, user agents and paths, so there was no stable pattern to block at the edge.

The actual problem was the origin. Its IP was publicly discoverable (I confirmed that with Censys and Shodan), Docker-published ports bypassed the UFW rules that were supposed to protect it, and there was no reverse proxy in front of the container, so the attack traffic simply went around Cloudflare.

I changed and isolated the origin IP, restricted direct access, tightened the Cloudflare WAF and rate-limiting rules (with help from [sefinek/Cloudflare-WAF-Expressions](https://github.com/sefinek/Cloudflare-WAF-Expressions)) and added database, view and route caching in the application itself. After that, legitimate users had stable access again.

### Authentication for an internal mobile app

An internal Ionic/Capacitor app for a printing company. Warehouse staff tag paper rolls by type and brand, machine operators mark how much of a roll is left, and the backend tracks material usage and stock.

I designed the change of its API from session-based authentication to access and refresh tokens, along with the mobile client built around it. Tokens made sense here because the client is a mobile app; for first-party browser applications I usually stick with sessions and cookies.

### zeskanuj.com

A marketing platform for restaurants, built by two developers in August–September 2024. I was the technical lead: architecture, data model, Laravel 11 backend, infrastructure and CI/CD were mine, and I reviewed the React frontend against the intended architecture and product requirements.

To keep the scope realistic, Filament covers the admin and CMS side instead of a separate internal frontend. Stack: Laravel, React, PostgreSQL, Redis, REST API, Docker, GitHub Actions and Hetzner. Development stopped when the project's funding ended.

### FrankenPHP → Swoole migration

In a couple of production applications running on FrankenPHP, memory and CPU usage kept growing over time without a matching growth in traffic. I moved the affected applications to Swoole and accepted slightly lower throughput in exchange for lower memory overhead and more predictable behaviour. This fixed the symptom; I never got to a proven root cause, so I don't present it as one.

## Independent infrastructure work

Non-commercial projects where I go deeper into networking and platform engineering than client work usually requires.

- **DN42 autonomous system, [dn42-as4242422169](https://github.com/maciej-jasiewicz/dn42-as4242422169).** Since May 2026 I've been running AS4242422169 in DN42 with the `fd14:e78e:db29::/48` prefix and three BGP peerings over WireGuard. BGP runs on MikroTik RouterOS; the export policy announces only the exact assigned prefix, and the import policy rejects bogons. The repo documents the architecture, addressing, routing policy and peering setup.
- **K3s lab.** Three Ubuntu Server 24.04 VPS nodes: one control plane and two workers, so not an HA control plane. Terraform provisions the core, and K3s, Helm, Ingress and local storage are the maintained baseline. Cilium, cert-manager, Hetzner CSI, Argo CD, Flux and Ansible were tested separately and aren't part of it.
- **mc-monitor, [itzg/mc-monitor#113](https://github.com/itzg/mc-monitor/issues/113).** Traced why the Prometheus exporter didn't work with PROXY protocol: the `UseProxy` setting wasn't being passed to mc-pinger. Reproduced on K3s behind HAProxy and Velocity. The issue was closed after another contributor's fix was merged; my part was the diagnosis and the report.
- **Minimal Linux.** A bootable command-line system built from the Linux kernel and BusyBox, mainly to understand how the pieces fit together.

## How I work

- **Diagnose before changing.** Before proposing changes I look at the code, deployment, logs and infrastructure. In the DDoS case that's what pointed to the exposed origin instead of more WAF rules.
- **Deployment should be boring.** In my first Laravel job we deployed with `git pull` on the server and sometimes resolved merge conflicts directly in production. Since then I keep builds and deployments in version-controlled pipelines, without steps that only one person knows.
- **Design for the next engineer.** I document architecture, configuration, deployment and the reasoning behind decisions. When I had to leave a project at short notice, another developer took it over and finished it without me walking them through it.
- **Complexity only when it pays for itself.** Static Next.js instead of WordPress for IceHost's website, where no server runtime was needed. Filament instead of a custom admin panel. K3s instead of a full Kubernetes distribution in the lab.

## Currently developing

- Automated testing in Laravel beyond the basics: feature and integration tests with Pest and PHPUnit
- Identity: OAuth 2.0 and OpenID Connect implementation, later SAML and LDAP
- Production-grade infrastructure as code and observability

---

Most of my commercial work lives in private repositories. The public ones here are for reproducible engineering examples, infrastructure documentation and selected independent projects, starting with [dn42-as4242422169](https://github.com/maciej-jasiewicz/dn42-as4242422169).
