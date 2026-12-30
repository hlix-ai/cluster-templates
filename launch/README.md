# launch

For: Founders.

hlix Clusters. Agent factories as code.

Agents build your work, then draft outreach about what shipped for you to launch.

Two clusters work together: `coding` builds and merges, and `launch` extends the built-in `growth` cluster. When a `coding` cycle merges into the preview, one research run starts. It drafts outreach about what shipped. You read the drafts and launch a campaign. New drafts replace the drafts you did not launch. The growth cluster handles the replies.

## Use it

```bash
hlix auth login
hlix init --template launch
hlix import
```

`hlix init --template` copies the files below into your folder and checks them. It never overwrites a file. `hlix import` sends the project to the cloud.

## What it needs

- Connectors: A mailbox connected in the workspace for sending.
- Secrets (names only): None.

## Files

- `hlix.yml` lists `coding` and `launch`.
- `.hlix/clusters/launch/cluster.yaml` extends `growth` and adds one trigger, on the merge of a `coding` cycle.
- `.hlix/clusters/launch/agents/write-agent.md` adds to the write agent.

## Change it

A campaign's own setting decides whether its first drafts and its answers wait for a person; a file does not.

After every change, run `hlix cluster validate`. It reads the files on your device and needs no sign-in.
