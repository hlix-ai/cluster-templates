# design-first

For: Agencies and founders.

hlix Clusters. Agent factories as code.

You approve a clickable prototype first, then agents build what it shows.

The design agent makes a clickable prototype on the canvas and never builds the app. A person approves it with the approval `prototype_ok`. Then the plan agent, a build agent and a review agent build what the prototype shows, and the project manager merges it.

## Use it

```bash
hlix auth login
hlix init --template design-first
hlix import
```

`hlix init --template` copies the files below into your folder and checks them. It never overwrites a file. `hlix import` sends the project to the cloud.

## What it needs

- Connectors: Nothing beyond your hlix workspace.
- Secrets (names only): None.

## Files

- `.hlix/blueprints/design-first.yaml` has the stages `design`, `approve`, `plan`, `build`, `review` and `merge`. The agents after `approve` are the ones `coding` already has.
- `.hlix/clusters/design-first/agents/design-agent.md` is the design agent.
- `.hlix/clusters/design-first/cluster.yaml` extends `coding`.

## Change it

Say in `design-agent.md` how big a prototype may be.

After every change, run `hlix cluster validate`. It reads the files on your device and needs no sign-in.
