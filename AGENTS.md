# Agent guidance

Follow the [shared engineering standards](https://github.com/hackelia-micrantha/.github/blob/main/docs/standards/README.md). Authorized internal agents also load the [private engineering bootstrap](https://github.com/hackelia-micrantha/.github-private/blob/main/AGENTS.md); do not copy private guidance into this public repository.

## Repository-specific requirements

- Follow [README.md](README.md), [architecture](docs/architecture.md), and [synthetic-data policy](docs/synthetic-data-policy.md). This public core owns deterministic, versioned contracts and algorithms, not private career orchestration or provider integrations.
- Keep behavior explicit-input, deterministic, local and read-only by default. Do not introduce implicit network access, provider credentials, application/tracker mutation, or personal data. Use independently synthetic fixtures only.
- Preserve API/schema/CLI compatibility and the current first-slice stabilization boundary. Validate with the existing `nix develop` / `mise run verify` contract; do not expand the public surface without its established review/release gates.
