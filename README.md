<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/brand/trinity-lockup-dark.svg">
    <img src="assets/brand/trinity-lockup-light.svg" alt="Trinity" width="240">
  </picture>
</h1>

<p align="center"><strong>A self-hosted IT service desk, delivered as one bootable appliance.</strong></p>

Trinity brings together helpdesk ticketing, IT asset and service management, and telephony behind a single
interface, on a single hardened Debian image that you run on your own hardware or cloud.

> [!IMPORTANT]
> **Status: early, pre-release.** This repository describes the project. The source code will be published here
> once the complete product works end to end. Nothing here is ready to install yet.

---

## Why Trinity

Service teams usually juggle three systems: a helpdesk for tickets, an ITSM tool for assets, and a phone
system for calls. Each has its own login, its own permissions, and its own view of the same customer. The
connections between them, such as "this call is about that ticket, which concerns this server", live in
people's heads.

Trinity is the layer above those systems. It does not replace them; it composes proven open-source engines
and owns the relationships between them:

- **[Zammad](https://zammad.org)** handles tickets and customer communication.
- **[GLPI](https://glpi-project.org)** handles assets and IT service management.
- **Telephony** is provider-agnostic: calls from your phone system are normalized and linked to the work.

Trinity adds one interface, one sign-in and role model, cross-links between tickets, assets and calls,
unified search, and an audit trail that covers all of it.

```mermaid
graph TD
    UI["One web interface"] --> Core["Trinity core<br/>roles · permissions · audit · cross-links · search"]
    Core --> Zammad["Zammad<br/>tickets"]
    Core --> GLPI["GLPI<br/>assets & ITSM"]
    Core --> Tel["Telephony<br/>calls"]
```

## Principles

- **Sovereign by deployment.** You run it on infrastructure you control. Data residency, external
  providers, and any use of external AI are visible, not hidden behind a SaaS boundary.
- **An appliance, not a bundle.** One image boots ready to run, with everything installed, configured,
  and hardened. No containers to orchestrate.
- **Upstream stays upstream.** Zammad and GLPI run as their official releases, unmodified. Trinity
  integrates with them; it does not fork them.
- **Security you can read.** Trinity explains permissions, denials, redactions and audit trails in plain
  language, instead of failing silently or leaking internals.
- **Flexible, but governed.** Teams can shape queues, roles, SLAs, forms and branding. High-impact
  changes are reviewed, versioned, audited and reversible.
- **Fail closed.** When something the system relies on for authority or audit is unavailable, Trinity
  refuses or degrades visibly. It never quietly defaults to "allow".

## What Trinity is not

- Not a Linux distribution, and not a container platform.
- Not a replacement for Zammad or GLPI, and not a competitor to them.
- Not a vehicle for proprietary AI features. Optional AI assistance is planned to be model-neutral and to
  run through the same permissions and audit as everything else.
- Not a compliance certification. Trinity aims to make compliance work easier; it does not claim it for you.

## Who it is for

IT and support teams who need to keep control of their data and infrastructure, and who want one coherent
workspace for tickets, assets and calls rather than three tools stitched together by hand.

## See it in practice

- **[A day with Trinity](docs/a-day-with-trinity.md):** follow a support team through a week of real-looking
  problems, from a two-centime accounting mismatch to a server that cannot be reached.
- **[Design principles](docs/design-principles.md):** how Trinity looks, speaks, and explains what it hides.

## Roadmap

The code will be released as a whole, once every part of the product works end to end:

- **Core:** the authority and audit service, and the web interface.
- **Helpdesk:** the Zammad integration.
- **Assets and ITSM:** the GLPI integration.
- **Telephony:** call normalization and linking from your phone system.
- **AI assistance:** optional and model-neutral, through the same permissions and audit as everything else.
- **Appliance:** the reproducible image build and first-boot provisioning.

Until then, this repository describes the project.

## Get involved

Code contributions open with the code. Until then, the most useful thing you can share is how you would use
Trinity: start a thread in [Discussions](https://github.com/celestearia/trinity/discussions), or read
[CONTRIBUTING.md](CONTRIBUTING.md). To report a security problem, see [SECURITY.md](SECURITY.md).

## License

Trinity is free software, licensed under the [GNU Affero General Public License v3.0](LICENSE).

The engines Trinity integrates keep their own licenses: Zammad is licensed under the AGPL-3.0, and GLPI
under the GPL. Trinity does not relicense or modify them.
