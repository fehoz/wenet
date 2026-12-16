# wenet

This repository holds wenet, a dependency-free TypeScript helper that makes salt score on checksums and digests predictable.

wenet: compact hash utility for salt score (typescript)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about salt score
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/wenet/releases) and [wiki](https://github.com/fehoz/wenet/wiki)

## Why

Two details cause most bugs here. First, hex digests may be upper or lower case for the same value. Second, base64 and base64url encodings differ in two characters and padding.

## Install

```sh
npm install github:fehoz/wenet
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx wenet input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N digests |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |

## Edge cases it handles

- Truncated digests are common in UIs but weaker.
- The same file hashed in text mode on Windows can differ.
- Line-ending conversion changes the hash of a text file.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my checksums and digests?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Hex digests may be upper or lower case for the same value. Base64 and base64url encodings differ in two characters and padding. Truncated digests are common in UIs but weaker. The same file hashed in text mode on Windows can differ. Line-ending conversion changes the hash of a text file. SRI strings prefix the algorithm name, which plain digests lack.

## Example report

```
wenet: digest 1: fix - hex digests may be upper or lower case for the same value
wenet: digest 2: ok - base64 and base64url encodings differ in two characters and 
wenet: digest 3: fix - truncated digests are common in UIs but weaker
wenet: digest 4: fix - the same file hashed in text mode on Windows can differ
wenet: digest 5: fix - line-ending conversion changes the hash of a text file
wenet: digest 6: ok - SRI strings prefix the algorithm name, which plain digests l
wenet: digest 7: ok - hex digests may be upper or lower case for the same value
wenet: digest 8: fix - base64 and base64url encodings differ in two characters and 
wenet: digest 9: warn - truncated digests are common in UIs but weaker
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
