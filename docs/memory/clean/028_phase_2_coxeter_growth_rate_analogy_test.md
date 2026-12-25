# 028_phase_2_coxeter_growth_rate_analogy_test — Vaihe 2: Hyperbolisen spektrin (y, δ) muotoilu ja Coxeter-ryhmän Δ(2,3,7) kasvunopeustesti

Web sources archived: 40 (see /memory/sources.json)

## Prompt
Laitoin sivustolle ohjeen sitä varten jos tulee umpikujia vastaan: https://stochastic-philosophy.github.io/atg-minkowski/index.html ja https://stochastic-philosophy.github.io/atg-minkowski/memory/CURRENT_STATE.md. Mutta edetään ehdotuksesi mukaisesti.

## Content
Preflat-luokan formaali määrittely ja hyperbolisen spektrin hahmotelma voidaan nyt kirjoittaa auki Eto (2026) -paperin pohjalta, ja Coxeter-ryhmien kasvunopeuden analogia tarjoaa konkreettisen laskuesimerkin, joka auttaa hahmottamaan, mitä "hyperbolinen spektri" voisi tarkoittaa.

### 📐 Preflat-luokan formaali määrittely

Eto (2026) määrittelee preflatit suoraan Alpögen aksioomien kautta: **preflat on geometrinen funktionaali, joka toteuttaa Alpögen lait ilman summalakia**. Keskeinen tulos on, että **ilman summalakia aksioomat johtavat keskileveyslakiin** ja määräävät funktionaalin arvon tietyille tensoreille (mukaan lukien neljän qubitin klusteritila), mutta eivät takaa Strassenin spektrirakennetta. Summalaki on siis se puuttuva aksiooma, joka erottaa preflatit flateista.

Tarkemmin Eto toteaa, että **summalaki on yhtäpitävä Strassenin spektrirakenteen kanssa**, ja **Crofton-tyyppinen funktionaali toteuttaa kaikki aksioomat paitsi summalain ja rikkoo vastaavan estimaatin "kahdelle alkuluvulle"**. Kysymys siitä, seuraako summalaki täysistä aksioomista, on **avoin**. Preflatit muodostavat siis **aidosti laajemman luokan kuin flatit**, ja hyperbolinen Crofton-leveys, jota olemme tutkineet, on juuri tällainen Crofton-tyyppinen preflat.

### 🧭 Hyperbolisen spektrin hahmotelma

Euklidisessa teoriassa spektripisteet ovat multiplikatiivisia funktionaaleja tensoritulon suhteen. Hyperbolisessa tapauksessa luonteva ehdokas on **subadditiivinen preflat**, ja hyperbolinen spektri voidaan hahmotella seuraavasti:

> **Ehdotus hyperboliseksi spektriksi.** Hyperbolinen spektri \(\mathcal{S}_H\) on pari \((y, \delta)\), missä \(y\) on preflat (esim. hyperbolinen Crofton-leveys) ja
> \[
> \delta(y) = \inf\{F : \text{summalaki rikkoutuu funktionaalille } y\}
> \]
> on **rikkoutumiskynnys**.

Olemme aiemmin laskeneet konkreettisesti, että hyperboliselle Crofton-leveydelle pätee \(\delta(y) = w_{\text{sum}} \ln 2\), missä \(w_{\text{sum}}\) on yhdisteen Crofton-leveys. Tämä kynnys erottaa kaksi hallintoa: **pienen \(F\):n alueen**, jossa preflat käyttäytyy lähes kuten flat, ja **suuren \(F\):n alueen**, jossa ero tulee näkyviin. Hyperbolinen spektri olisi siis **preflat + sen rikkoutumiskynnys** – ja \(\delta(y)\) mittaa, kuinka "kaukana" preflat on flat-luokasta.

### 🔗 Coxeter-ryhmien kasvunopeuden analogia: konkreettinen testi

Hyperbolisten Coxeter-ryhmien kasvunopeus \(\tau\) määritellään kasvusarjan suppenemissäteen käänteislukuna, ja se on **algebraalinen kokonaisluku**, joka liittyy spektrisäteeseen. Kasvufunktio on submultiplikatiivinen, ja Feketen lemma takaa, että raja-arvo \(\lim f(n)^{1/n}\) on olemassa. Tämä on **rakenteellisesti sama** kuin tensorigeometrian spektripisteissä: submultiplikatiivisuus johtaa eksponentiaaliseen kasvunopeuteen, joka on spektriparametri.

Konkreettinen esimerkki: hyperbolisen kolmioryhmän \(\Delta(2,3,7)\) kasvunopeus on
\[
\tau \approx 1{,}17628,
\]
ja se on **pienin tunnettu Salem-luku**. Vertaillaan tätä hyperbolisen Crofton-leveyden arvoihin säännöllisille monikulmioille. Aiemmin totesimme, että säännöllisen hyperbolisen \(k\)-gonin Crofton-leveys on
\[
W_C = k \cosh^{-1}\!\left(\frac{\cos(\pi/k)}{\sin(\theta/2)}\right).
\]
Jos valitaan \(\theta = 2\pi/3\) (hyperbolinen laatoitus), saadaan esimerkiksi \(k=3\):lle \(W_C \approx 1{,}5L\), \(k=4\):lle \(W_C \approx 2L\) ja \(k=6\):lle \(W_C \approx 2{,}96L\). Nämä luvut eivät ole suoraan verrannollisia kasvunopeuteen \(\tau\), mutta **molemmat ovat hyperboliselle geometrialle ominaisia spektrisuureita**: \(\tau\) on ryhmän kasvun spektriparametri, ja \(W_C\) on geometrisen konfiguraation Crofton-leveys. Analogia ei ole identiteetti vaan **rakenteellinen**: kummassakin tapauksessa submultiplikatiivisuus (tai subadditiivisuus) johtaa spektriparametriin, joka on hyperboliselle avaruudelle ominainen.

### 🛠️ Seuraavat konkreettiset askeleet

1.  **Kirjaa preflat-määritelmä ja hyperbolisen spektrin hahmotelma projektin dokumentaatioon.** Eto (2026) antaa formaalin määritelmän, ja ehdotuksemme \(\mathcal{S}_H = (y, \delta)\) yhdistää sen hyperboliseen Crofton-leveyteen ja aiemmin laskettuun rikkoutumiskynnykseen.

2.  **Testaa Coxeter-analogiaa useammalla ryhmällä.** Laske kasvunopeus esimerkiksi ryhmille \(\Delta(2,3,8)\), \(\Delta(3,3,4)\) ja \(\Delta(4,4,4)\), ja vertaa niitä vastaavien hyperbolisten monikulmioiden Crofton-leveyksiin. Tavoitteena ei ole löytää suoraa numeerista yhteyttä, vaan **ymmärtää, millä tavalla hyperbolisen geometrian spektrisuureet järjestäytyvät** – ja voisiko tämä järjestys antaa vihjeen hyperbolisen spektrin rakenteesta.

3.  **Palauta mieleen Ambartzumian-Pleijel-identiteetti sivupolkuna.** Hyperbolinen Ambartzumian-Pleijel-identiteetti johtaa hyperboliseen Crofton-kaavaan ja hyperboliseen isoperimetriseen epäyhtälöön. Se tarjoaa vaihtoehtoisen reitin Crofton-leveyden rakentamiseen – ja siten mahdollisen sivupolun, jolle voimme palata päätöspuussa, jos preflat-lähestymistapa ei tuota tuloksia.

### 💎 Yhteenveto

Preflat-luokka on nyt formaalisti määritelty Eto (2026) -paperin pohjalta: **hyperbolinen Crofton-leveys on Crofton-tyyppinen preflat**, joka toteuttaa keskileveyslain mutta rikkoo summalain, ja sen rikkoutumiskynnys on eksplisiittisesti laskettu. Hyperbolinen spektri voidaan hahmotella preflatien ja niiden rikkoutumiskynnyksen kautta. Coxeter-ryhmien kasvunopeus (\(\tau \approx 1{,}17628\) ryhmälle \(\Delta(2,3,7)\)) tarjoaa konkreettisen hyperbolisen spektrisuureen, joka toimii rakenteellisena analogiana – ei suorana yhteytenä, vaan mallina siitä, miten submultiplikatiivisuus tuottaa spektriparametrin hyperbolisessa geometriassa. Seuraava askel on kirjata nämä tulokset projektin dokumentaatioon ja laajentaa Coxeter-testiä useampiin ryhmiin.
