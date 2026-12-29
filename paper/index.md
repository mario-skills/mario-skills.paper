---
kernelspec:
  name: python3
  display_name: 'Python 3'
---

+++ {"part": "abstract"}

*(The abstract, written by the author.)*

+++

```{code-cell} python3
:tags: [remove-cell]
import sys
from pathlib import Path

root = next(p for p in (Path.cwd(), *Path.cwd().parents) if (p / "myst.yml").is_file())
sys.path.insert(0, str(root / "paper"))
from _results import RESULTS
```

## Introduction

*(Written by the author.)*

## Results

*(No result yet: the tables committed so far come from checks of the tools. Every number here will be an `{eval}` expression on
`RESULTS`, read from a table a component committed.)*

The commit of each component the article was built from is listed in
[](provenance.md).
