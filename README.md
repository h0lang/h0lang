# Project H0

H0 is an open-source, self-hosted native programming language designed for AI coding agents. Human readability is optional. Start by running the compiler or trying one of the standalone tools written in H0.

[Official site](https://h0lang.com/) | [H0 compiler and examples](https://github.com/h0lang/h0) | [Native toolchain release](https://github.com/h0lang/h0/releases/tag/v0.1.1)

## Five lines. One year.

[![Project H0’s printable 2027 calendar with January starting on Friday](https://hae.so/project-h0/h0-calendar-2027-share.png)](https://hae.so/project-h0/2027.html)

Can you spot twelve months in five lines of H0? [Read the calendar example](https://hae.so/project-h0/2027.html) with a coding agent, then compare February 2027 with February 2028.

[한국어](https://hae.so/project-h0/2027-ko.html) · [日本語](https://hae.so/project-h0/2027-ja.html) · [简体中文](https://hae.so/project-h0/2027-zh.html) · [Español](https://hae.so/project-h0/2027-es.html) · [Français](https://hae.so/project-h0/2027-fr.html) · [Deutsch](https://hae.so/project-h0/2027-de.html) · Print [A4](https://hae.so/project-h0/h0-calendar-2027-a4.pdf) or [US Letter](https://hae.so/project-h0/h0-calendar-2027-letter.pdf)

## Try a small source edit

[Download a complete H0 source replay](https://gist.github.com/h0lang/5d1689938570db6c2a6952ec4d7a3242): source files, pinned native compiler, checksums and Windows x64 compile-and-run steps. Ask your coding agent to adapt the ASCII lowercase counter to count uppercase bytes, then update the boundary fixtures and run them.

The published baseline is a project-run, reference-guided Codex check with four fixtures and a failing constant-zero control. It is a starting point for your own trial; other agents and platforms were not tested in that check.

## Use H0 in CI

Create a repository from the [H0 CLI starter](https://github.com/h0lang/h0-cli-starter/generate) to build and test a native SHA-256 utility on both platforms. The template includes an [x64 Dev Container](https://github.com/h0lang/h0-cli-starter#open-in-a-dev-container) with the H0 compiler and the test harness.

The [H0 setup action](https://github.com/h0lang/h0/tree/1edf69c2daa532619afc21cffa917f002ba3d199/.github/actions/setup-h0) installs the checksum-verified H0 v0.1.1 toolchain on Linux x64 and Windows x64 GitHub runners.

```yaml
- uses: h0lang/h0/.github/actions/setup-h0@1edf69c2daa532619afc21cffa917f002ba3d199
  with:
    version: v0.1.1
```

## Run the tools

[Choose an H0 tool by task](https://github.com/h0lang/h0/blob/main/AGENT-TOOLS.md): local MCP, JSON processing, log search, Markdown reports, RESP2 fixtures, HTTP, SQL, WebAssembly and ZIP archives. Each project documents its implemented behavior and compatibility scope.

The **r11 portable snapshot (2026-12-06)** contains all nine tools in the table below. Download the archive for [Linux x64](https://github.com/h0lang/h0/releases/download/v0.1.1/h0-tools-linux-x64-2026-12-06-r11.tar.gz) or [Windows x64](https://github.com/h0lang/h0/releases/download/v0.1.1/h0-tools-windows-x64-2026-12-06-r11.zip), verify it against the [published SHA-256 checksums](https://github.com/h0lang/h0/releases/download/v0.1.1/h0-tools-bundle-r11-SHA256SUMS.txt), and extract it into a fresh directory. The executables are under `bin`; the H0 compiler is a separate download.

See the [tools quickstart](https://github.com/h0lang/h0/blob/main/TOOLS-QUICKSTART.md) for the report workflow, optional package managers and version-pinned Debian/Docker snapshots. Those installation routes have their own tool versions and coverage; they are not interchangeable with r11.

The [agent quickstart](https://github.com/h0lang/h0/blob/main/llms.txt) covers the compiler and a runnable calendar example. The [H0 Tape skill](https://github.com/h0lang/h0/tree/main/skills/h0-tape) supplies editing instructions and supporting references for coding agents. You can also [install these instructions directly from the website](https://hae.so/project-h0/.well-known/agent-skills/INSTALL.md), with a tested project-scoped lock file; compiler binaries are separate.

| Repository | What it does |
| --- | --- |
| [h0-grep](https://github.com/h0lang/h0-grep) | Search files or stdin with fixed strings, BRE/ERE regular expressions, context and recursive traversal. |
| [h0-jq](https://github.com/h0lang/h0-jq) | Query and transform JSON with documented jq-style filters. |
| [h0-mcp](https://github.com/h0lang/h0-mcp) | Expose local SHA-256, Base64, H0 source Merkle roots, and C ABI layout over MCP stdio. |
| [h0-md](https://github.com/h0lang/h0-md) | Convert Markdown to HTML. |
| [h0-redis](https://github.com/h0lang/h0-redis) | Run a standalone RESP2 key-value server. |
| [h0-http](https://github.com/h0lang/h0-http) | Serve static files and a local HTTP/1.1 REST key-value API. |
| [h0-sql](https://github.com/h0lang/h0-sql) | Run SQL queries with JSON/CSV output and a journal for persistence. |
| [h0-wasm](https://github.com/h0lang/h0-wasm) | Inspect WebAssembly modules and run supported instructions, with limited WASI support. |
| [h0-zip](https://github.com/h0lang/h0-zip) | Create, test, list as JSON, and extract DEFLATE ZIP archives. |

Browse the [public MCP listing](https://glama.ai/mcp/servers/h0lang/h0-mcp) or try the [h0-jq CI report example](https://github.com/h0lang/h0-jq/releases/download/v0.2.0/h0-jq-ci-json-preview.png).

## Media kit

[![H0 concept artwork: nine native tools in an unmanned workshop](https://github.com/h0lang/h0lang/releases/download/media-2026-12-07/h0-native-tools-agent-world.jpg)](https://github.com/h0lang/h0lang/releases/tag/media-2026-12-07)

**Native tools. Agent world.** [Download the media pack](https://github.com/h0lang/h0lang/releases/tag/media-2026-12-07) for PNG and JPEG artwork, a silent eight-second video, English and Korean descriptions, source links, and SHA-256 checksums.

This is AI-generated concept artwork. The nine tools are experimental releases for Linux x64 and Windows x64, with documented subsets. The artwork does not demonstrate actual hardware, performance, or unattended operation.

## Contribute

Open an issue in the repository for the tool you tried. Include the platform, version, exact command, and expected output. The compiler repository documents [how its AI reviewer and CI gate merges](https://github.com/h0lang/h0/blob/main/.github/AI_REVIEW.md).

## AI in development

Generative AI is used substantially in Project H0. Codex has contributed code, tests, release packaging, and pull request reviews. Gemini assisted with benchmark-related work and launch materials. Project maintainers set the direction and configure the rules for accepting changes. Automated approvals still require the repository's configured CI checks before a merge.

The [review controller documentation](https://github.com/h0lang/h0/blob/main/.github/AI_REVIEW.md) explains those checks. The [h0-grep example PR](https://github.com/h0lang/h0-grep/pull/2) shows a public AI verdict, CI results, and the resulting merge.
