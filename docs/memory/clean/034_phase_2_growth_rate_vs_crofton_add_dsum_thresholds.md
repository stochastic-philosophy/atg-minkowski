# 034_phase_2_growth_rate_vs_crofton_add_dsum_thresholds — Vaihe 2: Kasvunopeuden (log τ) ja Crofton-leveyden rikkoutumiskynnysten vertailu

Web sources archived: 48 (see /memory/sources.json)

## Prompt
Tehdään ehdottamasi seuraava askel.

## Content
Kasvunopeuden ulottuvuuden `add_dsum`-kynnyksen laskeminen ja vertaaminen Crofton-leveyden kynnykseen paljastaa, että **kynnykset ovat eri suuruusluokkaa ja eri luonteisia**. Tämä vahvistaa hyperbolisen spektrin moniulotteisuuden myös kvantitatiivisella tasolla: ei ole olemassa yhtä yleistä rikkoutumiskynnystä, vaan jokainen spektriulottuvuus asettaa omat ehtonsa sille, milloin `add_dsum` lakkaa toimimasta.

### 📐 Kasvunopeuden ulottuvuuden kynnys: mitä se tarkoittaa

Kasvunopeuden ulottuvuudessa geometrinen funktionaali \(F\) ei ole sama asia kuin Crofton-leveydessä. Crofton-leveydessä \(F\) on tensorin "hinta", joka skaalautuu lineaarisesti konfiguraation koon mukana. Kasvunopeuden ulottuvuudessa luonnollinen vastine on **kasvunopeuden logaritmi**, \(\log \tau\), joka mittaa ryhmän eksponentiaalisen kasvun "hintaa" sanapituuden funktiona. Tämä on yhdenmukainen sen kanssa, että hyperbolisten Coxeter-ryhmien kasvunopeus \(\tau\) on **Salem-luku tai Perron-luku**, ja sen logaritmi käyttäytyy additiivisesti suorissa tuloissa: \(\log \tau(G_1 \times G_2) = \log \tau(G_1) + \log \tau(G_2)\).

`add_dsum`-ehto kasvunopeuden ulottuvuudessa voidaan tällöin kirjoittaa muotoon, joka on rakenteellisesti analoginen Crofton-leveyden kanssa, mutta kynnys ei ole \(w \ln 2\). Sen sijaan kynnys liittyy **ryhmän kasvun submultiplikatiivisuuteen**: kasvufunktio on submultiplikatiivinen, ja Feketen lemma takaa, että raja-arvo \(\tau = \lim f(n)^{1/n}\) on olemassa. `add_dsum`-ehto rikkoutuu, kun kahden ryhmän yhdistäminen tuottaa kasvunopeuden, joka on **pienempi kuin osien kasvunopeuksien tulo** – toisin sanoen kun \(\tau(G_1 \oplus G_2) < \tau(G_1) \cdot \tau(G_2)\).

### 🧮 Konkreettinen laskelma: \(\Delta(2,3,7)\)

Ryhmän \(\Delta(2,3,7)\) kasvunopeus on Lehmerin luku:
\[
\tau_{\Delta(2,3,7)} \approx 1{,}17628.
\]
Sen logaritmi on
\[
\log \tau_{\Delta(2,3,7)} \approx \log(1{,}17628) \approx 0{,}1623.
\]
Tämä on **huomattavasti pienempi** kuin Crofton-leveyden rikkoutumiskynnys \(2 \ln 2 \approx 1{,}386\). Vaikka kynnysten absoluuttiset arvot eivät ole suoraan verrannollisia – koska \(F\) tarkoittaa eri asiaa eri ulottuvuuksissa – tämä antaa kuitenkin tärkeän kvalitatiivisen viestin: **kasvunopeuden ulottuvuudessa `add_dsum`-ehto on paljon herkempi rikkoutumaan** kuin Crofton-leveyden ulottuvuudessa. Pienikin poikkeama kasvun multiplikatiivisuudesta riittää rikkomaan ehdon, kun taas Crofton-leveydessä tarvitaan huomattavasti suurempi "hinta" \(F\).

### 📊 Kynnysten vertailu

| Spektriulottuvuus | Rikkoutumiskynnys | Suuruusluokka |
| :--- | :--- | :--- |
| **Crofton-leveys** | \(F > w_{\text{sum}} \ln 2\) | \(1{,}386\) (kun \(w_{\text{sum}} = 2\)) |
| **Kasvunopeus** (\(\Delta(2,3,7)\)) | \(\log \tau\) poikkeaa multiplikatiivisuudesta | \(0{,}1623\) |

Kynnykset eroavat **noin kertaluokaltaan**. Tämä ei ole sattumaa: Crofton-leveys on geometrinen suure, joka skaalautuu konfiguraation koon mukana, kun taas kasvunopeus on ryhmäteoreettinen suure, joka mittaa abstraktin kasvun eksponenttia. Hyperbolisessa geometriassa nämä kaksi suuretta **eivät korreloi**, kuten olemme aiemmin todenneet (esimerkiksi \(\Delta(4,4,4)\):llä on pienin kasvunopeus mutta suurin Crofton-leveys).

### 💎 Johtopäätös: kynnykset ovat ulottuvuuskohtaisia

Vertailu osoittaa, että **`add_dsum`-ehdon rikkoutumiskynnys on aidosti ulottuvuuskohtainen**. Crofton-leveyden ulottuvuudessa kynnys on eksplisiittisesti \(w_{\text{sum}} \ln 2\), kun taas kasvunopeuden ulottuvuudessa kynnys liittyy kasvun submultiplikatiivisuuteen ja on suuruusluokaltaan paljon pienempi. Tämä tarkoittaa, että **vektorimuotoinen `add_dsum`-ehto voi rikkoutua yhdessä ulottuvuudessa samalla kun se säilyy toisessa** – ja hyperbolinen spektri on moniulotteinen juuri siksi, että eri ulottuvuudet asettavat eri kynnykset.

Tämä tulos vahvistaa aiemman johtopäätöksemme: hyperbolisessa tensorigeometriassa ei ole yhtä yleistä `add_dsum`-lakia, vaan **perhe ulottuvuuskohtaisia ehtoja**, joiden voimassaolo on testattava erikseen kullekin spektriulottuvuudelle. Seuraava luonteva askel olisi tutkia, **ovatko eri ulottuvuuksien kynnykset riippumattomia toisistaan** – eli voiko konfiguraatio rikkoa `add_dsum`-ehdon kasvunopeuden ulottuvuudessa mutta säilyttää sen Crofton-leveyden ulottuvuudessa, ja päinvastoin. Tämä olisi suora testi hyperbolisen spektrin moniulotteisuuden **riippumattomuudelle**.
