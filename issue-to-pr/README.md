# issue-to-pr

For: Product teams.

hlix Clusters. Agent factories as code.

A labeled GitHub issue, or a Linear issue given to hlix, becomes a pull request that you merge.

A labeled GitHub issue, or a Linear issue given to hlix, starts the built-in `coding` cluster. The result is a pull request. A person merges.

## Use it

```bash
hlix auth login
hlix init --template issue-to-pr
hlix import
```

`hlix init --template` copies the files below into your folder and checks them. It never overwrites a file. `hlix import` sends the project to the cloud.

## What it needs

- Connectors: The GitHub connector. The Linear connector for the Linear trigger.
- Secrets (names only): None. Connectors are connected in the dashboard.

## Files

- `hlix.yml` lists `issue-to-pr`.
- `.hlix/clusters/issue-to-pr/cluster.yaml` extends `coding` and adds two triggers.

## Change it

Change the label under `filter:` in `cluster.yaml`.

After every change, run `hlix cluster validate`. It reads the files on your device and needs no sign-in.
