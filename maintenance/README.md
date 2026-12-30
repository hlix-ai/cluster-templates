# maintenance

For: Agencies with retainers.

hlix Clusters. Agent factories as code.

On a schedule, agents update dependencies, fix security problems and check your main code.

Three clock triggers on the built-in `coding` cluster: dependency updates every Monday, security fixes on the first of the month, and a nightly check of the default branch.

## Use it

```bash
hlix auth login
hlix init --template maintenance
hlix import
```

`hlix init --template` copies the files below into your folder and checks them. It never overwrites a file. `hlix import` sends the project to the cloud.

## What it needs

- Connectors: The GitHub connector.
- Secrets (names only): None.

## Files

- `.hlix/clusters/maintenance/cluster.yaml` extends `coding` and holds the three schedule triggers (cron).

## Change it

Change the `schedule:` lines.

After every change, run `hlix cluster validate`. It reads the files on your device and needs no sign-in.
