# TIL: Switching from Quarto to marimo notebooks

*Date: 2026-11-05*

I had been writing analysis notebooks in Quarto, but my new colleagues are Jupyter users who had never touched Quarto, and getting them into a `.qmd`-based workflow was friction I didn't want to own. I switched to [marimo](https://marimo.io) instead. One honest caveat up front: Quarto and marimo are not exactly the same kind of tool. Quarto is a publishing system that turns Markdown into documents, websites, and slides, while marimo is an interactive notebook runtime. The real trade I made was giving up Quarto's publication formats in exchange for a notebook my Jupyter colleagues can actually work with.

---

## 🎯 1. Notebooks are plain `.py` files

A marimo notebook is a valid Python file, not JSON. There is no `.ipynb` blob with embedded outputs, so diffs and merge conflicts on GitHub are readable, and the notebook can be versioned like any other code in the repo. (If your only pain with Jupyter is git-friendliness, Jupytext gets you part of the way, but it doesn't give you the reactivity below.)

```python
import marimo

app = marimo.App()

@app.cell
def _():
    import polars as pl
    df = pl.read_parquet("data/sales.parquet")
    return (df,)
```

## 🔄 2. Reactive execution kills hidden-state bugs

marimo builds a dependency graph (a DAG) between cells: when you change one cell or a UI input, every downstream cell re-runs automatically. There is no "I edited the cell above but forgot to re-run the one below" problem, which is the classic Jupyter failure mode. It also enforces that a cell's variables are defined in a cell that runs before it, so notebooks always run deterministically top-to-bottom as scripts.

## 🛠️ 3. Built-in UI elements, no callbacks

marimo ships UI elements (sliders, dropdowns, tables, file uploaders) that bind directly to Python variables. Interacting with one triggers exactly the downstream cells that depend on it. Compared to `ipywidgets` in Jupyter, this was noticeably less ceremony. Because it is compatible with the anywidget ecosystem, custom components also work.

```python
@app.cell
def _(mo):
    threshold = mo.ui.slider(start=0, stop=100, value=50, label="Min sales")
    return (threshold,)
```

## 🚀 4. The same file is a script and a web app

`python notebook.py` runs the notebook top-to-bottom like a script, and `marimo run notebook.py` serves it as an interactive web app with code hidden and UI elements exposed. I didn't have to build anything extra for colleagues who just want to re-run an analysis or poke at a parameter.

## 🧑‍🤝‍🧑 5. Easier to share with Jupyter-native colleagues

This was the actual reason I switched. A marimo notebook is a Python file my colleagues can read, review, import from, and run in their existing environment (`pip install marimo && marimo edit notebook.py`). With Quarto, the bottleneck was that the tool itself was unfamiliar; with marimo, the only thing they need to know is "it's a Python file you open with marimo".

## ⚖️ 6. What I still miss from Quarto

Being honest about the losses: Quarto is far stronger for polished publication output, PDFs with cross-references, multi-language documents (R, Julia, Observable JS), and static reports for stakeholders. marimo's strength is interactive, always-consistent notebooks and apps, not print-quality documents. (marimo can export HTML, and there is now a `quarto-marimo` integration that embeds reactive marimo cells in Quarto publications, so the two can be combined if you need both.) If my deliverable were a formal report rather than a working analysis notebook, I would still reach for Quarto.

## 📈 Key Takeaways

- marimo notebooks are pure `.py` files: git-friendly, importable, and runnable as scripts.
- Reactive execution means no hidden-state bugs and no stale cells; downstream cells re-run automatically.
- Built-in UI elements bind to Python variables and replace most of what I used ipywidgets for.
- The same file runs as a script (`python nb.py`) or as an app (`marimo run nb.py`).
- The pragmatic reason for the switch was team fit: it is a much smaller jump for Jupyter users than Quarto.
- Quarto still wins for polished static publishing; marimo and Quarto can also be combined via the `quarto-marimo` integration.

## 🧠 Final Insight

> Choosing a notebook format is a team decision, not just a personal preference: marimo's reactivity is a genuine upgrade over Jupyter, but its biggest practical win here was that plain-Python notebooks required no workflow change from my colleagues.