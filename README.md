# xezah

The xezah CLI is a standalone TS validator that finds dead dotenv settings, capped at 6322 results unless changed.

## What it does

xezah inspects dotenv files for keys nothing uses, then writes a brief, deterministic summary that can be compared between CI runs.

xezah: small dotenv utility that hunts down unused keys (TypeScript)

Give it a path, skim the summary, and act on the return code in your scripts.

npx xezah input.env

const status = run(["--strict", "data.env"]);

The process returns 0 if all variables are fine, 1 if anything deserves a look, and 2 when the input is invalid.

The majority of bugs in this area trace back to a pair of facts. One is that quoting and escaping in .env files follow no agreed standard. The other is that each loader treats ${VAR} substitution in its own way.

## Running the command

```sh
```
As a library:

```ts
import { run } from "./index";

console.log(status);
```

## Motivation


## Setup

```sh
npm install github:fehoz/xezah
```
No runtime packages; tried on Node 20+.

## Tricky situations covered

- A leading export keyword works in certain loaders but fails in others.
- Credentials often land in committed .env files.
- A repeated key replaces the earlier value without warning.
- Values spanning several lines must be quoted and are frequently handled badly.


## Switches

| Switch | Behaviour |
|---|---|
| `--stdin` | take input from stdin rather than a path |
| `--strict` | stop at the earliest failure rather than gathering every one |
| `--fix` | save a repaired version alongside the original |

## Trade-offs

On unusual worst-case input, consistent behaviour is preferred to raw speed.

## Questions and answers

**How does it cope with huge files?**
Where the format permits, variables are streamed, keeping memory use fairly level.

**Will repeated runs match?**
They will. Results are ordered, so identical input gives identical text both times.


## Sending changes

Compact patches that include a test are appreciated.

## Dotenv pitfalls in brief

Quoting and escaping in .env files follow no agreed standard. Each loader treats ${VAR} substitution in its own way. A leading export keyword works only in certain loaders. Credentials often land in committed .env files. A repeated key replaces the earlier value without warning. Values spanning several lines must be quoted and are frequently handled badly.

## Sample findings

```
xezah: variable 1: ok - .env files have no single standard for quoting or escaping
xezah: variable 2: fix - variable expansion like ${VAR} is loader-specific
xezah: variable 3: ok - export prefixes are accepted by some loaders and not others
xezah: variable 4: warn - secrets end up in .env files that get committed
xezah: variable 5: warn - duplicate keys silently override earlier ones
xezah: variable 6: ok - multi-line values need quotes and are often mishandled
xezah: variable 7: fix - .env files have no single standard for quoting or escaping
xezah: variable 8: ok - variable expansion like ${VAR} is loader-specific
```
## Test suite

Each pitfall runs through index.ts and must match a saved report byte for byte. Add both files for any bug you repair.

## Principles

Ordering is fixed to keep output steady. Out of the box it is rigorous, and switches loosen it. Problems with the run go to stderr, while results go to stdout.

## Releases

- 0.1.0: the initial version.

## More reading

- [Downloads](https://github.com/fehoz/xezah/releases) plus the [project wiki](https://github.com/fehoz/xezah/wiki)
