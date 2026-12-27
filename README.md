# Salom, I’m Ravshanbek

I build Python tools for Uzbek text and work on data analysis and Arduino projects. My main project is [UzMatch](https://github.com/ravshanbek-ds/uzmatch), a search library that keeps the original spelling and character positions of each match.

## One search, three spellings

`Toshkent`, `Тошкент` and `Toşkent` can appear in the same dataset. With **[UzMatch 0.4.0](https://github.com/ravshanbek-ds/uzmatch/releases/tag/v0.4.0)**, you can prepare one query and reuse it across records.

```python
from uzmatch import Query

city = Query("toshkent", whole_word=True)
names = ["Тошкент", "Toşkent", "Toshkent", "Toshkentda"]
print([m.text for name in names for m in city.finditer(name)])
# ['Тошкент', 'Toşkent', 'Toshkent']
```

[Try the demo](https://ravshanbek-ds.github.io/uzmatch/#en) · [Install from PyPI](https://pypi.org/project/uzmatch/) · [Open in Colab](https://colab.research.google.com/github/ravshanbek-ds/uzmatch/blob/main/examples/quickstart.ipynb)

**O‘zbekcha** · Lotin va kirill yozuvidagi matndan bitta so‘rov bilan qidiring. Masalan, `loose=True` rejimida `qoqon` deb yozsangiz, **Qo‘qon** va **Қўқон** topiladi. [Demoni sinab ko‘ring](https://ravshanbek-ds.github.io/uzmatch/) yoki [qo‘llanmani o‘qing](https://github.com/ravshanbek-ds/uzmatch/blob/main/README.uz.md).

## Explore my work

| Project | What to look for |
| --- | --- |
| [Tashkent climate & Melbourne housing](https://github.com/ravshanbek-ds/Kaggle) | Inspect 34 years of climate records, spot duplicate observations and compare home prices by suburb. |
| [Housing regression](https://github.com/ravshanbek-ds/Arduino/blob/main/05-ml-07-LinerRegression-amaliyot.ipynb) · [K-means](https://github.com/ravshanbek-ds/Arduino/blob/main/05-ML-15-k-means.ipynb) | Explore prediction errors on a test set and visualise how K-means groups sample points. |
| [Arduino Uno LED fade](https://github.com/ravshanbek-ds/Arduino#readme) | Follow the Uzbek wiring guide and adjust the PWM timing to change the fade speed. |

## Open source

I’ve contributed [scoring validation to AutoXGB](https://github.com/esploro-group/autoxgb/pull/506), [XML escaping fixes to ctxpack](https://github.com/syedaamish11/ctxpack/pull/32) and [CLI tests to TokenTax](https://github.com/NAMAN-VERMA-02/tokentax/pull/15).

If an Uzbek spelling surprises you, [share a small example](https://github.com/ravshanbek-ds/uzmatch/issues/new?template=matching.md) with the text, query and expected match. Contributions are welcome in [Uzbek](https://github.com/ravshanbek-ds/uzmatch/blob/main/CONTRIBUTING.uz.md) or [English](https://github.com/ravshanbek-ds/uzmatch/blob/main/CONTRIBUTING.md).
