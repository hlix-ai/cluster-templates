# errors-to-fix

For: Product teams.

hlix Clusters. Agent factories as code.

A new error from your monitoring becomes a pull request that fixes it.

A new error reported by monitoring starts the built-in `coding` cluster. The result is a pull request that fixes it.

## Use it

```bash
hlix auth login
hlix init --template errors-to-fix
hlix import
```

`hlix init --template` copies the files below into your folder and checks them. It never overwrites a file. `hlix import` sends the project to the cloud.

## What it needs

- Connectors: The PostHog connector and the GitHub connector.
- Secrets (names only): None.

## Files

- `.hlix/clusters/errors-to-fix/cluster.yaml` extends `coding` and adds one trigger.

## Change it

Change the `prompt:` of the trigger to say how you want the fix.

After every change, run `hlix cluster validate`. It reads the files on your device and needs no sign-in.
