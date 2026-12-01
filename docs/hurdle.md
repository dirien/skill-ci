# Hurdle in skill-ci

## Status

This page is a proposal. Nothing on it is built: skill-ci evaluates skills with NVIDIA SkillEvaluator only, and no code, CRD, chart or contract change has been made for Hurdle. A later task builds the option this page recommends, once the maintainers agree.

## What Hurdle is

[Hurdle](https://github.com/togethercomputer/hurdle) is an agent eval framework from Together AI, MIT licensed. The facts below are from its [README][h-readme], [authoring guide][h-authoring], [sandbox setup][h-sandbox], [Together socket contract][h-socket] and [changelog][h-changelog] at commit `acd0e7a` (main on 2026-11-25), which matches the npm release 0.5.0 (published 2026-10-28). Anything else about Hurdle is listed under [Open questions](#open-questions).

- It is a Node.js tool (Node.js 22.18 or newer), installed from npm and run as `npx hurdle`. Its commands are `init`, `suites`, `models`, `setup`, `runtime`, `validate`, `run` and `view` ([CLI help][h-cli]).
- Tasks and checks are JavaScript. A Suite (`*.suite.mjs`, `defineSuite`) selects Tasks, agents, Conditions, `repeats`, `concurrency` and a `verdict`. A Task is a directory with `prompt.md`, `checks.mjs` (`defineChecks`), optional `guard.mjs`, `fixtures/` and `workspace/`.
- It runs Claude Code and Codex, nothing else. The agent CLI reads `ANTHROPIC_API_KEY` or `CLAUDE_CODE_OAUTH_TOKEN`, or `CODEX_API_KEY` or `OPENAI_API_KEY`.
- A Condition sets the skills and MCP servers the agent gets. The bundled `kitchen-sink` example has a `baseline` Condition and a `with-skill` Condition with `skills: [{name, sourceDirectory}]`, which is the same with and without comparison skill-ci makes.
- A run is scored by `code` checks, an LLM `judge` (a rubric from `run.judge(...)`, a Claude model) or `hybrid` (both must pass). Each run ends `pass`, `fail`, `incomplete` or `unknown`. Checks run on the captured results, not on the live workspace.
- It runs agents on the local machine or in a Together sandbox. Local execution "is not a security sandbox": the agent runs as the user and can read `.env.local` and every key in it. The Together sandbox is an ephemeral VM with no network of its own; all its traffic goes through one WebSocket to a Guardian process (mitmproxy) on the machine that runs Hurdle, which keeps the real model and API keys and gives the agent stand-ins. Together sizes the sandbox (no CPU or memory settings) and ends it after at most one hour.
- It has no Kubernetes or Agent Sandbox backend. Its execution environments are `local` and `together`; 0.5.0 removed E2B and the Together snapshot images.
- The Suite file, `checks.mjs` and `guard.mjs` run on the machine that runs Hurdle, with the same access to its environment as any script. "A sandbox isolates the Agent, not the Suite."
- Hurdle removes the exact text of known credentials and their escaped forms from captured evidence; an encoded copy such as base64 is not caught.
- Results go to a local directory (`.hurdle/results-v1`) or Postgres, and the Viewer (`hurdle view`) shows transcripts, HTTP calls, tool use and artifacts.
- Together hosts the image of its sandbox and updates it itself. "Upgrading Hurdle does not change the image your runs use, and Together updating its image can. A newer Agent CLI can change results."

## Where skill-ci depends on SkillEvaluator

SkillEvaluator is not one call in skill-ci. These are the seams a second engine has to meet or replace:

| Seam | Where | What it assumes |
| --- | --- | --- |
| The runner Job and its env | [runner/skill_eval.py](../runner/skill_eval.py), [CONTRACT.md, "Runner Job contract"](../CONTRACT.md#runner-job-contract) | The Job runs `skillevaluator validate` twice (Tier 1 and 2, then all three tiers), reads `result.json`, and writes the termination message (`withSkill`, `withoutSkill`, `lift`, `samples`, `tiers`, `publication`, `findings`, `report`, `agentVersion`). Env: `SKILL_REF`, `AGENT`, `AGENT_VERSION`, `MODEL`, `ATTEMPTS`, the judge (`SKILL_EVAL_LLM_*`), the keys from `llm-keys`, the sandbox settings |
| The trial score | [runner/scoring.py](../runner/scoring.py), [CONTRACT.md, "Trial score"](../CONTRACT.md#trial-score) | Each trial has a `reward.json` with SkillEvaluator's metrics (`security`, `accuracy`, `goal_accuracy`, `behavior_check`, `skill_efficiency`). The score is the mean of four dimensions, from 0 to 1 (score policy `skill-ci-task-mean-v1`) |
| The tiers and the gate | [docs/gate.md](gate.md), [CONTRACT.md, "Policy"](../CONTRACT.md#policy), "All tiers and publication", "Statistics" | Tier 1 (static and security scanners) and Tier 2 (deduplication) reject a version before any token is spent. Tier 3 gives up to 9 continuous scores per arm; the controller computes Welch intervals and applies thresholds tuned for that scale (`+0.10` to promote, `0.80` baseline for Obsolete) |
| Trial bundles and their schemas | [runner/trial_bundle.py](../runner/trial_bundle.py), [docs/schemas/](schemas/), CONTRACT "Trial bundles" | Sources are SkillEvaluator's per-trial directories (`trajectory.json` in ATIF, `reward.json`, `result.json`, `failure.json`, the agent log) and the run's `result.json` and `dataset_snapshot.json`. Redaction v1 and the fail-closed scan run over them before upload |
| The patch | [skillevaluator-patch/](../skillevaluator-patch/), [runner/check_patch.py](../runner/check_patch.py) | SkillEvaluator 0.6.0 plus hunks for the catalog, the sandbox environment, agent versions, the OpenCode gateway and the Codex exec grammar; the image build fails when a hunk no longer takes effect |
| The sandbox path | [harbor-agent-sandbox/](../harbor-agent-sandbox/), CONTRACT "Sandbox image", "Network modes" | Every trial runs through the Harbor framework in an Agent Sandbox pod from the sandbox image, labeled for the per-run `CiliumNetworkPolicy` and Hubble flow collection |
| The eval case format | `skills/*/evals/evals.json`, for example [skills/k8s-resource-naming/evals/evals.json](../skills/k8s-resource-naming/evals/evals.json) | Cases with `id`, `prompt`, `expected_output`, `assertions` and `expected_skill`, graded by SkillEvaluator's judges and trace checks. A skill without a Tier 3 source gets the Tier 1 and 2 gate only |
| The reporting site and UI | [controller/internal/reportsite/](../controller/internal/reportsite/), [ui/](../ui/), CONTRACT "Reporting site" | The run page shows the SkillEvaluator tiers, the six SkillEvaluator dimensions from the stored `result.json` and links to `report.html`; sessions render ATIF trajectories from the trial bundle |

The controller's statistics and tag policy are engine neutral as long as they get two arrays of trial scores from 0 to 1. Everything else in the table is SkillEvaluator specific.

## Options

### A. Hurdle as a second engine in the runner

What changes:

- A new field picks the engine per run. The proposal puts `engine: skillevaluator | hurdle` (default `skillevaluator`) on the model list entry, copies it into `SkillEval` `spec.engine`, and makes it part of the entry identity (name, labels, dedupe, metrics), like `agentVersion`. Runs of two engines are then never compared with each other by the regression gate, because the policy already works per entry. A single switch on `SkillCIConfig` would be simpler, but it would change the meaning of every stored score at once; `SkillCIConfig` should only say whether the platform allows the `hurdle` engine at all, because it sends trial content to a third party (below).
- The controller passes `ENGINE=hurdle` to the runner Job, and, only for those Jobs, a `TOGETHER_API_KEY` from a new `llm-keys` key `together`.
- The runner keeps SkillEvaluator's Tier 1 and 2 gate for every engine: it needs no tokens, has the pinned scanners, and Hurdle has no equivalent that this page could confirm. Only Tier 3 changes.
- For Tier 3 the runner generates a Hurdle Suite from `evals/evals.json`: one Task per case (`prompt.md` from `prompt`), a `judge` verdict whose rubric is built from `expected_output` and `assertions`, a `baseline` and a `with-skill` Condition (the pulled skill as `sourceDirectory`), `repeats` from `ATTEMPTS`, the agent and model of the entry. The runner writes `checks.mjs` itself and never runs JavaScript from the skill artifact: Suite code runs with the runner's environment, which holds the `llm-keys` values and the Harbor pull credentials.
- Hurdle runs with the Together sandbox, because local execution would run the agent inside the runner pod next to those keys. The Guardian runs in the runner pod, so the agent's model key stays out of the sandbox.
- An adapter maps Hurdle results to the termination message (`samples` and the means) and to the trial bundle (index entries, trial documents with `meta`, `prompt`, the transcript as the agent log, `trajectoryOmitted` until a transcript mapping to ATIF exists, the checks and the judge result in place of `reward`). Every string goes through the existing redaction v1 and fail-closed scan.
- The trial score of a Hurdle trial is 1 for `pass` and 0 for `fail`; `incomplete` and `unknown` trials are unscored. That is a new score policy (for example `hurdle-pass-v1`) with a different scale: the arm mean is a pass rate.
- The runner image gains Node.js and the Hurdle package at an exact pin, and the Guardian's dependencies (uv, Python 3.12, mitmproxy, which Hurdle installs on `setup`) baked in at build time instead of downloaded per run.

What stays: the webhook, the controller loop, the tag policy and the Welch statistics, the Tier 1 and 2 gate, the OCI referrers for reports and bundles, redaction v1, the `llm-keys` Secret, and the whole SkillEvaluator path for entries without `engine: hurdle`.

Effort: medium to large. The adapter and its golden fixtures, the engine field through the CRD, chart, controller and model list, the runner path, the image, contract and docs, and UI changes for runs without SkillEvaluator dimensions.

Risks:

- Trials leave the cluster. Prompts, skill content, fixtures and the agent's work run in Together's VMs, and the network modes, the `CiliumNetworkPolicy` and Hubble flows do not apply to them.
- Agent versions are not pinned by skill-ci: Together updates its image, so `agentVersion` can drift between two runs that the gate compares. The adapter must report the version that ran, and the gate must not compare runs whose versions differ.
- Pass or fail samples are coarse. With 9 trials per arm, Welch intervals on 0 and 1 are wide, and the thresholds in [gate.md](gate.md) were chosen for continuous scores, so promotion would need more attempts or its own thresholds.
- The judge is a Claude model. A platform whose `SkillCIConfig` judge is OpenAI or an OpenAI-compatible endpoint cannot use the same judge for Hurdle runs.
- Hurdle is young (repository created 2026-10-20, breaking changes in 0.4.0 and 0.5.0), and its result store format is not documented as a stable interface.

### B. Hurdle runs outside the cluster and reports back

Skill authors or a CI system run Hurdle themselves (locally or in a Together sandbox) against a skill version, and send the results to skill-ci, which keeps the gate.

What changes:

- A way in for results: an OCI referrer of a new artifact type (for example `application/vnd.skillci.hurdle-results.v1+json`) attached to the skill digest, or a write route on the controller. The controller turns a valid result into a `SkillEval` with `trigger: external` and scores it with the same adapter as in option A, inside the controller or a short Job.
- Authentication and provenance: the controller must know who sent the result and that it belongs to the digest. Today the reporting site is read only and has no authentication, and the webhook only accepts Harbor's bearer token.

What stays: no Tier 3 in the cluster for these entries, no sandbox or network change, no new key in `llm-keys` (the keys live with whoever runs Hurdle).

Effort: medium. Less runtime work than A, but a new write path and a trust model.

Risks:

- The scores are self reported. Whoever runs Hurdle chooses the model, the attempts, the cases and which runs to send, so a result can gate `stable` only if skill-ci trusts the sender. That breaks the main promise of skill-ci, that every promotion comes from a run the platform started on the exact digest.
- No trial bundle unless the sender uploads one, and no fail-closed redaction before the upload, because the upload happens outside the runner.
- The keys are wherever the sender keeps them, outside the `llm-keys` Secret.

### C. A Kubernetes or Agent Sandbox backend for Hurdle

Hurdle gets a third execution environment next to `local` and `together`, which starts each trial as an Agent Sandbox pod, so Hurdle trials run in the same sandboxes, warm pools and network policy as SkillEvaluator trials today. It is option A with in-cluster execution in place of the Together sandbox.

What changes:

- Upstream, or in a plugin if Hurdle accepts one: an environment that claims a pod from a `SandboxWarmPool`, starts Hurdle's in-sandbox server in it, and talks to it from the runner. The [Together socket contract][h-socket] suggests the shape: one control channel, file writes and reads, steps (`setup`, `stage`, `agent`, `collect`, `metadata`), and all agent egress through one stream to the Guardian. On Kubernetes that channel could be the pod's port reached from the runner, with the Guardian in the runner pod.
- A sandbox image for Hurdle trials (Node 22, the agent CLIs at skill-ci's pins, Hurdle's server), built and released like `sandbox/`.
- The trial pod labels and the per-run `CiliumNetworkPolicy`: with the Guardian as the only way out, the trial pod's policy allows only the runner pod, and the runner pod's egress carries the network mode. Hubble then sees the runner's flows, so mapping flows to trials needs the Guardian's records.

What stays: everything option A keeps, plus the data never leaves the cluster, and agent versions stay pinned by the sandbox image.

Effort: large, most of it in Hurdle or a fork of it, plus a second sandbox image to maintain.

Risks: the backend depends on Hurdle internals that are not a public interface today (the server protocol is "experimental" in its API path), so it needs upstream agreement or a fork. Maintaining a fork of a young, fast moving project is the cost skill-ci already pays for the SkillEvaluator patch.

### Do nothing

skill-ci stays on SkillEvaluator. Cost: no work and no new risk, but teams that write Hurdle Suites cannot gate skills with them, Hurdle's Guardian (agent keys never in the sandbox) and its request blocking and HTTP evidence stay out of reach, and skill-ci keeps a single engine whose gaps it fills with its own patch. A team can still run Hurdle next to skill-ci by hand, without any effect on tags.

## Comparison

| | A. Second engine | B. Outside, reports back | C. In-cluster backend | Do nothing |
| --- | --- | --- | --- | --- |
| Fit with the tier gate and statistics | Tier 1 and 2 unchanged; Tier 3 samples are pass or fail, so new thresholds or more attempts | Same scoring as A, but the samples come from an untrusted sender | Same as A | Unchanged |
| Sandbox and network isolation | Together VM, no network but the Guardian in the runner pod; network modes and Hubble do not apply | Whatever the sender uses; Local execution is no sandbox | Agent Sandbox pods with the per-run policy, as today | Unchanged |
| Secrets handling (keys in `llm-keys`, never logged) | Keys stay in `llm-keys` and the runner pod; the agent sees stand-ins; one new key `together` | Keys outside skill-ci | Keys stay in `llm-keys` and the runner pod; no third-party key | Unchanged |
| Trial bundle redaction | Redaction v1 and the fail-closed scan on the adapter's output, before upload | Not possible before the upload; only render-time redaction in the controller | Same as A | Unchanged |
| UI impact | Runs without SkillEvaluator dimensions, checks and judge results in sessions, transcripts that are not ATIF | Same as A, plus the trigger and sender | Same as A | None |
| Upstream work needed | None required; a documented result format would help | None | An execution backend in Hurdle, or a fork | None |

## Recommendation

Recommended: option A, Hurdle as a second engine in the runner, opt in per model list entry, and optional (`required: false`) entries only until the open questions are answered.

Reasons:

- It keeps what makes skill-ci a CI: the platform starts every run on the exact digest, the Tier 1 and 2 gate stays, keys stay in `llm-keys`, and the bundle is redacted fail closed before anything is uploaded. Reporting from outside the cluster gives all of that up.
- It needs no upstream change to start, while an in-cluster backend depends on Hurdle internals that are experimental today. The adapter and the engine field built for A are the parts an in-cluster backend would need anyway, so A does not close that door.
- Hurdle's own sandbox keeps the agent's model key out of the trial, which is stronger than today's path, where the agent's key reaches the sandbox.
- Optional entries never gate, so the pass or fail scale, the unpinned agent versions in Together's image and the data leaving the cluster cannot move a tag until the maintainers decide they are acceptable.

Staged path, each stage one later task:

1. The adapter, offline. A runner module that turns a recorded Hurdle result directory into `samples`, the means and a trial bundle that validates against [docs/schemas/](schemas/), with golden fixtures under `testdata/` from a real Hurdle run, and redaction tests with the fake-secret fixtures. No runtime change.
2. The engine field. `engine` on the model list entry and `SkillEval` `spec.engine`, part of the entry identity, plus a `SkillCIConfig` switch that allows the `hurdle` engine (off by default), with the CONTRACT changes below. The runner rejects `ENGINE=hurdle` with a clear error until stage 3.
3. The runner path. Suite generation from `evals/evals.json`, `hurdle run` with the Together sandbox and the Guardian in the runner pod, the pinned Node.js, Hurdle and Guardian dependencies in the runner image, `TOGETHER_API_KEY` from `llm-keys`, and `agentVersion` read from the run. Optional entries only: the controller refuses `required: true` for a `hurdle` entry.
4. The reporting site and UI. Hurdle runs without SkillEvaluator dimensions, the checks and the judge result in the session, the transcript, `apiv1` and `ui/src/api/types.ts` together, fixtures regenerated.
5. Gating. After enough runs, decide the thresholds or the attempts for pass or fail samples, and whether a `hurdle` entry may be required. Revisit in-cluster execution then, with the answers from upstream.

## Contract impact

None of this is in [CONTRACT.md](../CONTRACT.md) today. The recommended option would change these sections:

- "Model list": the `engine` field and its default, and that it is part of the entry identity.
- "CRD: `SkillEval`": `spec.engine`, the name, the `skillci.dev/engine` label and the dedupe key.
- "Secrets" and "LLM keys": the `llm-keys` key `together`, which Jobs get it, the agent and judge combinations Hurdle supports (Claude Code and Codex, a Claude judge), and the redaction of `TOGETHER_API_KEY`.
- "Runner Job contract": the `ENGINE` env, and the termination message for a Hurdle run (no `publication` from Tier 3, a score policy field).
- "SkillCIConfig": the switch that allows the `hurdle` engine.
- "Network modes": what a mode means when trials run in a Together sandbox, and the `NetworkPolicy` condition of such a run.
- "Eval reports": what the report referrer holds for a Hurdle run.
- "Trial bundles": the sources of a Hurdle trial, the trial document without ATIF, the network section from the Guardian's records.
- "All tiers and publication" and "Statistics": Tier 3 from Hurdle, and the pass or fail trial score as a second score policy.
- "Policy": thresholds per score policy, if stage 5 needs them.
- "Metrics": an `engine` label on the per-entry gauges.
- "Reporting site": the run page and session for a Hurdle run, and the `apiv1` fields.

## Open questions

For the maintainers:

- Is sending prompts, skill content and agent output to Together acceptable for any install, and should the `SkillCIConfig` switch default to off?
- May a pass or fail engine ever gate `stable`, and if so with which thresholds and how many attempts?
- Should skills be able to ship their own Hurdle Tasks in their `evals` directory, given that `checks.mjs` would run in the runner pod? If yes, where can that code run without keys?
- Is a second sandbox image (option C) worth its maintenance, compared with the SkillEvaluator patch skill-ci already carries?
- Does the reporting site show Hurdle checks as they are, or map them onto something like SkillEvaluator's dimensions?

For Hurdle upstream:

- Is the result store layout (`.hurdle/results-v1`) or some `run` output a stable, documented interface an adapter can rely on? What is in it per run: per-check outcomes, the judge's reasoning, token counts, costs, timing, the agent CLI version?
- Is there a continuous score per run, for example the fraction of required checks passed, or only `pass`, `fail`, `incomplete` and `unknown`?
- What format are transcripts in, and could they be exported as ATIF?
- Can a run pin or at least report the agent CLI version in Together's image?
- Would Hurdle accept a pluggable execution environment, or a Kubernetes one, and is the in-sandbox server protocol meant to become stable?
- Can the Guardian enforce a host allowlist for the agent's egress, so skill-ci's `none` and `allowlist` network modes have a meaning in a Together sandbox?
- Can the judge use a provider other than Anthropic, such as an OpenAI-compatible endpoint?
- Is OpenCode, or any agent beyond Claude Code and Codex, planned?
- Can the Guardian's dependencies be installed at image build time and used offline at run time?
- Where does Together run the sandboxes (regions), and what does it keep after a sandbox ends?

[h-readme]: https://github.com/togethercomputer/hurdle/blob/acd0e7a59de153008021ab35ed83d65b99f34a13/README.md
[h-authoring]: https://github.com/togethercomputer/hurdle/blob/acd0e7a59de153008021ab35ed83d65b99f34a13/docs/authoring.md
[h-sandbox]: https://github.com/togethercomputer/hurdle/blob/acd0e7a59de153008021ab35ed83d65b99f34a13/docs/sandbox-setup.md
[h-socket]: https://github.com/togethercomputer/hurdle/blob/acd0e7a59de153008021ab35ed83d65b99f34a13/docs/together-socket.md
[h-cli]: https://github.com/togethercomputer/hurdle/blob/acd0e7a59de153008021ab35ed83d65b99f34a13/harness/bin/hurdle.mjs
[h-changelog]: https://github.com/togethercomputer/hurdle/blob/acd0e7a59de153008021ab35ed83d65b99f34a13/CHANGELOG.md
