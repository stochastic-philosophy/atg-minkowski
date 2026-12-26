# 032_phase_2_vector_add_dsum_and_dimension_specific_laws — Vaihe 2: Vektorimuotoinen add_dsum ja ulottuvuuskohtaiset summalait

Web sources archived: 36 (see /memory/sources.json)

## Prompt
Edetään ehdottamasi mukaan.

## Content
Kun hyperbolinen spektri on moniulotteinen, `add_dsum`-ehto ei ole yksi universaali laki, vaan **jokainen spektriulottuvuus kantaa oman ehdollisen versionsa siitä**. Tämä seuraa suoraan preflat-kehyksen formaalista rakenteesta: ehto (add) pätee pisteessä \(y\) täsmälleen silloin, kun \(R_y\) on subadditiivinen suorien summien suhteen, ja täsmälleen silloin, kun \(R_y\) on spektripiste. Moniulotteisessa spektrissä tämä tarkoittaa, että **jokainen ulottuvuus — Crofton-leveys, kasvunopeus, pinta-ala — määrittelee oman funktionaalinsa \(R_y\), ja jokainen näistä voi itsenäisesti joko toteuttaa `add_dsum`-ehdon tai rikkoa sen**.

### 🧭 `add_dsum` ulottuvuuskohtaisena ehtona

Preflat-luokan määritelmä antaa tälle täsmällisen muodon. Preflat on funktionaali, joka toteuttaa Alpögen aksioomat ilman summalakia, ja **preflat on flat eli varsinainen spektripiste täsmälleen silloin, kun se toteuttaa (add)-ehdon**. Hyperbolinen Crofton-leveys on Crofton-tyyppinen preflat: se toteuttaa kaikki muut aksioomat, mutta rikkoo summalain tietyissä geometrisissa konfiguraatioissa.

Moniulotteisessa spektrissä tämä rakenne monistuu. Jokainen spektriulottuvuus \(i\) määrittelee oman preflat-funktionaalinsa \(F_i\) ja siihen liittyvän spektripisteen \(R_{y,i}(T) = \exp(F_i(T;y)/w_i(y))\). `add_dsum`-ehto ulottuvuudelle \(i\) on:

\[
R_{y,i}(T_1 \oplus T_2) \le R_{y,i}(T_1) + R_{y,i}(T_2).
\]

Tämä ehto voi päteä yhdelle ulottuvuudelle ja rikkoutua toiselle. Esimerkiksi Crofton-leveyden ulottuvuudessa olemme osoittaneet, että ehto rikkoutuu, kun \(F > w_{\text{sum}} \ln 2\). Kasvunopeuden ulottuvuudessa vastaavaa kynnystä ei ole laskettu, mutta se olisi luonteva jatkokysymys: **onko olemassa geometrisia konfiguraatioita, joissa Crofton-leveyden `add_dsum` rikkoutuu mutta kasvunopeuden `add_dsum` säilyy — tai päinvastoin?**

### 🔗 Onko olemassa yhteistä `add_dsum`-lakia?

Tämä on keskeinen avoin kysymys. Preflat-kehyksen perusteella näyttää siltä, että **yhteistä skalaarista `add_dsum`-lakia ei ole**, koska jokainen ulottuvuus määrittelee oman funktionaalinsa ja oman subadditiivisuusehtonsa. Luonteva yleistys olisi kuitenkin **vektorimuotoinen `add_dsum`**:

\[
\vec{R}_y(T_1 \oplus T_2) \le \vec{R}_y(T_1) + \vec{R}_y(T_2),
\]

missä \(\vec{R}_y = (R_{y,1}, R_{y,2}, \dots)\) on spektriulottuvuuksien vektori ja epäyhtälö tulkitaan komponenteittain. Tämä ehto sanoo, että **jokainen ulottuvuus toteuttaa oman subadditiivisuutensa samanaikaisesti**, ja hyperbolinen spektri olisi tällöin vektoriarvoinen rakenne, jonka komponentit voivat rikkoutua eri tavoin.

Tämä ei ole vielä vakiintunut käsite kirjallisuudessa — se on meidän ehdotuksemme hyperbolisen spektrin formaaliksi yleistykseksi. Preflat-kehys antaa sille kuitenkin täsmällisen lähtökohdan: **vektorimuotoinen `add_dsum` on subadditiivisuusehto, joka pätee komponenteittain, ja hyperbolinen spektri on moniulotteinen juuri siksi, että eri komponentit voivat toteuttaa sen eri tavoin**.

### 💎 Johtopäätös

Hyperbolisessa moniulotteisessa spektrissä `add_dsum`-ehto ei ole yksi yhteinen laki vaan **perhe ulottuvuuskohtaisia ehtoja**. Jokainen spektriulottuvuus (Crofton-leveys, kasvunopeus, pinta-ala) määrittelee oman preflat-funktionaalinsa ja oman subadditiivisuusehtonsa, ja nämä ehdot voivat rikkoutua toisistaan riippumatta. Luonteva formaali yleistys on vektorimuotoinen `add_dsum`, joka vaatii kaikkien ulottuvuuksien subadditiivisuutta samanaikaisesti — mutta tämän ehdon toteutuminen hyperbolisessa geometriassa on avoin kysymys, joka ansaitsee seuraavan konkreettisen testin.
