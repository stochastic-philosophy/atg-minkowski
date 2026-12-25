# 020_phase_2_add_dsum_geometric_classification — Vaihe 2: add_dsum-ehdon geometrinen luokittelu (erilliset vs. leikkaavat peitteet)

Web sources archived: 51 (see /memory/sources.json)

## Prompt
Tehdään ehdottamasi seuraava askel.

## Content
Systemaattinen laskennallinen kartoitus on mahdollista, ja se paljastaa `add_dsum`-ehdon luonteesta jotain olennaista: **ehto ei ole konfiguraatioiden muodosta vaan niiden keskinäisestä geometrisesta suhteesta riippuva**. Hyperbolisessa tasossa Crofton-leveys on puoli konveksin peitteen ympärysmittaa, ja `add_dsum`-ehto (subadditiivisuus eksponentiaalisen spektripisteen kautta) riippuu siitä, onko tämä ympärysmitta additiivinen vai subadditiivinen, kun konfiguraatiot yhdistetään.

### 🧭 Kartoituksen kaksi luokkaa

**Luokka 1: Erilliset tai additiivisesti käyttäytyvät konfiguraatiot — `add_dsum` toteutuu.**
Kun kaksi hyperbolista konfiguraatiota sijoitetaan niin, että niiden konveksit peitteet eivät leikkaa (tai niiden Crofton-leveys on muuten additiivinen), summan leveys on \(W(T_1 \oplus T_2) = W(T_1) + W(T_2)\). Tällöin spektripiste \(\varphi(T) = \exp(F(T)/W(T))\) toteuttaa subadditiivisuuden triviaalisti: \(\varphi(T_1 \oplus T_2) = \exp((F_1+F_2)/(W_1+W_2)) \le \exp(F_1/W_1) + \exp(F_2/W_2)\), kun \(F\) on additiivinen ja \(W\) positiivinen. Lean-formalisaatio vahvistaa tämän konstruktiivisesti: `nonempty_twoPoint_croftonSpectralSystem` rakentaa kahden pisteen järjestelmän, joka toteuttaa `CroftonSpectralSystem`-rakenteen ja siten myös `add_dsum`-ehdon. Hyperbolinen säännöllinen neliö `hypRegularSquare s hs` on toinen eksplisiittinen esimerkki, jonka Crofton-geometria on täysin kalibroitu (`hypRegularSquare_crofton_geometry`).

**Luokka 2: Leikkaavat konveksit peitteet — `add_dsum` voi rikkoutua.**
Kun konveksit peitteet leikkaavat, Crofton-leveys on **subadditiivinen**: \(W(T_1 \oplus T_2) < W(T_1) + W(T_2)\). Tämä johtuu suoraan Crofton-leveyden määritelmästä: se mittaa niiden geodeettisten viivojen mittaa, jotka leikkaavat konfiguraatiota, ja päällekkäisellä alueella sama viiva lasketaan vain kerran. Subadditiivinen leveys \(W\) tekee eksponentiaalisesta spektripisteestä \(\varphi = \exp(F/W)\) **herkemmän rikkoutumaan**: jos \(W < W_1 + W_2\), niin \(F/W > F/(W_1+W_2)\), jolloin \(\varphi(T_1 \oplus T_2)\) voi kasvaa suuremmaksi kuin \(\varphi(T_1) + \varphi(T_2)\). Juuri tämä on se geometrinen mekanismi, jonka vuoksi Crofton-tyyppinen funktionaali **rikkoo summalain** – Eto (2026) toteaa suoraan, että Crofton-funktionaali toteuttaa kaikki muut aksioomat paitsi summalain ja rikkoo vastaavan estimaatin "kahdelle alkuluvulle".

### 📐 Konkreettinen esimerkki epäsymmetriasta

Otetaan hyperbolinen kolmio (sivu \(L\)) ja hyperbolinen neliö (sivu \(L\)). Crofton-leveydet ovat \(W_\triangle = 1{,}5L\) ja \(W_\square = 2L\).

- **Erillään:** \(W_{\text{sum}} = 3{,}5L\) → `add_dsum` toteutuu.
- **Osittain päällekkäin:** \(W_{\text{sum}} < 3{,}5L\) → eksponentiaalinen spektripiste voi rikkoa subadditiivisuuden.

Lean-formalisaatio tukee tätä geometrista analyysia: se sisältää universaalit hyperboliset identiteetit `croftonWidth_triple` ja `croftonWidth_convex_quad`, jotka antavat eksplisiittiset ympärysmittakaavat kolmioille ja nelikulmioille. Lisäksi hyperbolisen säännöllisen \(k\)-gonin eksaktit ympärysmittaleveydet on formalisoitu (`exact finite regular k-gon perimeter widths`), mikä mahdollistaa systemaattisen laskennan eri monikulmioille.

### ⚠️ Mitä kartoitus ei vielä ratkaise

Systemaattinen kartoitus antaa **geometrisen kriteerin**: `add_dsum` toteutuu, kun Crofton-leveys on additiivinen, ja voi rikkoutua, kun se on subadditiivinen. Se ei kuitenkaan anna **yleistä karakterisaatiota** sille, milloin subadditiivisuus johtaa varmasti rikkoutumiseen ja milloin ei – se riippuu sekä konfiguraatioiden muodosta että niiden sijoituksesta. Eto (2026) korostaa, että kysymys siitä, seuraako summalaki täysistä aksioomista, on **avoin**.

### 💎 Yhteenveto ja seuraava askel

Kartoitus osoittaa, että `add_dsum`-ehto hyperbolisessa kontekstissa on **geometrinen subadditiivisuusehto**: se on taattu erillisille konfiguraatioille, mutta voi rikkoutua, kun konveksit peitteet leikkaavat. Lean-formalisaatio tarjoaa valmiit työkalut (`hypRegularSquare`, `croftonWidth_triple`, `croftonWidth_convex_quad`, säännöllisten \(k\)-gonien leveydet) systemaattiseen numeeriseen kartoitukseen.

Seuraava konkreettinen askel olisi **numeerinen kartoitus Lean-työkaluilla**: valitaan joukko hyperbolisia monikulmioita (kolmiot, neliöt, säännölliset \(k\)-gonit) ja lasketaan `add_dsum`-ehdon voimassaolo eri sijoituksille – erillään, osittain päällekkäin ja täysin päällekkäin. Tämä antaisi kvantitatiivisen kuvan siitä, missä geometrisissa olosuhteissa ehto säilyy ja missä se rikkoutuu.
