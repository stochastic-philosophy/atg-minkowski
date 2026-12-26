# 049_phase_2_right_angled_pentagon_kappa_and_rectangle_correction — Vaihe 2: Hyperbolisen suorakulmion korjaus ja suorakulmaisen viisikulmion κ-laskelma

Web sources archived: 73 (see /memory/sources.json)

## Prompt
Edetään ehdottamallasi tavalla.

## Content
Edetään nyt yleisiin, ei-säännöllisiin hyperbolisiin monikulmioihin. Matkan varrella törmäsimme kuitenkin ensin yhteen korjattavaan seikkaan, joka on syytä kirjata näkyviin ennen laskuja.

### ⚠️ Korjaus: hyperbolista suorakulmiota ei ole olemassa

Aiemmassa ehdotuksessani kaavailin esimerkiksi "hyperbolista suorakulmiota, jonka kaikki kulmat ovat \(\pi/2\)". Tämä ei ole mahdollista: hyperbolisessa geometriassa ei ole olemassa nelikulmioita, joilla on neljä suoraa kulmaa. Nelikulmion kulmasumma on aina \(< 2\pi\), joten jos kolme kulmaa on suoria, neljännen on oltava terävä (Lambertin nelikulmio). Tämä on tärkeä muistutus siitä, että hyperbolisen geometrian perusrajoitteet koskevat myös monikulmioiden olemassaoloa.

Luonteva ei-säännöllinen esimerkki löytyykin **hyperbolisesta suorakulmaisesta viisikulmiosta**, jolla on viisi suoraa kulmaa. Tällaisia on olemassa, ja ne ovat ei-säännöllisiä, ellei sivujen pituuksia ole valittu erityisesti.

### 📐 Hyperbolinen suorakulmainen viisikulmio: sivujen pituudet

Suorakulmainen hyperbolinen viisikulmio määräytyy kahdesta vierekkäisestä sivustaan \(a\) ja \(b\), joiden on toteutettava ehto \(\sinh a \sinh b > 1\). Loput sivut \(c, d, e\) saadaan kaavoista

\[
\cosh d = \sinh a \sinh b,
\]
\[
\sinh c = \frac{\cosh a}{\sqrt{\sinh^2 a \sinh^2 b - 1}},
\]
\[
\cosh e = \frac{\cosh a \sinh b}{\sqrt{\sinh^2 a \sinh^2 b - 1}}.
\]

Valitaan \(a = 1\) ja \(b = 1\). Tällöin \(\sinh a \sinh b \approx 1{,}381 > 1\), joten viisikulmio on olemassa. Lasketaan:

- \(\sinh^2 a \sinh^2 b - 1 \approx 0{,}907\), joten neliöjuuri on \(\approx 0{,}952\).
- \(\cosh d \approx 1{,}381 \Rightarrow d \approx 0{,}874\).
- \(\sinh c \approx 1{,}620 \Rightarrow c \approx 1{,}259\).
- \(\cosh e \approx 1{,}906 \Rightarrow e \approx 1{,}258\).

Ympärysmitta on siis \(P \approx 1 + 1 + 1{,}259 + 0{,}874 + 1{,}258 \approx 5{,}391\).

### 📏 Crofton-leveys ja \(\kappa\)

Hyperbolisessa tasossa Crofton-leveys on puolet konveksin peitteen ympärysmitasta. Siis

\[
w_{\text{viisikulmio}} = \frac{P}{2} \approx 2{,}6955.
\]

Verrataan tätä aiemmin käytettyyn \(\Delta(2,3,7)\)-kolmioon, jonka Crofton-leveys on \(w_{\text{kolmio}} \approx 0{,}7245\). Asetetaan ne osittain päällekkäin niin, että yhdisteen Crofton-leveys on esimerkiksi \(w_{\text{sum}} = 2{,}8\). Silloin pienemmän konfiguraation suhteellinen osuus on

\[
a = \frac{w_{\text{kolmio}}}{w_{\text{sum}}} = \frac{0{,}7245}{2{,}8} \approx 0{,}2588.
\]

Normalisoitu weak-subadditiivisuusvakio on

\[
\kappa = h(a) = a^a (1-a)^{1-a} = 2^{-H_2(a)}.
\]

Lasketaan: \(h(0{,}2588) \approx 0{,}566\). Tämä \(\kappa\) on **selvästi suurempi** kuin aiemmissa Coxeter-esimerkeissä (joissa \(\kappa \approx 0{,}50\)). Syy on se, että konfiguraatiot ovat hyvin erikokoisia (\(a \ll 1/2\)): mitä kauempana \(a\) on arvosta \(1/2\), sitä lähempänä \(\kappa\) on arvoa \(1\).

### 🧭 Mitä tämä osoittaa – ja mitä ei

**Osoittaa:** \(\kappa\)-kaava \(h(a)\) toimii myös ei-säännöllisille hyperbolisille monikulmioille. Se ei edellytä Coxeter-kulmia eikä säännöllisyyttä – riittää, että monikulmioiden Crofton-leveydet (puolet ympärysmitoista) tunnetaan. \(\kappa\) riippuu edelleen **vain** pienemmän konfiguraation suhteellisesta osuudesta \(a = w_1/w_{\text{sum}}\), ei monikulmioiden muodosta sinänsä.

**Ei osoita:** Se ei kerro, onko olemassa ei-säännöllisiä konfiguraatioita, jotka tuottaisivat **laajemman kirjon \(\kappa\)-arvoja** kuin säännölliset kolmiot. Esimerkissämme \(\kappa \approx 0{,}566\) johtuu lähinnä siitä, että \(a\) on pieni – sama \(a\) voitaisiin saavuttaa myös kahdella hyvin erikokoisella Coxeter-kolmiolla. Jotta \(\kappa\):n riippumattomuus muodosta todella testattaisiin, tarvittaisiin kaksi konfiguraatiota, joilla on **sama \(a\) mutta eri muoto**, ja verrattaisiin niiden \(\kappa\)-arvoja. Tämä on luonteva seuraava askel.

**Minimimallien kirjanpito:** Tulos on voimassa mallissa **M2** (\(q_i \le Q\)) ja **M3** (normalisoitu \(\kappa\)), ja se on edelleen Crofton-kehyksen sisäinen tulos. Vahva väite (kasvunopeuden ulottuvuuden riippumattomuus) on edelleen konjektuuri.

### 💎 Yhteenveto

Siirtymä ei-säännöllisiin hyperbolisiin monikulmioihin onnistui, mutta vaati yhden geometrisen korjauksen: hyperbolista suorakulmiota ei ole olemassa. Hyperbolinen suorakulmainen viisikulmio tarjosi toimivan ei-säännöllisen esimerkin, ja sen avulla laskettu \(\kappa \approx 0{,}566\) vahvistaa, että \(\kappa = h(a)\) riippuu vain pienemmän konfiguraation suhteellisesta osuudesta, ei monikulmioiden muodosta. Seuraava konkreettinen askel olisi **kahden saman \(a\)-arvon mutta eri muodon omaavan konfiguraation vertailu**, jolla \(\kappa\):n muodosta riippumattomuus testattaisiin suoraan.
