# growth-outbound

For: Agencies and founders.

hlix Clusters. Agent factories as code.

Agents research your leads, draft and send outreach, and handle the replies.

A cluster with no code: research, drafts, approval, sending, follow-ups and replies. It extends the built-in `growth` cluster, so it shows campaigns, leads and the inbox.

## Use it

```bash
hlix auth login
hlix init --template growth-outbound
hlix import
```

`hlix init --template` copies the files below into your folder and checks them. It never overwrites a file. `hlix import` sends the project to the cloud.

## What it needs

- Connectors: A mailbox connected in the workspace for sending.
- Secrets (names only): None.

## Files

- `hlix.yml` lists `outbound`.
- `.hlix/clusters/outbound/cluster.yaml` extends `growth`.
- `.hlix/clusters/outbound/agents/research-agent.md` adds to the research agent.

## Change it

A campaign's own setting decides whether its first drafts and its answers wait for a person; a file does not.

After every change, run `hlix cluster validate`. It reads the files on your device and needs no sign-in.
