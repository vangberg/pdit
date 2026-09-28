# pdit Manual

## Getting Started

### Quickstart

```bash
pip install "pdit[demo]"
pdit --demo
```

With [uv](https://docs.astral.sh/uv/):

```bash
uvx --with "pdit[demo]" pdit --demo
```

### Installation

```bash
pip install pdit
pdit example.py
```

## Output

### Plots

Matplotlib figures display inline. Call `plt.show()` when you're ready to emit a plot.

```python
import matplotlib.pyplot as plt

plt.figure()
plt.plot(x, y)
plt.show()
```

### DataFrames

Pandas and Polars DataFrames render as interactive tables automatically.

### Markdown

Top-level strings render as Markdown, including f-strings for dynamic content.

```python
"""
# Static heading
"""

name = "pdit"
f"Welcome to **{name}**"
```

### HTML

Rich HTML output is supported for objects that implement `_repr_html_()`; see note: [IPython.display.display](https://ipython.readthedocs.io/en/latest/api/generated/IPython.display.html#IPython.display.display).

### IPython display

IPython display objects render inline; see [IPython.display](https://ipython.readthedocs.io/en/latest/api/generated/IPython.display.html) for details.

### Streaming output

Stdout and stderr stream inline while a statement runs, so long-running loops can show live progress.

```python
import time

for i in range(3):
    print(f"step {i + 1}")
    time.sleep(1)
```

## How-to

### Suppress output with a trailing semicolon

Like IPython, pdit suppresses inline output if a statement ends with `;`.

```python
import pandas as pd
df = pd.read_csv("data.csv");
```
