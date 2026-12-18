# Worker image publication

`Publish tested blog images` builds the existing Astro Dockerfile and the Payload
`runner` target on a hosted Linux amd64 worker. It starts both images against a
disposable PostgreSQL database and checks the public posts API and frontend before
publishing those exact tested images, without rebuilding.

Use a full application commit SHA with the manual workflow. `publish=false` only
builds and tests; `publish=true` publishes:

- `ghcr.io/p4ul-m/deway-blog-astro:sha-<full commit>`
- `ghcr.io/p4ul-m/deway-blog-payload:sha-<full commit>`

The worker records the real GHCR visibility and verifies source-repository
metadata. Public images are accepted only for this already-public source
repository; private packages require a read-only credential during a separately
authorized installation. Record the verified registry digests in infrastructure. No `latest` tag is changed. The `initializer` target is used only to prepare the disposable CI database,
then stopped before testing the production runner. It is never published or
run against production: schema operations remain separately authorized.

No production `.env`, secrets, volumes or media are transferred to the worker.
The workflow never connects to or deploys Watson. The source parity audit of
17 December 2026 found production at `f51ffe20778496c874009f8f39d5698197c72072`,
identical to GitHub main, with only `compose.yaml` modified outside both build
contexts. This proves the source comparison, not byte-for-byte identity with
old locally built images or restoration of application data.
