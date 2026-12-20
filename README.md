## [UzMatch](https://github.com/ravshanbek-ds/uzmatch) · Uzbek search for Python

Type `qoqon` and find both **Qo‘qon** and **Қўқон**. UzMatch searches Uzbek Latin and Cyrillic text, keeps the original spelling and gives you the exact positions to highlight.

Install [UzMatch from PyPI](https://pypi.org/project/uzmatch/) on Python 3.10 or newer.

```sh
pip install uzmatch
```

```python
from uzmatch import finditer

cities = "Qo‘qon, Қўқон, Qarshi"
print([hit.text for hit in finditer(cities, "qoqon", loose=True)])
# ['Qo‘qon', 'Қўқон']
```

[Live demo](https://ravshanbek-ds.github.io/uzmatch/#en) · [O‘zbekcha demo](https://ravshanbek-ds.github.io/uzmatch/) · [Try it in Colab](https://colab.research.google.com/github/ravshanbek-ds/uzmatch/blob/main/examples/quickstart.ipynb) · [O‘zbekcha qo‘llanma](https://github.com/ravshanbek-ds/uzmatch/blob/main/README.uz.md) · [Share a spelling example](https://github.com/ravshanbek-ds/uzmatch/issues/new?template=matching.md)
