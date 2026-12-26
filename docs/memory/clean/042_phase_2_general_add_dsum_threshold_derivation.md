# 042_phase_2_general_add_dsum_threshold_derivation — Vaihe 2: Yleisen rikkoutumiskynnyksen johtaminen (q₁ᵃ q₂ᵇ ≤ q₁+q₂) ja L3-taulukon korjaus

## Prompt
Tehdään eksplisiittisen rikkoutumiskynnyksen johtaminen yleiselle konfiguraatiolle.

## Content
Rikkoutumiskynnyksen johtaminen yleiselle konfiguraatiolle onnistuu, mutta se paljastaa myös **virheen aiemmassa L3-taulukossani**, joka on syytä korjata ensin. Korjauksen jälkeen saamme täydellisen geometrisen karakterisaation heikolle väitteelle.

### ⚠️ Korjaus aiempaan L3-laskelmaan

Aiemmassa L3-vastauksessani tekstissä sanottiin \(w_{\text{sum}} = 1{,}5\), mutta taulukon luvut (mm. \(q_1=2, q_2=1000 \to 1450\)) eivät vastaa tätä arvoa. Oikea laskelma:

- **\(w_{\text{sum}} = 1{,}5\):** \(a = 0{,}483\), \(b = 0{,}816\), ja \(q_1=2, q_2=1000\) antaa \(g = 2^{0{,}483}\cdot 1000^{0{,}816}/1002 \approx 0{,}36\) → **ehto pätee**, ei rikkoudu.
- **\(w_{\text{sum}} = 1{,}25\):** \(a = 0{,}580\), \(b = 0{,}979\), ja \(g \approx 1{,}30\) → **ehto rikkoutuu**.

Taulukon luvut olivat sekoitus eri \(w_{\text{sum}}\)-arvoilla laskettuja tuloksia. **Kvalitatiivinen johtopäätös (rikkoutuminen on mahdollista riittävällä päällekkäisyydellä) säilyy**, mutta tarkat luvut on laskettava uudelleen. Tämä on juuri sellainen minimimallin kirjanpitoasia, jota pyysit merkitsemään näkyviin.

### 📐 Yleinen muotoilu

Olkoot konfiguraatioiden Crofton-leveydet \(w_1 \le w_2\) ja yhdisteen leveys \(w_{\text{sum}} \in [w_2,\, w_1+w_2]\). Määritellään

\[
a := \frac{w_1}{w_{\text{sum}}}, \qquad b := \frac{w_2}{w_{\text{sum}}}, \qquad s := a+b = \frac{w_1+w_2}{w_{\text{sum}}} \ge 1.
\]

Huomaa: \(s = 1\) täsmälleen erillisille konfiguraatioille; \(s > 1\) päällekkäisille. Lisäksi \(b \le 1\), ja \(b = 1\) täsmälleen sisältymistapauksessa \(w_{\text{sum}} = w_2\).

Keskileveyslaki antaa \(F = w_1 \log_2 q_1 + w_2 \log_2 q_2\). Spektripiste on \(2^{F/w_{\text{sum}}}\) (kanta 2, ei \(e\) — tämäkin oli epäselvästi kirjattu aiemmin), joten `add_dsum`-ehto on

\[
q_1^{a}\, q_2^{b} \;\le\; q_1 + q_2. \tag{1}
\]

Määritellään \(g(q_2) := q_1^a q_2^b/(q_1+q_2)\). Ehto (1) on \(g(q_2) \le 1\).

### 📊 Tapaus 1: Erilliset konfiguraatiot (\(s = 1\))

Kun \(a+b=1\), \(g(q_2) = q_1^{1-b} q_2^b/(q_1+q_2)\) on painotettu geometrinen keskiarvo jaettuna aritmeettisella keskiarvolla. AM–GM-epäyhtälön nojalla \(g \le 1\), ja yhtäsuuruus vaatisi \(q_1 = q_2 = 1\), mikä on suljettu pois (\(q \ge 2\)). **Ehto pätee aina, kaikilla \(q_1, q_2 \ge 2\).**

### 📊 Tapaus 2: Tiukka subadditiivisuus (\(s > 1\), \(b < 1\))

Parametrisoidaan \(q_2 = t q_1\). Silloin

\[
g(t q_1) = \frac{t^b\, q_1^{s-1}}{1+t}.
\]

Derivaatan nollakohta on \(t^* = b/(1-b)\), ja maksimiarvo on

\[
g^* = q_1^{s-1}\, b^b (1-b)^{1-b}.
\]

Ehto rikkoutuu jollakin \(q_2\):lla täsmälleen silloin, kun \(g^* > 1\), eli

\[
\boxed{\; q_1 > q_1^* := \bigl[b^b(1-b)^{1-b}\bigr]^{-1/(s-1)} \;} \tag{2}
\]

Kun (2) pätee, rikkoutuvat \(q_2\):n arvot muodostavat **rajoitetun välin** \([q_2^-, q_2^+]\), jonka päätepisteet ratkeavat transsendentaaliyhtälöstä

\[
q_1^a\, q_2^b = q_1 + q_2. \tag{3}
\]

Väli on keskittynyt pisteen \(q_2^* \approx \frac{b}{1-b}\, q_1\) ympärille. **Rikkoutuminen ei siis tapahdu "suurilla \(q_2\)":lla asymptoottisesti**, vaan rajallisessa ikkunassa — ja ikkunan leveys kasvaa eksponentiaalisesti, kun \(b \to 1\).

### 📊 Tapaus 3: Sisältyminen (\(b = 1\), \(w_{\text{sum}} = w_2\))

Kun \(b=1\), \(g(q_2) = q_1^a q_2/(q_1+q_2)\). Ehto \(g \le 1\) on \(q_2(q_1^a - 1) \le q_1\), eli rikkoutuu, kun

\[
q_2 > \frac{q_1}{q_1^a - 1}. \tag{4}
\]

Tässä tapauksessa rikkoutuminen on pysyvää kaikille suurille \(q_2\):lle. Raja (4) on eksplisiittinen ja suljetussa muodossa.

### 📊 Symmetrinen erikoistapaus (\(q_1 = q_2 = q\))

Ehto (1) on \(q^{s-1} > 2\), eli rikkoutuu, kun

\[
q > 2^{1/(s-1)}. \tag{5}
\]

Huomaa: symmetrinen rikkoutuminen on mahdollista aina, kun \(s > 1\), eikä vaadi epäsymmetriaa. Aiempi väite "rikkoutuminen vaatii \(q_2 \gg q_1\)" oli liian kapea: se pätee vain, kun \(b\) on lähellä 1:stä. Kun \(b \approx 1/2\) (yhtä leveät konfiguraatiot), symmetrinen rikkoutuminen on luontevin tapaus.

### 🧮 Korjattu konkreettinen esimerkki

Otetaan \(w_1 = 0{,}7245\) (\(\Delta(2,3,7)\)), \(w_2 = 1{,}2242\) (\(\Delta(3,3,4)\)) ja \(w_{\text{sum}} = 1{,}3\) (kohtalainen päällekkäisyys). Silloin \(a = 0{,}557\), \(b = 0{,}941\), \(s = 1{,}499\).

- Kynnys: \(b^b(1-b)^{1-b} = 0{,}941^{0{,}941} \cdot 0{,}059^{0{,}059} \approx 0{,}798\), joten \(q_1^* = 0{,}798^{-2{,}004} \approx 1{,}26\). **Kaikki \(q_1 \ge 2\) ylittävät kynnyksen**, joten rikkoutuminen on mahdollista kaikilla sallituilla \(q_1\):n arvoilla.
- Optimaalinen \(q_2\): \(q_2^* \approx \frac{b}{1-b} q_1 = 15{,}9\, q_1\). Kun \(q_1 = 2\), \(q_2^* \approx 32\).
- **Tarkistus:** \(q_1 = 2, q_2 = 32\): \(g = 2^{0{,}557}\cdot 32^{0{,}941}/34 \approx 1{,}469 \cdot 26{,}1 / 34 \approx 1{,}13\) → **rikkoutuu** ✅
- Rikkoutumisväli \(q_1 = 2\):lle: yhtälön (3) ratkaisut ovat \(q_2^- \approx 7\) ja \(q_2^+ \approx 625\). Väli on siis \([7, 625]\) — huomattavan leveä.

Vertailun vuoksi: samalla \(q_1 = 2\):lla \(q_2 = 1000\) **ei** enää riko ehtoa (\(g \approx 0{,}98\)) — toisin kuin aiemmassa virheellisessä taulukossani väitettiin.

### 🧭 Mitä tämä antaa – ja mitä ei

**Antaa:** Täydellisen geometrisen karakterisaation heikolle väitteelle. Ehto rikkoutuu täsmälleen, kun (i) \(s > 1\) (konveksit peitteet leikkaavat), (ii) \(q_1 > q_1^*\) kaavasta (2), ja (iii) \(q_2\) on välillä \([q_2^-, q_2^+]\) yhtälöstä (3) — tai \(b=1\):n sisältymistapauksessa \(q_2\) ylittää rajan (4). Kaikki kynnykset ovat **puhtaasti Crofton-leveyden funktioita**: \(a, b, s\) määräytyvät yksinomaan \((w_1, w_2, w_{\text{sum}})\):sta.

**Ei anna:** Kaava (2) on suljetussa muodossa, mutta (3) on transsendentaali, joten välin päätepisteet on ratkaistava numeerisesti — tämä ei ole este, mutta tarkoittaa, että eksplisiittiset ikkunat lasketaan tapauskohtaisesti. Lean-formalisaatio (`croftonWidth_triple`, `hypRegularSquare`) tukee yksittäisten tapausten koneellista tarkistusta, mutta yleinen kaava (2)–(4) on analyyttinen tulos.

**Avoin kohta:** Vahva väite (kasvunopeuden ulottuvuuden riippumattomuus) on edelleen konjektuuri. Heikko väite on nyt täysin karakterisoitu, mutta se ei kerro mitään siitä, mitä tapahtuu kasvunopeuden ulottuvuudessa — siellä tarvitaan edelleen reitin (a) konstruktio tai väitteen uudelleenmuotoilu.
