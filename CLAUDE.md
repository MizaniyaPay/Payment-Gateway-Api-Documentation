# Mizaniya Pay — Payment Gateway API Documentation

The public developer documentation for the Mizaniya Pay Payment Gateway API: how merchants register
CIB / Edahabia card payments in DZD, send customers to the hosted checkout, receive webhooks, test,
and read error codes. It is a Mintlify site (`docs.json` declares the `mintlify.com/docs.json` schema).

Team rules come from the `mizaniya` plugins enabled in `.claude/settings.json` (install steps are in
the `MizaniyaPay/Claude-Config` README). Follow the `team-rules` skill for every change — this repo is
MDX content plus JSON config, so its TypeScript/TypeORM items do not apply. Use
`/mizaniya-core:pr-describe` to write PR descriptions.

## Stack
- Mintlify (`theme: "mint"`), pages in `.mdx` with YAML frontmatter, site config in `docs.json`.
- No `package.json`, build scripts or OpenAPI file in the repo.

## Commands
```bash
npx mint dev            # local preview (Mintlify CLI, not a repo dependency)
npx mint broken-links   # check internal links
```

## Environment & deploys
No environment variables and no `.github/workflows` in this repo.

## Repo notes
- Navigation is explicit: a new page must be added to `navigation.tabs[].groups[].pages` in
  `docs.json` (paths without the `.mdx` extension), or it will not appear in the site.
- Tabs: Documentation (getting started, core concepts, webhooks, testing), API Reference, Errors.
- API reference pages are hand-written MDX whose frontmatter `api: "<METHOD> <path>"` drives the
  playground against the server set in `docs.json` → `api.mdx.server`; keep paths under `/api/v1`.
- Keep pages consistent with the Payment Gateway backend's real behaviour (fields, statuses, error
  codes, webhook signature) — this site is what merchants integrate against.
