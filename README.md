# hlix cluster templates

hlix Clusters. Agent factories as code.

A cluster is a team of agents with its own stages, triggers and scorers, written as files. Each folder here is a template you can start from.

## Use one

```bash
hlix auth login
hlix init --template issue-to-pr
hlix import
```

`hlix init --template <name>` copies the template into your folder and checks it. It never overwrites a file. `hlix import` sends the project to the cloud.

## Templates

| Template | For | What it does |
| --- | --- | --- |
| [`agency-client-delivery`](./agency-client-delivery/) | Agencies | Your work is merged only after the client says yes, or your agency answers for the client. |
| [`design-first`](./design-first/) | Agencies and founders | You approve a clickable prototype first, then agents build what it shows. |
| [`errors-to-fix`](./errors-to-fix/) | Product teams | A new error from your monitoring becomes a pull request that fixes it. |
| [`growth-outbound`](./growth-outbound/) | Agencies and founders | Agents research your leads, draft and send outreach, and handle the replies. |
| [`issue-to-pr`](./issue-to-pr/) | Product teams | A labeled GitHub issue, or a Linear issue given to hlix, becomes a pull request that you merge. |
| [`launch`](./launch/) | Founders | Agents build your work, then draft outreach about what shipped for you to launch. |
| [`maintenance`](./maintenance/) | Agencies with retainers | On a schedule, agents update dependencies, fix security problems and check your main code. |
| [`measured`](./measured/) | Teams that tune their cluster | Every review gets a score, so you can see how well the review agent does its job. |
| [`multi-harness`](./multi-harness/) | Developers with their own subscriptions | Claude Code builds your work and Codex reviews it. |
| [`per-package-review`](./per-package-review/) | Bigger teams | Your web and API packages each get their own review, on a Cloud Machine sized for them. |
| [`quickstart`](./quickstart/) | Everyone | The standard hlix team of agents plans, builds, reviews and merges your work. |
| [`review-with-proof`](./review-with-proof/) | Teams that keep their own build flow | Label a pull request, and the review agent uses your app like a person and records it. |

Each folder has its own README: what it needs, the files it holds and how to change it. After every change, run `hlix cluster validate`. It reads the files on your device and needs no sign-in.

## License

Apache License 2.0. Copyright 2026 Hlix, Inc. Templates are made to be copied into your own repository.

## Contact

Hlix, Inc., 28 Geary Street, Suite 650, San Francisco, CA 94108, United States.

- General: hello@hlix.ai
- Help: support@hlix.ai
- Security reports: security@hlix.ai
