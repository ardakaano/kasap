# Kasap

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Built with Blood by @anomalyco](https://img.shields.io/badge/built%20with-Blood%20by%20%40anomalyco-e11d48.svg)](https://github.com/anomalyco/blood)
[![Tests](https://img.shields.io/badge/tests-75%20passing-brightgreen.svg)](#tests)
[![Latest release](https://img.shields.io/github/v/release/ardakaano/kasap?color=2ea44f)](https://github.com/ardakaano/kasap/releases/latest)

**The butcher for noisy context.** *Kasap* is Turkish for *butcher*: it trims the fat from noisy Markdown, HTML dumps, logs, and text before they reach an LLM — in one zero-dependency native binary, built with [Blood](https://blood-lang.org/) by [@anomalyco](https://github.com/anomalyco).

`kasap` is a small command-line filter that strips the parts of scraped pages and pasted documents that waste context tokens: images, base64 blobs, inline SVG, scripts, styles, HTML comments and tags, tracking links, and repeated nav/footer boilerplate. It runs locally, needs no network or API key, and reports real before/after statistics on demand.

On the included 110 KB fixture it reduces the estimated token count from **27,562 to 5,830 (−78.8%)** in about **2 ms**.

**Repository:** [github.com/ardakaano/kasap](https://github.com/ardakaano/kasap)

> **Built with Blood, the early pre-alpha language from [@anomalyco](https://github.com/anomalyco).** See [Built with Blood by @anomalyco](#built-with-blood-by-anomalyco-early-pre-alpha) below.

## Why it exists

Scraped documentation and pricing pages arrive bloated. A typical page copied into Markdown carries hundreds of image tags, data URIs, embedded styles and scripts, tracking parameters on every link, and the same navigation and footer blocks repeated after every section. None of that helps a model answer a question, but all of it is billed as input tokens and occupies context.

`kasap` is the pre-processing step between "fetch the page" and "send it to the model":

- **Fast by default.** One pass per cleaning stage, compiled to native code, no regex engine or runtime packages.
- **Safe to pipe.** Cleaned text goes to stdout; `--stats` goes only to stderr, so `kasap --stats page.md > clean.md` never mixes the two.
- **Predictable rules.** Every transformation is explicit and covered by tests, so you can see exactly what was removed.
- **Hard budget when you need one.** `--max-tokens N` truncates at a line boundary with a `[truncated]` marker.

### Why the name?

*Kasap* is Turkish for *butcher*. A good butcher trims the fat, not the cut — and that is exactly the job here. Your scraped page goes in loaded with tracking pixels, scripts, base64 blobs, and repeated menus; the useful content comes out on the other side, weighed and ready for the model. The name is a small joke with a serious point: token budgets are worth protecting.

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

Measured on December 29, 2026, with `blood build` (Blood 0.0.26) on macOS arm64 (Apple Silicon). Size, character, line, token, and percentage figures are deterministic for this fixture and binary. Elapsed time varies by run and machine; elapsed time includes reading the input, cleaning, and writing the output.

## Download a prebuilt release

Every tagged release is published on the [GitHub Releases page](https://github.com/ardakaano/kasap/releases/latest).

**macOS 15+ on Apple Silicon (arm64)** — single native binary, about 716 KB, no runtime dependencies beyond the OS:

```sh
curl -fsSL https://github.com/ardakaano/kasap/releases/latest/download/kasap-macos-arm64 -o kasap-macos-arm64
curl -fsSL https://github.com/ardakaano/kasap/releases/latest/download/SHA256SUMS.txt -o SHA256SUMS.txt
shasum -a 256 -c SHA256SUMS.txt
chmod +x kasap-macos-arm64
mv kasap-macos-arm64 kasap
./kasap --version
```

On Linux, verify the checksum with `sha256sum -c SHA256SUMS.txt`. No prebuilt Linux binary is published yet; build it from source below. Release assets are verified with `shasum -a 256 -c SHA256SUMS.txt` before upload, and the same command is a quick integrity check after download.

## Install and build from source

Requirements: Blood 0.0.26 (the compiler version this project was built and tested with) and its host requirements (on macOS, Xcode Command Line Tools). `kasap` has no third-party package dependencies. Because Blood is pre-alpha, a different compiler version may require small source changes.

```sh
# 1. Install Blood if it is not already present
curl -fsSL https://blood-lang.org/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"
blood --version

# 2. From this project's root: run tests and build the release binary
blood test
blood build

# 3. Try it
./kasap --stats ./fixtures/noisy_pricing.md > /dev/null
```

`blood build` writes the native executable to `./kasap`. To put it on your `PATH`:

```sh
mkdir -p "$HOME/.local/bin"
install -m 0755 ./kasap "$HOME/.local/bin/kasap"
# or: install -m 0755 ./kasap /usr/local/bin/kasap
```

The project entry is `kasap.main` in [`package.blood`](./package.blood); the CLI flags and help text are generated by Blood's `@derive(cli.Command)`.

## Usage

```text
kasap [OPTIONS] [FILE]...
```

With no `FILE`, or when a file operand is `-`, input is read from stdin. Multiple files are read in order and joined as one document, with a newline inserted only when the previous file did not end in one. Input must be valid UTF-8.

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
| `-V, --version` | — | Print the version (`0.1.0`). |

`--max-tokens` operates on the post-cleaning text. The estimate is `characters / 4` (integer division, so 4 characters ≈ 1 token). If the cleaned text already fits, nothing is added. If truncation is needed, the marker `[truncated]` plus its newline is counted against the cap; a cap of 0, 1, or 2 tokens cannot fit the marker, so such a truncating request produces empty output.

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
   - Removes image-only lines together with surrounding horizontal whitespace and their line break. Inline images are removed in place, leaving surrounding text.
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

`kasap` is a text filter, not a Markdown renderer or an HTML parser. Link and image detection is syntax-based and does not skip fenced code blocks, so patterns inside code examples are cleaned too. Reference-style links (`[label][id]`), autolinks (`<https://...>`), and arbitrary custom HTML tags are left in place. Image links such as `[![alt](image.png)](url)` become an empty line when images are stripped. Input must already be valid UTF-8.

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

## Tests

```sh
blood test
```

The suite in [`kasap_tests.blood`](./kasap_tests.blood) contains 75 tests covering every pipeline rule, CLI parsing (defaults, every flag, invalid values), Unicode character counts, line counts, stats formatting, empty and already-clean input, and in-memory end-to-end runs through stdin, `-o`, multiple files, and `-`. `blood check` and `blood lint` are also clean.

The fixture is plain Markdown and can be opened or edited directly: [`fixtures/noisy_pricing.md`](./fixtures/noisy_pricing.md). Its content is fictional (Brightstack Labs) and was assembled for this benchmark.

## Project layout

```text
.
├── LICENSE
├── README.md
├── package.blood            # package manifest (no dependencies)
├── main.blood               # CLI, cleaning pipeline, stats, entry point
├── kasap_tests.blood        # 75 unit and integration tests
└── fixtures/
    └── noisy_pricing.md     # 110 KB realistic noisy scraped page
```

## Built with Blood by @anomalyco (early pre-alpha)

Kasap is written entirely in [Blood](https://blood-lang.org/), the native, self-hosted programming language from [@anomalyco](https://github.com/anomalyco). Thank you to the Blood team for building a language that makes a tiny, fast native CLI this pleasant to write.

Blood is **early pre-alpha**: its own documentation warns that it will change a lot and makes no backward-compatibility promises before 1.0. This project was written and tested against **Blood 0.0.26** (`blood 0.0.26 (#26b18274, store vintage #33f2e756)`). A newer or older Blood compiler may need source changes. Blood's compiler and standard library are MIT licensed; see the [@anomalyco/blood repository](https://github.com/anomalyco/blood) for its current status, supported platforms, and security notes. Kasap itself uses no cryptography, TLS, or network access.

## License

[MIT](./LICENSE) © 2026 Kasap contributors.
