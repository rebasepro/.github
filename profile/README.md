<p align="center">
<a href="https://rebase.pro">
  <img src="https://rebase.pro/img/logo_small.png" width="140px" alt="Rebase" />
</a>
</p>

<p align="center">
  Point Rebase at a database you own and get REST, a typed SDK, auth, storage,
  realtime, functions, cron and backups — with access control enforced by Postgres
  itself. Then add a schema-driven admin panel, or don't.
</p>

<p align="center">
  <a href="https://rebase.pro"><strong>rebase.pro</strong></a> •
  <a href="https://rebase.pro/docs">Docs</a> •
  <a href="https://demo.rebase.pro">Live demo</a> •
  <a href="https://github.com/rebasepro/rebase">Source</a> •
  <a href="https://discord.gg/fxy7xsQm3m">Discord</a>
</p>

<p align="center">
  <a href="https://github.com/rebasepro/rebase/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/rebasepro/rebase/ci.yml?branch=main&style=flat-square&label=CI" alt="CI" /></a>
  <a href="https://www.npmjs.com/package/@rebasepro/app"><img src="https://img.shields.io/npm/v/@rebasepro/app.svg?style=flat-square&color=orange" alt="npm version" /></a>
  <a href="https://opensource.org/licenses/MIT"><img src="https://img.shields.io/badge/license-MIT-purple.svg?style=flat-square" alt="MIT" /></a>
  <a href="https://discord.gg/fxy7xsQm3m"><img src="https://img.shields.io/discord/1013768502458470442?style=flat-square&logo=discord&logoColor=white&label=Discord" alt="Discord" /></a>
</p>

---

### What we build

A collection definition compiles to a Drizzle schema, REST routes, an OpenAPI spec,
typed SDK accessors and Postgres row-level security policies — and, if you want one,
a full admin panel over the same public API. There is no second data model.

- **Security lives in the database.** RLS, fail-closed by default, generated from the
  same definition. Tables without row-level security are not served.
- **No vendor lock-in.** Self-host anywhere, on a database you own. Or run it on
  [Rebase Cloud](https://app.rebase.pro) and move back out whenever you like.
- **Agent-native.** A built-in MCP server, scoped API keys, and installable agent
  skills — agents are a first-class caller under the same authorization as humans.

### Adopt only what you want

| Mode | You get | Comparable to |
| --- | --- | --- |
| **BaaS** | REST + auth + storage + realtime + backups over your database. No config files, no UI, no React in the dependency tree. | Supabase |
| **CMS** | BaaS + a schema-driven admin panel built from your collection definitions. | Payload, Directus |
| **Full** | CMS + Studio — SQL editor, schema visualizer, RLS editor, logs, API explorer. | Supabase + Payload |

### Try it in a minute

```bash
pnpm dlx @rebasepro/cli init my-project
```

Already have a Postgres database? Point Rebase at it and it will infer your
collections from the existing schema. Want the API only?
`rebase init my-api --headless`.

### Repositories

| Repo | What it is |
| --- | --- |
| [**rebase**](https://github.com/rebasepro/rebase) | The monorepo — server, admin panel, Studio, CLI, client SDK, UI library. MIT. |
| [**.github**](https://github.com/rebasepro/.github) | This profile and the shared community health files. |

### Say hello

Questions, bugs and feature requests are welcome — open an
[issue](https://github.com/rebasepro/rebase/issues) or join us on
[Discord](https://discord.gg/fxy7xsQm3m).

<p align="center">
  <sub>Built in Spain 🇪🇸 · MIT licensed · <a href="https://rebase.pro">rebase.pro</a></sub>
</p>
