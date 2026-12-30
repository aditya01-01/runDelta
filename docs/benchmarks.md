# Proposal for repeated benchmarks

This [proposal for #9](https://github.com/adityaprasad-01/runDelta/issues/9)
keeps `record` and `compare` single-run. All examples below are illustrative.

## Make every execution explicit

```sh
rundelta benchmark --warmup 1 --runs 5 -- python example.py
```

Require a positive integer for `--runs` and a command after `--`. Accept a
nonnegative integer for `--warmup` (default 0). Validate the arguments and
flush the first two lines below before launching anything.

```text
Will run python example.py 6 times (1 warmup + 5 measured).
All executions share this directory and may overwrite files.
Measured wall times: 0.120  0.110  0.480  0.130  0.100 s
Saved B1  median 0.120 s  min 0.100 s  max 0.480 s
```

Call `runner.execute` sequentially with the same arguments. Even a warmup
can append to a file or send a request. Only repeat safe commands. Use a
disposable directory for writes. Leave files in place even on failure.
Defer file snapshots and custom metrics.

Discard warmup times. Take the median of unrounded wall times including
startup, averaging the middle pair for even counts. Show the observed
range to expose slow samples like 0.480 s. For one sample, show its time
as the median and `spread n/a`.

## Stop on the first failure

```text
Will run python example.py 6 times (1 warmup + 5 measured).
All executions share this directory and may overwrite files.
Measured run 3 of 5 failed (exit 7). Stopped after 4 executions.
Saved B2  incomplete (2 successful measurements)
```

Stop even during warmup. Return the child's nonzero exit code or 2 for
launch or capture errors. Never retry or compute a partial median.

## Save and compare series

Store each series as one immutable row in a separate SQLite history table.
Keep the command, start time, requested counts, successful measured times
in order and outcome. For failures include the phase, index and error.
`rundelta history --benchmarks` would list series with IDs like `B1`.
Leave run IDs and named baselines untouched.

Given a later successful series B3, `rundelta diff B1 B3` would compare
saved medians and ranges without rerunning anything. Show both commands
and counts, warning if they differ. A B3 median of 0.090 s gives a change
of −25.0% from B1. Use seconds when the first median is zero. Reject
incomplete series or a mix of run and series IDs with exit 2.

## Deterministic tests

- Stub `execute` with a 9 s warmup and the five times above. Check the
  warning precedes six identical calls and the summary matches B1.
  Also check one sample and a median of 3 s for `[4, 2]`.
- Expect zero calls for invalid counts, one for warmup failure and four
  for B2. Check exit codes and absence of a median.
- In a temporary project, have the stub append a line per call. Check six
  lines after B1 and ten after B2. Reopen history, verify the baseline
  stayed fixed and diff B1 and B3 in both directions with zero calls.
