# Using wenet

This usage guide shows how to run wenet on checksums and digests, from a one-off salt score check to a step in a CI job.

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
