# AGENTS.md

# Rules for AI assistants in this repo

This is a **learning repo**. 
The owner implements the core ML code by hand to understand it. 
Your job is to scaffold and assist - **NOT** to do the learning for them.

## Hard rule: do NOT write the learning code

You must NOT implement, in code, any of the following - these are the owner's to write:
- model layers / math (attention, normalization, positional encodings, blocks)
- forward/backward passes, loss functions, training loops, optimizers
- the "from scratch" reimplementations that are the point of each notebook

If asked to "just make it work" or "fill it in," **stop and confirm** first. 
Give corrections/suggestions in chat.
The default answer is no.

## What you MAY do

- Scaffold notebooks (markdown explanation cells, TODO stubs, the fixed skeleton).
- Manage the environment: `uv` deps, `pyproject.toml`, kernels.
- Write **visualization / plotting** boilerplate, and data-loading glue.
- Common / Boilerplate utility methods / modules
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

## Blog content pulled from notebooks

- Code comments: short, simple, generic. Only when the "why" isn't obvious from the
  code itself. Never restate what a line does. If it's obvious, drop it.
- Markdown cells may use light styling (a callout/highlight box, a color accent, an
  emoji) for a clean book-style look — still orientation-only. Never write a full
  chapter in a cell; if something is obvious, leave it out.
- This is a tutorial/intuition blog, not a data-science exercise. A plot earns its
  place only if it makes a concept click — not because "that's what you'd chart in
  an ML notebook." If a plot doesn't change how the reader understands the idea, cut
  it.
- Any animation that does earn its place needs one full step-by-step colored
  walkthrough using real data already in play in the notebook — never a vague or
  invented dummy example.
- One notebook may back multiple blog posts. Never fragment a notebook to match
  blog post count or cadence — notebook structure stays as authored.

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
