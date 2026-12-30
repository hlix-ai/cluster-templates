# agency-client-delivery

For: Agencies.

hlix Clusters. Agent factories as code.

Your work is merged only after the client says yes, or your agency answers for the client.

The normal cycle, then the cycle waits for the client's yes before the agency merges. The client answers the approval `client_ok` in the portal, under Actions needed. An agency member can answer in the client's place. With no client on the project, the approval goes to the agency. When the client says no, the client's note goes back to the cycle and the work is built again.

## Use it

```bash
hlix auth login
hlix init --template agency-client-delivery
hlix import
```

`hlix init --template` copies the files below into your folder and checks them. It never overwrites a file. `hlix import` sends the project to the cloud.

## What it needs

- Connectors: Nothing beyond your hlix workspace. Invite your client to the project, so they can answer in the client portal.
- Secrets (names only): None.

## Files

- `.hlix/blueprints/client-delivery.yaml` is a copy of the normal cycle with one more stage, `client-review`, that holds the approval `client_ok`.
- `.hlix/clusters/client-delivery/cluster.yaml` extends `coding` and uses that blueprint.

## Change it

The final merge into the main branch still waits for a person; a file cannot change that.

After every change, run `hlix cluster validate`. It reads the files on your device and needs no sign-in.
