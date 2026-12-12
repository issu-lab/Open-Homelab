<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/issu-lab/Open-Homelab/main/assets/issu-open-homelab-banner-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/issu-lab/Open-Homelab/main/assets/issu-open-homelab-banner-light.png">
  <img src="https://raw.githubusercontent.com/issu-lab/Open-Homelab/main/assets/issu-open-homelab-banner-light.png" alt="iSSU Open Homelab" width="100%">
</picture>

**Built for my homelab. Shared with the community.**

iSSU Open Homelab is a collection of personal projects created to solve real needs across my digital environment and home infrastructure.

These projects are designed, tested and improved through everyday use. Some are stable tools, while others are public experiments still under development.

The goal is simple: build practical solutions, document them clearly and share what may also be useful to others.

---

## Featured Projects

### [loadManager](https://github.com/issu-lab/loadmanager)

A native Home Assistant integration that sheds and restores configured loads according to power thresholds and priority. Supervised switch, climate and two-load trials passed at Lodi.

**Area:** Home Automation · Energy Management<br>
**Status:** Stable · 0.1.0<br>
**Distribution:** Home Assistant Marketplace custom repository · Integration

### [Energy Report](https://github.com/issu-lab/energy-report)

A native Home Assistant integration for consumption tracking, monthly cost reports, forecasts and portable CSV history. It preserves the energy ledger across meter resets and replacements. Production use has been validated.

**Area:** Home Automation · Energy Management<br>
**Status:** Stable · 1.1.6<br>
**Distribution:** Home Assistant Marketplace · Integration

### [VinylMatrix Card](https://github.com/issu-lab/vinylmatrix-card)

An animated turntable and cassette card for Home Assistant, with active-player selection and Music Assistant library browsing and playback. Used regularly in Home Assistant.

**Area:** Home Automation<br>
**Status:** Stable · [1.2.0](https://github.com/issu-lab/vinylmatrix-card/releases/tag/v1.2.0)<br>
**Distribution:** Marketplace on Home Assistant 2026.11+ · HACS on earlier versions · Custom repository

### [ThermoMatrix Card](https://github.com/issu-lab/thermomatrix-card)

A compact LCD-inspired climate card for Home Assistant, with visual configuration and Classic green or state-colored styling in light and dark modes. Used in my homelab.

**Area:** Home Automation<br>
**Status:** Stable · 1.5.1<br>
**Distribution:** Home Assistant Marketplace custom repository · Dashboard card

### [ThermoPilot](https://github.com/issu-lab/thermopilot)

A native Home Assistant climate controller that combines sensors, presets and hardware commands, with optional dedicated power feedback. Runs reliably in both of my test sites.

**Area:** Home Automation<br>
**Status:** Stable in both test sites · 0.3.0 tagged<br>
**Distribution:** HACS or Home Assistant Marketplace · Custom integration

### [AmpMatrix Card](https://github.com/issu-lab/ampmatrix-card)

A compact hi-fi amplifier card for Home Assistant with direct volume, source and EQ controls and optional script presets. Runs reliably in both of my test sites. Marketplace installation and upgrade are separate checks.

**Area:** Home Automation<br>
**Status:** Stable in both test sites · 0.3.0 published<br>
**Distribution:** HACS custom repository · Marketplace preparation

---

## Projects in Testing

### [noduS](https://github.com/issu-lab/nodus)

A minimal Android launcher with a notification hub, terminal-style search, configurable widgets and portable configuration backups. Initial phone trials have taken place. Device validation for this beta is still open.

**Area:** Mobile · Android<br>
**Status:** Experimental · 0.1.30 beta<br>
**Distribution:** GitHub beta

---

## Other Projects

### [Matrix Home](https://github.com/issu-lab/matrix-home)

A self-hosted dashboard for organizing and accessing personal services. Used in my homelab.

**Area:** Infrastructure · Docker<br>
**Status:** Active Development · 1.3.10 documented

### [i3 Matrix](https://github.com/issu-lab/i3-matrix)

A reproducible i3 desktop theme for local and remote sessions, with automatic backups and checksum-verified installation of Matrix-Icons. Used in my homelab.

**Area:** Infrastructure · Linux Desktop<br>
**Status:** Active Development

### [iSSU Material Dark](https://github.com/issu-lab/issu-material-dark)

A Material Dark theme for Firefox, built around graphite surfaces and restrained contrast.

**Area:** Browser Theme<br>
**Status:** Stable · 3.0<br>
**Distribution:** Firefox Add-ons

---

## On Hold and Superseded

### [ESPHome Update](https://github.com/issu-lab/esphome-update)

A Home Assistant automation for sequential ESPHome device and add-on updates. Further work is deferred while I decide what to do with the project.

**Status:** On hold · Status under review

### [Load Manager (AppDaemon)](https://github.com/issu-lab/load-manager)

The original AppDaemon load controller. Its Lodi deployment was retired after the move to [loadManager](https://github.com/issu-lab/loadmanager).

**Status:** Superseded by loadManager

### [IR Thermostat](https://github.com/issu-lab/ir-thermostat)

The earlier AppDaemon controller for stateless infrared devices, retained for reference. Its successor is [ThermoPilot](https://github.com/issu-lab/thermopilot).

**Status:** Superseded by ThermoPilot

---

## In Development

### MikroTik Network Framework

A modular and documented framework for managing MikroTik RouterOS configurations.

The project focuses on structured firewall rules, VLAN segmentation, routing policies and reusable configuration modules.

**Area:** Networking<br>
**Status:** Active Development<br>
**Availability:** Coming later

---

## Project Areas

### Mobile

Focused Android applications and interfaces built for practical everyday use.

### Home Automation

Interfaces, integrations and tools for managing the home through Home Assistant and related platforms.

### Networking

Documented and reusable network configurations, with a focus on segmentation, security and maintainability.

### Infrastructure

Projects for self-hosted services, virtualization, containers and homelab management.

### Automation

Tools that reduce repetitive work and connect different parts of the infrastructure.

### Shared Resources

Documentation, templates and common resources used across the iSSU ecosystem.

---

## Project Maturity

Projects can be public at any stage of development. Their current maturity is always stated clearly so that users know what to expect.

| Status | Meaning |
|---|---|
| 🟢 **Stable** | Used regularly and considered reliable for its documented purpose. |
| 🟡 **Active Development** | Used and actively developed. Features or configuration may change. |
| 🔵 **Experimental** | Published for development and testing. Not recommended for regular or production use. |
| ⚪ **Archived** | No longer actively maintained, but kept available for reference. |

A public repository does not automatically mean that a project is ready for everyday use. Experimental projects include a clear warning in their documentation.

---

## Principles

- Solve a real problem.
- Build for actual use.
- Keep the structure simple and reusable.
- Treat documentation as part of the project.
- Test changes in a real homelab.
- State limitations and maturity clearly.
- Improve projects gradually.

---

## Development Approach

Most projects begin as solutions for my own infrastructure.

They may be published early when a public repository is useful for testing, versioning or working across multiple systems. When this happens, the documentation clearly explains that the project is still experimental or under active development.

The priority is not to make every project appear finished. The priority is to make its current condition clear.

---

## License

Unless otherwise stated in an individual repository, projects in the iSSU Open Homelab ecosystem are released under the MIT License.

---

<div align="center">

<a href="https://github.com/issu-lab/Open-Homelab">
  <img src="https://raw.githubusercontent.com/issu-lab/Open-Homelab/main/assets/issu-open-homelab-badge.png"
       alt="Explore iSSU Open Homelab"
       width="480">
</a>

</div>
