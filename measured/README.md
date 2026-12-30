# measured

For: Teams that tune their cluster.

hlix Clusters. Agent factories as code.

Every review gets a score, so you can see how well the review agent does its job.

The normal cycle, and each run of the review agent is scored. A benchmark names two requests the review agent is checked on.

## Use it

```bash
hlix auth login
hlix init --template measured
hlix import
```

`hlix init --template` copies the files below into your folder and checks them. It never overwrites a file. `hlix import` sends the project to the cloud.

## What it needs

- Connectors: Nothing beyond your hlix workspace.
- Secrets (names only): None.

## Files

- `.hlix/clusters/measured/scorers/review-quality.md` is the scorer: labels, scores and the passing score.
- `.hlix/clusters/measured/benchmarks/review-basics.yaml` is the benchmark.

## Change it

Add a label to the scorer, or a case to the benchmark.

After every change, run `hlix cluster validate`. It reads the files on your device and needs no sign-in.
