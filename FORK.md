# raulstechtips/k3s-ansible

This repository is a fork of
[k3s-io/k3s-ansible](https://github.com/k3s-io/k3s-ansible). The HomeLab
`k3s-automation-service` repository pins it by release tag in its
`requirements.yml` and uses the `k3s_server` and `k3s_agent` roles for the
bootstrap and for the worker addition. K3s upgrades do not use this fork:
System Upgrade Controller does them through Argo CD.

## Rule for changes

Every change is a variable whose default is the upstream behavior. Our
inventory sets the value that we need. So a playbook that does not set the
variable works the same as with upstream, and a sync from upstream conflicts
only near the lines that we changed.

`no_log` is the one exception: it only hides values in the output, so it is
always on.

## Changes from upstream

| Change | Variable | Upstream default | Where |
|---|---|---|---|
| Do not copy the admin kubeconfig to the control node | `k3s_server_kubeconfig_fetch` | `true` | `roles/k3s_server` |
| Separate agent token: the servers get `agent-token`, and the agents join with it | `agent_token` | not set (agents join with `token`) | `roles/k3s_server`, `roles/k3s_agent` |
| `no_log: true` on every task whose arguments or result hold a token or the server config | none | n/a | `roles/k3s_server`, `roles/k3s_agent` |

`k3s_server_config_mode` (the mode of `/etc/rancher/k3s/config.yaml`) is
already upstream. Set it to `"0600"`, because the file holds the tokens.

## Sync from upstream

1. `git remote add upstream https://github.com/k3s-io/k3s-ansible.git`
   (once).
2. `git fetch upstream main`, then merge `upstream/main` into a new branch.
   Do not fetch the upstream tags: this fork has its own release tags.
3. Resolve the conflicts:
   - In the roles, keep the upstream change and our variable.
   - In `CHANGELOG.md`, always keep our file: `git checkout --ours CHANGELOG.md`.
     The upstream changes stay in the upstream changelog.
4. Add a line under `## [Unreleased]` in `CHANGELOG.md`, for example
   "Merge upstream `k3s-io/k3s-ansible` at `<sha>` (upstream release 1.2.3)",
   and open a pull request.

## Releases

`CHANGELOG.md` records only the changes of this fork, in the Keep a Changelog
format of the other HomeLab repositories. Add each change under
`## [Unreleased]` in the same pull request.

To make a release, open the `main` job of this repository in Jenkins, click
**Build with Parameters**, and set `RELEASE_VERSION` (`X.Y.Z`, higher than the
latest tag of this fork). The `releaseConfigurablePipeline()` job releases
`CHANGELOG.md`, commits `release: X.Y.Z` to `main`, and pushes the tag
`X.Y.Z`. A tag never moves and never gets deleted.
