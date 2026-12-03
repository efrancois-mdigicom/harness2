# Harness² — Review

**Repo:** https://github.com/google-research/harness2
**Paper:** https://arxiv.org/abs/2610.14224 ("Harness²: Recursive Agent Harnessing for an Open World", Xu et al., Google Cloud AI Research + Northwestern University)
**License:** Apache 2.0
**Reviewed:** 2026-11-30, from a local clone at `~/workspace/harness2` (main branch, `--depth 1`)

## What it is, in plain words

A "harness" is everything around an AI model that turns it into an agent: the
system prompt, guardrails, memory, tool instructions, sub-agents, skills,
scripts, and plugins. Harness² is a framework that **improves that harness
automatically, without retraining the model**.

For each new task it runs a **Propose–Probe–Compose** loop: propose edits to
the harness, run the task with each candidate harness to see what changes, and
compose a refined harness from the differences. It then saves what worked
(adopted harnesses and lessons) into a persistent "improvement harness" that
guides the next task. Two modes: **parallel** (try several candidates at once)
and **sequential** (refine step by step). The model itself never changes; only
the scaffolding around it does.

The eight editable harness components: system prompt, guardrails, memory,
tool guidance, subagents, skills, scripts, plugins.

## What it does (and what it is for)

It is a **research framework for benchmarking agents**, not a product. The
three built-in benchmarks are professional work tasks:

| Benchmark | What it tests |
|---|---|
| LAB | Legal work |
| JobBench | General professional work |
| WorkBuddy-Bench | Office, web, and code tasks |

Reported gains (the authors' own numbers, one Harness² step): up to +11.5
points on WorkBuddy-Bench, +4.5 on JobBench, +11.8 percentage points on LAB's
partial pass rate, for GLM-5 and Gemini 3.5 Flash over their base harnesses.
Every gain is paid for with extra model executions: each probe is another run
of the task.

## Install — done here, works

Environment: Linux VM, Python 3.12.3, Node v24.22.1, `uv` installed via the
official Astral installer (`uv 0.13.10`).

```bash
uv venv --python 3.12 .venv
source .venv/bin/activate
uv pip install -e '.[render]'
```

Result: clean install, 8 packages, `harness2 0.1.0`. No errors. The venv lives
at `~/workspace/harness2/.venv`.

## Demo — done here, works

```bash
harness2-demo --output runs/demo --k 2
```

Result: exit 0, **2 tasks completed, 0 failed**, in ~3 seconds, with no model
credentials. Output in `runs/demo/` (7.0 MB, `demo.json` at the root).

What the demo actually is: two toy accounting tasks ("sum every signed amount
in ledger.csv") run through **both** recursion modes (parallel `demo-oc-agg2`
and sequential `demo-oc-seq2`) with **deterministic scripted editors** (no
model involved) and real Python executions. `demo.json` records 28 executions
and 32 editor calls. It proves the install and the pipeline work; it proves
nothing about model quality, because no model is called.

## What real use would need

Model-backed benchmark runs were **not** run here (no Vertex AI credentials,
and none were requested or stored). To run them you need:

- A **Google Cloud project with Vertex AI** enabled and model access
  (Gemini executors/judges; Claude or Gemini as the improver), plus
  `gcloud auth application-default login`.
- **Node.js 20+** and the **Google Cloud CLI** (both installed/available here
  for Node; gcloud was not checked).
- **Docker** for WorkBuddy-Bench; **Pandoc + Poppler** for LAB.
- `.env` with `GOOGLE_CLOUD_PROJECT` and model IDs (`.env.example` in repo).
- **Money:** model-backed runs incur Vertex AI API costs, and Harness²
  multiplies them — each recursion step probes multiple candidate harnesses,
  so one task costs several task-runs. The README says to start with a small
  task selection.

## Security warnings (from the README and setup docs)

- **Executor network access is unrestricted, and Codex runs with its sandbox
  disabled.** Public benchmark rubrics may be reachable online. Configure
  network restrictions before any evaluation, or an agent could fetch the
  grading answers.
- The local bridge for the Codex executor binds to `0.0.0.0` for WorkBuddy
  (all network interfaces); restrict who can reach it.
- **Not an officially supported Google product**, and not eligible for
  Google's Open Source Software Vulnerability Rewards Program.
- Setup downloads from github.com, registry.npmjs.org, huggingface.co, and a
  Docker registry.

## Verdict for a small Montreal digital agency

**Interesting research, not a tool for the business.** Harness² is a lab
framework for squeezing benchmark points out of agent scaffolding. It has no
UI, no hosted service, and nothing client-facing: nothing here becomes a
website feature, a client automation, or a sellable service without building
a product on top of it. Real runs need a Vertex AI project and pay per model
call, multiplied by every probe.

The transferable idea is worth keeping: an agent's prompts, tools, memory,
and skills are editable components, and you can test harness changes against
real tasks instead of guessing. That is already how the agency's own agent
work is iterated (prompts and skills revised per task). Harness² formalises
it, at research-grade cost and complexity.

Recommendation: keep the repo as a reference (fork it if you want it on your
own GitHub), do not build client work on it, and do not spend on Vertex AI
for it unless you specifically want to do agent research. The demo running
here is the whole free part; everything beyond it costs model calls.
