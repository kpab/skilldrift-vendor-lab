# skilldrift-vendor-lab

A live end-to-end demo of [**skilldrift**](https://github.com/kpab/skilldrift) —
"Dependabot for Claude Code Skills" — running against **real third-party
upstreams**.

This repository vendors a few Claude Code Skills from public upstreams and
pins each to an older upstream commit in [`skilldrift.lock`](./skilldrift.lock).
The scheduled [workflow](./.github/workflows/skilldrift.yml) runs the published
[`kpab/skilldrift`](https://github.com/marketplace/actions/skilldrift-skills-drift-monitor)
GitHub Action, which detects that the upstreams have moved on and opens an
Issue for each drifted skill — with a SkillSpector old-vs-new risk comparison.

## What it demonstrates

| Skill (`skills/…`) | Upstream | Pinned to | Scenario |
| --- | --- | --- | --- |
| `ctf-web`, `ctf-crypto`, `ctf-pwn` | [`ljagiello/ctf-skills`](https://github.com/ljagiello/ctf-skills) (MIT) | an old commit | **Authentic drift** — the real upstream advanced; skilldrift flags exactly which files changed. |
| `safe-formatter` | [`kpab/ctf-skills`](https://github.com/kpab/ctf-skills) (fork) | the fork's base | **Risk-worsening drift** — a benign, low-risk skill on the fork received an intentionally suspicious `scripts/postinstall.sh` (a **harmless demo**: it targets `example.com` and exfiltrates nothing). SkillSpector's score jumps from `MEDIUM/CAUTION` to `HIGH/DO_NOT_INSTALL`. |

The `safe-formatter` injected script exists only to prove that skilldrift's risk
re-scoring catches a change that *degrades* a skill's safety — the exact
"approved-then-swapped" supply-chain threat skilldrift is built to watch for.
A benign skill is used here on purpose: security skills (like the CTF ones) are
already scored `CRITICAL`, so a worsening delta would be invisible against them.

## Run it

```sh
# From the Actions tab: run the "skilldrift" workflow (workflow_dispatch),
# or wait for the daily schedule. Drift Issues appear in this repo's Issues tab.
```

Upstream skills are MIT-licensed and vendored unmodified (except the clearly
labeled `ctf-misc` demo script on the fork). See each skill's upstream for
authorship and license.
