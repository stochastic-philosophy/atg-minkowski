# 039_phase_2_l1_audit_coxeter_obstacles_and_reformulation — Vaihe 2: Laajennus L1 — Coxeter-sillan esteet, korjaus τ(G₁×G₂)=max ja vahva vs. heikko väite

## Prompt
Valitse kumpi mielenkiintoisempi L3 vai L1 ja tehdään se.

## Content
Valitsen **L1:n**, koska se on projektin kriittisin kohta: ilman sitä riippumattomuustulos on ehdollinen, eikä sen kattavuudesta tiedetä. L1:n tulos on kahdessa osassa: reitti (a) ei tuota todistusta mutta paljastaa kaksi aiemmin huomaamatonta ongelmaa; reitti (b) antaa täsmällisen uudelleenmuotoilun ja osoittaa, että riippumattomuuden puhdas versio on saavutettavissa Crofton-kehyksen sisällä ilman Coxeter-siltaa.

### 🧪 Reitti (a): konstruktiivinen yritys ja sen kaksi estettä

Luontevin konstruktiivinen yritelmä on koodata Coxeter-ryhmän kasvu tensoriverkkoon:

1. Coxeter-ryhmällä \(G\) on geometrinen esitys \(\mathrm{Isom}(\mathbb{H}^n)\):ssä. Valitaan peruspiste \(o \in \mathbb{H}^n\), jolloin rata \(Go\) on diskreetti pistejoukko.
2. Pallot \(S_n = \{go : |g| \le n\}\) kasvavat kooltaan kuten \(\tau^n\), ja niiden Crofton-leveys \(W(S_n)\) kasvaa lineaarisesti \(n\):n mukana.
3. Yritetään määritellä tensorikonfiguraatio, jonka jaettu \(q\)-arvoinen indeksi on hajautettu \(S_n\):lle. Keskileveyslain mukaan \(F = W(S_n)\log q \sim n \log q\). Jos \(q \sim \tau^n\), saadaan \(F \sim n^2 \log \tau\) — **neliöllinen skaala**, ei lineaarinen.

**Este 1 (skaalaepäsopivuus):** Tarvitsisimme \(F(T) = \log \tau\) yksittäiselle tensorille, mutta luonnolliset konstruktiot tuottavat \(F \sim n \log\tau\) tai \(n^2 \log\tau\). Tensoripotenssi \(T^{\otimes n}\) antaisi \(F(T^{\otimes n}) = nF(T)\), mikä sopisi \(n\)-askeleen kasvuun — mutta perustensorin \(T\), jonka preflat-arvo olisi \(\log\tau\), konstruktiota ei ole.

**Este 2 (vakavampi): "summa"-operaatio on epämääräinen.** `add_dsum`-ehto on subadditiivisuus \(R_y(T_1 \oplus T_2) \le R_y(T_1) + R_y(T_2)\), ja ryhmille vastaava operaatio voisi olla joko suora tulo tai vapaa tulo — ja nämä antavat **vastakkaisia tuloksia**:

- **Suora tulo:** \(\tau(G_1 \times G_2) = \max(\tau_1, \tau_2)\) (vakiomuotoisella sanamitalla). Silloin \(\max(\tau_1,\tau_2) \le \tau_1 + \tau_2\) pätee triviaalisti, eli subadditiivisuus **ei rikkoudu koskaan**.
- **Vapaa tulo:** \(\tau(\mathbb{Z} * \mathbb{Z}) = 3\) (vapaan ryhmän \(F_2\) kasvunopeus symmetrisellä virittäjäjoukolla), kun taas \(\tau(\mathbb{Z}) = 1\). Siis \(\tau(\mathbb{Z}*\mathbb{Z}) = 3 > 1 + 1 = 2\), eli subadditiivisuus **rikkoutuu**.

Kumpikaan operaatio ei vastaa ilmeisellä tavalla tensorien summaa. Aiempi väite "kasvunopeuden kynnys on \(\log\tau\)" nojasi ääneen lausumattomaan oletukseen siitä, mikä operaatio on kyseessä — ja oletus ratkaisee, rikkoutuuko ehto lainkaan.

### ⚠️ Korjaus aiempaan päättelyyn

Reitti (a):n analyysi paljastaa myös virheen aiemmassa argumentissa: **\(\log\tau\) ei ole additiivinen suoran tulon suhteen.** Aiemmin oletimme implisiittisesti \(\tau(G_1 \times G_2) = \tau_1 \tau_2\), mutta vakiomuotoisella sanamitalla \(\tau(G_1 \times G_2) = \max(\tau_1, \tau_2)\) (kasvusarjojen tulo antaa suppenemissäteen minimin). Tämä muuttaa kynnysargumenttia ja on kirjattava dokumentaatioon.

### 📝 Reitti (b): uudelleenmuotoilu

**Vahva väite (avoin):** On olemassa kaksi preflatia, joilla on eri `add_dsum`-kynnykset — toinen Crofton-leveydestä, toinen jostakin hyperbolisesta kasvufunktionaalista. Tämä vaatii reitin (a) konstruktion ja summaoperaation täsmentämisen. **Tällä hetkellä tämä on konjektuuri, ei teoreema.**

**Heikko väite (todistettavissa Crofton-kehyksessä):** Pelkän Crofton-geometrian sisällä `add_dsum`-ehto riippuu konfiguraatioiden suhteellisesta koosta ja päällekkäisyydestä. Tarkastellaan kahta konfiguraatiota, joiden Crofton-leveydet ovat \(w_1 \le w_2\) ja joiden jaetut indeksit ovat \(q_1\)- ja \(q_2\)-arvoisia. Summan leveys on \(w_{\text{sum}} \in [w_2, w_1+w_2]\). Ehto on
\[
\exp\!\left(\frac{w_1 \log q_1 + w_2 \log q_2}{w_{\text{sum}}}\right) \le q_1 + q_2.
\]
Kaksi rajatapausta:

- **Täysi päällekkäisyys (\(w_{\text{sum}} = w_2 = w_1\)):** vasen puoli on \(q_1 q_2\), joten ehto on \(q_1 q_2 \le q_1 + q_2\) — rikkoutuu, kun \(q_1, q_2 \ge 2\).
- **Erilliset konfiguraatiot (\(w_{\text{sum}} = w_1 + w_2\)):** vasen puoli on \((q_1^{w_1} q_2^{w_2})^{1/(w_1+w_2)} \le \max(q_1,q_2) \le q_1+q_2\) — pätee aina.

**Lisähuomio:** aiempi esimerkkimme \(F = 0{,}3\) ei ole realisoitavissa tensorikonfiguraationa, koska \(F = w \log_2 q\) vaatii \(q\):n kokonaisluvuksi (tyypillisesti \(2^k\)). \(\Delta(2,3,7)\):n leveydellä \(w = 0{,}7245\) sallitut arvot ovat \(F = 0{,}502\) (\(q=2\)), \(1{,}449\) (\(q=4\)) jne. — yksikään ei osu välille \((0{,}162, 0{,}502)\). Riippumattomuusikkuna on siis kapeampi kuin aiemmin oletimme, ja eksplisiittinen esimerkki vaatii konfiguraation, jonka \(w\) on sopiva.

### 💎 Johtopäätös ja suositus

L1:n tulos: **vahva riippumattomuusväite on konjektuuri**, ja sen tueksi tarvitaan (i) konstruktio, joka tekee \(\log\tau\):sta preflatin arvon, ja (ii) täsmennys siitä, mikä operaatio vastaa tensorien summaa kasvunopeuden ulottuvuudessa. **Heikko väite sen sijaan on todistettavissa pelkän Crofton-kehyksen sisällä** — ja se on itse asiassa vahvempi tulos, koska se ei nojaa heuristiseen rinnastukseen.

Suositukseni seuraavaksi askeleeksi on **L3 heikon väitteen muodossa**: lasketaan `add_dsum`-ehto kahdelle erikokoiselle tai erimuotoiselle hyperboliselle konfiguraatiolle puhtaassa Crofton-kehyksessä, ilman Coxeter-siltaa. Tämä antaa eksplisiittisen riippumattomuustuloksen, joka kestää tarkastelun — ja Coxeter-ulottuvuus jää erilliseksi alaprojektiksi, joka voidaan aktivoida, jos reitin (a) konstruktio joskus onnistuu.

Dokumentaatioon kirjattavaksi: (1) korjaus \(\tau(G_1 \times G_2) = \max(\tau_1,\tau_2)\); (2) vahva väite = konjektuuri, heikko väite = todistettavissa; (3) \(F = w\log_2 q\):n kokonaislukuvaatimus ja sen seuraus riippumattomuusikkunan leveydelle.
