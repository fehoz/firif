# tegoz

tegoz is a small TypeScript tool for sha1 watch on checksums and digests: it reads input, reports what it finds, and exits with a clear status code.

tegoz: compact hash utility for sha1 watch (typescript)


## Links

- [Releases](https://github.com/fehoz/firif/releases) and [wiki](https://github.com/fehoz/firif/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: line-ending conversion changes the hash of a text file, and SRI strings prefix the algorithm name, which plain digests lack.

## Usage

```sh
npx tegoz input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Base64 and base64url encodings differ in two characters and padding.
- The same file hashed in text mode on Windows can differ.
- Truncated digests are common in UIs but weaker.
- Hex digests may be upper or lower case for the same value.

## Install

```sh
npm install github:fehoz/firif
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |

## Limitations

It does not try to repair every malformed digest; it reports what it cannot handle.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Line-ending conversion changes the hash of a text file. SRI strings prefix the algorithm name, which plain digests lack. Base64 and base64url encodings differ in two characters and padding. The same file hashed in text mode on Windows can differ. Truncated digests are common in UIs but weaker. Hex digests may be upper or lower case for the same value.

## Example report

```
tegoz: digest 1: fix - line-ending conversion changes the hash of a text file
tegoz: digest 2: fix - SRI strings prefix the algorithm name, which plain digests l
tegoz: digest 3: warn - base64 and base64url encodings differ in two characters and 
tegoz: digest 4: warn - the same file hashed in text mode on Windows can differ
tegoz: digest 5: warn - truncated digests are common in UIs but weaker
tegoz: digest 6: fix - hex digests may be upper or lower case for the same value
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
