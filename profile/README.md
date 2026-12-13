<img src="logo.svg" width="96" alt="Contest Keeper">

Contest Keeper helps contest organizers compare what the judge shows with what their contest computers reported. It
gives a person evidence to look at; it does not prove who wrote a solution or that no AI was used.

The organizer prepares USB sticks that boot a locked contest environment. Each stick reports who logged
in and what was submitted to a server. The server compares those reports with the contest on the judge
and flags submissions that did not come from a contest machine.

<p align="center">
  <a href="https://github.com/contest-keeper/ck-forge/releases/latest">Download Keeper Forge</a> ·
  <a href="#how-it-fits">How it fits</a> ·
  <a href="#repositories">Repositories</a> ·
  <a href="https://github.com/contest-keeper/.github/blob/main/CONTRIBUTING.md">Contributing</a>
</p>

## Get the apps

- **Keeper Forge** (Windows and macOS): [download it](https://github.com/contest-keeper/ck-forge/releases/latest).
  You use it to prepare and write the USB sticks.
- **Keeper OS** (the system on the sticks): Keeper Forge downloads it from the Hub after you sign in.
- **Keeper Hub** (the web dashboard): nothing to install, open [hub.contestkeeper.com](https://hub.contestkeeper.com).

## How it fits

```mermaid
flowchart LR
    Forge["Keeper Forge"] -->|writes| Stick["USB stick<br/>Keeper OS + ck-agent"]
    Forge -->|registers sticks| Hub["Keeper Hub"]
    Stick -->|signed reports| Hub
    Hub -->|commands| Stick
    Stick -->|submissions| Judge["Judge<br/>Codeforces, vJudge"]
    Judge -->|submission list| Hub
```

## Repositories

| Repository | What it is | Language |
|---|---|---|
| [ck-os](https://github.com/contest-keeper/ck-os) | Bootable system for contest machines, with the agent that reports to the Hub | Rust, shell |
| [ck-forge](https://github.com/contest-keeper/ck-forge) | Prepares the USB sticks: contest profile, image, writing | Rust |
| [ck-hub](https://github.com/contest-keeper/ck-hub) | Server and dashboard for organizers | Rust |
| [ck-protocol](https://github.com/contest-keeper/ck-protocol) | Shared code: settings format, events, signing | Rust |
| [ck-infra](https://github.com/contest-keeper/ck-infra) | Deployment to Azure: Terraform and deploy workflows | Terraform |
| [ck-website](https://github.com/contest-keeper/ck-website) | Website and download page | Svelte |

## Where it stands

Work in progress. Today a stick reports heartbeats and the contestant's Codeforces and vJudge sign-ins and
submissions. The Hub shows every stick, follows Codeforces and vJudge contests, matches their submissions to
the stick events, and lets organizers send sticks messages and commands.

Known limits: nothing has been tested end to end on real contest hardware, Kilonova is not watched, there is
no production Hub yet, and the Keeper Forge installer is not code-signed yet.

Limits of what it can show: whoever holds a stick can forge its reports, a contestant who never logs in on the stick is
not compared, and a submission from another device is only noticed when the judge lists it. A missing warning does not
mean there was no cheating.

Sticks record the screen and open the HTTPS traffic to the allowed sites. Read
[what a stick records and sends](https://github.com/contest-keeper/ck-os/blob/develop/README.md#security-and-privacy) before using
them with contestants.

## Get started

- Organizers: deploy the Hub with [ck-infra](https://github.com/contest-keeper/ck-infra), then install
  [Keeper Forge](https://github.com/contest-keeper/ck-forge/releases/latest).
- Contributors: read the [contribution guide](https://github.com/contest-keeper/.github/blob/main/CONTRIBUTING.md)
  and the [code conventions](https://github.com/contest-keeper/.github/tree/main/conventions).
- Vulnerabilities: use the [security policy](https://github.com/contest-keeper/.github/blob/main/SECURITY.md).
- Contact for privacy, security, legal matters and abuse: [support@contestkeeper.com](mailto:support@contestkeeper.com).

All repositories are licensed under Apache 2.0.
