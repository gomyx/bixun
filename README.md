# kocij

This repository holds kocij, a dependency-free TypeScript helper that makes img guard on Markdown files predictable.

kocij: compact md utility for img guard (typescript)


## Links

- [Releases](https://github.com/gomyx/bixun/releases) and [wiki](https://github.com/gomyx/bixun/wiki)

## Install

```sh
npm install github:gomyx/bixun
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx kocij input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N files |

## Why

The tool exists because fenced code blocks can use backticks or tildes, and the fence length matters. A related trap is that heading anchors differ between renderers when titles contain punctuation or emoji.

## Edge cases it handles

- Trailing double spaces create hard line breaks that editors often strip.
- CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.
- Setext headings (underlined with === or ---) are easy to miss with a regex.
- HTML blocks inside Markdown switch the parser into a different mode.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams files where the format allows, so memory stays roughly flat.


## Contributing

Small pull requests with a test case are welcome.

## Background

Fenced code blocks can use backticks or tildes, and the fence length matters. Heading anchors differ between renderers when titles contain punctuation or emoji. Trailing double spaces create hard line breaks that editors often strip. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. Setext headings (underlined with === or ---) are easy to miss with a regex. HTML blocks inside Markdown switch the parser into a different mode.

## Example report

```
kocij: file 1: fix - fenced code blocks can use backticks or tildes, and the fenc
kocij: file 2: fix - heading anchors differ between renderers when titles contain
kocij: file 3: warn - trailing double spaces create hard line breaks that editors 
kocij: file 4: fix - CommonMark and GitHub Flavored Markdown disagree on some lis
kocij: file 5: warn - setext headings (underlined with === or ---) are easy to mis
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
