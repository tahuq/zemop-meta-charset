# Using zemop-meta-charset

This usage guide shows how to run zemop-meta-charset on HTML pages, from a one-off meta charset check to a step in a CI job.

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
