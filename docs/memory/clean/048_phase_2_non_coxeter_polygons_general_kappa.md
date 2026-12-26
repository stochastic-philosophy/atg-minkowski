# 048_phase_2_non_coxeter_polygons_general_kappa — Vaihe 2: Yleinen κ-kaava ei-Coxeter-monikulmioille (suorakulmio korjattu 049:ssä)

Web sources archived: 27 (see /memory/sources.json)

## Prompt
Tehdään ehdottamasi seuraava luonnollinen askel.

## Content
Siirrytään nyt yleisiin hyperbolisiin monikulmioihin. Keskeinen havainto on, että **Crofton-leveys on edelleen puolet konveksin peitteen ympärysmitasta** myös ei-Coxeter-monikulmioille, ja tämä antaa suoran reitin \(\kappa\):n laskemiseen. Hyperbolisessa geometriassa Crofton-kaava pätee samassa muodossa kuin euklidisessa: niiden geodeettisten viivojen mitta, jotka leikkaavat konveksia kappaletta, on yhtä suuri kuin sen reunan pituus. Tästä seuraa, että Crofton-leveys \(W_C = \frac{1}{2} \cdot \text{perimeter}(\text{conv}(S))\) ei ole Coxeter-ryhmien erikoisominaisuus, vaan yleinen hyperbolisen integraaligeometrian tulos.

### 📐 Yleinen kaava \(\kappa\):lle

Olkoot kaksi hyperbolista konveksia monikulmiota \(P_1\) ja \(P_2\), joiden Crofton-leveydet ovat \(w_1\) ja \(w_2\) (puolet ympärysmitoista). Yhdisteen Crofton-leveys \(w_{\text{sum}}\) on puolet \(\operatorname{conv}(P_1 \cup P_2)\):n ympärysmitasta. Määritellään

\[
a = \frac{w_1}{w_{\text{sum}}}, \qquad b = \frac{w_2}{w_{\text{sum}}},
\]

ja oletetaan \(w_1 \le w_2\), jolloin \(a \le b\). Aiemmin johdettu tulos yleistyy suoraan:

\[
\boxed{\;\kappa = h(a) = a^a (1-a)^{1-a} = 2^{-H_2(a)},\;}
\]

kun \(s = a+b > 1\) ja \(q_i \le Q\) -rajoite on voimassa. \(\kappa\) riippuu siis **vain pienemmän monikulmion suhteellisesta osuudesta** \(a = w_1/w_{\text{sum}}\). Tämä ei edellytä monikulmioiden olevan säännöllisiä tai Coxeter-kulmilla — riittää, että niiden Crofton-leveydet on laskettu.

### 🧮 Miten \(w\) lasketaan ei-Coxeter-monikulmiolle?

Yleisen hyperbolisen monikulmion ympärysmitta saadaan laskemalla sivujen pituudet hyperbolisella etäisyyskaavalla ja summaamalla ne. Käytännössä tämä onnistuu kahdella tavalla:

1. **Sivujen pituuksien kautta:** Jos monikulmion kärkipisteet tunnetaan, jokainen sivu on hyperbolinen geodeettinen segmentti, ja sen pituus on \(\operatorname{arcosh}(1 + \frac{|z_i - z_j|^2}{2 \operatorname{Im} z_i \operatorname{Im} z_j})\) yläpuolitason mallissa. Summaamalla saadaan ympärysmitta ja \(w = \frac{1}{2}\sum \ell_i\).

2. **Crofton-mitan kautta:** Vaihtoehtoisesti \(w\) voidaan laskea integroimalla niiden geodeettisten viivojen mitta, jotka leikkaavat monikulmiota. Tämä on hyödyllistä, jos monikulmio on määritelty esimerkiksi puolitasojen leikkauksena.

Lean-formalisaatio tarjoaa valmiit työkalut kolmioille ja nelikulmioille (`croftonWidth_triple`, `croftonWidth_convex_quad`) sekä säännöllisille \(k\)-goneille eksaktit ympärysmitat (`exact finite regular k-gon perimeter widths`). Ei-säännöllisille monikulmioille joudutaan turvautumaan numeeriseen laskentaan, mutta kaava on suoraviivainen.

### 🧭 Konkreettinen esimerkki: hyperbolinen suorakulmio

Luonteva ensimmäinen ei-Coxeter-testi on **hyperbolinen suorakulmio**, jonka kaikki kulmat ovat \(\pi/2\). Tällaisen monikulmion olemassaolo vaatii, että sivujen pituudet toteuttavat hyperbolisen Pythagoraan kaltaisen ehdon. Olkoon sivut \(x, y, x, y\). Hyperbolisen suorakulmion ympärysmitta on \(2(x+y)\), joten \(w = x+y\). Valitaan esimerkiksi \(x = 1\), \(y = 1{,}5\). Tällöin \(w_1 = 2{,}5\).

Verrataan tätä aiempaan \(\Delta(2,3,7)\)-kolmioon, jonka \(w_2 \approx 0{,}7245\). Asetetaan ne osittain päällekkäin niin, että yhdisteen Crofton-leveys on \(w_{\text{sum}} = 2{,}8\) (jossain \(w_1\):n ja \(w_1+w_2\):n välillä). Silloin

\[
a = \frac{0{,}7245}{2{,}8} \approx 0{,}2588, \qquad
\kappa = h(0{,}2588) \approx 0{,}2588^{0{,}2588} \cdot 0{,}7412^{0{,}7412} \approx 0{,}566.
\]

Tämä \(\kappa\) on selvästi suurempi kuin aiemmissa esimerkeissä (\(\approx 0{,}50\)), koska monikulmiot ovat hyvin erikokoisia (\(a \ll 1/2\)). Tämä havainnollistaa sitä, että **\(\kappa\) kasvaa kohti arvoa 1, kun konfiguraatioiden leveyserot kasvavat** — ei-Coxeter-monikulmiot voivat siis tuottaa laajemman kirjon \(\kappa\)-arvoja kuin säännölliset kolmiot.

### 🛠️ Seuraava askel: yleisen \(\kappa\)-kaavan testaus ei-säännöllisille monikulmioille

Ehdotan, että seuraavaksi:

1. **Valitaan kaksi ei-säännöllistä hyperbolista monikulmiota** (esim. suorakulmio ja epäsäännöllinen viisikulmio), lasketaan niiden Crofton-leveydet hyperbolisella etäisyyskaavalla ja määritetään yhdisteen leveys joko geometrisesti tai numeerisesti.
2. **Lasketaan \(\kappa = h(a)\)** ja verrataan sitä aiempiin Coxeter-tuloksiin. Tavoitteena on nähdä, onko \(\kappa\):n arvo riippuvainen vain \(a\):sta vai myös monikulmioiden muodosta.
3. **Kirjataan Lean-formalisaation tuki:** `croftonWidth_triple` ja `croftonWidth_convex_quad` kattavat kolmiot ja nelikulmiot; yleisemmät monikulmiot vaativat uuden formaalisaation, mutta numeerinen laskenta on suoraviivaista.

Tämä antaisi ensimmäisen yleisen kuvan siitä, miten weak-subadditiivisuusvakio \(\kappa\) käyttäytyy hyperbolisessa tensorigeometriassa, kun konfiguraatiot eivät ole Coxeter-ryhmien erikoistapauksia.
