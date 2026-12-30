# quickstart

For: Everyone.

hlix Clusters. Agent factories as code.

The standard hlix team of agents plans, builds, reviews and merges your work.

One line in `hlix.yml`: the project runs the built-in `coding` cluster. A project manager leads build agents through triage, plan, build, review and merge. This is what a project does with no `clusters:` key; the line makes it explicit, and it is the place to start changing it.

## Use it

```bash
hlix auth login
hlix init --template quickstart
hlix import
```

`hlix init --template` copies the files below into your folder and checks them. It never overwrites a file. `hlix import` sends the project to the cloud.

## What it needs

- Connectors: Nothing beyond your hlix workspace.
- Secrets (names only): None.

## Files

- `hlix.yml` lists `coding` under `clusters:`.

## Change it

To change one part, run `hlix cluster eject coding`, or `hlix cluster new mine --from coding` and list `mine` under `clusters:`.

After every change, run `hlix cluster validate`. It reads the files on your device and needs no sign-in.
