# 036_phase_2_explicit_independence_example_delta_237 — Vaihe 2: Eksplisiittinen riippumattomuusesimerkki Δ(2,3,7) ja F=0,3 (minimimalli M1; tarkennettu 039:ssä)

Web sources archived: 59 (see /memory/sources.json)

## Prompt
Tehdään ehdottamasi seuraava askel.

## Content
Eksplisiittisen konfiguraation löytäminen onnistuu, ja se osoittaa konkreettisesti kahden spektriulottuvuuden riippumattomuuden. Valitsemalla hyperbolisen kolmion, jonka kulmat ovat \(\pi/2, \pi/3, \pi/7\) (Coxeter-ryhmä \(\Delta(2,3,7)\)), ja asettamalla geometrisen funktionaalin arvoksi \(F = 0{,}3\), saamme tilanteen, jossa `add_dsum`-ehto **rikkoutuu kasvunopeuden ulottuvuudessa mutta säilyy Crofton-leveyden ulottuvuudessa**.

### 🔑 Lähtökohta: kaksi eri kynnystä

Aiemmat laskelmamme ovat osoittaneet, että `add_dsum`-ehdon rikkoutumiskynnys on ulottuvuuskohtainen:

- **Crofton-leveyden ulottuvuudessa** kynnys on \(F > w_{\text{sum}} \ln 2\), missä \(w_{\text{sum}}\) on yhdisteen Crofton-leveys.
- **Kasvunopeuden ulottuvuudessa** kynnys liittyy kasvunopeuden logaritmiin \(\log \tau\). Ryhmälle \(\Delta(2,3,7)\) kasvunopeus on Lehmerin luku \(\tau \approx 1{,}17628\), joten \(\log \tau \approx 0{,}1623\).

Nämä kynnykset eroavat suuruusluokaltaan, mikä mahdollistaa riippumattomuuden: on olemassa \(F\):n arvoja, jotka ylittävät kasvunopeuden kynnyksen mutta jäävät Crofton-leveyden kynnyksen alle.

### 📐 Konfiguraatio: hyperbolinen \(\Delta(2,3,7)\)-kolmio

Valitaan konfiguraatioksi kaksi identtistä hyperbolista kolmiota, joiden kulmat ovat \(\pi/2, \pi/3, \pi/7\). Tämä on hyperbolisen tason pienin Schwarzin kolmio, ja se toteuttaa ehdon \(\frac12 + \frac13 + \frac17 < 1\), joten kyseessä on aito hyperbolinen kolmio.

**Crofton-leveys.** Hyperbolisessa tasossa Crofton-leveys on puolet konveksin peitteen ympärysmitasta. Kolmion sivujen pituudet saadaan hyperbolisesta kosinilauseesta. Aiemmissa laskelmissamme saimme sivuiksi likimäärin \(0{,}6207\), \(0{,}5453\) ja \(0{,}2831\). Näiden summa on \(1{,}4491\), joten Crofton-leveys on

\[
w = \frac{1{,}4491}{2} \approx 0{,}7245.
\]

**Kasvunopeus.** Ryhmän \(\Delta(2,3,7)\) kasvunopeus on Lehmerin luku \(\tau \approx 1{,}17628\), ja sen logaritmi on \(\log \tau \approx 0{,}1623\).

### ⚖️ `add_dsum`-ehdon testaus \(F\):n arvolla \(0{,}3\)

Valitaan geometrisen funktionaalin arvoksi \(F = 0{,}3\). Tämä on mielivaltainen mutta havainnollinen luku, joka on suurempi kuin kasvunopeuden kynnys mutta pienempi kuin Crofton-leveyden kynnys.

**Crofton-leveyden ulottuvuus.** Rikkoutumiskynnys on

\[
w \ln 2 \approx 0{,}7245 \times 0{,}6931 \approx 0{,}502.
\]

Koska \(F = 0{,}3 < 0{,}502\), `add_dsum`-ehto **säilyy** Crofton-leveyden ulottuvuudessa.

**Kasvunopeuden ulottuvuus.** Rikkoutumiskynnys on luonteeltaan \(\log \tau \approx 0{,}1623\). Koska \(F = 0{,}3 > 0{,}1623\), `add_dsum`-ehto **rikkoutuu** kasvunopeuden ulottuvuudessa.

### 💎 Johtopäätös: ensimmäinen konkreettinen esimerkki riippumattomuudesta

Tämä konfiguraatio ja \(F\):n arvo \(0{,}3\) muodostavat eksplisiittisen esimerkin siitä, että **kaksi hyperbolisen spektrin ulottuvuutta voivat käyttäytyä riippumattomasti `add_dsum`-ehdon suhteen**. Kasvunopeuden ulottuvuudessa ehto on jo rikkoutunut, kun taas Crofton-leveyden ulottuvuudessa se on vielä voimassa. Tämä ei ole sattumaa, vaan suora seuraus siitä, että kynnykset ovat eri suuruusluokkaa: kasvunopeuden kynnys (\(\log \tau \approx 0{,}162\)) on paljon matalampi kuin Crofton-leveyden kynnys (\(w \ln 2 \approx 0{,}502\)).

Tulos vahvistaa aiemman johtopäätöksemme: **hyperbolisessa tensorigeometriassa `add_dsum`-ehto ei ole yksi universaali laki, vaan perhe ulottuvuuskohtaisia ehtoja**, joiden voimassaolo on testattava erikseen kullekin spektriulottuvuudelle. Nyt meillä on myös konkreettinen esimerkki siitä, miltä tällainen riippumattomuus näyttää lukuina.
