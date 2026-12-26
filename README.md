<a href="https://github.com/TechNaom"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/TechNaom/TechNaom/main/assets/brand/logo-dark.svg">
  <img src="https://raw.githubusercontent.com/TechNaom/TechNaom/main/assets/brand/logo-light.svg" alt="TechNaom AI R&amp;D Lab" height="44">
</picture></a>

# gemma4-agentic-swe

**Open research on making a single-accelerator open model a reliable software-engineering agent.**

By **Manohar Papasani** ([@TechNaom](https://github.com/TechNaom)), GenAI Solution Architect.

This repo is our entry for Google DeepMind's
[Gemma 4 Developer Agent Paper Track](https://www.kaggle.com/competitions/gemma-4-developer-agent-paper)
on Kaggle. It may also feed the companion
[Gemma 4 Developer Agent Competition](https://www.kaggle.com/competitions/gemma-4-developer-agent).
Everything is done in the open: the method, the experiments, the raw numbers, and the parts that didn't work.

> **Status (2 November 2026): experiments done, paper in draft.** On the 68 tasks that can tell agents apart, the plain agent
> resolves 50% (34/68); adding the code-graph tools gives 47% (p = 0.69). Draft paper: [paper/paper.md](paper/paper.md).

## How to use this repo

- **Understand the idea:** read [the big picture](docs/big-picture.md), then the [draft paper](paper/paper.md).
- **See the agent work, with no setup:** open a [recorded run](demo/sample_run.txt). It finds and fixes a planted bug, step by step.
- **Check the numbers:** raw results are in [experiments/](experiments/) and the notebooks that made them are in [notebooks/](notebooks/).

**Run the demo agent yourself** (Python 3.10 or newer):

1. Click **Code**, then **Download ZIP**, and extract it. Open a terminal in that folder.
2. Copy `.env.example` to a new file called `.env`. Get a key from [Google AI Studio](https://aistudio.google.com/apikey) and put it after `GEMINI_API_KEY=`. Never share this file.
3. Run:

```bash
python -m pip install -r requirements.txt
python demo/mini_agent.py --step
```

Press Enter to move one step at a time. It works on a copy of a small sample project, so your own files are not changed.
If you see `KeyError: 'GEMINI_API_KEY'`, the key is missing from `.env`.

## Why

The best coding agents today run on large cloud models. This project asks how far a model
that fits on consumer hardware can go on real repository issues, and which techniques
(post-training, tooling, code graphs, evaluation) close the gap. The results should be
reproducible on free Kaggle compute.

## The setting

| | |
|---|---|
| Model | `gemma-4-31b-it-qat-w4a16-ct` (the only variant the competition harness supports) |
| Agent format | Google ADK Agent Config (`agent.yaml`) with optional prompts, sub-agents, skills and PEFT LoRA adapters |
| Harness tools | `run_command`, `read_file`, `edit_file`, `write_file`, `submit_patch`, `get_status`, plus code-graph tools `get_code_neighbors`, `search_similar_code`, `get_code_subgraph` |
| Scoring (main track) | SWE-bench style: the patch is applied, the issue's tests run, pass/fail; 12-hour total budget |
| Compute | Kaggle notebooks (L4x4, 96 GB GPU memory, no internet) |

## Timeline

| Date (23:59 UTC) | Milestone |
|---|---|
| 2026-10-15 | Project start |
| 2026-11-10 | Internal target: paper final |
| **2026-11-12** | **Paper track deadline** |
| 2026-11-25 | Main competition: entry and team-merger deadline |
| 2026-12-02 | Main competition: final submission |

## Repository layout (planned)

```
docs/        plan, design notes, experiment log
paper/       the writeup (max 3,000 words) and figures
src/         research code
agent/       the ADK submission (agent.yaml, prompts, skills, adapters)
notebooks/   public Kaggle notebooks to reproduce every number
```

## Principles

- **Reproducible:** every reported number links to the notebook and config that produced it.
- **Honest:** negative results and failure analyses are reported, not hidden.
- **Cheap:** everything runs on free or near-free compute.

## License

[Apache 2.0](LICENSE). Gemma models are subject to the [Gemma Terms of Use](https://ai.google.dev/gemma/terms).
