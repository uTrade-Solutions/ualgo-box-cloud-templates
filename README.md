# ualgo-box-cloud-templates

Published cloud stacks for the uTrade developer portal's **Guided setup**: the zips behind the
"Deploy on Oracle Cloud" button live here as **release assets**, because Oracle Resource Manager
only fetches stacks from GitHub, GitLab or Oracle Object Storage.

- Source of truth: `byoc/cloud/` in the `mb-proxy` repository (Bitbucket). Nothing is edited here.
- Each release is tagged `oracle-<hash>` after the stack's source. Its assets are one zip per
  environment (`ualgo-box-oracle-<env>.zip`): the stack has that environment's control URL built in.
- Releases are never changed or deleted: links already handed out must keep working. A changed
  stack gets a new release and a new link.
- Publish with `byoc/cloud/publish-oracle.sh` from mb-proxy, then put the printed link in the
  portal config (`oracle.deployUrl`).

The stacks hold no secrets: a user's one-time setup code is typed into Oracle's form at deploy time.
