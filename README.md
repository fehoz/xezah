# xezah

xezah checks environment files for unused keys problems and prints a short, stable report you can diff in CI.

xezah: compact env utility for unused keys (typescript)


## Links

- [Releases](https://github.com/fehoz/xezah/releases) and [wiki](https://github.com/fehoz/xezah/wiki)

## Usage

```sh
npx xezah input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 4 on bad input.

## Why

Two details cause most bugs here. First, .env files have no single standard for quoting or escaping. Second, variable expansion like ${VAR} is loader-specific.

## Install

```sh
npm install github:fehoz/xezah
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Export prefixes are accepted by some loaders and not others.
- Secrets end up in .env files that get committed.
- Duplicate keys silently override earlier ones.
- Multi-line values need quotes and are often mishandled.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**What about very large inputs?**
It streams variables where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Small pull requests with a test case are welcome.

## Background

.env files have no single standard for quoting or escaping. Variable expansion like ${VAR} is loader-specific. Export prefixes are accepted by some loaders and not others. Secrets end up in .env files that get committed. Duplicate keys silently override earlier ones. Multi-line values need quotes and are often mishandled.

## Example report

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

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Defaults are strict; flags relax them. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
