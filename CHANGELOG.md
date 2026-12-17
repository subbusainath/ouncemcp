# Changelog

All notable changes to OunceMCP. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [semantic versioning](https://semver.org/) with the promises in [proposal 0029](https://github.com/subbusainath/ouncemcp/blob/main/docs/proposals/0029-api-freeze.md).

## 1.0.0rc7 (17 December 2026)

A maintenance release: no change to the library code or its public API since 1.0.0rc4.

The tags `v1.0.0rc5` and `v1.0.0rc6` were pushed but never published: the release workflow refused both because the package version did not match the tag. Version tags are never reused, so the next published version is 1.0.0rc7. There is no 1.0.0rc5 or 1.0.0rc6 on PyPI.

### Changed

- The `docs` extra pins `mkdocs-material` 9.8.2 (was 9.8.1).
- Development dependencies in `uv.lock` and the GitHub Actions used by CI and the release workflow are updated. The supported FastMCP range is unchanged (`>=4.1.8,<5`); the test suite passes on both 4.1.8 and 4.2.8.

## 1.0.0rc4 (26 November 2026)

### Added

- A `NOTICE` file naming the copyright holder, shipped in the wheel and the source package next to `LICENSE`.
- `ouncemcp init` writes a README that links the docs and the community Discord.
- The PyPI page links the community [Discord](https://discord.gg/mQz4ZuZe3u).

### Changed

- The lowest supported FastMCP is now 4.1.8 (`>=4.1.8,<5`), the version CI tests from the lockfile. FastMCP 4.1.6 and 4.1.7 are no longer tested.
- The project description on PyPI (the README) gains badges, a link to the blog series and a Community section.

## 1.0.0rc3 (16 November 2026)

### Security

Found by an internal audit ([report](https://subbusainath.github.io/ouncemcp/maintainers/security-audit-2026-11/)); upgrading is recommended.

- **High:** error redaction could take minutes on a long argument echoed in an error message, letting one request stall the server. The patterns are now linear and the scanned text is capped.
- `check_url` and `safe_client` refuse IPv6 addresses that carry a private IPv4 address (NAT64, IPv4-compatible, 6to4, Teredo).
- Calls to unknown tool names share one `(unknown tool)` metric series; the metrics sink is bounded.
- `MemoryStore` removes expired records on writes and is bounded (`max_entries`, default 100,000).
- A continuation token that carries an approval works once.
- Audit reports leave out URL credentials and query strings.

## 1.0.0rc2 (15 November 2026)

### Fixed

- The project description on PyPI (the README) used relative links, which PyPI resolves against pypi.org, so every link returned a 404. All links are now absolute.

## 1.0.0rc1 (15 November 2026)

Release candidate for 1.0.0. Install it with `pip install --pre ouncemcp` or `pipx install "ouncemcp==1.0.0rc1"`. 1.0.0 follows the external security review; the API below will not change before it unless the review requires it.

The first stable release. The public API is frozen: names listed as stable in proposal 0029 do not change in a breaking way before 2.0.

### Stable

- **Server and tools** (`ouncemcp`): `OunceServer` with typed tools, declared effects, resources, prompts and background jobs; `ToolContext`; budgets and per-tool overrides; response shaping with `Detail`, `Paginated` and signed `Cursor`s; automatic discovery; errors in eight categories; deadlines, retries and limits; stores, idempotent writes and approvals; handles and resumable jobs; tokenizers and cost reports.
- **Security** (`ouncemcp.security`): verified identity, policies, partitioned caches, signed state, safe outbound fetches and token-passthrough guards.
- **Clients** (`ouncemcp.client`): the `Broker` over many servers and `OunceOAuth`.
- **Traces** (`ouncemcp.trace`): the tracer, its sinks and redaction.
- **Testing** (`ouncemcp.testing`) and the **security suite** (`ouncemcp.eval`).
- **Contracts outside Python:** error categories and codes, `_meta["ouncemcp"]` keys, the `handles.read` and `jobs.get` tools, command names, flags and exit codes, report `report_version`, and lint rule names.

### Provisional

May change in a minor release, with the change named here: `ouncemcp.eval.agent` (task suites and models), `ouncemcp.eval.bench`, `ouncemcp.ui` and `AnthropicCounter`.

### Added

- `AnthropicCounter` and `--tokenizer anthropic:MODEL`: token counts from Anthropic's counting API, through the official SDK (`pip install "ouncemcp[anthropic]"`). Provisional (spec BUD-6).

### Deprecated

- `ouncemcp.security.resolve_http_options` and `ouncemcp.security.partition_key` are internal. They still work but raise a `DeprecationWarning`, and will be removed in 1.1. `OunceServer.run` and `PartitionedCache` use them for you.

### Changed

- FastMCP is supported as a range, `>=4.1.6,<5`, instead of an exact pin. CI tests the lowest version (the lockfile) and the newest release in the range.

### Supported versions

- Python 3.11, 3.12 and 3.13.
- FastMCP 4.1.6 and later 4.x releases.
