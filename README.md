# Kasap

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Built with Blood by @anomalyco](https://img.shields.io/badge/built%20with-Blood%20by%20%40anomalyco-e11d48.svg)](https://github.com/anomalyco/blood)
[![Tests](https://img.shields.io/badge/tests-105%20passing-brightgreen.svg)](#tests-and-fixture)
[![Latest release](https://img.shields.io/github/v/release/ardakaano/kasap?color=2ea44f)](https://github.com/ardakaano/kasap/releases/latest)

**The butcher for noisy context.** *Kasap* is Turkish for *butcher*: it trims the fat from noisy Markdown, HTML dumps, logs, and text before they reach an LLM — in one zero-dependency native binary, written in [Blood](https://blood-lang.org/) by [@anomalyco](https://github.com/anomalyco).

`kasap` is a small command-line filter for the step between “fetch the page” and “send it to the model”. It strips the parts of scraped pages and pasted documents that waste context tokens — images, base64 blobs, inline SVG, scripts, styles, HTML comments and tags, tracking links, and repeated nav/footer boilerplate — and reports exactly how much it saved. No network, no API key, no runtime.

On the included 110 KB fixture it cuts estimated tokens from **27,562 to 5,830 (−78.8%)** in about **2 ms**.

> **Built with Blood, the early pre-alpha language from [@anomalyco](https://github.com/anomalyco).** See [Built with Blood](#built-with-blood-by-anomalyco-early-pre-alpha) below.

**Links:** [Releases](https://github.com/ardakaano/kasap/releases/latest) · [Source](https://github.com/ardakaano/kasap) · [Project page](https://ardakaanozcan.com/kasap/) · [Blood](https://blood-lang.org/) · [@anomalyco](https://github.com/anomalyco)

## Contents

- [Quick start](#quick-start)
- [See it work](#see-it-work)
- [Real benchmark](#real-benchmark)
- [Why it exists](#why-it-exists)
- [Usage](#usage)
- [MCP server mode](#mcp-server-mode)
- [What the cleaning pipeline does](#what-the-cleaning-pipeline-does)
- [Statistics format](#statistics-format)
- [Built with Blood by @anomalyco](#built-with-blood-by-anomalyco-early-pre-alpha)
- [Tests and fixture](#tests-and-fixture)
- [Project layout](#project-layout)
- [License](#license)

## Quick start

### Prebuilt binaries

The [latest release](https://github.com/ardakaano/kasap/releases/latest) ships `kasap-linux-arm64`, a single arm64 Linux binary, with a `SHA256SUMS.txt` checksum file.

```sh
curl -fsSL https://github.com/ardakaano/kasap/releases/latest/download/kasap-linux-arm64 -o kasap-linux-arm64
curl -fsSL https://github.com/ardakaano/kasap/releases/latest/download/SHA256SUMS.txt -o SHA256SUMS.txt
sha256sum -c SHA256SUMS.txt
chmod +x kasap-linux-arm64
mv kasap-linux-arm64 kasap
./kasap --version
```

macOS 15+ on Apple Silicon has no `v0.2.0` asset: Blood 0.0.26 links Mach-O against the Apple SDK, so the macOS binary is built on a Mac with one command (`blood test && blood build`, below) rather than cross-linked. The `v0.1.0` release still carries `kasap-macos-arm64` for the pre-MCP CLI. Then, optionally:

```sh
mkdir -p "$HOME/.local/bin"
install -m 0755 ./kasap "$HOME/.local/bin/kasap"
# or: install -m 0755 ./kasap /usr/local/bin/kasap
```

### From source

Requirements: [Blood](https://blood-lang.org/) **0.0.26** (the compiler this project was built and tested with) and its host requirements — on macOS, Xcode Command Line Tools. `kasap` has no third-party package dependencies. Because Blood is pre-alpha, a newer or older compiler may need small source changes.

```sh
# 1. Install Blood if it is not already present
curl -fsSL https://blood-lang.org/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"
blood --version

# 2. From this repository's root
blood test
blood build

# 3. Try it
./kasap --stats ./fixtures/noisy_pricing.md > /dev/null
```

`blood build` writes the native executable to `./kasap`. The project entry is `kasap.main` in [`package.blood`](./package.blood); CLI flags and help are generated with Blood's `@derive(cli.Command)`.

## See it work

Input — 497 bytes of typical scraped page:

```md
# Pricing

![Hero banner](hero.png)
<div class="hero"><p>Plans that <strong>scale</strong> with you.</p></div>

See the [full comparison](https://example.com/compare?utm_source=page).

[Pricing](https://example.com/pricing?utm_source=nav) | [Docs](https://example.com/docs?utm_source=nav)
[Pricing](https://example.com/pricing?utm_source=nav) | [Docs](https://example.com/docs?utm_source=nav)
[Pricing](https://example.com/pricing?utm_source=nav) | [Docs](https://example.com/docs?utm_source=nav)
```

```sh
kasap --stats pricing.md > pricing.clean.md
```

Output:

```md
# Pricing

Plans that scale with you.

See the full comparison.

Pricing | Docs
```

`497 bytes / ~124 estimated tokens` becomes `80 bytes / ~20 estimated tokens`: **83.8% fewer tokens**, in 0.162 ms on the test machine. The image vanished, the HTML kept its readable text, the link lost its tracking URL, and the navigation repeated three times kept only its first line.

## Real benchmark

The fixture at [`fixtures/noisy_pricing.md`](./fixtures/noisy_pricing.md) is a realistic scraped pricing page: 110,359 bytes and 939 lines containing 239 Markdown image lines (six of them base64 data URIs), inline SVG, script and style blocks, HTML comments and tags, 175 text links carrying `utm_*` tracking parameters, repeated navigation and footer blocks, and long runs of blank lines.

Command, run from the project root with the release binary:

```sh
./kasap --stats ./fixtures/noisy_pricing.md > /dev/null
```

Output on stderr:

```text
kasap stats
  input:  110359 bytes, 110248 chars, 939 lines, ~27562 tokens
  output: 23396 bytes, 23321 chars, 328 lines, ~5830 tokens
  saved:  78.8% tokens (21732), 78.8% bytes
  time:   1.515 ms
```

Measured on December 29, 2026, with `blood build` (Blood 0.0.26) on macOS arm64 (Apple Silicon). Size, character, line, token, and percentage figures are deterministic for this fixture and binary. Elapsed time varies by run and machine; it includes reading the input, cleaning, and writing the output.

## Why it exists

Scraped documentation and pricing pages arrive bloated. A typical page copied into Markdown carries hundreds of image tags, data URIs, embedded styles and scripts, tracking parameters on every link, and the same navigation and footer blocks repeated after every section. None of that helps a model answer a question, but all of it is billed as input tokens and occupies context.

`kasap` is the pre-processing step between “fetch the page” and “send it to the model”:

- **Fast by default.** One pass per cleaning stage, compiled to native code, no regex engine or runtime packages.
- **Safe to pipe.** Cleaned text goes to stdout; `--stats` goes only to stderr, so `kasap --stats page.md > clean.md` never mixes the two.
- **Predictable rules.** Every transformation is explicit and covered by tests, so you can see exactly what was removed.
- **Hard budget when you need one.** `--max-tokens N` truncates at a line boundary with a `[truncated]` marker.
- **Yours to audit.** MIT licensed, no telemetry, no network calls, no hidden model.

### Why the name?

*Kasap* is Turkish for *butcher*. A good butcher trims the fat, not the cut — and that is exactly the job here. Your scraped page goes in loaded with tracking pixels, scripts, base64 blobs, and repeated menus; the useful content comes out on the other side, weighed and ready for the model. The name is a small joke with a serious point: token budgets are worth protecting.

## Usage

```text
kasap [OPTIONS] [FILE]...
```

With no `FILE`, or when a file operand is `-`, input is read from stdin. Multiple files are read in order and joined as one document, with a newline inserted only when the previous file did not end in one. Input must be valid UTF-8.

### Options

| Flag | Default | Description |
| --- | --- | --- |
| `-o, --output <PATH>` | stdout | Write cleaned text to `PATH` instead of stdout. Statistics still go to stderr. |
| `--stats` | off | Print input/output bytes, characters, lines, estimated tokens, percentage saved, and elapsed time to **stderr**. |
| `--keep-images` | off | Keep Markdown image syntax and image-only lines. |
| `--keep-links` | off | Keep Markdown link URLs instead of reducing links to their labels. `utm_*` query parameters are still removed. |
| `--[no-]dedupe` | dedupe on | Drop later occurrences of identical non-empty lines that appear 3 or more times. Use `--no-dedupe` to keep every occurrence. |
| `--max-tokens <N>` | no cap | Hard cap on estimated output tokens. When truncation is needed, cut at a line boundary and append `[truncated]`. |
| `-h, --help` | — | Print help. |
| `-V, --version` | — | Print the version (`0.2.0`). |

`--max-tokens` operates on the post-cleaning text. The estimate is `characters / 4` (integer division, so 4 characters ≈ 1 token). If the cleaned text already fits, nothing is added. If truncation is needed, the marker `[truncated]` plus its newline is counted against the cap; a cap of 0, 1, or 2 tokens cannot fit the marker, so such a truncating request produces empty output.

### Examples

```sh
# Pipe a scraped page from stdin and print only the cleaned text
cat scraped.md | kasap > clean.md

# Show statistics on stderr while sending cleaned text to stdout
cat scraped.md | kasap --stats > clean.md

# Clean a file into another file, printing stats to the terminal
kasap --stats -o clean.md ./fixtures/noisy_pricing.md

# Keep links, but remove utm_* tracking parameters from their URLs
kasap --keep-links page.html > page.clean.md

# Keep images and repeated boilerplate, and cap output at ~800 estimated tokens
kasap --max-tokens 800 --keep-images --no-dedupe notes.md

# Clean several files as one document
kasap part1.md part2.md part3.md > combined.md

# Read stdin explicitly
printf '# Title\n\n![hero](hero.png)\n' | kasap -
```

## MCP server mode

`kasap mcp` runs as a [Model Context Protocol](https://modelcontextprotocol.io/) server on stdin and stdout (newline-delimited JSON-RPC 2.0), so the page your agent just fetched is butchered *before* it reaches the context window.

```sh
kasap mcp
```

It implements `initialize`, `tools/list` and `tools/call`, with two tools:

| Tool | Input | What it does |
| --- | --- | --- |
| `clean` | `text` (required), `keep_images`, `keep_links`, `dedupe`, `max_tokens` | Runs the same cleaning pipeline as the CLI on text you already have. No network. |
| `fetch_clean` | `url` (required), `keep_images`, `keep_links`, `dedupe`, `max_tokens` | Fetches an `http://` or `https://` page, then cleans the body. |

Both answer with three things: the cleaned text as the first content item, a one-line stats summary as the second, and the same numbers as `structuredContent` (`chars_before`, `chars_after`, `tokens_before`, `tokens_after`, `tokens_saved`, `bytes_saved`, `saved_percent`, `ms`). Failures (bad URL, curl missing, timeout, empty page) come back as a tool result with `isError: true` and a readable reason, not as a protocol error, so the model can retry or fall back.

### Honest note: `fetch_clean` shells out to `curl`

`fetch_clean` is the only place kasap touches the network, and it does that by running `curl` as a child process:

```sh
curl -sS -L --compressed --max-time 20 --max-filesize 2000000 \
  --proto =http,https --proto-redir =http,https \
  --user-agent "kasap/<version> (+https://github.com/ardakaano/kasap)" -- <url>
```

- No shell is involved: the URL is one argv entry, and URLs with whitespace, control characters, or a scheme other than `http`/`https` are refused before curl starts, so a URL cannot smuggle curl flags.
- Two limits, both enforced: 20 seconds (`--max-time`, plus a process timeout that kills curl) and 2 MB (`--max-filesize`).
- If `curl` is not installed, `fetch_clean` returns an `isError` result that says so. The plain CLI (`kasap file.md`, `cat x | kasap`) still makes no network calls at all.

### OpenCode

Project `opencode.json` (or global `~/.config/opencode/opencode.json`):

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "kasap": {
      "type": "local",
      "command": ["kasap", "mcp"],
      "enabled": true
    }
  }
}
```

### Claude Code

```sh
claude mcp add kasap -- kasap mcp
```

Or a `.mcp.json` in the repository root:

```json
{
  "mcpServers": {
    "kasap": {
      "command": "kasap",
      "args": ["mcp"]
    }
  }
}
```

### Cursor

`~/.cursor/mcp.json` for every project, or `.cursor/mcp.json` for one:

```json
{
  "mcpServers": {
    "kasap": {
      "command": "kasap",
      "args": ["mcp"]
    }
  }
}
```

Clients that do not inherit your shell `PATH` need an absolute path: `"command": "/Users/you/.local/bin/kasap"`.

### Try it without a client

```sh
printf '%s\n' '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"fetch_clean","arguments":{"url":"https://example.com"}}}' | kasap mcp
```

## What the cleaning pipeline does

Stages run in this order:

1. **HTML noise and data URIs**
   - Removes `<svg>...</svg>`, `<script>...</script>`, and `<style>...</style>` blocks, including multi-line blocks and tag attributes, case-insensitively. An unclosed block removes the rest of the input.
   - Removes `<svg/>`, `<script/>`, and `<style/>` self-closing tags without removing following content.
   - Removes inline `data:...;base64,...` blobs, including uppercase variants and data URIs with extra media-type parameters.
   - Removes HTML comments `<!-- ... -->`; an unclosed comment removes the rest of the input.
   - Removes known HTML tags while keeping the text between them. `<br>`, `<br/>`, `<hr>`, and closing block tags (such as `</p>`, `</div>`, `</li>`, `</tr>`, `</td>`, `</section>`) become line breaks without doubling existing newlines. `<!DOCTYPE ...>` declarations are removed.
   - Leaves generic angle brackets such as `Vec<T>`, comparisons such as `a < b`, unknown custom tags, and unclosed angle brackets alone.
2. **Markdown images** (unless `--keep-images`)
   - Removes inline images `![alt](url)`, including images with titles, nested brackets in the alt text, and balanced parentheses in the URL.
   - Removes image-only lines together with surrounding horizontal whitespace and their line break. A line holding two images and nothing else is also removed. Inline images are removed in place, leaving surrounding text.
3. **Markdown links**
   - By default, rewrites `[label](url)` as `label`. Titles, nested brackets in labels, and balanced parentheses in URLs are handled.
   - With `--keep-links`, keeps `[label](url)`, but removes every query parameter whose name starts with `utm_` (case-insensitive). Other parameters, their order, and any `#fragment` are preserved. If all parameters are removed, the `?` is removed too. Angle-bracket destinations and optional titles are preserved.
4. **Line normalization and dedupe**
   - Trims trailing spaces and tabs from every line and normalizes CRLF input to LF.
   - With dedupe enabled, counts identical non-empty lines (after trimming trailing whitespace) and removes every occurrence after the first when the line appears 3 or more times. Lines appearing once or twice are kept. Leading indentation is significant. Empty lines are not deduplicated.
   - Collapses each run of 3 or more consecutive blank lines into one blank line. Runs of one or two blank lines are left as they are. Blank collapse runs after dedupe, so gaps left by removed boilerplate are tidied too.
   - Non-empty output ends with a newline.
5. **Optional token cap**
   - If `--max-tokens` is set and the result exceeds the cap, keeps as many complete lines as fit alongside the marker, then appends `[truncated]`. The result never ends in a partial line. The byte budget is conservative for UTF-8, so the estimated-token cap also holds for non-ASCII text.

### What it does not do

`kasap` is a text filter, not a Markdown renderer or an HTML parser. Link and image detection is syntax-based and does not skip fenced code blocks, so patterns inside code examples are cleaned too. Reference-style links (`[label][id]`), autolinks (`<https://...>`), and arbitrary custom HTML tags are left in place. Image links such as `[![alt](image.png)](url)` become an empty line when images are stripped.

## Statistics format

`--stats` writes a block like the benchmark above to stderr:

| Field | Meaning |
| --- | --- |
| `bytes` | UTF-8 byte length of the input or output text. |
| `chars` | Unicode scalar values (code points), not bytes. |
| `lines` | Logical lines: each newline starts a line, and a non-empty final line without a newline counts as one. Empty text has 0 lines. |
| `tokens` | Estimated tokens: `chars / 4`, rounded down. |
| `saved` | Percentage reduction in estimated tokens and in bytes, shown to one decimal place. Negative values mean the output grew. Percentage is `n/a` for tokens when the input has 0 estimated tokens. |
| `time` | Real elapsed wall time in milliseconds with three decimal places, covering input read, cleaning, and output write. |

## Built with Blood by @anomalyco (early pre-alpha)

Kasap is written entirely in [Blood](https://blood-lang.org/), the native, self-hosted programming language from [@anomalyco](https://github.com/anomalyco). It uses Blood's standard library only — no third-party packages — and leans on `@derive(cli.Command)` for the CLI, `std.sys` for files, stdin/stdout and stderr, and Blood's native test runner for the suite. Thank you to the Blood team for building a language that makes a tiny, fast native CLI this pleasant to write.

Blood is **early pre-alpha**: its own documentation warns that it will change a lot and makes no backward-compatibility promises before 1.0. This project was written and tested against **Blood 0.0.26** (`blood 0.0.26 (#26b18274, store vintage #33f2e756)`). A newer or older Blood compiler may need source changes. Blood's compiler and standard library are MIT licensed; see the [@anomalyco/blood repository](https://github.com/anomalyco/blood) for its current status, supported platforms, and security notes. Kasap itself uses no cryptography, TLS, or network access.

## Tests and fixture

```sh
blood test            # 105 tests
blood test --release  # same suite, optimized
blood check
blood lint
```

The suite in [`kasap_tests.blood`](./kasap_tests.blood) contains 105 tests covering every pipeline rule, CLI parsing (defaults, every flag, invalid values), Unicode character counts, line counts, stats formatting, empty and already-clean input, in-memory end-to-end runs through stdin, `-o`, multiple files and `-`, and the MCP server: the JSON-RPC handshake, `tools/list`, both tools, the URL gate, the curl argv, every `fetch_clean` failure branch, and the stdin loop (split messages, blank lines, parse errors, end of input). `blood check` reports no errors and `blood lint` reports 0 findings.

The benchmark fixture is plain Markdown and can be opened or edited directly: [`fixtures/noisy_pricing.md`](./fixtures/noisy_pricing.md). Its content is fictional (Brightstack Labs), assembled to look like a real scraped pricing page. Regenerate the benchmark numbers on your machine with:

```sh
./kasap --stats ./fixtures/noisy_pricing.md > /dev/null
```

## Project layout

```text
.
├── LICENSE                  # MIT
├── README.md
├── package.blood            # package manifest: name, version, entry, no dependencies
├── main.blood               # CLI, cleaning pipeline, stats, entry point
├── mcp.blood                # MCP server mode: JSON-RPC, clean and fetch_clean, curl runner
├── kasap_tests.blood        # 105 unit and integration tests
└── fixtures/
    └── noisy_pricing.md     # 110 KB realistic noisy scraped page
```

## Contributing

Issues and pull requests are welcome: [github.com/ardakaano/kasap/issues](https://github.com/ardakaano/kasap/issues). If you change cleaning behaviour, add a test to `kasap_tests.blood`, keep `blood check`, `blood lint`, and `blood test` clean, and update the README when a rule or flag changes. If Kasap saves you tokens, a star helps other people find it.

## License

[MIT](./LICENSE) © 2026 Kasap contributors.
