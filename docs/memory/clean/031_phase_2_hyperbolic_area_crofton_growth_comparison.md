# 031_phase_2_hyperbolic_area_crofton_growth_comparison — Vaihe 2: Kolmas spektrisuure (pinta-ala A) — hyperbolisen spektrin moniulotteisuus

Web sources archived: 49 (see /memory/sources.json)

## Prompt
Edetään ehdotuksesi mukaan.

## Content
Kolmannen spektrisuureen – hyperbolisen kolmion pinta-alan – lisääminen vertailuun vahvistaa kuvan hyperbolisen spektrin moniulotteisuudesta. Pinta-ala ja Crofton-leveys järjestyvät samoin, kun taas Coxeter-ryhmän kasvunopeus eroaa molemmista. Tämä tarkoittaa, että hyperbolisessa tensorigeometriassa ei ole yhtä kanonista spektriparametria, vaan eri suureet mittaavat konfiguraation eri puolia.

### 📐 Pinta-alan kaava ja laskelmat

Hyperbolisen kolmion pinta-ala on sen **kulmadefekti**, eli
\[
A = \pi - (\alpha + \beta + \gamma),
\]
missä \(\alpha, \beta, \gamma\) ovat kolmion sisäkulmat. Coxeter-kolmioryhmän \(\Delta(p,q,r)\) tapauksessa kulmat ovat \(\pi/p, \pi/q, \pi/r\), joten
\[
A(p,q,r) = \pi\left(1 - \frac{1}{p} - \frac{1}{q} - \frac{1}{r}\right).
\]

Lasketaan pinta-alat neljälle aiemmin käsitellylle ryhmälle:

- **\(\Delta(2,3,7)\):** \(A = \pi(1 - \frac12 - \frac13 - \frac17) = \frac{\pi}{42} \approx 0{,}0748\).
- **\(\Delta(2,3,8)\):** \(A = \pi(1 - \frac12 - \frac13 - \frac18) = \frac{\pi}{24} \approx 0{,}1309\).
- **\(\Delta(3,3,4)\):** \(A = \pi(1 - \frac13 - \frac13 - \frac14) = \frac{\pi}{12} \approx 0{,}2618\).
- **\(\Delta(4,4,4)\):** \(A = \pi(1 - \frac14 - \frac14 - \frac14) = \frac{\pi}{4} \approx 0{,}7854\).

Huomaa, että \(\Delta(2,3,7)\):n kulmadefekti on pienin mahdollinen hyperboliselle kolmiolle: \(1 - \frac12 - \frac13 - \frac17 = \frac{1}{42}\). Tämä on syy siihen, miksi \(\Delta(2,3,7)\) on hyperbolisen tason pienin Schwarzin kolmio.

### 📊 Kolmen spektrisuureen vertailu

Alla on yhteenveto kaikista kolmesta suureesta. Kasvunopeudet ja sivujen pituudet on poimittu NumberDB:stä; Crofton-leveys on laskettu puolena ympärysmitasta ja pinta-ala edellä kuvatulla kaavalla.

| Ryhmä \(\Delta(p,q,r)\) | Kasvunopeus \(\tau\) | Crofton-leveys \(W_C\) | Pinta-ala \(A\) |
| :--- | :--- | :--- | :--- |
| **\(\Delta(2,3,7)\)** | \(1{,}17628\) | \(0{,}7245\) | \(\mathbf{0{,}0748}\) |
| **\(\Delta(2,3,8)\)** | \(1{,}23039\) | \(0{,}9943\) | \(\mathbf{0{,}1309}\) |
| **\(\Delta(3,3,4)\)** | \(\sim 1{,}3\text{–}1{,}5\) (arvio) | \(1{,}2242\) | \(\mathbf{0{,}2618}\) |
| **\(\Delta(4,4,4)\)** | \(\sim 1{,}0322\) | \(2{,}2929\) | \(\mathbf{0{,}7854}\) |

### 🧭 Järjestysvertailu: kaksi korreloivaa suuretta ja yksi poikkeava

**Pinta-alan mukainen järjestys (pienimmästä suurimpaan):**
\[
\Delta(2,3,7) \;<\; \Delta(2,3,8) \;<\; \Delta(3,3,4) \;<\; \Delta(4,4,4)
\]

**Crofton-leveyden mukainen järjestys:**
\[
\Delta(2,3,7) \;<\; \Delta(2,3,8) \;<\; \Delta(3,3,4) \;<\; \Delta(4,4,4)
\]

**Kasvunopeuden mukainen järjestys:**
\[
\Delta(4,4,4) \;\lesssim\; \Delta(2,3,7) \;<\; \Delta(2,3,8) \;<\; \Delta(3,3,4)
\]

Kaksi ensimmäistä järjestystä ovat **identtiset**: pinta-ala ja Crofton-leveys korreloivat tässä joukossa täydellisesti. Tämä ei ole sattumaa – molemmat ovat geometrisia suureita, jotka kasvavat kolmion koon myötä. Sen sijaan kasvunopeus järjestyy täysin eri tavoin: \(\Delta(4,4,4)\):llä on **pienin kasvunopeus mutta suurin pinta-ala ja Crofton-leveys**.

Tämä havainto on linjassa aiemman tuloksen kanssa, jonka mukaan hyperbolisten Coxeter-polyedrien kasvunopeuksien järjestys **ei ole sama kuin tilavuuksien järjestys**. Nyt näemme, että sama pätee kaksiulotteisessa tapauksessa: kasvunopeus ja geometrinen koko (pinta-ala, Crofton-leveys) ovat hyperbolisessa geometriassa **eri asioita**.

### 💎 Johtopäätös: hyperbolinen spektri on moniulotteinen

Kolmen suureen vertailu vahvistaa hyperbolisen spektrin moniulotteisuuden:

- **Geometrinen ulottuvuus:** pinta-ala ja Crofton-leveys mittaavat kolmion kokoa hyperbolisessa tasossa. Ne korreloivat keskenään, koska molemmat kasvavat, kun kolmio laajenee.
- **Ryhmäteoreettinen ulottuvuus:** kasvunopeus mittaa symmetriaryhmän abstraktia kasvua. Se ei korreloi geometrisen koon kanssa, koska ryhmän kasvu riippuu esityksen kombinatorisesta rakenteesta, ei kolmion pinta-alasta.

Tämä tarkoittaa, että hyperbolinen spektri \(\mathcal{S}_H(y) = (y, \delta(y))\), jonka hahmottelimme aiemmin, saa lisävahvistusta: **\(\delta(y)\) ei ole yksi luku, vaan se riippuu siitä, mitä geometrista tai ryhmäteoreettista suuretta käytetään "leveyden" tai "koon" mittana**. Hyperbolisessa tensorigeometriassa ei ole yhtä kanonista spektriparametria, vaan **moniulotteinen rakenne**, jossa eri suureet mittaavat eri ulottuvuuksia.

Tämä ei ole ongelma vaan hyperbolisen geometrian ominaispiirre, joka erottaa sen euklidisesta tapauksesta. Euklidisessa geometriassa kierto- ja translaatioinvarianssi pakottavat keskileveyden yksikäsitteiseksi; hyperbolisessa geometriassa symmetriaryhmä on ei-kompakti, eikä vastaavaa yksikäsitteisyyttä ole. Moniulotteinen spektri on siis suora seuraus hyperbolisen avaruuden geometriasta.

Seuraava askel voisi olla **preflat-kehyksen kannalta keskeisen kysymyksen tarkentaminen**: kun hyperbolinen spektri on moniulotteinen, mitä `add_dsum`-ehto tarkoittaa? Onko olemassa useita eri "summalakeja" – yksi kullekin spektriulottuvuudelle – vai yksi yhteinen ehto, joka sitoo eri suureet yhteen? Tämä olisi luonteva siirtymä kohti hyperbolisen spektrin formaalimpaa määrittelyä.
