# review-with-proof

For: Teams that keep their own build flow.

hlix Clusters. Agent factories as code.

Label a pull request, and the review agent uses your app like a person and records it.

Review only: the review agent runs the app on its own Desktop, uses it as a person would, and records what it did.

## Use it

```bash
hlix auth login
hlix init --template review-with-proof
hlix import
```

`hlix init --template` copies the files below into your folder and checks them. It never overwrites a file. `hlix import` sends the project to the cloud.

## What it needs

- Connectors: The GitHub connector.
- Secrets (names only): None.

## Files

- `.hlix/blueprints/review-only.yaml` has one stage, `review`.
- `.hlix/clusters/review-with-proof/cluster.yaml` extends `coding`, runs only the stage `review` and starts on a pull request labeled `hlix-review`.

## Change it

Change the label under `filter:` in `cluster.yaml`.

After every change, run `hlix cluster validate`. It reads the files on your device and needs no sign-in.
