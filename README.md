# Intro to evaluations

Materials for a talk at the Theoretical AI Safety Learning Seminar (UC Berkeley): a case study in
alignment faking, and a demo of evals with [Inspect](https://inspect.aisi.org.uk/) on Amazon's Ergo.

## Files

| file | what |
|---|---|
| `slides.tex` | Beamer slides (metropolis theme) |
| `alignment_faking.ipynb` | Jones Foods alignment-faking experiment on Ergo, plain OpenAI client |
| `inspect_evals.ipynb` | Two Inspect evals: model-as-judge QA, and a bash agent in Docker |
| `prompts/` | Jones Foods system prompt (the scratchpad variant is included but unused), reasoning examples and queries, copied from ARENA 3.1 |
| `ctf/` | Docker compose file and the three capture-the-flag challenges |
| `figures/` | Images used in the slides and produced by the notebooks |

## Setup

- Put `OPENROUTER_API_KEY=...` in `.env` (never committed).
- Python 3.14: install the dependencies with `pip install -r requirements.txt`.
  The notebooks are set to the default `python3` kernel; switch to the kernel for your environment.
- Docker must be running for the agent eval; the sandbox image is `python:3.12-slim`.
- Run the notebooks from this folder (they look for `.env`, `prompts/` and `ctf/` in the working directory).

## Slides

```
latexmk -pdf slides.tex
```

Set `\author` and `\date` at the top of `slides.tex`.

## Credits

- The alignment-faking setup is from Greenblatt et al., [Alignment faking in large language models](https://arxiv.org/abs/2412.14093) (2024).
- The files in `prompts/` are copied from the [ARENA](https://github.com/ARENA-education/ARENA_materials) 3.1 "Intro to Evals" exercises.
  ARENA adapted the system prompt and reasoning examples from the paper's code,
  [redwoodresearch/alignment_faking_public](https://github.com/redwoodresearch/alignment_faking_public) (MIT License),
  and wrote the animal-welfare queries itself. See `prompts/LICENSE`.

## Costs

Ergo via OpenRouter is about $0.01 per alignment-faking call (reasoning tokens dominate);
the full 3 efforts x 2 tiers experiment on 20 prompts is a few dollars. The Inspect demos are a few cents.
