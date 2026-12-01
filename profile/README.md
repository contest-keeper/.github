<img src="logo.svg" width="96" alt="Contest Keeper">

Contest Keeper helps contest organizers check that submissions are genuine: written by the contestant, without AI.

The organizer prepares USB sticks that boot a locked contest environment. Each stick reports who logged
in and what was submitted to a server. The server compares those reports with the contest on the judge
and flags submissions that did not come from a contest machine.

<p align="center">
  <a href="https://github.com/contest-keeper/ck-forge/releases/latest">Download Keeper Forge</a> ·
  <a href="#how-it-fits">How it fits</a> ·
  <a href="#repositories">Repositories</a> ·
  <a href="https://github.com/contest-keeper/.github/blob/main/CONTRIBUTING.md">Contributing</a>
</p>

## How it fits

```mermaid
flowchart LR
    Forge["Keeper Forge<br/>settings, image, write"] -->|writes the stick| Stick["USB stick<br/>Keeper OS + ck-agent"]
    Stick -->|signed heartbeats and events| Hub["Keeper Hub"]
    Judge["Judge<br/>Codeforces, vJudge"] -->|submissions| Hub
    Forge -->|registers sticks| Hub
```

## Repositories

| Repository | What it is | Language |
|---|---|---|
| [ck-os](https://github.com/contest-keeper/ck-os) | Bootable system for contest machines, with the agent that reports to the Hub | Rust, shell |
| [ck-forge](https://github.com/contest-keeper/ck-forge) | Prepares the USB sticks: contest profile, image, writing | Rust |
| [ck-hub](https://github.com/contest-keeper/ck-hub) | Server and dashboard for organizers | Rust |
| [ck-protocol](https://github.com/contest-keeper/ck-protocol) | Shared code: settings format, events, signing | Rust |
| [ck-infra](https://github.com/contest-keeper/ck-infra) | Deployment: Terraform, Azure and Docker Compose | Terraform |
| [ck-website](https://github.com/contest-keeper/ck-website) | Website and download page | Svelte |

## Where it stands

Work in progress. Today the Hub shows every stick with its last heartbeat, and it follows Codeforces and
vJudge contests and matches their submissions to the stick events. Watching Kilonova, contestant login and
submission capture on the stick are not built yet, and real contest hardware has not been tested.

## Get started

- Organizers: install [Keeper Forge](https://github.com/contest-keeper/ck-forge/releases/latest) and
  deploy the Hub with [ck-infra](https://github.com/contest-keeper/ck-infra).
- Contributors: read the [contribution guide](https://github.com/contest-keeper/.github/blob/main/CONTRIBUTING.md)
  and the [code conventions](https://github.com/contest-keeper/.github/tree/main/conventions).
- Vulnerabilities: use the [security policy](https://github.com/contest-keeper/.github/blob/main/SECURITY.md).

All repositories are licensed under Apache 2.0.
