# multi-harness

For: Developers with their own subscriptions.

hlix Clusters. Agent factories as code.

Claude Code builds your work and Codex reviews it.

One harness builds and another reviews: the build agent runs Claude Code and the review agent runs Codex.

## Use it

```bash
hlix auth login
hlix init --template multi-harness
hlix import
```

`hlix init --template` copies the files below into your folder and checks them. It never overwrites a file. `hlix import` sends the project to the cloud.

## What it needs

- Connectors: A Claude Code account and a Codex account connected in the workspace.
- Secrets (names only): None. An agent that uses your own account is not charged to your hlix balance for model use.

## Files

- `.hlix/clusters/multi-harness/agents/senior-engineer.md` sets `harness: claude-code`.
- `.hlix/clusters/multi-harness/agents/review-agent.md` sets `harness: codex`.

## Change it

Use any harness id that `hlix cluster validate` accepts for `harness:`.

After every change, run `hlix cluster validate`. It reads the files on your device and needs no sign-in.
