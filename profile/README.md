# Vericairn

Vericairn is a local-first creation and operations platform. It helps a person or an organization turn an
intention into an understood, authorized, produced, reviewed, delivered and maintained result, with its
decisions, sources, relationships and history intact.

Work in Vericairn lives in an estate: the continuing body of work behind a venture, held as append-only records of
its decisions, work, reviews, acceptances and releases. Vericairn renders the estate's current state from those
records and refuses a record that would make the estate invalid. Agents propose and produce; milestones and
releases are accepted by a person, from the recorded evidence.

Vericairn is built, released and maintained in its own estate, by one person working with coding agents.

Vericairn's official destinations are [vericairn.com](https://vericairn.com),
[vericairn.org](https://vericairn.org), this [GitHub organization](https://github.com/Vericairn) and the
[dotnet-vc](https://www.nuget.org/packages/dotnet-vc) and [Vericairn](https://www.nuget.org/packages/Vericairn)
packages on nuget.org. Other sites using the name are not Vericairn's.

## Editions

- **Community** is the free foundation, under the Apache License 2.0, commercial use included. Everything released
  so far is Community.
- **Standard** is planned to license the coordinated production features for one person, on the same core.
  Nothing is offered or sold under it yet.
- **Pro** is planned to license those features for teams and organizations, with coordination programs that
  operate goals across work orders. Its repository is public for review under the PolyForm Noncommercial
  License 1.0.0, and it never becomes open source. Commercial use needs a license, and none is offered yet.
  Nothing has been released from it.
- Every paid service is planned as software you can run yourself at the edition that sells it, and no access
  to an estate will require a Vericairn account; the
  [roadmap](https://github.com/Vericairn/vericairn/blob/main/ROADMAP.md#editions--planned-direction) lists the
  five no-lock-in rules.

## Repositories

- [vericairn](https://github.com/Vericairn/vericairn): the Community edition under Apache-2.0, with the record
  format, the runtime and its daemon, the command line, the SDK, Workbench and the
  [documentation sets](https://github.com/Vericairn/vericairn/blob/main/docs/releases/README.md) for releases from 0.2.0 on.
- [vericairn-pro](https://github.com/Vericairn/vericairn-pro): the repository for the planned Pro edition, published
  for review under the PolyForm Noncommercial License 1.0.0. It is not open source and takes no outside contributions.
- [.github](https://github.com/Vericairn/.github): this profile, and the default community files for every
  Vericairn repository that has none of its own.

## Get it

Vericairn is published on [GitHub Releases](https://github.com/Vericairn/vericairn/releases) as unsigned developer
builds. Nothing is code-signed or notarized yet, so verify every download against its checksum.

- The current published release is [0.9.6](https://github.com/Vericairn/vericairn/releases/tag/v0.9.6), published
  on December 13, 2026, a patch of 0.9.5: self-contained archives of the command line, of Workbench and of the
  self-run relay for Linux, macOS and Windows, on x64 and arm64, with `SHA256SUMS`, a software bill of materials,
  the third-party notices and its documentation set.
- Its [install guide](https://github.com/Vericairn/vericairn/blob/v0.9.6/docs/releases/0.9.6/install.md) covers
  Linux, macOS and Windows, checking a download, Workbench, the MCP server, NuGet installation and upgrading an
  estate.
- Its [documentation set](https://github.com/Vericairn/vericairn/blob/v0.9.6/docs/releases/0.9.6/README.md)
  describes the published release and its limits.

0.9.6 is a patch of 0.9.5 with three fixes found in Vericairn's own estate on 0.9.5 and in its CI. A checked push,
pull request opening, merge or observation, and the operator actions that carry them, check their deadline only at
safe points before an effect is dispatched, and a change that keeps reporting progress is never stopped; the first
presence prompt on a device names that device, and a push from a clone that lacks the remote's head of its target
is refused before anything is pushed. One command reads each pinned commit of a registered clone once, so an estate
check and the judgments of a record write fit their deadlines on a large estate, and an estate's bootstrap, once
refreshed, unpacks a release on Windows without `unzip`. Its
[release notes](https://github.com/Vericairn/vericairn/blob/v0.9.6/docs/releases/0.9.6/release-notes.md) have no
Security section. 0.9.5, before it, extended Remote and network MCP and checked what a worker can hold, read and
send before dispatch: Remote gained reviews of goal and run interventions and a way to reach the runtime through a
self-run relay, network MCP gained an opt-in HTTPS listener for OAuth clients, a checked push, pull request opening or
merge gained a stop for the operator's exact, signed review, and the archives moved to .NET SDK 10.0.405 and the
10.0.16 runtimes.
0.9.4 readied an estate for work that goes on between the commands a person runs: step timing, decision steps and
standing agents, each still taken one step per command, and its
[Security](https://github.com/Vericairn/vericairn/blob/v0.9.4/docs/releases/0.9.4/release-notes.md#security)
section describes three corrections to how Vericairn runs git, scans a checked push for secrets and starts
programs. 0.9.3 corrected what the estates running 0.9.2 reported: presence prompts announced and counted,
required merge queues and a command that names an estate's first authority. 0.9.2 let a goal run a declared flow,
routed one step per command, signed an estate's history with checkpoints, added an event journal, MCP over
Streamable HTTP and keyword search, and moved every distributable to the .NET 10.0.15 runtimes on .NET SDK
10.0.404. 0.9.1 let a worker run
prepare its workspace before the agent starts. 0.9.0 brought Remote, the phone companion for iOS and Android, as a
developer build; release lines, channels and cadence, the disclosure hold and blocked terms; requested progress
and a redacted support bundle; guides for running Vericairn with people only, with people and agents, and with
agents only, and for connecting LangGraph, CrewAI and AutoGen agents over MCP; and a public
[example estate](https://github.com/Vericairn/vericairn-example-estate) that shows the whole loop. 0.8.4 added document
templates, saved prompts and closing finished work in one signed action, and 0.8.0 added estate policies and recurring
duties, readable views, cancellable client operations and checked pull requests and merges.
The [documentation set](https://github.com/Vericairn/vericairn/blob/v0.9.6/docs/releases/0.9.6/README.md)
gives the published behavior and limits. The earlier 0.7.0 and 0.8.1 candidates were withdrawn before
publication.

All eight packages are available at 0.9.6 on nuget.org: `dotnet-vc`, `Vericairn`, `Vericairn.Daemon`,
`Vericairn.Mcp`, `Vericairn.Protocol`, `Vericairn.Records`, `Vericairn.Runtime` and `Vericairn.Sdk`.
With the .NET 10 SDK:

```sh
dotnet tool install --global dotnet-vc --version 0.9.6
dotnet vc version
```

In a .NET 10 project, `dotnet add package Vericairn --version 0.9.6` adds the SDK front door and its client,
protocol and record dependencies. The NuGet tool is framework-dependent and includes neither Workbench nor
the macOS Secure Enclave helper; use the archives for those components. From 0.9.2 the
[official MCP Registry](https://registry.modelcontextprotocol.io/) lists the MCP server as
`io.github.Vericairn/vericairn`, now at 0.9.6.

## Status

Released, in the Community edition:

- **The command line**, `vericairn`, for people and scripts. It includes `vericairn mcp serve`, a Model Context
  Protocol server through which coding agents work in an estate. The live worker observation below has a narrow scope.
- **The daemon**, which owns an estate's live state and serves it to clients on the same machine and, where the
  operator turns that on, to paired devices and network MCP clients.
- **The SDK**, the typed .NET client of the daemon's API.
- **Workbench**, the desktop application, a client of the daemon.

0.7.1 introduced hand-over and resume from retained records, observations of agent runs, personal communication
settings and delegation, measured context packages with pinned source retrieval, and explicit model, effort
and environment admission for each run. Workbench adds local communication settings and hand-over/resume
views. Context tokens remain unknown without a qualified local tokenizer. The local efficiency adapter is built in
0.9.0 and disabled by default; it runs only where the operator admits it on a machine.

Community retains goals and independent evaluations, roster routing and asks, progress reporting, coding-agent
launchers and local-network pairing. It dispatches one goal step per command. In the planned 0.10.x series,
Standard and Pro carry a run from step to step at the times its steps declare, stopping only where a person
holds the role, a reserved act has no grant, or attention is needed. Multi-machine resource scheduling for both
editions is on the backlog. Alongside stand-in tests, seven live runs qualified the Codex worker path carried by
0.7.3 for the tested configuration. The fifth ran at `max` effort, recorded usage and a signed attempt and result
through MCP, and made the permitted file change. The seventh, on macOS, committed the permitted change in its own workspace
repository, and its branch was audited and fetched into the registered clone for review. This does not qualify
other harness or platform combinations. 0.9.6's Codex baselines, unchanged from 0.9.0, are `0.159.0-alpha.12.1`,
`0.163.0-alpha.10.2` (the build the desktop app bundles, observed in one live run on macOS) and `0.163.0`; Claude
Code's is `2.1.296`.
Native runs require machine-local configuration and an admitted exact harness version; generic dispatch is refused.
A saved paired connection is opened from Workbench's opening screen, used through the SDK or, for an agent's or a
service's device, bridged to a local MCP client with `vericairn mcp serve --connection`. Workbench has no pairing
form; pair a computer through the command line.

Remote, the phone companion for iOS and Android, is a
[developer build](https://github.com/Vericairn/vericairn/blob/v0.9.6/docs/releases/0.9.6/remote.md):
it is built from source and it is not distributed through the App Store or Google Play. Developer builds were
exercised on an Android phone and an iPhone for 0.9.5, and 0.9.6 leaves Remote unchanged; Remote's qualification
on real phones is planned for 0.9.8.

In 0.9.6 the command line is qualified on linux-x64, osx-arm64 and win-x64, where the release's tests ran; its
linux-arm64, osx-x64 and win-arm64 builds are provided but have not been run. Workbench is not qualified on any
platform. The release's documentation set lists its known limitations.

## Security

Report a vulnerability privately, never in a public issue: on the affected repository's **Security** tab, choose
**Report a vulnerability**, or email vericairn@jasonfurr.com. No response time is promised. The
[0.9.6 security policy](https://github.com/Vericairn/vericairn/blob/v0.9.6/SECURITY.md) has the details.

## Help

Help is self-service. Start with the documentation set of the release you run: installation, the operator's
guide, the references and the known limitations. Bugs and feature requests go in the issues of the repository
concerned. Vericairn has no support commitment yet, so no response time is promised. Issues are welcome; outside
pull requests are not accepted yet (see [contributing](https://github.com/Vericairn/.github/blob/main/CONTRIBUTING.md)).

## Contact

vericairn@jasonfurr.com

## Sponsor

Vericairn is built by one person working with coding agents. If it is useful to you, you can
[sponsor Jason Furr on GitHub](https://github.com/sponsors/Jayson-Furr). Sponsorship supports the work and the AI usage
it takes; it includes no support, priority, features or license.
