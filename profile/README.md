<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner-light.svg" alt="Escarp. Every documentable subject has a place." width="100%">
  </picture>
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

| Project | Purpose | Status |
| --- | --- | --- |
| **Escarp** | The encyclopedia: articles with an immutable revision history, accounts, a reader and a public API. | In development |
| **Escarp Studio** | The article editor, with a simple mode for text and sources and a canvas mode for free, responsive layouts. | In design |
| **Escarp Console** | The workspace for moderation and instance administration, built on server-defined roles, permissions and an audit log. | Planned |
| **Developer platform** | Application registration, scoped bot credentials, OAuth2, webhooks and WebSocket events for bots, clients and integrations. | Planned |

Articles are stored in an open, versioned document format that keeps content
separate from design. Authors can shape how an article looks, while its
structure, reading order and citations stay intact, and readers can always
switch to a plain reader view.

### Principles

- **Free software.** Licensed under AGPL-3.0, with encyclopedia content
  intended to be published under CC BY-SA 4.0.
- **Transparent.** Edits are published immediately and stay traceable in the
  revision history. Moderation and administration are auditable.
- **Private.** No advertising, no mandatory telemetry and no account required
  for reading.
- **Self-hostable.** A small installation runs on a single server and does not
  depend on services operated by the Escarp project.
- **Open to developers.** One documented API serves the Escarp web
  application and third-party clients alike.
- **Independent.** Developed in Germany and intended to run on European
  infrastructure.

### Repositories

- [**escarp**](https://github.com/escarphq/escarp): the platform, with the
  API, the web application and the document model.
- [**.github**](https://github.com/escarphq/.github): this profile and shared
  community files.

### Get involved

Escarp is developed in the open. Read the
[contributing guide](https://github.com/escarphq/escarp/blob/main/CONTRIBUTING.md)
to set up the project, ask questions or share ideas in
[Discussions](https://github.com/escarphq/escarp/discussions), and report
vulnerabilities privately as described in the
[security policy](https://github.com/escarphq/escarp/blob/main/SECURITY.md).
