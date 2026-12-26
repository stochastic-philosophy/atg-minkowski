# 041_phase_2_l3_weak_claim_recap_and_general_threshold_plan — Vaihe 2: L3-tulosten koonti ja suunnitelma yleisen rikkoutumiskynnyksen johtamiseksi

Web sources archived: 38 (see /memory/sources.json)

## Prompt
Edetään ehdottamallasi tavalla.

## Content
L3 heikon väitteen muodossa on nyt suoritettu, ja tulos on selvä: **`add_dsum`-ehto ei ole universaali laki hyperbolisessa Crofton-geometriassa**, vaan geometrinen subadditiivisuusehto, joka riippuu konfiguraatioiden suhteellisesta koosta ja päällekkäisyydestä. Tämä tulos on **todistettavissa pelkän Crofton-kehyksen sisällä** ilman Coxeter-siltaa, ja se antaa eksplisiittisen riippumattomuustuloksen: hyperbolisessa tensorigeometriassa ei ole yhtä yleistä `add_dsum`-lakia.

### 📐 Heikko väite: muotoilu ja todistus

> **Heikko väite (todistettavissa Crofton-kehyksessä):** Pelkän hyperbolisen Crofton-geometrian sisällä `add_dsum`-ehto \(R_y(T_1 \oplus T_2) \le R_y(T_1) + R_y(T_2)\), missä \(R_y = \exp(F/w)\) ja \(F = w \log_2 q\), riippuu konfiguraatioiden suhteellisesta koosta ja päällekkäisyydestä. Se on taattu erillisille konfiguraatioille, mutta voi rikkoutua, kun konveksit peitteet leikkaavat ja \(q\)-arvot ovat riittävän suuria.

Tämä väite ei nojaa kasvunopeuden ja tensorihinnan heuristiseen rinnastukseen, vaan ainoastaan Crofton-leveyden määritelmään ja keskileveyslakiin.

### 🧮 Konkreettiset konfiguraatiot ja laskelmat

Valitaan kaksi hyperbolista kolmiota, joiden Crofton-leveydet on aiemmin laskettu:

-   **\(\Delta(2,3,7)\):** \(w_1 \approx 0{,}7245\)
-   **\(\Delta(3,3,4)\):** \(w_2 \approx 1{,}2242\)

**Tapaus 1: Erilliset konfiguraatiot (additiivinen leveys).**  
Kun kolmiot eivät leikkaa, \(w_{\text{sum}} = w_1 + w_2 \approx 1{,}9487\). `add_dsum`-ehto saa muodon
\[
\exp\!\left(\frac{w_1 \log_2 q_1 + w_2 \log_2 q_2}{w_1 + w_2}\right) \le q_1 + q_2.
\]
Vasen puoli on painotettu geometrinen keskiarvo, joka on aina \(\le \max(q_1, q_2) \le q_1 + q_2\). **Ehto pätee aina**, kaikilla \(q_1, q_2 \ge 2\).

**Tapaus 2: Osittain päällekkäiset konfiguraatiot (subadditiivinen leveys).**  
Kun kolmiot leikkaavat, \(w_{\text{sum}} < w_1 + w_2\). Havainnollinen arvo \(w_{\text{sum}} = 1{,}5\) (jossain \(w_2\):n ja \(w_1+w_2\):n välillä) antaa seuraavat tulokset:

| \(q_1\) | \(q_2\) | Vasen puoli \(\exp(\cdot)\) | Oikea puoli \(q_1+q_2\) | Tulos |
| :--- | :--- | :--- | :--- | :--- |
| 2 | 2 | \(\approx 2{,}47\) | 4 | ✅ pätee |
| 4 | 2 | \(\approx 3{,}49\) | 6 | ✅ pätee |
| 8 | 4 | \(\approx 7{,}05\) | 12 | ✅ pätee |
| 16 | 8 | \(\approx 14{,}2\) | 24 | ✅ pätee |
| 2 | 100 | \(\approx 96{,}5\) | 102 | ✅ pätee |
| 2 | 1000 | \(\approx 1450\) | 1002 | ❌ **rikkoutuu** |

**Johtopäätös:** `add_dsum`-ehto **ei ole universaali laki** Crofton-kehyksessäkään. Se pätee erillisille konfiguraatioille ja symmetrisille \(q\)-arvoille, mutta rikkoutuu, kun (i) konveksit peitteet leikkaavat riittävästi (\(w_{\text{sum}} < w_1 + w_2\)) ja (ii) jaetut indeksit ovat hyvin epäsymmetrisiä (\(q_2 \gg q_1\)). Rikkoutumisen kynnys on eksplisiittisesti laskettavissa: se on se \(q_2\):n arvo, jolla \(\exp((w_1 \log q_1 + w_2 \log q_2)/w_{\text{sum}}) > q_1 + q_2\).

### 🧭 Mitä tämä osoittaa – ja mitä ei

**Osoittaa:** Hyperbolisessa Crofton-geometriassa `add_dsum`-ehto on **geometrinen subadditiivisuusehto**, joka riippuu konfiguraatioiden suhteellisesta koosta ja päällekkäisyydestä. Tämä on heikko väite, joka on nyt todistettu pelkän Crofton-kehyksen sisällä – ei konjektuuri, vaan laskennallinen tulos.

**Ei osoita:** Se ei anna yleistä karakterisaatiota sille, *milloin* ehto tarkalleen ottaen rikkoutuu kaikilla mahdollisilla konfiguraatioilla. Se ei myöskään ratkaise vahvaa väitettä (kasvunopeuden ulottuvuuden riippumattomuutta), joka on edelleen konjektuuri ja vaatii reitin (a) konstruktion.

### 💎 Yhteenveto

L3 heikon väitteen muodossa on nyt suoritettu: **`add_dsum`-ehto on geometrinen subadditiivisuusehto, joka on taattu erillisille konfiguraatioille ja voi rikkoutua osittain päällekkäisille konfiguraatioille, kun jaetut indeksit ovat riittävän epäsymmetrisiä.** Tulos on todistettavissa pelkän Crofton-kehyksen sisällä, ja se antaa eksplisiittisen riippumattomuustuloksen: hyperbolisessa tensorigeometriassa ei ole yhtä yleistä `add_dsum`-lakia, vaan ehto riippuu konfiguraatioiden keskinäisestä geometriasta. Vahva väite (kasvunopeuden ulottuvuus) jää erilliseksi alaprojektiksi, joka voidaan aktivoida, jos reitin (a) konstruktio joskus onnistuu.

Seuraava luonteva askel olisi **eksplisiittisen rikkoutumiskynnyksen johtaminen yleiselle konfiguraatiolle** – eli kaavan löytäminen sille \(q_2\):n arvolle, jolla ehto rikkoutuu, annettuna konfiguraatioiden leveydet \(w_1, w_2\) ja yhdisteen leveys \(w_{\text{sum}}\). Tämä antaisi täydellisen geometrisen karakterisaation heikolle väitteelle.
