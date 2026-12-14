# kekaw

Lint-style v7 time checks for UUIDs and IDs, implemented in TypeScript with zero dependencies.

V7 time checks for UUIDs and IDs (typescript, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Quick start

```sh
npx kekaw sample.uuid
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.uuid"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: uppercase and lowercase hex forms denote the same UUID; and separately, byte order of UUIDs differs in some Microsoft formats.

## Setup

```sh
npm install github:tahuq/kekaw
```

Zero dependencies; requires Node 20 or newer.

## Checks

- UUID version 7 is time-ordered, version 4 is random.
- Some systems store UUIDs with braces or without hyphens.
- ULIDs use Crockford base32 and sort lexically by time.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N identifiers |
| `--no-output` | only the exit status matters |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Does it touch the original UUIDs and IDs?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Uppercase and lowercase hex forms denote the same UUID. Byte order of UUIDs differs in some Microsoft formats. UUID version 7 is time-ordered, version 4 is random. Some systems store UUIDs with braces or without hyphens. ULIDs use Crockford base32 and sort lexically by time. The nil UUID (all zeros) often slips through validation.

## Example run

```
[FIXABLE] kekaw identifier=1 uppercase and lowercase hex forms denote the same UUID
[FIXABLE] kekaw identifier=2 byte order of UUIDs differs in some Microsoft formats
[WARN] kekaw identifier=3 UUID version 7 is time-ordered, version 4 is random
[WARN] kekaw identifier=4 some systems store UUIDs with braces or without hyphens
[FIXABLE] kekaw identifier=5 ULIDs use Crockford base32 and sort lexically by time
[OK] kekaw identifier=6 the nil UUID (all zeros) often slips through validation
[OK] kekaw identifier=7 uppercase and lowercase hex forms denote the same UUID
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted.

## Releases

- No release yet.
