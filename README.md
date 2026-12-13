# Artifact Relay

> [!WARNING]
> **Archived on December 13, 2026.** This project is no longer maintained.
> No further updates, security fixes, or support are planned.
> The source code and existing releases remain available. Forks are welcome.
>
> The documentation below is preserved for reference. Descriptions of the managed beta,
> pricing, and support reflect the project at the time of release. They do not indicate current availability.

Artifact Relay is a small, self-hosted, single-user service for publishing Markdown or
standalone HTML as mobile-friendly web pages. A bearer-authenticated API publishes immutable
artifacts; viewers log in with one password. Optional, revocable share links can grant access
to one artifact without exposing the private library.

**Website:** <https://artifact-relay.lok-labs.com/>

[Install for Hermes Desktop](hermes://plugin/install?repo=eloktev/hermes-artifact-relay&enable=1) · [Try the managed beta](https://relay.lok-labs.com/) · [Star Artifact Relay on GitHub](https://github.com/eloktev/artifact-relay)

[![A real local Artifact Relay run: an API publish succeeds, then the private viewer renders the Markdown artifact](site/assets/publish-private-view.webp)](https://artifact-relay.lok-labs.com/self-host/)

**Publish → private view — captured from a local v1.2.0 run** with synthetic content; no production
data or credentials appear in the image. Follow the [first-artifact guide](https://artifact-relay.lok-labs.com/self-host/)
to reproduce the same flow.

## Managed beta

**Don’t deploy Artifact Relay. Ask your agent to connect it.** The recommended path gives you a
private Artifact Relay hosted and maintained by Lok Labs, while keeping the publish credential local
to Hermes:

```sh
hermes plugins install eloktev/hermes-artifact-relay
hermes artifact-relay setup
```

[Connect with Hermes](https://relay.lok-labs.com/) to start device authorization. Hermes stores the
credential outside chat and model output, verifies the endpoint, and publishes a test artifact.

Using Hermes Desktop? [Install the plugin in one click](hermes://plugin/install?repo=eloktev/hermes-artifact-relay&enable=1),
then run `hermes artifact-relay setup`. Hermes always shows a confirmation dialog before installing.

**Managed beta — free during beta. Planned price: $24/year. Limited availability.** Early customer
instances use separate containers, volumes, hostnames, and credentials. Self-hosting remains fully
supported below.

- Markdown is sanitized; standalone HTML runs in a sandboxed, capability-scoped iframe.
- Artifact IDs are opaque, payloads and login attempts are bounded, and logs redact secrets.
- SQLite metadata and artifact bytes live in one persistent Docker volume.
- Mermaid, syntax highlighting, and DejaVu fonts are bundled; pages make no CDN requests.

## Localhost quick start

Requirements: Docker Engine with Compose v2, OpenSSL, and a POSIX shell.

```sh
docker build -t artifact-relay:1.3.0 .
./scripts/bootstrap.sh
docker compose up -d
docker compose ps
curl -fsS http://localhost:8000/api/health
./scripts/publish-example.sh
```

Open <http://localhost:8000>. The bootstrap script prompts for the viewer password without
echoing it, hashes it inside the application image, generates independent random API and session
secrets, and creates `.env` with mode `0600`. It refuses to overwrite an existing file. The final
command publishes the bundled agent report and prints only its private artifact URL.

The default Compose deployment is intentionally local-only:

- port 8000 binds to `127.0.0.1`;
- `BASE_URL=http://localhost:8000`;
- `COOKIE_SECURE=false` because local HTTP cannot set Secure cookies;
- `SHARE_LINKS_ENABLED=false`;
- data persists in the named volume `artifact-data`.

The default Compose deployment keeps building the checkout and gives it the readable local tag
`artifact-relay:1.3.0`. This source-build path remains the default.

Release tags publish multi-architecture images to GHCR only from strict `vX.Y.Z` tags that match
the version in `pyproject.toml`. For release `v1.3.0`, inspect
`ghcr.io/eloktev/artifact-relay:v1.3.0` and resolve its manifest-list digest before deployment:

```sh
docker buildx imagetools inspect ghcr.io/eloktev/artifact-relay:vX.Y.Z --format '{{json .Manifest.Digest}}'
export ARTIFACT_RELAY_DIGEST='<the 64 hexadecimal characters after sha256:>'
./scripts/bootstrap.sh
docker compose -f docker-compose.yml -f deploy/compose.ghcr.yml up -d
```

The GHCR override constructs only
`ghcr.io/eloktev/artifact-relay@sha256:${ARTIFACT_RELAY_DIGEST}`. It cannot consume a mutable
tag, disables the source build, and pulls only when that exact digest is absent locally. Never copy
a platform-specific child digest from the image index; use the manifest-list digest printed by the
preflight command. Keep using the localhost quick start above to build from source.

### Managed tenant deployment

The control plane exports a root/operator-only tenant env file. Validate the exact digest and that
file before rendering, then use all three overrides. The `--env-file` option supplies Compose
interpolation while `ARTIFACT_RELAY_TENANT_ENV` makes the same exported file the container's
runtime env file:

```sh
export ARTIFACT_RELAY_DIGEST='<64 lowercase hexadecimal characters>'
python deploy/validate_managed_deployment.py "$ARTIFACT_RELAY_DIGEST" /secure/tenant.env
ARTIFACT_RELAY_TENANT_ENV=/secure/tenant.env docker compose --env-file /secure/tenant.env -f docker-compose.yml -f deploy/compose.ghcr.yml -f deploy/compose.managed.yml config
ARTIFACT_RELAY_TENANT_ENV=/secure/tenant.env docker compose --env-file /secure/tenant.env -f docker-compose.yml -f deploy/compose.ghcr.yml -f deploy/compose.managed.yml up -d --wait --wait-timeout 120 app
```

The managed override requires the exported HTTPS `BASE_URL`, forces secure cookies, disables
share links, binds the application only to loopback, and persists `/data` in `artifact-data`.

## VPS deployment

For an Internet-facing host, use HTTPS and keep the application port on loopback behind Caddy.
The generic Compose override enables secure cookies and scoped sharing:

```sh
docker compose -f docker-compose.yml -f deploy/compose.vps.yml config
docker compose -f docker-compose.yml -f deploy/compose.vps.yml up -d
```

Replace `artifacts.example.com` in both the override and Caddy example first. Complete setup,
proxy-trust guidance, DNS, and verification are in [docs/VPS.md](docs/VPS.md).

## Configuration

Secrets belong only in `.env`; use `scripts/bootstrap.sh` rather than editing placeholder secrets.
At startup the application rejects the documented placeholder token and signing key, malformed or
non-Argon2id password hashes, and sharing enabled on a non-HTTPS `BASE_URL`.

| Variable | Local value / default | Purpose |
| --- | --- | --- |
| `ARTIFACT_API_TOKEN` | generated | Bearer credential for publish/read/delete API calls. |
| `VIEW_PASSWORD_HASH` | generated Argon2id hash | Viewer password verifier; never store plaintext. |
| `SESSION_SECRET_KEY` | generated | Signs viewer and capability cookies/tokens. |
| `BASE_URL` | `http://localhost:8000` | Exact public origin, without trailing slash. |
| `DATA_DIR` | `/data` | SQLite database and artifact files. |
| `COOKIE_SECURE` | `false` locally | Must be `true` behind HTTPS. |
| `SHARE_LINKS_ENABLED` | `false` locally | Enables scoped sharing only on an HTTPS origin. When false, the share UI is absent and all `/s/*` plus share-management routes return `404`, including previously created links. |
| `FORWARDED_ALLOW_IPS` | `127.0.0.1` | Proxy peers uvicorn may trust; never use `*` on an exposed port. |
| `DEFAULT_TTL_DAYS` / `MAX_TTL_DAYS` | `30` / `3650` | Default and maximum artifact retention. |
| `MAX_CONTENT_BYTES` | `5242880` | Source body limit. |
| `MAX_ASSETS` / `MAX_ASSET_BYTES` | `20` / `20971520` | Attachment count and aggregate byte limit. |
| `LOGIN_MAX_ATTEMPTS` / `LOGIN_WINDOW_SECONDS` | `10` / `900` | Login throttle. |
| `LOGIN_MAX_CONCURRENT_VERIFICATIONS` | `4` | Process-wide Argon2 memory-admission bound. |

See [.env.example](.env.example) for the complete non-secret configuration template.

## API

Interactive documentation is at `/api/docs`; OpenAPI JSON is at `/api/openapi.json`.

The canonical first publish is included in the localhost quick start. For publishing arbitrary
Markdown or standalone HTML, use the hardened shell helper described below instead of assembling
a bearer-authenticated `curl` request by hand.

Important routes:

| Route | Authentication | Purpose |
| --- | --- | --- |
| `POST /api/artifacts` | bearer token | Publish source and optional assets. |
| `GET /api/artifacts/{id}` | bearer token | Read metadata and original source. |
| `DELETE /api/artifacts/{id}` | bearer token | Permanently delete an artifact. |
| `GET /api/health` | none | Health probe with no secret data. |
| `GET /` and `GET /a/{id}` | viewer session | Library and rendered artifact. |
| `POST /a/{id}/shares` | viewer session | Create a scoped share when enabled. |

The bearer token and viewer password are separate trust boundaries. Share links are narrower:
they grant access only to one rendered artifact and its assets, can expire, and can be revoked.
Treat share URLs as credentials.

## Generic agent and shell integration

[`scripts/publish-example.sh`](scripts/publish-example.sh) is the bounded first-artifact path: it
loads only the bootstrap-generated repository `.env` inside a subshell, publishes the bundled
report, and prints its URL. Use [`scripts/publish-file.sh`](scripts/publish-file.sh) from Claude
Code, Codex, OpenCode, or any shell-capable agent for an arbitrary existing Markdown or standalone
HTML file. It reads `ARTIFACT_RELAY_API_TOKEN` only from the environment; the token is not placed
in the `curl` command arguments. See
[Publish from any shell-capable agent](docs/GENERIC_AGENT_PUBLISHING.md) for secure setup, options,
and the exact request scope.

### Publish a CI report with GitHub Actions

The repository also ships a composite action for publishing a generated Markdown or standalone HTML
report without copying the publisher token into workflow arguments. Store the token as the repository
secret `ARTIFACT_RELAY_API_TOKEN`, then use the versioned release tag:

```yaml
- name: Publish release report
  id: relay
  uses: eloktev/artifact-relay@v1.3.0
  env:
    ARTIFACT_RELAY_API_TOKEN: ${{ secrets.ARTIFACT_RELAY_API_TOKEN }}
  with:
    relay-url: https://artifacts.example.com
    artifact-path: build/release-report.md
    title: Release report
    summary: Build and deployment checks
    expires-in-days: 30
```

The action exposes only the validated `artifact-url` output. Treat that private viewer URL as sensitive
workflow output, and do not publish it to public logs when the relay requires viewer authentication.
For a copyable end-to-end example that generates a standalone report, publishes it even when tests
fail, and then preserves pytest's exit status, use the
[pytest-html workflow example](examples/github-actions/pytest-html.yml). Adapt its dependency-install
step to your project, and do not expose the publisher secret to untrusted pull-request code. See the
[generic publishing guide](docs/GENERIC_AGENT_PUBLISHING.md#publish-from-github-actions)
for runner requirements and trust-boundary details.

## Hermes Agent integration

Install the optional portable plugin from its separate repository:

```sh
hermes plugins install eloktev/hermes-artifact-relay --no-enable
hermes config set plugins.entries.artifact-relay.settings.base_url http://localhost:8000
```

Provide `ARTIFACT_RELAY_API_TOKEN` through the secret environment used to launch Hermes,
then enable the plugin and start a new Hermes session:

```sh
export ARTIFACT_RELAY_API_TOKEN='<token generated in .env>'
hermes plugins enable artifact-relay
```

Do not copy the token into `config.yaml`, chat, or an artifact. For a VPS, configure the HTTPS
publisher origin instead. The plugin registers `artifact_publish` and `artifact_read` plus a
bundled skill that automatically turns long results into concise private links. See the
[plugin repository](https://github.com/eloktev/hermes-artifact-relay) for cross-platform
secret setup and immutable installation options.

## Operations

- [Backup and restore](docs/BACKUP_RESTORE.md) — executable scripts, consistency, and verification.
- [Upgrade and rollback](docs/UPGRADE_ROLLBACK.md) — image digests, pinned source revisions, and data rollback.
- [Security policy](SECURITY.md) — private vulnerability reporting and deployment controls.
- [Contributing](CONTRIBUTING.md) — tests and quality gates.

## Development

Requires Python 3.12 and [uv](https://docs.astral.sh/uv/).

```sh
uv sync --frozen --extra dev
uv run ruff check .
uv run ruff format --check .
uv run mypy
uv run pytest

docker build -t artifact-relay:local .
./scripts/smoke.sh artifact-relay:local 18080
```

`DEVELOPMENT.md` records the project's test-driven implementation history. Vendored component
provenance and licenses are documented in `THIRD_PARTY_NOTICES.md`.

## License

Artifact Relay is licensed under the [MIT License](LICENSE).
