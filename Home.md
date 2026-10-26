# Hackasandbox documentation

Find a hackathon, explore attributed repositories and build in a participant workbench.

## Architecture

- **GitHub Pages**: public static discovery portal, eight browser-local utilities, repository showcase and machine-readable catalog. No backend execution or user data.
- **Full-stack app**: React/Vinext, Workers/D1, authenticated projects, ten feed readers and BYOK text routing. Separate deployment and authentication.
- **Self-hosted kit**: Python/SQLite local accounts and bounded rootless Docker check/test/build/serve recipes on an operator-controlled host.

## Quickstart

Requires Node 24. Clone this repository, then run:

```sh
node --test tests/portal.test.mjs
node scripts/build-pages.mjs
python3 -m http.server 8000 --directory _site
```

For the full-stack application run `npm run install:ci` then `npm run dev`; configure your own hosting identity and database. See [self-hosted instructions](https://github.com/CodesbyFebin/HackAsandboX/tree/main/hacksandbox) for the participant runner. Never reuse the original private Site identity for a fork.

## Feeds and repositories

Ten attributed RSS sources are configured in `lib/feed-sources.ts`. The authenticated workspace refreshes every six hours and retains previous data when a source fails. Public Pages generation filters expired explicit deadlines but does not export private user data. Confirm current eligibility and prizes with organizers.

Repository cards show existing verified forks and upstream star snapshots checked 26 October 2026. GitHub Trending placement was not measured. Upstream code is not automatically executed or security-qualified. Original licenses remain attached.

## Security and release gates

Never commit keys or user data. Pages cannot host Python, Workers/D1, inference proxies or Docker execution. Hosted and local accounts remain separate.

Pending: live Docker hostile-workload and recovery qualification; external inference tests; operational monitoring and backup/restore; independent security review. Modal/GPU training, RL and ZK proving are not connected. No 100/100 production score or ranking guarantee is claimed.

Read [SECURITY.md](https://github.com/CodesbyFebin/HackAsandboX/blob/main/SECURITY.md), [CONTRIBUTING.md](https://github.com/CodesbyFebin/HackAsandboX/blob/main/CONTRIBUTING.md) and [extended documentation](https://github.com/CodesbyFebin/HackAsandboX/blob/main/docs/wiki/Home.md).

## Search and machine readability

The portal generates semantic HTML, unique metadata, canonicals, sitemap, robots policy, JSON-LD matching visible content, a JSON catalog and llms.txt navigation. These aid discovery without guaranteeing indexing or AI citations. No fake engagement, link schemes or doorway pages.