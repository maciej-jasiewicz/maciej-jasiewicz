# Maciej Jasiewicz

Software engineer at ONEXO.pl. I build back-end systems in PHP and Laravel for things a company runs on, and I usually deploy and maintain them on Linux myself. Front ends for client sites are Next.js.

Almost all of my commercial code is in private repositories. Below is what I worked on and what problem it solved, followed by what you can look at here.

## Recent work

**Internal CRM at ONEXO (2026, used by the team).** The sales agreement defines protection periods for submitted clients, commission reserves and when a monthly statement becomes final. The CRM applies those rules: periods in business days, statements locked after publication and checked with a hash. It stores data of people the team calls, so it anonymises stale leads, keeps personal data in the audit log only as fingerprints, and chains that log with HMAC, verified daily by a scheduled job. Laravel 13, Filament 5, PostgreSQL. I wrote most of it; larger changes were made with an AI coding agent and reviewed by me.

**Order app takeover for Altholz (2026, in use at the client).** A prototype on Cloudflare Workers written by someone else, rewritten in Next.js 16 with MariaDB and S3 on the client's server. Data migrated with a verification script. From a security review: order and stock now saved in one atomic write, secrets out of the code, httpOnly session cookie, rate-limited login. The client got a report that also lists what is still open.



## Public

- [dn42-as4242422169](https://github.com/maciej-jasiewicz/dn42-as4242422169) - my DN42 network: three eBGP sessions over WireGuard on MikroTik RouterOS 7, announcing one /48 and accepting only DN42 prefixes.
- Polish translation for CodeIgniter 4 ([codeigniter4/translations#3](https://github.com/codeigniter4/translations/pull/3)); I'm listed as the Polish locale maintainer.
- A README fix in [nestjs/throttler#1709](https://github.com/nestjs/throttler/pull/1709).
- A diagnosis of a missing PROXY protocol option in [itzg/mc-monitor#113](https://github.com/itzg/mc-monitor/issues/113).

## Earlier

WEBERRY (2023-2024): Next.js and Strapi sites and their Linux servers, then technical lead of a two-person team on Laravel 11 back ends.
ConnectTo Event Solutions (2022-2023): my first developer job, a Laravel 5.8 platform for event registration and tickets.

In 2025 I learned Kubernetes on a K3s lab (three VPS, Terraform, Helm). It's shut down now and I haven't used Kubernetes in paid work.

## Next

Automated testing and OAuth/OIDC. The Pest tests in my projects are mostly AI-generated, and I want to get better at designing tests myself.

## Contact

maciej@jasiewicz.pro · [jasiewicz.pro](https://jasiewicz.pro) · [LinkedIn](https://www.linkedin.com/in/jasiewicz)
