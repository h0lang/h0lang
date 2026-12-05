# Project H0

H0 is an open-source, self-hosted native programming language designed for AI coding agents. Human readability is optional. Start by running the compiler or trying one of the standalone tools written in H0.

[Official site](https://h0lang.com/) | [H0 compiler and examples](https://github.com/h0lang/h0) | [Native toolchain release](https://github.com/h0lang/h0/releases/tag/v0.1.1)

## Use H0 in CI

Create a repository from the [H0 CLI starter](https://github.com/h0lang/h0-cli-starter/generate) to build and test a native SHA-256 utility on both platforms. The template includes an [x64 Dev Container](https://github.com/h0lang/h0-cli-starter#open-in-a-dev-container) with the H0 compiler and the test harness.

The [H0 setup action](https://github.com/h0lang/h0/tree/1edf69c2daa532619afc21cffa917f002ba3d199/.github/actions/setup-h0) installs the checksum-verified H0 v0.1.1 toolchain on Linux x64 and Windows x64 GitHub runners.

```yaml
- uses: h0lang/h0/.github/actions/setup-h0@1edf69c2daa532619afc21cffa917f002ba3d199
  with:
    version: v0.1.1
```

## Run the tools

[Choose an H0 tool by task](https://github.com/h0lang/h0/blob/main/AGENT-TOOLS.md): local MCP, JSON processing, log search, Markdown reports, RESP2 fixtures, HTTP and SQL. The guide links reproducible checks and describes compatibility scope.

Download the bundle for [Linux x64](https://github.com/h0lang/h0/releases/download/v0.1.1/h0-tools-linux-x64-2026-12-03-r5.tar.gz) or [Windows x64](https://github.com/h0lang/h0/releases/download/v0.1.1/h0-tools-windows-x64-2026-12-03-r5.zip) and extract it. The prebuilt tools run without installing the H0 compiler. Check the archives against the [SHA-256 checksums](https://github.com/h0lang/h0/releases/download/v0.1.1/h0-tools-bundle-r5-SHA256SUMS.txt).

[Agent quickstart](https://hae.so/project-h0/docs/llms.txt) covers the compiler, a runnable calendar example, and the native Tape guides. With Docker, try the [Linux x64 compiler image](https://github.com/h0lang/h0/pkgs/container/h0-compiler).

### Install H0 on Windows with Scoop

With [Scoop](https://scoop.sh/) installed on Windows x64, add the H0 bucket and install the compiler:

```powershell
scoop bucket add h0 https://github.com/h0lang/scoop-h0
scoop install h0/h0
```

The same [Scoop bucket](https://github.com/h0lang/scoop-h0) contains all five tools.

Debian and Ubuntu x64 users can install the [H0 tools .deb](https://github.com/h0lang/h0/releases/download/v0.1.1/h0-tools-linux-amd64-2026-12-03-r5.deb). See the [release notes](https://github.com/h0lang/h0/releases/tag/v0.1.1) for checksum and install commands.

Use `docker pull ghcr.io/h0lang/h0-tools:0.1.1-20261203-r5` to get the [public H0 tools container](https://github.com/h0lang/h0/pkgs/container/h0-tools).

On Linux amd64, you can also [load the five tools as a Docker image](https://github.com/h0lang/h0/releases/download/v0.1.1/h0-tools-docker-linux-amd64-2026-12-03-r5.tar.gz). The [release notes](https://github.com/h0lang/h0/releases/tag/v0.1.1) include its checksum and a working command.

| Repository | What it does |
| --- | --- |
| [h0-grep](https://github.com/h0lang/h0-grep) | Search files or stdin with fixed strings, BRE/ERE regular expressions, context and recursive traversal. |
| [h0-jq](https://github.com/h0lang/h0-jq) | Query and transform JSON with documented jq-style filters. |
| [h0-mcp](https://github.com/h0lang/h0-mcp) | Expose local SHA-256, Base64, H0 source Merkle roots, and C ABI layout over MCP stdio. |
| [h0-md](https://github.com/h0lang/h0-md) | Convert Markdown to HTML. |
| [h0-redis](https://github.com/h0lang/h0-redis) | Run a standalone RESP2 key-value server. |
| [h0-http](https://github.com/h0lang/h0-http) | Serve static files and a local HTTP/1.1 REST key-value API. |
| [h0-sql](https://github.com/h0lang/h0-sql) | Run SQL queries with JSON/CSV output and a journal for persistence. |
| [h0-wasm](https://github.com/h0lang/h0-wasm) | Run WebAssembly 1.0 MVP and WASI modules in a ~60 KB native binary. |
| [h0-zip](https://github.com/h0lang/h0-zip) | Create, test, inspect, and smart-extract RFC 1951 DEFLATE ZIP archives with Zip-Slip defense. |

Browse the [public MCP listing](https://glama.ai/mcp/servers/h0lang/h0-mcp) or try the [h0-jq CI report example](https://github.com/h0lang/h0-jq/releases/download/v0.2.0/h0-jq-ci-json-preview.png).

## Contribute

Open an issue in the repository for the tool you tried. Include the platform, version, exact command, and expected output. The compiler repository documents [how its AI reviewer and CI gate merges](https://github.com/h0lang/h0/blob/main/.github/AI_REVIEW.md).

## AI in development

Generative AI is used substantially in Project H0. Codex has contributed code, tests, release packaging, and pull request reviews. Gemini assisted with benchmark-related work and launch materials. Project maintainers set the direction and configure the rules for accepting changes. Automated approvals still require the repository's configured CI checks before a merge.

The [review controller documentation](https://github.com/h0lang/h0/blob/main/.github/AI_REVIEW.md) explains those checks. The [h0-grep example PR](https://github.com/h0lang/h0-grep/pull/2) shows a public AI verdict, CI results, and the resulting merge.
