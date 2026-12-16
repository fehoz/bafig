# bafig

This repository holds bafig, a dependency-free TypeScript helper that makes sri format on checksums and digests predictable.

bafig: compact hash utility for sri format (typescript)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about sri format
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/bafig/releases) and [wiki](https://github.com/fehoz/bafig/wiki)

## Why

Two details cause most bugs here. First, base64 and base64url encodings differ in two characters and padding. Second, the same file hashed in text mode on Windows can differ.

## Usage

```sh
npx bafig input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Line-ending conversion changes the hash of a text file.
- Hex digests may be upper or lower case for the same value.
- Truncated digests are common in UIs but weaker.

## Install

```sh
npm install github:fehoz/bafig
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N digests |
| `--stdin` | read from standard input instead of a file |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

Base64 and base64url encodings differ in two characters and padding. The same file hashed in text mode on Windows can differ. Line-ending conversion changes the hash of a text file. Hex digests may be upper or lower case for the same value. Truncated digests are common in UIs but weaker. SRI strings prefix the algorithm name, which plain digests lack.

## Example report

```
bafig: digest 1: warn - base64 and base64url encodings differ in two characters and 
bafig: digest 2: ok - the same file hashed in text mode on Windows can differ
bafig: digest 3: fix - line-ending conversion changes the hash of a text file
bafig: digest 4: fix - hex digests may be upper or lower case for the same value
bafig: digest 5: ok - truncated digests are common in UIs but weaker
bafig: digest 6: warn - SRI strings prefix the algorithm name, which plain digests l
bafig: digest 7: warn - base64 and base64url encodings differ in two characters and 
bafig: digest 8: warn - the same file hashed in text mode on Windows can differ
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Errors go to stderr and findings to stdout. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
