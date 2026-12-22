# Authentic Islamic Duas Open Dataset

**Version:** 1.0.0
**Publisher:** [DuaForAll](https://duaforall.com/)
**License:** [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)
**Records:** 93 verified duas
**Categories:** 16

A free, machine-readable collection of authentic Islamic supplications (*duas*) and
remembrances (*adhkar*), compiled and verified by **DuaForAll**
([duaforall.com](https://duaforall.com/)). Each record includes the Arabic text,
transliteration, English translation, the original Quran or Hadith reference, and a
link to the full page on DuaForAll where the dua is explained in context.

Browse the full collection online in the
[DuaForAll Dua Library](https://duaforall.com/dua-library/).

---

## Contents

```
.
├── README.md          # this file
├── LICENSE            # CC BY 4.0 license text
├── CITATION.cff       # citation metadata
├── EMBED.md           # how to embed the free widgets on your website
├── data/
│   ├── duas.json      # dataset with metadata header (JSON, UTF-8)
│   └── duas.csv       # same records, one row per dua (CSV, UTF-8, quoted)
└── embed/
    ├── index.html             # preview of both widgets + copyable embed codes
    ├── dua-of-the-day.html    # embeddable Dua of the Day widget
    └── zakat-calculator.html  # embeddable Zakat calculator widget
```

## Categories

| Category | Duas |
|---|---:|
| Quranic Duas | 11 |
| Family & Children | 9 |
| Morning & Evening Adhkar | 8 |
| Daily Routine | 8 |
| Protection | 7 |
| Travel | 7 |
| Knowledge & Success | 6 |
| Deceased & Funeral | 6 |
| Forgiveness | 5 |
| Anxiety & Hardship | 5 |
| Health & Healing | 5 |
| Prayer | 5 |
| Rizq & Provision | 4 |
| Dhikr & Tasbeeh | 3 |
| Friday & Salawat | 3 |
| Ramadan | 1 |
| **Total** | **93** |

## Data schema

### `data/duas.json`

The JSON file is an object with dataset-level metadata and a `duas` array:

| Field | Type | Description |
|---|---|---|
| `dataset` | string | Dataset name |
| `version` | string | Dataset version (semantic versioning) |
| `publisher` | string | Publisher name and URL |
| `license` | string | License identifier |
| `count` | integer | Number of records in `duas` |
| `duas` | array | List of dua records (schema below) |

### Record fields (JSON and CSV)

| Field | Type | Description |
|---|---|---|
| `id` | string | Stable identifier, e.g. `DFA-001` |
| `title` | string | Short English title of the dua |
| `category` | string | One of the 16 categories listed above |
| `arabic` | string | Arabic text with diacritics (tashkeel) |
| `transliteration` | string | Romanised pronunciation |
| `english_translation` | string | English meaning |
| `source_reference` | string | Quran surah/ayah or Hadith collection and number, with grading notes where relevant |
| `duaforall_url` | string | Page on duaforall.com where the dua appears with context |

Example record:

```json
{
  "id": "DFA-001",
  "title": "Dua When Waking from Sleep",
  "category": "Morning & Evening Adhkar",
  "arabic": "الْحَمْدُ لِلَّهِ الَّذِي أَحْيَانَا بَعْدَ مَا أَمَاتَنَا وَإِلَيْهِ النُّشُورُ",
  "transliteration": "Al-ḥamdu lillāhil-ladhī aḥyānā ba’da mā amātanā wa-ilayhin-nushūr.",
  "english_translation": "Praise be to Allah, Who has given us life after He caused us to die, and to Him is the resurrection.",
  "source_reference": "Bukhari 6312",
  "duaforall_url": "https://duaforall.com/morning-prayers/"
}
```

The CSV file uses the same field names as its header row, is UTF-8 encoded, and
quotes every field.

## Verification

- Quranic verses were checked against the Uthmani text of the Quran, and each is
  referenced by surah and ayah number.
- Prophetic supplications are referenced to the standard Hadith collections
  (Sahih al-Bukhari, Sahih Muslim, Abu Dawud, Tirmidhi, Ibn Majah and others).
  Where a narration carries a known grading note (for example *da'if*), the note
  is kept in `source_reference` so users can judge for themselves.
- All text in this release is taken from the published pages of DuaForAll.

## Usage

### Python

```python
import json
from collections import Counter

with open("data/duas.json", encoding="utf-8") as f:
    dataset = json.load(f)

duas = dataset["duas"]
print(dataset["dataset"], dataset["version"], len(duas))

# Duas in one category
morning = [d for d in duas if d["category"] == "Morning & Evening Adhkar"]
for d in morning:
    print(d["id"], d["title"], "—", d["source_reference"])

# Count per category
print(Counter(d["category"] for d in duas))
```

With pandas (CSV):

```python
import pandas as pd

df = pd.read_csv("data/duas.csv")
print(df.groupby("category").size().sort_values(ascending=False))
```

### JavaScript (Node.js)

```javascript
import { readFile } from "node:fs/promises";

const dataset = JSON.parse(await readFile("data/duas.json", "utf8"));
const duas = dataset.duas;

// Quranic duas
const quranic = duas.filter((d) => d.category === "Quranic Duas");
for (const d of quranic) {
  console.log(`${d.id} | ${d.title} | ${d.source_reference}`);
}

// Pick a random dua of the day
const pick = duas[Math.floor(Math.random() * duas.length)];
console.log(pick.arabic, "\n", pick.transliteration, "\n", pick.english_translation);
```

In the browser:

```javascript
const { duas } = await fetch("data/duas.json").then((r) => r.json());
document.querySelector("#dua").textContent = duas[0].arabic;
```

> Render Arabic with `dir="rtl"` and `lang="ar"` so diacritics display correctly.

## Free embeddable widgets

Masjid websites, Islamic schools and community blogs can embed a free
**Dua of the Day** or **Zakat Calculator** widget with a single `<iframe>`.
See [EMBED.md](EMBED.md) for the embed codes and details, or open the
[widget preview page](embed/index.html).

## Related resources on DuaForAll

- [Dua Library — browse all duas by category](https://duaforall.com/dua-library/)
- [Daily Duas — morning, evening and everyday supplications](https://duaforall.com/daily-duas/)
- [Quranic Duas — supplications from the Quran, including the Rabbana duas](https://duaforall.com/quranic-duas/)
- [Free Islamic Calculators — Zakat, inheritance (Faraid), Qibla, prayer times and more](https://duaforall.com/free-islamic-calculators/)
- [DuaForAll home page](https://duaforall.com/)

## License

This dataset is released under the
[Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
You are free to share and adapt the material for any purpose, including
commercially, as long as you give appropriate credit. The full license text is in
[`LICENSE`](LICENSE).

**Suggested attribution:**

> "Authentic Islamic Duas Open Dataset" by DuaForAll (https://duaforall.com/dua-library/), licensed under CC BY 4.0.

The underlying Quranic and Hadith texts are part of the Islamic heritage; the
license applies to this compilation, its selection, structure and annotations.

## Citation

Machine-readable citation metadata is provided in [`CITATION.cff`](CITATION.cff).

```bibtex
@misc{duaforall_authentic_duas_2026,
  title     = {Authentic Islamic Duas Open Dataset},
  author    = {{DuaForAll}},
  year      = {2026},
  version   = {1.0.0},
  url       = {https://duaforall.com/dua-library/},
  note      = {Licensed under CC BY 4.0}
}
```

## Contributing and corrections

If you find an error in the text, transliteration, translation or reference,
please report it via [duaforall.com](https://duaforall.com/) so it can be
reviewed and corrected in a future version.
