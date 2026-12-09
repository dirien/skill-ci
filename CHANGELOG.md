# Changelog

All notable changes to skill-ci. The controller, runner, sandbox image and Helm chart share one version. The [GitHub releases](https://github.com/dirien/skill-ci/releases) carry the full list of commits, binaries, checksums and SBOMs of each version.

## Unreleased

- Reporting UI: lint with Oxlint (`oxlint --type-aware`, rules in `ui/.oxlintrc.json`) instead of ESLint and typescript-eslint, and typecheck with TypeScript 7.0.2. typescript-eslint supports TypeScript below 6.1 only. The migrated rules cover ESLint's recommended set and all 43 rules of typescript-eslint's `recommendedTypeChecked`; `react/no-danger` replaces the `no-restricted-syntax` ban on `dangerouslySetInnerHTML`. Lint runs in under a second.
- Hand-pinned versions that Dependabot does not update, each on the newest release that was at least 14 days old on 2026-12-09:
  - Agent Sandbox v1.0.12 (was v1.0.9).
  - goharbor Helm chart 1.19.5, Harbor 2.15.5 (was 1.19.4, Harbor 2.15.4).
  - kube-prometheus-stack chart 93.11.0, Prometheus Operator 0.95.2 (was 92.10.1, operator 0.94.1). Helm does not upgrade the operator CRDs: on a cluster that runs the stack already, apply the 0.95.2 CRDs before the upgrade (`deploy/README.md`, step 5).
  - ORAS toolbox image v1.4.0 (was v1.3.0).
  - curl image of the toolbox and the Harbor setup Job 8.23.0 (was 8.14.1).
  - Runner image: ORAS 1.4.0 (was 1.3.0).
  - Runner image: kubernetes Python client 37.0.3 (was 37.0.1).
  - Runner image: hubble CLI 1.20.4 (was 1.20.2).
  - Runner image: Semgrep 1.187.0 (was 1.183.0).
  - Runner image: SkillSpector v2.13.7 (was v2.12.0).
  - Sandbox image: nvm v0.41.0 and Node.js 22.23.5 (was v0.40.2 and 22.23.3).
  - Agent CLIs in the sandbox image, which are also the runner defaults without `AGENT_VERSION`, the controller and chart `--preinstalled-agents` default and the seeded model list: Claude Code 2.1.332, Codex 0.172.0, OpenCode 1.19.6 (were 2.1.292, 0.161.0, 1.19.1). Claude Code and Codex no longer follow SkillEvaluator 0.6.0's own pins; the runner sets the release through `SKILLEVALUATOR_AGENT_VERSION` as before. A new release is a new model list entry: a cluster whose model list pins the old releases keeps running them, installed in each trial sandbox, until the list is edited.

## [0.12.1](https://github.com/dirien/skill-ci/releases/tag/v0.12.1) (2026-11-24)

- Dependencies: controller-runtime 0.25.3, client-go, api and apimachinery 0.37.2, grpc 1.85.0, x/sync 0.25.0; the reporting UI's react-router 8.5.1, vite 8.3.6, vitest 5.1.0, eslint 10.14.0, typescript-eslint 8.72.1 and @vitejs/plugin-react 6.2.1; ruff 0.17.5 in CI; and the setup-helm, cosign-installer, upload-sarif, login-action and setup-uv actions. No behavior change.

## [0.12.0](https://github.com/dirien/skill-ci/releases/tag/v0.12.0) (2026-11-02)

- Change: the gate scores a trial without Discoverability. A trial's score is the mean of SkillEvaluator's other four dimensions (Security, Correctness, Effectiveness, Efficiency); Discoverability is 0 by definition without a skill and added up to +0.20 to every lift, twice the promotion threshold. `withSkill`, `withoutSkill`, `lift`, `samples`, the trial bundle scores and the run page's summary row ("Score without skill execution") all use it. A run whose trials lack a metric keeps SkillEvaluator's overall score. Runs from before keep their stored scores: re-run the `stable` version of each skill after upgrading, so the regression gate compares runs scored the same way.
- Fix: the default `spec.network.agentInstallHosts` adds `downloads.claude.ai`. A Claude Code release that is not preinstalled is installed from there, so with network mode `none` or `allowlist` every trial failed with `NetworkConnectionError` (curl exit 28). A SkillCIConfig that sets the field keeps its own list.

## [0.11.2](https://github.com/dirien/skill-ci/releases/tag/v0.11.2) (2026-11-01)

- Fix: the Tier 3 verifier decodes the native `exec` calls of Codex 0.161.0 (inline `text(await tools.NAME(...))`, single-quoted strings, `Promise.allSettled` batches). Before, 140 of the 148 such calls in our runs were unsupported, which lowered the security, skill efficiency and skill execution scores of Codex trials. SkillEvaluator patch hunk 14, until [NVIDIA/SkillEvaluator#235](https://github.com/NVIDIA/SkillEvaluator/issues/235) is fixed upstream.
- Fix (deploy): the vanilla Grafana dashboard is regenerated with the Skill variable, `install.sh` waits for the CRDs and keeps existing `llm-keys` entries on a re-run, `uninstall.sh` removes all three skill-ci CRDs, and `deploy/README.md` has a GitOps section.
- The Grafana dashboard filters every per-skill panel by a Skill variable.
- Fix: the reporting UI writes log offsets before the first step as -0.5s, not +-0.5s.

## [0.11.1](https://github.com/dirien/skill-ci/releases/tag/v0.11.1) (2026-10-31)

- A trial that a provider rate-limited is retried inside Harbor (`TRIAL_RETRIES`, default 2, with a backoff of 20 s doubling to 300 s), before the run-level retry.
- The network section leaves out resolver search-path lookups and multicast or link-local traffic of the pod's own network stack.
- Reporting UI: Pending runs get their own tile and pill, runs without trial sessions say why, the phase tiles link to their lists, and a review pass fixed layout and copy on every page.
- Fix: a cancelled request no longer caches a Harbor tag error for every viewer of the overview.
- Fix: the runs list no longer writes to its trial state map from several goroutines without a lock.
- `make deploy` sets the Hubble Relay on an existing SkillCIConfig.

## [0.11.0](https://github.com/dirien/skill-ci/releases/tag/v0.11.0) (2026-10-31)

- New reporting UI: a React app embedded in the controller with overview, runs, skills, models and run pages, a trial session viewer (log with filters, tool calls, findings and eval criteria linked to steps, files, judge and network tabs) and a with/without compare view. The controller serves it with a read-only JSON API under `/api/v1/`; the server-rendered pages are gone.
- The runner stores every trial as a redacted trial bundle next to the report in Harbor, also for runs that fail after Tier 3 started. A trial in which a secret survives redaction is withheld.
- Network flows per trial from Hubble Relay (`spec.observability.hubbleRelay` in the SkillCIConfig).
- The LLM judge is configurable in the SkillCIConfig (`spec.judge`: anthropic, openai, openai-compatible or nv_build). Anthropic stays the default.
- Retries keep earlier attempts in `status.attempts`, failed runs keep their report, and pushes record the Harbor user as `skillci.dev/pushed-by`.
- The controller retries a run that failed only because an LLM provider rate-limited it.
- The README stands on its own, and the topic guides moved to `docs/`. skill-ci is documented as running on any conformant Kubernetes cluster, with the DOKS stack as one reference setup.
- The project is licensed under the Apache License 2.0 (`LICENSE`, `NOTICE`) and has community files: Code of Conduct, contributing guide, governance, maintainers, security policy, roadmap, adopters, issue and pull request templates, and a list of dependency licenses.
- New workflows check the DCO sign-off of every pull request commit and run the OpenSSF Scorecard.

## [0.10.1](https://github.com/dirien/skill-ci/releases/tag/v0.10.1) (2026-10-31)

- Fix: the network modes `none` and `allowlist` allow the judge host, so the Tier 3 verifier can reach it from the trial pod.

## [0.10.0](https://github.com/dirien/skill-ci/releases/tag/v0.10.0) (2026-10-31)

- New `SkillCIConfig` resource for the platform settings of an install.
- New `SandboxProfile` resource for the trial pod, and network modes `none`, `allowlist` and `full` that a skill declares in its metadata, enforced with Cilium network policies.
- Trials claim their pods from Agent Sandbox warm pools and carry eval labels and network metadata.
- A failed run records the tiers it completed.
- The Pulumi reference stack installs the controller from the OCI chart and applies the new CRDs, and `make deploy` runs `pulumi up` with the stack's release.

Version 0.9.0 was prepared but never tagged or released. Its changes are part of 0.10.0.

## [0.8.1](https://github.com/dirien/skill-ci/releases/tag/v0.8.1) (2026-10-31)

- The runner says what is missing when a skill has no eval dataset.
- `make draft-evals` drafts an `evals/evals.json` with SkillEvaluator for a person to review.
- `deploy/install.sh` and `make deploy` can turn on the OpenTelemetry export.

## [0.8.0](https://github.com/dirien/skill-ci/releases/tag/v0.8.0) (2026-10-31)

- The controller pushes the `skillci_*` metrics over OpenTelemetry (OTLP), configured through new chart values.
- Grafana dashboard fixes: the lift and its interval share one row, and the dashboard ConfigMap is replaced cleanly.

## [0.7.3](https://github.com/dirien/skill-ci/releases/tag/v0.7.3) (2026-10-31)

- The runner rejects an OpenRouter provisioning key before it starts any work.

## [0.7.2](https://github.com/dirien/skill-ci/releases/tag/v0.7.2) (2026-10-31)

- Fix: the runner forwards the gateway key to OpenCode in the sandbox.

## [0.7.1](https://github.com/dirien/skill-ci/releases/tag/v0.7.1) (2026-10-31)

- Fix: the runner allows the OpenCode gateway wrapper on the `ack` backend.
- The install path pins the sandbox image tag like the controller and runner tags, and upgrades Harbor only when its chart version or values change.
- The runner and sandbox images stay on Python 3.12.
- CI checks the plain Helm and kubectl install path: versions, generated manifests, rendering and validation.

## [0.7.0](https://github.com/dirien/skill-ci/releases/tag/v0.7.0) (2026-10-30)

First tagged release.

- The controller creates a `SkillEval` for every skill version pushed to Harbor, runs it as a Job, and moves the `beta` and `stable` tags with a statistical promotion and regression gate.
- The runner runs SkillEvaluator Tier 1, Tier 2 and Tier 3 in one `validate` run, with Claude Code, Codex and OpenCode as agents in the model list.
- One prebuilt sandbox image from CI replaces the per-task image builds in the cluster.
- A reporting site shows every run and its SkillEvaluator report.
- Helm chart for the controller, and an install path with plain Helm and Kubernetes manifests that needs no Pulumi.
- CI, linting and signed releases with GitHub Actions and GoReleaser v2.
