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

### Help improve Uzbek search

[Pick a first issue](https://github.com/ravshanbek-ds/uzmatch/issues?q=is%3Aissue%20is%3Aopen%20label%3A%22good%20first%20issue%22) in Python, documentation or the browser demo. Try a [Unicode test](https://github.com/ravshanbek-ds/uzmatch/issues/9) or [help users restore their own text after trying a sample](https://github.com/ravshanbek-ds/uzmatch/issues/14). Questions are welcome in Uzbek and English.

**Birinchi PR uchun** [vazifa tanlang](https://github.com/ravshanbek-ds/uzmatch/issues?q=is%3Aissue%20is%3Aopen%20label%3A%22good%20first%20issue%22). Savolingizni oʻzbekcha yozishingiz mumkin.
