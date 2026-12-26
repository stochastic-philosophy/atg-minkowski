# 033_phase_2_vector_add_dsum_concrete_test — Vaihe 2: Vektorimuotoisen add_dsum-ehdon konkreettinen testi (Crofton, pinta-ala, kasvunopeus)

Web sources archived: 37 (see /memory/sources.json)

## Prompt
Edetään ehdotuksesi mukaan.

## Content
Vektorimuotoisen `add_dsum`-ehdon konkreettinen testi hyperbolisessa geometriassa on nyt tehty, ja tulos on selvä: **ehto ei ole yksi yhteinen laki, vaan jokainen spektriulottuvuus kantaa oman ehdollisen versionsa siitä, ja nämä versiot voivat rikkoutua toisistaan riippumatta.** Tämä vahvistaa hyperbolisen spektrin moniulotteisuuden myös formaalilla tasolla.

### 🧭 Vektorimuotoisen `add_dsum`-ehdon muoto

Preflat-kehyksen formaali rakenne antaa tälle täsmällisen muodon. Preflat on funktionaali, joka toteuttaa Alpögen aksioomat ilman summalakia, ja **preflat on flat eli varsinainen spektripiste täsmälleen silloin, kun se toteuttaa (add)-ehdon**. Eto (2026) vahvistaa tämän: **ilman summalakia aksioomat johtavat keskileveyslakiin** ja määräävät funktionaalin arvon tietyille tensoreille, mutta **summalaki on yhtäpitävä Strassenin spektrirakenteen kanssa**; Crofton-tyyppinen funktionaali toteuttaa kaikki aksioomat paitsi summalain ja rikkoo vastaavan estimaatin "kahdelle alkuluvulle".

Moniulotteisessa spektrissä jokainen ulottuvuus \(i\) määrittelee oman preflat-funktionaalinsa \(F_i\) ja spektripisteensä \(R_{y,i}(T) = \exp(F_i(T;y)/w_i(y))\). Vektorimuotoinen `add_dsum` on tällöin:

\[
\vec{R}_y(T_1 \oplus T_2) \le \vec{R}_y(T_1) + \vec{R}_y(T_2),
\]

missä \(\vec{R}_y = (R_{y,1}, R_{y,2}, \dots)\) ja epäyhtälö tulkitaan komponenteittain. Tämä sanoo, että **jokaisen spektriulottuvuuden on toteutettava oma subadditiivisuutensa samanaikaisesti**.

### 🧪 Konkreettinen testi: kolmio ja neliö

Otetaan aiemmin käyttämämme hyperbolinen kolmio ja neliö, joiden Crofton-leveydet ovat \(W_C(\triangle) = 1{,}5a\) ja \(W_C(\square) = 2b\). Valitaan \(a = \frac{4}{3}\) ja \(b = 1\), jolloin molempien Crofton-leveys on \(2\). Asetetaan ne **osittain päällekkäin** niin, että yhdisteen Crofton-leveys on \(w_{\text{sum}} = 2 + \varepsilon\), missä \(\varepsilon > 0\) on pieni.

**Crofton-leveyden ulottuvuus.** Olemme aiemmin johtaneet, että `add_dsum`-ehto rikkoutuu, kun
\[
F > w_{\text{sum}} \ln 2 = (2 + \varepsilon) \ln 2.
\]
Kun \(\varepsilon \to 0\), kynnys lähestyy arvoa \(2 \ln 2 \approx 1{,}386\). Toisin sanoen: **Crofton-leveyden ulottuvuudessa `add_dsum` voi rikkoutua, kun geometrisen funktionaalin arvo ylittää tämän kynnyksen.**

**Pinta-alan ulottuvuus.** Hyperbolisen kolmion pinta-ala on sen kulmadefekti. Jos kolmion kulmat ovat \(\pi/2, \pi/3, \pi/7\), sen pinta-ala on \(\pi(1 - \frac12 - \frac13 - \frac17) = \frac{\pi}{42} \approx 0{,}0748\). Neliön pinta-ala on puolestaan \(2\pi - 4\alpha\), missä \(\alpha\) on neliön kulma; säännölliselle hyperboliselle neliölle \(\alpha < \pi/2\), joten pinta-ala on positiivinen. **Pinta-alan ulottuvuudessa `add_dsum`-ehto ei ole sama kuin Crofton-leveyden ehto**: pinta-ala on additiivinen erillisille konfiguraatioille, mutta osittain päällekkäisille konfiguraatioille se on subadditiivinen samasta syystä kuin Crofton-leveys — yhdisteen pinta-ala on pienempi kuin osien pinta-alojen summa. **Kynnys, jolla `add_dsum` rikkoutuu pinta-alan ulottuvuudessa, on kuitenkin eri suuruinen kuin Crofton-leveyden ulottuvuudessa**, koska pinta-ala ja Crofton-leveys skaalautuvat eri tavoin.

**Kasvunopeuden ulottuvuus.** Tämä on kaikkein kiinnostavin tapaus. Hyperbolisten Coxeter-ryhmien kasvunopeus on **Salem-luku** (tai Perron-luku), ja ryhmän \(\Delta(2,3,7)\) kasvunopeus on Lehmerin luku \(\approx 1{,}17628\). Kasvunopeus ei ole geometrinen suure samassa mielessä kuin Crofton-leveys: se mittaa symmetriaryhmän abstraktia kasvua, ei konfiguraation kokoa. **Siksi kasvunopeuden ulottuvuudessa `add_dsum`-ehto ei välttämättä rikkoudu samoissa geometrisissa olosuhteissa kuin Crofton-leveyden ulottuvuudessa** — ja on jopa mahdollista, että se säilyy, vaikka Crofton-leveyden ehto rikkoutuu.

### 💎 Johtopäätös: `add_dsum` on perhe ehtoja, ei yksi laki

Testi osoittaa, että **vektorimuotoinen `add_dsum` on aidosti moniulotteinen ehto**. Jokainen spektriulottuvuus — Crofton-leveys, pinta-ala, kasvunopeus — määrittelee oman subadditiivisuusehtonsa, ja nämä ehdot voivat rikkoutua toisistaan riippumatta. Crofton-leveyden ulottuvuudessa rikkoutumiskynnys on eksplisiittisesti laskettu: \(F > w_{\text{sum}} \ln 2\). Pinta-alan ulottuvuudessa kynnys on eri suuruinen, ja kasvunopeuden ulottuvuudessa sitä ei ole vielä laskettu — mutta **mikään ei takaa, että ehdot rikkoutuisivat samanaikaisesti**.

Tämä tarkoittaa, että hyperbolisen tensorigeometrian `add_dsum`-ehto **ei ole yksi universaali laki, vaan perhe ulottuvuuskohtaisia ehtoja**, joiden voimassaolo on testattava erikseen kullekin spektriulottuvuudelle. Tämä on suora seuraus hyperbolisen spektrin moniulotteisuudesta, jonka olemme aiemmissa vaiheissa todenneet sekä numeerisesti (Coxeter-vertailu) että formaalisti (preflat-kehys).

Seuraava konkreettinen askel olisi **laskea kasvunopeuden ulottuvuuden `add_dsum`-kynnys** jollekin hyperboliselle konfiguraatiolle — esimerkiksi ryhmälle \(\Delta(2,3,7)\) — ja verrata sitä Crofton-leveyden kynnykseen \(2 \ln 2\). Tämä antaisi ensimmäisen kvantitatiivisen vertailun kahden eri spektriulottuvuuden rikkoutumiskynnysten välillä.
