# Directus Engineering

Directus on an existing SQL database: collections, policies, Flows, and extensions.

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
![Format](https://img.shields.io/badge/format-SKILL.md-blue)
![Language](https://img.shields.io/badge/language-English%20%2F%20فارسی-blue)
![Updated](https://img.shields.io/badge/updated-December%202026-purple)
![Pack](https://img.shields.io/badge/pack-product--cms--skills-orange)

> **در یک نگاه:** دایرکتوس: مدل داده، نقش و پالیسی، Flows، افزونه و امنیت نقش عمومی.

## Why this exists

Directus is a data-first backend and admin app: it wraps an existing SQL database, exposes REST/GraphQL, and gives non-technical teams a Data Studio to manage content and operations. It is not a classic page-building CMS; it is a strong choice when the database already exists, when you need granular permissions, or when you want a headless backend without writing CRUD.

## When to use it

- Putting an admin UI/API in front of an existing SQL database.
- Modeling collections, fields, relations, and translations.
- Designing roles, policies, and field-level permissions.
- Building Flows (automation) or extensions.
- REST/GraphQL/real-time integrations.
- Auditing security (especially the public role), performance, or deployment.
- Choosing between Directus, Payload, Strapi, and a custom admin.

## What it covers

- Non-negotiables
- Stack baseline
- Build workflow
- Content/data modeling
- Security
- Performance
- Deployment and operations
- Licensing and productization
- Common pitfalls

## How an agent uses it

This is an operating procedure, not a checklist dump. Given a real project, the agent will:

1. Ask the intake questions it cannot infer from the repository.
2. Propose architecture and a file tree before writing files.
3. Build in slices, with lint and tests after each slice.
4. Finish against the definition of done below and report what is still open.

## Definition of done

- [ ] Public role reviewed; every permission scoped by item/field.
- [ ] System collections admin-only; users/roles/policies/permissions audited.
- [ ] Admin 2FA enforced; admin list reviewed; IP allowlists where appropriate.
- [ ] Flows reviewed; webhook triggers authenticated; Run Script audited.
- [ ] Extensions vetted and deployed via code, `MARKETPLACE_TRUST=sandbox`.
- [ ] Upload limits/MIME allowlist; public files folder-scoped.
- [ ] SSRF deny list, CSP, CORS, rate limits, secure cookies.
- [ ] Schema snapshot/apply in CI; migrations tested; backups restore-tested.
- [ ] Indexes/query shape/caching tuned; p95 latency measured.
- [ ] Persian/RTL admin and content verified.
- [ ] BSL compliance confirmed; handoff docs complete.

## Install

```bash
# Shared agent skills directory
git clone https://github.com/navidamirnejat-design/directus-engineering.git ~/.agents/skills/directus-engineering

# Claude Code
git clone https://github.com/navidamirnejat-design/directus-engineering.git ~/.claude/skills/directus-engineering
```

Start a new session so the skill is discovered. To update later:

```bash
git -C ~/.agents/skills/directus-engineering pull
```

## Use it

Ask naturally — the skill description contains Persian and English triggers:

- دایرکتوس را روی دیتابیس موجود راه‌اندازی کن
- نقش‌ها و پالیسی‌های Directus را برای این پروژه طراحی کن
- یک Flow برای انتشار محتوا در دایرکتوس بساز

Or name it explicitly: *"Use the `directus-engineering` skill on this project."*

## Files

| File | Purpose |
|---|---|
| `SKILL.md` | The skill itself — this is what the agent loads |
| `CHANGELOG.md` | Version history and behavior changes |
| `LICENSE` | MIT |

## Related skills

- [`payload-cms-engineering`](https://github.com/navidamirnejat-design/payload-cms-engineering) — Payload CMS Engineering
- [`custom-cms-typescript`](https://github.com/navidamirnejat-design/custom-cms-typescript) — Custom CMS — TypeScript / Node
- [`cms-engineering`](https://github.com/navidamirnejat-design/cms-engineering) — CMS Engineering

Part of the [`product-cms-skills`](https://github.com/navidamirnejat-design/product-cms-skills) pack.

## License

MIT © 2026 [Navid Amirnejat](https://github.com/navidamirnejat-design)
