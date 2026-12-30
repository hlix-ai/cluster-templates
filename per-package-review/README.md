# per-package-review

For: Bigger teams.

hlix Clusters. Agent factories as code.

Your web and API packages each get their own review, on a Cloud Machine sized for them.

A review for each package, each on a machine sized for it: a standard one for `web`, a large one for `api`. The blueprint nests a second blueprint for the package reviews.

## Use it

```bash
hlix auth login
hlix init --template per-package-review
hlix import
```

`hlix init --template` copies the files below into your folder and checks them. It never overwrites a file. `hlix import` sends the project to the cloud.

## What it needs

- Connectors: Nothing beyond your hlix workspace.
- Secrets (names only): None.

## Files

- `.hlix/runtimes/web-package.yaml` and `api-package.yaml` are the two runtimes.
- `.hlix/blueprints/per-package-review.yaml` is the cycle; its stage `review` uses `.hlix/blueprints/package-review.yaml`.
- `.hlix/clusters/per-package-review/agents/` holds one review agent for each package.

## Change it

Add a package: one runtime, one review agent, one stage in `package-review.yaml`.

After every change, run `hlix cluster validate`. It reads the files on your device and needs no sign-in.
