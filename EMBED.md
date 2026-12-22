# Free Embeddable Islamic Widgets

Two free, lightweight widgets from [DuaForAll](https://duaforall.com/) that **masjid websites, Islamic schools, madrasas and community blogs** can add to any page with a single `<iframe>`.

| Widget | File | What it does |
|---|---|---|
| **Dua of the Day** | [`embed/dua-of-the-day.html`](embed/dua-of-the-day.html) | Shows one verified dua each day from the 93-record dataset in [`data/duas.json`](data/duas.json), with Arabic, transliteration, English translation and source reference, plus an **Another Dua** button. |
| **Zakat Calculator** | [`embed/zakat-calculator.html`](embed/zakat-calculator.html) | Calculates 2.5% Zakat on cash and bank savings, gold and silver (grams or value), investments, business inventory and receivables, minus short-term liabilities, checked against the gold (87.48 g) or silver (612.36 g) Nisab. |

A live preview of both widgets, with one-click copyable embed codes, is in [`embed/index.html`](embed/index.html).

## Why embed them

- **No dependencies.** Plain HTML, CSS and JavaScript. No jQuery, no fonts or scripts loaded from other sites, no tracking, no cookies.
- **Works offline and inside any iframe.** All 93 duas are stored inside the Dua of the Day file, so it makes no network requests and cannot break because of an external API.
- **Mobile-friendly.** The layout adapts to phones, narrow sidebars and wide content columns.
- **Free.** The dua data is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); please keep the attribution link.

## Embed the Dua of the Day

~~~html
<iframe src="https://muhammad-ji.github.io/duaforall-authentic-duas/embed/dua-of-the-day.html"
        title="Dua of the Day by DuaForAll.com"
        width="100%" height="720" style="border:0;max-width:660px;" loading="lazy"></iframe>
<p style="font-size:13px;">Source: Authentic Duas Library by <a href="https://duaforall.com/dua-library/">DuaForAll.com</a> (CC BY 4.0)</p>
~~~

How the daily dua is chosen: the widget counts the days since 1 January 1970 in the visitor's local calendar and cycles through the 93 duas in dataset order, so every visitor sees the same "dua of the day" on a given date and a new one the next day. **Another Dua** moves to the next record; **Back to Today** returns to the day's dua.

## Embed the Zakat Calculator

~~~html
<iframe src="https://muhammad-ji.github.io/duaforall-authentic-duas/embed/zakat-calculator.html"
        title="Zakat Calculator by DuaForAll.com"
        width="100%" height="1500" style="border:0;max-width:660px;" loading="lazy"></iframe>
<p style="font-size:13px;">Full Zakat Guide &amp; Nisab Calculator at <a href="https://duaforall.com/zakat-calculator/">DuaForAll.com</a></p>
~~~

### How the Zakat Calculator works

1. **Assets** = cash in hand + bank savings and deposits + gold + silver + investments + business inventory + recoverable receivables.
2. **Gold** is valued as grams × purity (24k, 22k, 21k or 18k) × gold price per gram, unless a gold value is entered directly. **Silver** is valued as grams × silver price per gram, unless a silver value is entered directly.
3. **Net zakatable wealth** = assets − short-term liabilities (debts and bills due now). It never goes below zero.
4. **Nisab** = 87.48 g × gold price per gram, or 612.36 g × silver price per gram, depending on the Nisab basis selected (silver is the default, as the more cautious threshold).
5. If net zakatable wealth is at or above the Nisab, **Zakat due = 2.5% × net zakatable wealth**; otherwise no Zakat is due.

The result is an estimate. Include only wealth held for a full lunar year (Hawl). Scholars differ on some details, such as jewellery for personal use.

## WordPress and website builders

- **WordPress:** add a **Custom HTML** block and paste the embed code.
- **Wix, Squarespace, Google Sites and similar builders:** add an **Embed / Custom code** element and paste the embed code.
- **Self-hosting:** you may also download the HTML files from this repository and upload them to your own site, then point the iframe `src` to your copy. Please keep the attribution footer inside the widget.

## Attribution

Please keep the attribution footer that is built into each widget, and the attribution line under the iframe:

- Dua of the Day: *Source: Authentic Duas Library by [DuaForAll.com](https://duaforall.com/dua-library/) (CC BY 4.0)*
- Zakat Calculator: *Full Zakat Guide & Nisab Calculator at [DuaForAll.com](https://duaforall.com/zakat-calculator/)*

## Corrections

If you notice an error in a dua's text, transliteration, translation or reference, please report it via [duaforall.com](https://duaforall.com/).
