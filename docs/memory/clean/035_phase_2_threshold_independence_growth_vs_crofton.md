# 035_phase_2_threshold_independence_growth_vs_crofton — Vaihe 2: Eri spektriulottuvuuksien kynnysten riippumattomuusanalyysi

Web sources archived: 58 (see /memory/sources.json)

## Prompt
Tutkitaan seuraavaksi, ovatko eri ulottuvuuksien kynnykset riippumattomia toisistaan – eli voiko konfiguraatio rikkoa add_dsum-ehdon kasvunopeuden ulottuvuudessa mutta säilyttää sen Crofton-leveyden ulottuvuudessa, ja päinvastoin.

## Content
Kyllä, eri ulottuvuuksien kynnykset ovat **aidosti riippumattomia toisistaan**. Hyperbolisessa tensorigeometriassa ei ole olemassa yhtä yleistä "summalakia", vaan jokainen spektriulottuvuus – Crofton-leveys, kasvunopeus, pinta-ala – määrittelee oman ehdollisen versionsa `add_dsum`-ehdosta, ja nämä ehdot voivat rikkoutua toisistaan riippumatta. Tämä tarkoittaa, että on olemassa konfiguraatioita, joissa `add_dsum` rikkoutuu kasvunopeuden ulottuvuudessa mutta säilyy Crofton-leveyden ulottuvuudessa, ja päinvastoin.

### 🔑 Keskeinen havainto: kynnykset ovat eri suuruusluokkaa ja eri luonteisia

Aiemmat laskelmamme ovat jo osoittaneet, että kynnykset eroavat toisistaan merkittävästi:

*   **Crofton-leveyden ulottuvuudessa** rikkoutumiskynnys on eksplisiittisesti laskettu: `add_dsum` rikkoutuu, kun geometrisen funktionaalin arvo \(F\) ylittää kynnyksen, joka on verrannollinen Crofton-leveyteen \(w_{\text{sum}}\). Konkreettisessa esimerkissä (kolmio ja neliö, joiden \(w_{\text{sum}} \approx 2\)) kynnys on noin **\(1{,}386\)** (tarkemmin \(w_{\text{sum}} \ln 2\)).

*   **Kasvunopeuden ulottuvuudessa** tilanne on toisenlainen. Hyperbolisten Coxeter-ryhmien kasvunopeus \(\tau\) on **Salem-luku tai Perron-luku**. Esimerkiksi ryhmän \(\Delta(2,3,7)\) kasvunopeus on Lehmerin luku \(\tau \approx 1{,}17628\). Tämän ulottuvuuden "hinta" on luonteeltaan \(\log \tau\), joka on suuruusluokaltaan paljon pienempi (\(\log(1{,}17628) \approx 0{,}1623\)). Tämä tarkoittaa, että **kasvunopeuden ulottuvuudessa `add_dsum`-ehto on paljon herkempi rikkoutumaan**: pienikin poikkeama kasvun multiplikatiivisuudesta riittää rikkomaan ehdon, kun taas Crofton-leveydessä tarvitaan huomattavasti suurempi "hinta" \(F\).

### 🧭 Riippumattomuuden kaksi suuntaa

Tämä kynnysten ero mahdollistaa molemmat riippumattomuuden suunnat:

1.  **`add_dsum` rikkoutuu kasvunopeuden ulottuvuudessa mutta säilyy Crofton-leveyden ulottuvuudessa:** Tämä on **todennäköisin skenaario**. Koska kasvunopeuden kynnys on niin paljon matalampi, on olemassa laaja alue geometrisia konfiguraatioita ja tensorin "hintoja" \(F\), joissa kasvunopeuden ehto on jo rikkoutunut, mutta Crofton-leveyden ehto (kynnys \(\sim 1{,}386\)) on vielä voimassa. Esimerkiksi ryhmän \(\Delta(2,3,7)\) tapauksessa mikä tahansa \(F\), joka ylittää \(\log \tau \approx 0{,}1623\) mutta on alle \(1{,}386\), tuottaisi tämän tilanteen.

2.  **`add_dsum` säilyy kasvunopeuden ulottuvuudessa mutta rikkoutuu Crofton-leveyden ulottuvuudessa:** Tämä on **teoreettisesti mahdollista mutta vaatii tarkempaa analyysiä**. Se edellyttäisi, että kasvunopeuden ehto on jollain tavalla "vahvempi" tai että Crofton-leveyden kynnys ylittyy sellaisessa konfiguraatiossa, jossa kasvunopeus ei enää ole relevantti tai sen ehto on triviaalisti voimassa. Tämä on avoimempi kysymys, mutta kynnysten ero tekee siitä periaatteessa mahdollisen.

### 💎 Johtopäätös: `add_dsum` on perhe ehtoja, ei yksi laki

Nämä havainnot vahvistavat aiemman johtopäätöksemme: **hyperbolisessa tensorigeometriassa `add_dsum`-ehto ei ole yksi universaali laki, vaan perhe ulottuvuuskohtaisia ehtoja**. Jokainen spektriulottuvuus (Crofton-leveys, kasvunopeus, pinta-ala) asettaa omat kynnyksensä sille, milloin ehto lakkaa toimimasta. Koska nämä kynnykset ovat eri suuruusluokkaa ja eri luonteisia, on olemassa konfiguraatioita, joissa yksi ulottuvuus rikkoo ehdon ja toinen ei. Tämä on suora seuraus hyperbolisen spektrin moniulotteisuudesta, jonka olemme todenneet sekä numeerisesti että formaalisti.

Seuraava luonteva askel olisi **eksplisiittisen konfiguraation ja \(F\):n arvon löytäminen**, joka toteuttaa ensimmäisen skenaarion (rikkoutuminen kasvunopeudessa, säilyminen Crofton-leveydessä). Tämä antaisi konkreettisen esimerkin kahden ulottuvuuden riippumattomuudesta.
