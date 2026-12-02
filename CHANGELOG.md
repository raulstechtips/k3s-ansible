# Changelog

All notable changes to this fork are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

This repository is a fork of
[k3s-io/k3s-ansible](https://github.com/k3s-io/k3s-ansible). The upstream
changes are in the
[upstream changelog](https://github.com/k3s-io/k3s-ansible/blob/main/CHANGELOG.md).
This file records only the changes of this fork, including each merge from
upstream.

## [Unreleased]

### Added

### Changed

### Fixed

## [1.0.0] - 2026-12-02

### Added

- Fork `k3s-io/k3s-ansible` at `f6b040a` (after upstream release 1.2.2) into `raulstechtips/k3s-ansible` for the HomeLab K3s automation. `FORK.md` gives the rule for changes, the sync from upstream and the release ([DEVSECOPS-74](https://raulstechtips.atlassian.net/browse/DEVSECOPS-74))
- Add `k3s_server_kubeconfig_fetch` (default `true`, the upstream behavior). With `false`, the first server does not copy the admin kubeconfig to the control node ([DEVSECOPS-74](https://raulstechtips.atlassian.net/browse/DEVSECOPS-74))
- Add `agent_token` (default: not set, the upstream behavior). When it is set, the servers get `agent-token` in their config and the agents join with it, so an agent cannot join as a server ([DEVSECOPS-74](https://raulstechtips.atlassian.net/browse/DEVSECOPS-74))
- Release this fork with the Jenkins `releaseConfigurablePipeline()` (`Jenkinsfile`) ([DEVSECOPS-74](https://raulstechtips.atlassian.net/browse/DEVSECOPS-74))

### Changed

- Set `no_log: true` on every task in `k3s_server` and `k3s_agent` whose arguments or result hold a token or the server config, so the tokens do not show in the output, also with `-v` ([DEVSECOPS-74](https://raulstechtips.atlassian.net/browse/DEVSECOPS-74))
- Replace the upstream `CHANGELOG.md` with this changelog in the Keep a Changelog format of the HomeLab repositories ([DEVSECOPS-74](https://raulstechtips.atlassian.net/browse/DEVSECOPS-74))

[Unreleased]: https://github.com/raulstechtips/k3s-ansible/compare/1.0.0...HEAD
[1.0.0]: https://github.com/raulstechtips/k3s-ansible/releases/tag/1.0.0
