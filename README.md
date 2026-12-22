# weruf

Semantic version range checker: the weruf CLI examines release numbers for trouble in how caret notation widens, then signals the outcome through its exit status.

In weruf you have a TypeScript program that spells out what a caret range admits.


## Further material

- USAGE.md walks through switches and status values
- DESIGN.md says what is deliberately included and how reports are shaped
- FAQ.md collects recurring puzzles about caret ranges
- CHANGELOG.md records how one release differs from the last
- EXAMPLES.md shows sample version lists beside their output
- packaged releases and a wiki belong to the gomyx/weruf project

## Why it exists

Here is the context. A candidate or beta build ranks lower than the finished release sharing its numbers. Also, when the leading number is zero, a caret allows far less movement than it does from major version one upward.

## Installation

```sh
npm i -g gomyx/weruf
```

One file holds everything and no outside packages are pulled in. It runs under Node from version 20.

## Invocation

```sh
npx --yes weruf versions.txt
```

Use from a script of your own:

```ts
import * as weruf from "weruf";

const status = weruf.run(["versions.txt", "--format", "ndjson"]);
process.exit(status);
```

A status of 0 is success, 1 means remarks were made, and 4 means the list of versions was unreadable.

## Command switches

| Option | Behaviour |
|---|---|
| `--format ndjson` | print findings as individual JSON lines |
| `--write` | emit a mended file called <input>.fixed |
| `--fail-fast` | end processing on the first complaint |
| `--silent` | hide all messages and rely upon the status |

## Problems it reports

- A numeric part may not begin with a superfluous zero.
- Whatever follows the plus sign plays no role when ranking versions.
- Among prerelease labels, those made of digits are ordered by value and the rest by character order.

## Common queries

**Could it change the file holding my versions?**
It will not. The `--write` switch puts results into a new file and keeps your source intact.

**Why a single source file?**
Copying it into a project is painless, and reading it through takes only minutes.

**Is output order stable?**
Items are listed by where they appear, then by rule.


## Current shortcomings

A badly formed version is pointed out and left for you to correct.

## Contributing

Pull requests that include a reproducing sample go through without friction.

## Background on versioning

Anything tagged as a prerelease precedes the plain release of identical major, minor and patch numbers. The caret operator behaves one way for 0.x and another for 1.x onwards. Writing 01 where 1 belongs breaks the specification. Two builds differing only in metadata have equal rank. Identifiers like 9 and 10 in a prerelease compare as numbers, whereas words compare alphabetically. Git tags often start with the letter v, which the formal SemVer syntax does not contain.

## What the report looks like

```
1) Info. weruf observed that anything tagged as a prerelease precedes the plain release of identical major, minor and patch numbers
2) Good. weruf observed that the caret operator behaves one way for 0.x and another for 1.x onwards
3) Good. weruf observed that writing 01 where 1 belongs breaks the specification
4) Info. weruf observed that two builds differing only in metadata have equal rank
5) Info. weruf observed that identifiers like 9 and 10 in a prerelease compare as numbers, whereas words compare alphabetically
```

## Verification

Saved examples cover the rules one by one, and each expected report must be reproduced exactly. New examples arrive whenever a defect is closed.

## Design decisions

The report itself goes to stdout and trouble messages go to stderr. Lenient behaviour has to be requested with a switch. Where meaning is uncertain, the tool raises it instead of choosing.

## Release notes

- History opens at tag v0.1.0.
