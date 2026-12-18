<p align="center">
  <img src="assets/banner-light.svg#gh-light-mode-only" alt="Escarp. Every documentable subject has a place." width="100%">
  <img src="assets/banner-dark.svg#gh-dark-mode-only" alt="Escarp. Every documentable subject has a place." width="100%">
</p>

Escarp is an independent, open-source encyclopedia built around
accessibility, creative freedom, transparency and the preservation of
knowledge.

Encyclopedias usually ask whether a subject is notable enough to be included.
Escarp asks whether it can be documented. A regional dish, a small software
project or a local band can have an article, as long as it is accurate,
supported by sources and respects privacy. Popularity, commercial success and
public recognition are not requirements.

> [!NOTE]
> Escarp is in early development. There are no releases and no public instance
> yet, and most of what is described here is still being built.

### What we are building

- **Escarp** (in development): the encyclopedia, with articles, an immutable
  revision history, accounts, a reader and a public API.
- **Escarp Studio** (in design): the article editor, with a simple mode for
  text and sources and a canvas mode for free, responsive layouts.
- **Escarp Console** (planned): the workspace for moderation and instance
  administration, built on server-defined roles, permissions and an audit log.
- **Developer platform** (planned): application registration, scoped bot
  credentials, OAuth2, webhooks and WebSocket events for bots, clients and
  integrations.

Articles are stored in an open, versioned document format that keeps content
separate from design. Authors can shape how an article looks, while its
structure, reading order and citations stay intact, and readers can always
switch to a plain reader view.

### Principles

- **Free software.** Licensed under AGPL-3.0, with encyclopedia content
  intended to be published under CC BY-SA 4.0.
- **Transparent.** Edits are published immediately and stay traceable in the
  revision history. Administrative changes are recorded in an audit log, and
  moderation will follow the same rule.
- **Private.** No advertising, no mandatory telemetry and no account required
  for reading.
- **Self-hostable.** A small installation runs on a single server and does not
  depend on services operated by the Escarp project.
- **Open to developers.** One documented API serves the Escarp web
  application and third-party clients alike.
- **European infrastructure.** Running Escarp on European infrastructure is a
  goal of the project; no public instance exists yet.

### Repositories

- [**escarp**](https://github.com/escarphq/escarp): the platform, with the
  API, the web application and the document model.
- [**.github**](https://github.com/escarphq/.github): this organization
  profile.

### Get involved

Escarp is developed in the open. Read the
[contributing guide](https://github.com/escarphq/escarp/blob/main/CONTRIBUTING.md)
to set up the project, ask questions or share ideas in
[Discussions](https://github.com/escarphq/escarp/discussions), and report
vulnerabilities privately as described in the
[security policy](https://github.com/escarphq/escarp/blob/main/SECURITY.md).
