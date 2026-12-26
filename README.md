# link-in-bio-service

One page for every profile: a link-in-bio page rendered on the server from a small JSON document, accessible (WCAG 2.2
AAA contrast), private by default (no cookies, no trackers, no redirector), and readable by other software through open
formats.

- **Pages work without JavaScript.** Groups are native `<details>`; the only script adds a colour-mode control and copy
  buttons.
- **A constrained theme.** Colour mode, season, accent, button style, corner radius, density, layout and a system font
  stack. Every combination is checked for 7:1 text contrast in every mode the page can show; one that fails is refused with
  a message that names the fix (`link-in-bio theme-table` prints the whole table).
- **Open formats.** [Profile Links](spec/profile-links-v1.md) (an RFC 9264 link set), microformats h-card with `rel="me"`,
  schema.org `ProfilePage`, WebFinger and a read-only ActivityPub actor, Nostr NIP-05 and the AT Protocol handle file.
- **One binary.** `serve --mode static` serves one page from files; `serve --mode local` is the editor's loopback backend;
  `check` validates a page document; `render` writes the page to a directory.
- **A hosted service in the same binary.** `serve --mode pages|app|admin`, `worker` and `migrate` run pages for many
  accounts on PostgreSQL. Accounts sign in with passkeys or a Sui wallet; invite codes come only from the operator; paid
  periods go through pluggable payment providers; links are screened. Every switch defaults to closed:
  [docs/HOSTED.md](docs/HOSTED.md).

## Quick start

```bash
cargo run -p link-in-bio -- check examples/manifest.json --owner operator
cargo run -p link-in-bio -- serve --mode static --config examples/site.json --manifest examples/manifest.json --listen 127.0.0.1:4298
# open http://127.0.0.1:4298/
```

Container: `quay.io/meddleware/link-in-bio-service` (also on Docker Hub), multi-arch, signed with cosign (keyless,
this repository's `docker-publish.yml` on a `v*` tag) and shipped with SBOMs and build provenance:

```bash
cosign verify --certificate-identity-regexp '^https://github.com/meddleware-hq/link-in-bio-service/\.github/workflows/docker-publish\.yml@refs/tags/v' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com quay.io/meddleware/link-in-bio-service@<digest>
docker run --rm --read-only -p 127.0.0.1:8080:8080 -v "$PWD/examples:/config:ro" \
  -e SITE_CONFIG=/config/site.json -e MANIFEST=/config/manifest.json quay.io/meddleware/link-in-bio-service:<version> serve --mode static
```

The static page takes each setting as a variable or a flag:

| Variable | Flag | What it is |
| --- | --- | --- |
| `SITE_CONFIG` | `--config` | the site configuration (JSON); required |
| `MANIFEST` | `--manifest` | the page document; required |
| `ASSETS_DIR` | `--assets` | the directory of the page's picture; by default the manifest's own |
| `ACTOR_PUBLIC_KEY` | `--actor-key` | a public key (PEM) to publish for fediverse servers that expect one; none by default |
| `LISTEN_ADDR` | `--listen` | the address to listen on; `0.0.0.0:8080` by default (the hosted roles use it too) |

## Run, upgrade and back up the hosted service

- **Run.** One image, five processes (the table in [docs/HOSTED.md](docs/HOSTED.md#process-roles)): `migrate` once, then `serve --mode pages`, `app` and `admin`, and one `worker`. Each takes the database role named there, so a process that serves the public never holds write rights. Every setting is an environment variable; the list, with what each switch does when it is unset, is in [docs/HOSTED.md](docs/HOSTED.md#configuration). The page is a separate image (`link-in-bio-ui`).
- **Upgrade.** Roll in this order: run `link-in-bio migrate` from the new image (it applies the schema and exits; it is the only process with the owner role), then start the new `app`, `admin` and `pages` processes, then the `worker`. Only one worker holds the advisory lock at a time, so a second one idles until the first stops. The images are signed; verify the digest before you pin it (the `cosign verify` command above).
- **Back up.** Everything the service keeps is in PostgreSQL (the table under [Data](docs/HOSTED.md#data); pictures are rows in `lib.assets`, not files), so a backup is a backup of that database: `pg_dump` the service's database (the one `DATABASE_URL` names), copy it somewhere that is not the same disk, and test the restore into an empty database. The platform's own schedule is the workspace's `postgres-backup` job (daily dump, optional encrypted offsite copy) and its restore drill; a self-hoster needs the same two things, a copy off the machine and a restore that has been run.
- **Restore.** Restore the dump into an empty database, run `link-in-bio migrate` (the migrations are tracked, so it applies only what is missing), and start the processes. A single account's page can also be put back from its own export (`GET /api/v1/me/export`, then `PUT /api/v1/page`).

## The page document

```json
{
  "schema": 1,
  "identity": { "displayName": "Ada Example", "handle": "ada", "bio": "One line about you.", "avatar": "me.jpg" },
  "items": [
    { "id": "gh", "title": "GitHub", "url": "https://github.com/example", "identity": true },
    { "kind": "group", "id": "work", "title": "Work", "items": [ { "id": "docs", "title": "Docs", "url": "https://docs.example.org/" } ] }
  ],
  "theme": { "colorMode": "system", "accent": "season", "buttons": "outline" }
}
```

Links are `https:` or `mailto:` only; `identity: true` marks your own profiles (`rel="me"`). Limits:
`link-in-bio schema`. The site configuration (host, footer, contact for `security.txt`) is `examples/site.json`; its `footer.operator` (who runs the site: name, registration, office, contact and abuse addresses, or `"notice"` for the platform's own) puts the trading disclosure on the operator's page.

## Development

```bash
bash scripts/test-postgres.sh start && . "${TMPDIR:-/tmp}/link-in-bio-test-pg/env.sh"   # a throwaway PostgreSQL 18 with TLS (DOCKER=podman works)
cargo fmt --check && cargo clippy --workspace --all-targets --locked -- -D warnings      # a missing doc comment on any item fails the build
cargo test --workspace --locked                                                          # the database tests skip without TEST_DATABASE_URL; CI forbids a skip
bash scripts/test-postgres.sh stop
cd page && npm ci && npm run check:vendored && npm run lint:css && npm run test:e2e      # the page: vendored files, styles, browsers
```

How to propose a change: [CONTRIBUTING.md](CONTRIBUTING.md). The project's invariants and layout: [CLAUDE.md](CLAUDE.md). Licence: [0BSD](LICENSE).
