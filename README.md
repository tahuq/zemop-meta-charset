# zemop-meta-charset

Lint-style meta charset checks for HTML pages, implemented in TypeScript with zero dependencies.

Meta charset checks for HTML pages (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about meta charset
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/zemop-meta-charset/releases) and [wiki](https://github.com/tahuq/zemop-meta-charset/wiki)

## Setup

```sh
npm install github:tahuq/zemop-meta-charset
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx zemop-meta-charset sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |

## The problem

Edge cases drive this project. Example one: heading levels are often skipped, which hurts navigation for screen readers. Example two: relative links resolve against the base element when one is present.

## Checks

- The lang attribute affects hyphenation and screen reader voice.
- A canonical link only helps when it points to a reachable page.
- Inline event handlers block a strict content security policy.
- Browsers repair broken markup differently than strict parsers.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Heading levels are often skipped, which hurts navigation for screen readers. Relative links resolve against the base element when one is present. The lang attribute affects hyphenation and screen reader voice. A canonical link only helps when it points to a reachable page. Inline event handlers block a strict content security policy. Browsers repair broken markup differently than strict parsers.

## Example run

```
[FIXABLE] zemop-meta-charset page=1 heading levels are often skipped, which hurts navigation for
[OK] zemop-meta-charset page=2 relative links resolve against the base element when one is 
[OK] zemop-meta-charset page=3 the lang attribute affects hyphenation and screen reader voi
[WARN] zemop-meta-charset page=4 a canonical link only helps when it points to a reachable pa
[WARN] zemop-meta-charset page=5 inline event handlers block a strict content security policy
[OK] zemop-meta-charset page=6 browsers repair broken markup differently than strict parser
[WARN] zemop-meta-charset page=7 heading levels are often skipped, which hurts navigation for
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Everything is a command-line option. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
