<p align="center">
  <img src="https://github.com/sillcms.png" width="96" height="96" alt="Sill">
</p>

<h3 align="center">Sill: a self-hosted, open-source CMS</h3>

<p align="center">
  One Go binary and an Astro front end. Multilingual, built for agents, and fast without rebuilds.
</p>

---

In Sill, the Go binary is the public front door, with a built-in page cache. Every page carries cache tags, and a publish purges only the tags it touched, so nothing rebuilds and every other page stays cached.

- **No rebuilds on publish.** Tag-based purge, ETags and stale-if-error. Cached pages keep serving if the renderer is down. Prefer static files? Set `SITE_RENDER_MODE=static`.
- **A small attack surface.** The renderer and the admin API are private. The front door serves only GET and HEAD, and no plugin code runs between visitors and the database.
- **Languages in the core.** Language prefixes, hreflang, per-language sitemaps and RSS, and a view of which translations are out of date. No translation plugin.
- **Built for agents.** An MCP server for Claude Code, Codex and other clients, OAuth 2.1 sign-in for the admin API, and OpenAPI discovery.
- **Structured content.** Entry bodies are Portable Text, so the same content can feed a page, an email or another API.
- **Yours to host.** Free, MIT-licensed, and runs on any container host with PostgreSQL. There is no hosted service and no paid plan.

### Repositories

| Repository | What it is |
| --- | --- |
| [sill](https://github.com/sillcms/sill) | The CMS: Go API and front door, React admin app, Astro themes, CLI |
| [docs](https://github.com/sillcms/docs) | The documentation site |

### Get started

```sh
git clone https://github.com/sillcms/sill && cd sill
cp .env.example .env
docker compose --profile app up -d --build
```

See the [quick start](https://github.com/sillcms/sill#quick-start) for running it from source.

> [!NOTE]
> Sill is in early development. Breaking API changes follow the [versioning policy](https://github.com/sillcms/sill/blob/main/docs/api/versioning.md): they ship in a new API version, the old one stays available for at least six months, and the [upgrade notes](https://github.com/sillcms/sill/blob/main/docs/api/upgrading.md) cover each migration.

### Contributing

Issues and pull requests are welcome. Read [CONTRIBUTING.md](https://github.com/sillcms/sill/blob/main/CONTRIBUTING.md) and [AGENTS.md](https://github.com/sillcms/sill/blob/main/AGENTS.md) first. Both hold the rules for people and coding agents alike.
