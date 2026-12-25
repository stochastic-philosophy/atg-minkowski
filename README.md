# Arithmetic Tensor Geometry in Minkowski Metric (`atg-minkowski`)

[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Tutkimusarkisto-6ea8fe)](https://stochastic-philosophy.github.io/atg-minkowski/)
[![Code License: MIT](https://img.shields.io/badge/Code%20License-MIT-yellow.svg)](LICENSE)
[![Content License: CC BY 4.0](https://img.shields.io/badge/Content%20License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

Avoin tutkimusarkisto ja koneluettava AI-muisti, jossa tutkitaan euklidisen **aritmeettisen tensorigeometrian (ATG)** yleistettävyyttä indefiniittiin **Minkowskin metriikkaan**, hyperboliseen Crofton-geometriaan ja kausaalisiin rakenteisiin.

> **In English:** Open exploratory research log and machine-readable AI memory investigating whether Euclidean *Arithmetic Tensor Geometry* (placed tensors, geometric price functionals, mean-width laws, and connections to Strassen's asymptotic spectrum) can be generalized to indefinite Minkowski signature, hyperbolic Crofton geometry, and causal structures. Primary research notes are written in Finnish, with English mathematical terminology and linked literature references.

---

## Julkaistu sivusto ja koneluettava muisti

* **Tutkimusarkisto (etusivu):** [https://stochastic-philosophy.github.io/atg-minkowski/](https://stochastic-philosophy.github.io/atg-minkowski/)
* **Tilannekuva (`CURRENT_STATE.md`):** [memory/CURRENT_STATE.md](https://stochastic-philosophy.github.io/atg-minkowski/memory/CURRENT_STATE.md)
* **Päätöspuu (visuaalinen & koneluettava):** [tree.html](https://stochastic-philosophy.github.io/atg-minkowski/tree.html) · [memory/DECISION_TREE.md](https://stochastic-philosophy.github.io/atg-minkowski/memory/DECISION_TREE.md) · [memory/decision_tree.json](https://stochastic-philosophy.github.io/atg-minkowski/memory/decision_tree.json)
* **Koottu lähdeluettelo:** [sources.html](https://stochastic-philosophy.github.io/atg-minkowski/sources.html) · [memory/sources.json](https://stochastic-philosophy.github.io/atg-minkowski/memory/sources.json)
* **AI-hakemisto:** [llms.txt](https://stochastic-philosophy.github.io/atg-minkowski/llms.txt) · [memory/index.json](https://stochastic-philosophy.github.io/atg-minkowski/memory/index.json)

---

## Tutkimusohjelman päälinjat

1. **Tausta ja euklidinen ydin (`001–004`):** Sijoitettujen tensorien neljä peruslakia, keskileveyslaki sekä summalain kytkentä Strassenin asymptoottiseen spektriin.
2. **Indefiniitin metriikan esteet (`005–008`):** Suoran pseudo-euklidisen korvauksen hajoaminen, parien summaan perustuvan kandidaatin kumoutuminen laskuesimerkeillä sekä rakenteellinen este (avaruudellisten suuntien hyperboloidi $\mathbb{H}^n$ on ei-kompakti, kun taas kompaktit nollasuunnat eivät määrää $\ge 2$D-geometriaa).
3. **Hyperbolinen Crofton-geometria ja `add_dsum` (`009–018`):** Kurssinkorjaus hyperbolisista quermassintegraaleista ($W_1$) kanoniseen Crofton-leveyteen ($W_C$, Liouville–Santaló-mitta), summalain itsenäisyys aksioomana (*preflat* vs. *flat*) sekä numeeriset ja konfiguraatiokohtaiset testit (esim. hyperbolinen säännöllinen neliö).

Tutkimuslokissa säilytetään avoimesti myös **hylätyt ehdokkaat, kumotut välitulokset ja avoimet paluupisteet**, jotta päättelyketju pysyy läpinäkyvänä ja falsifioitavana.

---

## Repositorion rakenne

```text
.
├── docs/                      # GitHub Pages -julkaisukansio
│   ├── index.html             # Etusivu ja vaihekohtainen sisällysluettelo
│   ├── tree.html              # Interaktiivinen Mermaid-päätöspuu ja avoimet haarat
│   ├── sources.html           # Suodatettava koottu lähdeluettelo
│   ├── llms.txt               # Tiivis hakemisto kielimalleille
│   ├── assets/                # CSS-tyylit ja favicon
│   ├── entries/               # Renderöidyt HTML-merkinnät (MathJax, ajatteluketjut ja lähteet)
│   └── memory/                # Koneluettava muisti
│       ├── CURRENT_STATE.md   # Projektin ajantasainen tilannekuva
│       ├── DECISION_TREE.md   # Päätöspuu Markdown-muodossa
│       ├── decision_tree.json # Päätöspuu JSON-muodossa
│       ├── index.json         # Merkintöjen, liitteiden ja työkirjojen hakemisto
│       ├── sources.json       # Deduplikoitu lähdemetadata
│       └── clean/             # Siivotut .md-merkinnät ilman ajatteluketjuja ja hakukatkelmia
├── notebooks/                 # Mahdolliset numeeriset ja symboliset Colab/Jupyter-työkirjat
├── LICENSE                    # MIT-lisenssi ohjelmistokoodille
└── README.md
```

---

## Episteeminen status ja työskentelytapa

* Kyseessä on itsenäinen, tutkiva työmuisti (*exploratory research log*), jota edistetään ihmisen ja kielimallien (DeepSeek, Gemini) sekä laskennallisten työkalujen yhteistyönä.
* Aineisto ei ole vertaisarvioitu julkaisu. Kirjallisuudesta ja Lean 4 -formalisaatioista poimitut tulokset erotetaan työmuistissa omista hypoteeseista ja kokeellisista laskuista.
* Kaikki sivuston rakentamisessa käytetyt rakenteet on suunniteltu niin, että uudet keskustelut ja ulkopuoliset lukijat voivat tarkistaa jokaisen johtopäätöksen ja hylätyn haaran alkuperäisestä merkinnästä.

---

## Viittaaminen (Citation)

Jos hyödynnät tämän repositorion tekstiä, analyysejä, päätöspuuta tai koodia, viittaa lähteeseen esimerkiksi seuraavasti:

> Arvilommi, L. (2026). *Arithmetic Tensor Geometry in Minkowski Metric — Tutkimusarkisto ja AI-muisti* (`atg-minkowski`). GitHub. https://github.com/stochastic-philosophy/atg-minkowski

---

## Lisenssit (Dual Licensing)

Tämä repositorio käyttää kaksoislisensointia, jotta sekä lähdekoodin että tieteellisen sisällön avoin jatkokäyttö olisi yksiselitteistä ja juridisesti selkeää:

### 1. Ohjelmistokoodi — MIT License
Kaikki repositorion ohjelmistokoodi — mukaan lukien skriptit, sivustogeneraattori, HTML/CSS/JavaScript-pohjat sekä mahdolliset Python- ja Jupyter/Colab-työkirjat (`notebooks/`, `docs/assets/`, `*.py`, `*.ipynb`) — on lisensoitu **MIT-lisenssillä**. Katso tarkemmat ehdot tiedostosta [`LICENSE`](LICENSE).

### 2. Tieteellinen sisältö, teksti ja kaaviot — CC BY 4.0
Kaikki repositorion alkuperäinen tekstisisältö, tutkimusmerkinnät, analyysit, yhteenvedot, tilannekuvat, päätöspuut ja dokumentaatio (`README.md`, `docs/memory/*`, `docs/entries/*`, `docs/tree.html`, `docs/llms.txt`) on lisensoitu kansainvälisellä **[Creative Commons Nimeä 4.0 (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)** -lisenssillä.

[![CC BY 4.0](https://licensebuttons.net/l/by/4.0/88x31.png)](https://creativecommons.org/licenses/by/4.0/)

Voit vapaasti:
* **Jakaa** — kopioida ja levittää aineistoa missä tahansa välineessä ja muodossa.
* **Muunnella** — remiksata, muokata ja luoda uutta aineiston pohjalta missä tahansa tarkoituksessa, myös kaupallisesti.

Seuraavin ehdoin:
* **Nimeä (Attribution)** — Sinun on mainittava tekijä (*Lauri Arvilommi*), lisättävä linkki lisenssiin ja ilmoitettava, jos olet tehnyt muutoksia.

### 3. Kolmannen osapuolen viitemateriaali
Merkintöjen `DeepSeek-lähteet`-osioihin sekä tiedostoihin `sources.html` ja `memory/sources.json` arkistoidut lyhyet hakukatkelmat, otsikot ja bibliografiset metatiedot kuuluvat niiden alkuperäisille tekijöille ja julkaisijoille. Ne on sisällytetty arkistoon ainoastaan lähdeviitteiksi ja tutkimuspolun jäljitettävyyttä varten, eivätkä ne kuulu tämän repositorion MIT- tai CC BY 4.0 -lisenssien piiriin.
