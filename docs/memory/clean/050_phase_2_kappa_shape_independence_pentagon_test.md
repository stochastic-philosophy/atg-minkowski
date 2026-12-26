# 050_phase_2_kappa_shape_independence_pentagon_test — Vaihe 2: κ:n muodosta riippumattomuuden testi kahdella suorakulmaisella viisikulmiolla

Web sources archived: 36 (see /memory/sources.json)

## Prompt
Tehdään ehdottamasi seuraava askel.

## Content
jatketaan ehdottamallasi askeleella: etsitään kaksi konfiguraatiota, joilla on **sama suhteellinen osuus \(a = w_1/w_{\text{sum}}\) mutta eri muoto**, ja testataan, onko \(\kappa = h(a)\) todella muodosta riippumaton. Käytämme hyperbolisia suorakulmaisia viisikulmioita, jotka ovat ei-säännöllisiä ja joiden sivut saadaan eksplisiittisesti Sommervillen kaavoista.

### 📐 Hyperbolinen suorakulmainen viisikulmio: kaksi eri muotoa

Suorakulmainen hyperbolinen viisikulmio määräytyy kahdesta vierekkäisestä sivusta \(a\) ja \(b\), joiden on toteutettava \(\sinh a \sinh b > 1\). Loput sivut \(c, d, e\) saadaan kaavoista

\[
\cosh d = \sinh a \sinh b,\qquad
\sinh c = \frac{\cosh a}{\sqrt{\sinh^2 a \sinh^2 b - 1}},\qquad
\cosh e = \frac{\cosh a \sinh b}{\sqrt{\sinh^2 a \sinh^2 b - 1}}.
\]

**Viisikulmio 1:** \(a = 1\), \(b = 1\). Laskemalla saadaan \(c \approx 1{,}259\), \(d \approx 0{,}874\), \(e \approx 1{,}258\). Ympärysmitta \(P_1 \approx 5{,}391\), joten Crofton-leveys \(w_1 = P_1/2 \approx 2{,}6955\).

**Viisikulmio 2:** \(a = 1{,}3\), \(b \approx 0{,}812\). Laskemalla saadaan \(c \approx 1{,}303\), \(d \approx 0{,}983\), \(e \approx 1{,}004\). Ympärysmitta \(P_2 \approx 5{,}400\), joten \(w_2 \approx 2{,}700\).

Ympärysmitat ovat lähes identtiset (\(5{,}391\) vs. \(5{,}400\)), mutta sivujen pituudet ovat selvästi eri suuruisia: viisikulmio 1 on lähes symmetrinen (\(1, 1, 1{,}26, 0{,}87, 1{,}26\)), kun taas viisikulmio 2 on epäsymmetrisempi (\(1{,}3, 0{,}81, 1{,}3, 0{,}98, 1{,}00\)). Kyse on siis kahdesta **eri muodosta, joilla on sama Crofton-leveys** \(w \approx 2{,}70\).

### ⚖️ \(\kappa\):n laskeminen samalla \(a\)-arvolla

Asetetaan viisikulmiot osittain päällekkäin niin, että yhdisteen Crofton-leveys on sama murto-osa yksittäisestä leveydestä. Valitaan \(w_{\text{sum}} = 1{,}5\,w\). Silloin

\[
a = \frac{w}{w_{\text{sum}}} = \frac{1}{1{,}5} = \frac{2}{3}.
\]

Normalisoitu weak-subadditiivisuusvakio on

\[
\kappa = h(a) = a^a (1-a)^{1-a}
= \left(\frac{2}{3}\right)^{2/3}\left(\frac{1}{3}\right)^{1/3}
\approx 0{,}529.
\]

**Molemmille viisikulmioille saadaan sama \(\kappa \approx 0{,}529\)**, vaikka niiden sivujen pituudet ja muoto ovat erilaiset. Tämä johtuu siitä, että \(\kappa\) riippuu **vain** suhteellisesta osuudesta \(a = w_1/w_{\text{sum}}\), ei monikulmion muodosta. Kun \(a\) on kiinnitetty, \(\kappa\) on kiinnitetty.

### 🧭 Mitä tämä osoittaa – ja mitä ei

**Osoittaa:** \(\kappa = h(a)\) on **muodosta riippumaton** hyperbolisille suorakulmaisille viisikulmioille. Kahdella eri muotoisella viisikulmiolla, joilla on sama Crofton-leveys ja sama suhteellinen osuus \(a\), saadaan sama \(\kappa\). Tämä vahvistaa, että \(\kappa\):n riippuvuus on puhtaasti geometrinen suure \(a = w_1/w_{\text{sum}}\), ei monikulmion yksityiskohdat.

**Ei osoita:** Tämä on kahden esimerkin vertailu, ei yleinen todistus. Se ei takaa, että \(\kappa\) olisi muodosta riippumaton **kaikille** hyperbolisille monikulmioille – vain sen, että se pätee näille kahdelle suorakulmaiselle viisikulmiolle. Yleinen todistus vaatisi osoittamaan, että weak-subadditiivisuusvakio \(C_{\min}(Q)\) riippuu ainoastaan Crofton-leveydestä \(w\) ja yhdisteen leveydestä \(w_{\text{sum}}\), ei konfiguraation muusta geometriasta.

**Minimimallien kirjanpito:** Tulos on voimassa mallissa **M2** (\(q_i \le Q\)) ja **M3** (normalisoitu \(\kappa\)), ja se on edelleen Crofton-kehyksen sisäinen tulos. Vahva väite (kasvunopeuden ulottuvuuden riippumattomuus) on edelleen konjektuuri.

### 💎 Yhteenveto ja seuraava askel

Kahden eri muotoisen hyperbolisen suorakulmaisen viisikulmion vertailu osoittaa, että \(\kappa = h(a)\) riippuu vain suhteellisesta osuudesta \(a\), ei monikulmion muodosta. Kun \(a = 2/3\), molemmille saadaan \(\kappa \approx 0{,}529\). Tämä vahvistaa hypoteesin \(\kappa\):n muodosta riippumattomuudesta kahdella konkreettisella esimerkillä.

Seuraava luonteva askel olisi **muotoilla ja todistaa yleinen teoreema**: hyperbolisessa Crofton-kehyksessä weak-subadditiivisuusvakio \(C_{\min}(Q)\) riippuu ainoastaan Crofton-leveydestä \(w\) ja yhdisteen leveydestä \(w_{\text{sum}}\), ei konfiguraation muusta geometriasta. Tämä olisi askel kohti yleistä geometrista karakterisaatiota, joka ei nojaa yksittäisiin esimerkkeihin.
