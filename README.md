<div align=center><a href="https://apps.umbrel.com/app/openclaw"><img src="https://cdn.jsdelivr.net/gh/selfhst/icons@main/png/openclaw.png" alt="OpenClaw" height="60"></a></div>

# OpenClaw for umbrelOS

> A Docker image for running [OpenClaw](https://openclaw.ai) on umbrelOS.

⚠️ WARNING: Running this on systems other than umbrelOS is likely very insecure. This configuration is only secure when running behind the umbrelOS app proxy.

<a href="https://apps.umbrel.com/app/openclaw"><img src="https://apps.umbrel.com/badge-dark.svg" alt="badge-dark" height="60"></a>

## What is this?

This is a containerized version of OpenClaw with seamless onboarding on umbrelOS. It provides:

- A simple browser-based setup UI for configuring providers and API keys
- Headless browser setup and configured out of the box
- Sandboxing so OpenClaw runs in its own environment and cannot interfere with other Umbrel apps
- Automatic credential management for internal Gateway clients
- Homebrew pre-installed for OpenClaw to install additional tools configured in a way that will persist between app updates
- apt/apt-get disabled with a message telling openclaw to use brew instead
- Globally installed node modules persisted between app updates
- One-click Control UI access through Umbrel's authenticated proxy, with same-origin browser checks and automatic browser device enrollment
- Container-owned Gateway supervision and updates, with OpenClaw self-updates disabled

This creates a seamless one click install experience for OpenClaw on umbrelOS.

## Wrapper authentication

The Gateway listens on `127.0.0.1:18790`. The wrapper accepts app traffic on
`18789` after Umbrel authentication and identifies it to OpenClaw as the Umbrel
owner. It replaces incoming identity and forwarding headers and checks browser
Origin against the original Host and protocol before forwarding HTTP or WebSocket
requests. Umbrel's proxy must preserve Host and set `X-Forwarded-Proto` when
terminating TLS.

On upgrade, the wrapper removes the retired device-auth flags and shared Gateway
token, enables trusted-proxy browser authentication, and provisions a persistent
password for direct internal CLI/RPC clients. Device auto-approval grants ordinary
UI scopes. The verified Umbrel owner receives admin access at sign-in. OpenClaw
issues a personal credential bound to that profile and paired browser. Signed
reconnects can reuse it. For protected HTTP resources, the Control UI sends it
in `X-OpenClaw-Gateway-Authorization`. The wrapper forwards this header and the
Gateway's acceptance or rejection headers while stripping ordinary `Authorization`.
Keep the Gateway on loopback and the wrapper behind Umbrel authentication.

The wrapper rejects proxy requests from loopback because they cannot provide a
non-loopback proxy peer. Internal clients should use OpenClaw's CLI or the
internal Gateway port with its password.

## Tests

Run `npm ci` and `npm test` for config migration, environment, proxy-boundary,
and onboarding completion tests. The image-shipped plugin test also runs when
testing inside the wrapper image, where `/app/openclaw-context` is available.

For integration checks, start a disposable configured wrapper using the current
source, then run `OPENCLAW_TEST_URL=http://127.0.0.1:<port> npm run test:integration`.
These checks enroll a test browser device and verify dashboard/bootstrap access,
device-less and signed-device handshakes, protected HTTP resources, signed
reconnects, admin RPC access, stale credentials and cross-origin request rejection.
They do not call an AI provider.

### Migration compatibility lab

The optional historical lab records the migration expectations investigated for
`2026.10.5`. Run that investigation with Docker available:

```sh
OPENCLAW_MIGRATION_TARGET=2026.10.5 npm run test:migrations
```

The lab builds a separate image containing the candidate and pinned `2026.9.5`,
`2026.9.7`, and `2026.9.8` packages. It runs the real Doctor CLI with networking
disabled against disposable synthetic homes. It never mounts app data or uses
real credentials. The command prints the location of `matrix.json`, per-step
logs, and copies of failed fixtures. The image is retained for subsequent runs;
the test container is removed. Set `MIGRATION_CASES` to a comma-separated list
of case IDs from `test/migrations/matrix.cjs` to repeat a specific case.

Coverage includes legacy cron JSON, Voice Wake settings, retired configuration,
Workboard cards/boards/subscriptions/attachment bytes, conversation messages,
saved provider credentials, and workspace files. Tests also cover retained
legacy data beside a `2026.9.8` database, interruption after a cron import commits,
idempotent retries, and restoring a matching old runtime after a full snapshot
that includes committed SQLite WAL data. Verification reads persisted records
and checks database integrity; a successful Doctor exit alone is insufficient.

The Doctor matrix records expected refusals as well as working migration paths;
passing that matrix alone does not establish release readiness. Expectations can
differ between release lines; this lab is separate from the release qualification
below. Upstream's [extended-stable migration guidance](https://github.com/openclaw/openclaw/blob/v2026.9.34/docs/cli/doctor/state-migrations.md)
and [intermediate-release guidance](https://github.com/openclaw/openclaw/blob/v2026.9.34/docs/install/updating.md#upgrading-very-old-versions)
describe historical formats that need intermediate releases. Those recovery
routes are not implemented by the Umbrel wrapper.

### Upgrade support and release qualification

The release matrix covers the three newest versions in the public App Store
image inventory, plus a fresh installation. For the `2026.12.13` update, the
upgrade sources are `2026.12.2`, `2026.12.4` and `2026.12.7`. This assumes an installation
has completed normal upstream migrations on a recent release. A recent version number alone does not prove
that disabled plugins or imported data have current formats.

The wrapper uses the image's pinned OpenClaw CLI and upstream's Gateway startup
migrations. Its existing bounded startup repair uses that same version's Doctor.
It does not ship older Doctor runtimes, rewrite credential databases, or maintain
a separate snapshot/rollback engine. Upstream refusals remain failures; the
wrapper does not bypass them or delete retained data. Very old installations
and retained retired formats may need upstream's intermediate-release recovery
steps and are outside this automatic-upgrade qualification. Back up app data
before updating; changing the image back alone does not reverse database changes.

When upgrading to 2026.11.4, an existing scheduled task that uses a stored Claude
CLI account may report `Automation has no recorded inference account`. Select its
intended account once with `openclaw cron edit <job-id> --model <provider/model>@<profile-id>`.
New tasks record the account when created.

Run `npm run test:upgrades` with Docker available. It builds the production
image, prepares synthetic records with each digest-pinned published image's own
Node and Doctor, saves automation and Voice Wake settings through that source Gateway's RPC,
then starts the normal candidate wrapper on the same volume.
The checks cover conversation history, saved automation, Voice Wake, API-key and
inline OAuth profiles, workspace/settings preservation, SQLite integrity,
Gateway readiness, wrapper authentication and restart. A separate fresh volume
covers the setup page, upstream non-interactive onboarding, readiness and restart.
Persisted records are inspected with the Gateway stopped before and after the
restart; live readiness and authentication checks use HTTP and WebSocket APIs.
A pinned upstream Codex runtime is installed from npm in that volume before introducing
synthetic credentials, so OpenAI onboarding can run without external access.
A retired-config fixture checks that upstream refusal preserves its source data.
Neither the preparation nor verification runs custom production migration code.
Use `UPGRADE_CASES=fresh` or a comma-separated list of supported versions for a
focused investigation; subset reports do not count as complete qualification.

CI runs the complete suite on native amd64 and arm64. Image builds and dependency
installation require registry access; credential-bearing fixtures and Gateway
checks run on isolated Docker networks. They do not prove live provider replies, channel
delivery, interactive TUI onboarding or encrypted Matrix recovery. The historical
image inventory remains in `test/migrations/shipped-history.json` for reference,
not as a promise to support every old version indefinitely.

## License

MIT
