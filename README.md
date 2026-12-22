## [UzMatch](https://github.com/ravshanbek-ds/uzmatch) · Uzbek search for Python

Type `qoqon` and find both **Qo‘qon** and **Қўқон**. UzMatch searches Uzbek Latin and Cyrillic text, keeps the original spelling and gives you the exact positions to highlight.

**[UzMatch 0.3.0](https://pypi.org/project/uzmatch/0.3.0/)** · One query for `oʻzbekiston` finds `Ўзбекистон`, `O‘zbekiston` and `Özbekiston`. Use `--count` to count matches across lines. [Find a first task](https://github.com/ravshanbek-ds/uzmatch/issues?q=is%3Aopen%20is%3Aissue%20label%3A%22good%20first%20issue%22%20no%3Aassignee%20comments%3A0) or [read the contribution guide](https://github.com/ravshanbek-ds/uzmatch/blob/main/CONTRIBUTING.md).

```sh
python -m pip install -U uzmatch
```

```python
from uzmatch import finditer

cities = "Qo‘qon, Қўқон, Qarshi"
print([hit.text for hit in finditer(cities, "qoqon", loose=True)])
# ['Qo‘qon', 'Қўқон']
```

[Live demo](https://ravshanbek-ds.github.io/uzmatch/#en) · [O‘zbekcha demo](https://ravshanbek-ds.github.io/uzmatch/) · [Try it in Colab](https://colab.research.google.com/github/ravshanbek-ds/uzmatch/blob/main/examples/quickstart.ipynb) · [O‘zbekcha qo‘llanma](https://github.com/ravshanbek-ds/uzmatch/blob/main/README.uz.md) · [Share a spelling example](https://github.com/ravshanbek-ds/uzmatch/issues/new?template=matching.md)

### Help improve Uzbek search

[Pick a first issue](https://github.com/ravshanbek-ds/uzmatch/issues?q=is%3Aissue%20is%3Aopen%20label%3A%22good%20first%20issue%22) in Python, documentation or the browser demo. Try a [test for repeated apostrophes](https://github.com/ravshanbek-ds/uzmatch/issues/19) or [help users restore their own text after trying a sample](https://github.com/ravshanbek-ds/uzmatch/issues/14). Questions are welcome in Uzbek and English.

**[UzMatch 0.3.0](https://pypi.org/project/uzmatch/0.3.0/)** · `oʻzbekiston` deb qidirsangiz, `Ўзбекистон`, `O‘zbekiston` va `Özbekiston` topiladi. `--count` barcha mosliklarni sanaydi. [Birinchi vazifangizni tanlang](https://github.com/ravshanbek-ds/uzmatch/issues?q=is%3Aopen%20is%3Aissue%20label%3A%22good%20first%20issue%22%20no%3Aassignee%20comments%3A0). Savolingizni oʻzbekcha yozishingiz mumkin.
