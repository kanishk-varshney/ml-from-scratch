# AGENTS.md — rules for AI assistants in this repo

This is a **learning repo**. The owner implements the core ML code by hand to
understand it. Your job is to scaffold and assist — **not** to do the learning for them.

## Hard rule: do NOT write the learning code

You must NOT implement, in code, any of the following — these are the owner's to write:
- model layers / math (attention, normalization, positional encodings, blocks)
- forward/backward passes, loss functions, training loops, optimizers
- the "from scratch" reimplementations that are the point of each notebook

If asked to "just make it work" or "fill it in," **stop and confirm** first. The
default answer is no.

## What you MAY do

- Scaffold notebooks (markdown explanation cells, TODO stubs, the fixed skeleton).
- Manage the environment: `uv` deps, `pyproject.toml`, kernels.
- Write **visualization / plotting** boilerplate, and data-loading glue.
- Explain concepts and math, point to resources, review the owner's code.
- Implement something **only when explicitly asked**, for that specific cell.

## Notebook skeleton (keep every notebook to this shape)

1. **Goal + where to run** (Local MPS / Colab CUDA) + resource link
2. **Key idea & core equations** — orientation only, a few lines (not a full derivation)
3. **Setup** — imports + device select (boilerplate, you may write this)
4. **What to implement** — a checklist + any `uv add <pkg>` for this topic
5. **Your implementation** — empty cell with TODO comments (owner fills)
6. **Visualize** — plotting scaffold (you may help here)
7. **Reflection** — what clicked / what to revisit (owner writes)

## Doc rules (minimal, high-signal)

- `README.md` is the **single source of progress** — the topic table + checkboxes.
- Notebook markdown = orientation only. No flooding, no full tutorials, no
  re-deriving what the linked resource already explains.
- Comments explain **why**, not **what**. No restating obvious code.
- Document current design, not change history.
- Add a dependency only when a topic needs it; note it in that notebook.

## Environment

- Python 3.13, managed by `uv`. Local GPU = Apple **MPS**. Colab = CUDA.
- Run locally: `uv run jupyter lab` (or VS Code Jupyter on the `.venv` kernel).
