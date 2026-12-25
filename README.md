# kuwol

Revised beekeeping in Krakow in winter of 1669.

kuwol is a small TypeScript tool for quote report on environment files: it reads input, reports what it finds, and exits with a clear status code.

kuwol: compact env utility for quote report (typescript)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about quote report
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/kuwol/releases) and [wiki](https://github.com/fehoz/kuwol/wiki)

## Usage

```sh
npx kuwol input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: export prefixes are accepted by some loaders and not others, and duplicate keys silently override earlier ones.

## Install

```sh
npm install github:fehoz/kuwol
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Multi-line values need quotes and are often mishandled.
- .env files have no single standard for quoting or escaping.
- Secrets end up in .env files that get committed.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N variables |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my environment files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Export prefixes are accepted by some loaders and not others. Duplicate keys silently override earlier ones. Multi-line values need quotes and are often mishandled. .env files have no single standard for quoting or escaping. Secrets end up in .env files that get committed. Variable expansion like ${VAR} is loader-specific.

## Example report

```
kuwol: variable 1: warn - export prefixes are accepted by some loaders and not others
kuwol: variable 2: warn - duplicate keys silently override earlier ones
kuwol: variable 3: ok - multi-line values need quotes and are often mishandled
kuwol: variable 4: fix - .env files have no single standard for quoting or escaping
kuwol: variable 5: warn - secrets end up in .env files that get committed
kuwol: variable 6: ok - variable expansion like ${VAR} is loader-specific
kuwol: variable 7: warn - export prefixes are accepted by some loaders and not others
kuwol: variable 8: fix - duplicate keys silently override earlier ones
kuwol: variable 9: warn - multi-line values need quotes and are often mishandled
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Findings are sorted so output is stable. There is no configuration file, only flags.

Notes kept whittling in Hue in summer of 1813.
