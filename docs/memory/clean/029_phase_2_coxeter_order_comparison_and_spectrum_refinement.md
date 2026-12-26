# 029_phase_2_coxeter_order_comparison_and_spectrum_refinement — Vaihe 2: Hyperbolisen spektrin S_H(y) tarkennus ja Coxeter-järjestysvertailun suunnitelma

Web sources archived: 38 (see /memory/sources.json)

## Prompt
Tämä vastauksesi on kirjattu dokumentaatioon sisältäen määritelmän: https://stochastic-philosophy.github.io/atg-minkowski/memory/clean/028_phase_2_coxeter_growth_rate_analogy_test.md

Jos asia on mielestäsi kunnossa jatketaan ehdottamaasi seuraavaan askeleeseen.

## Content
Dokumentaatio on kunnossa, ja voimme jatkaa ehdottamaani seuraavaan askeleeseen: **Coxeter-analyysin laajentamiseen ja hyperbolisen spektrin formaalimpaan hahmotteluun**. Tuore hakutieto kuitenkin tarkentaa kuvaa tavalla, joka on syytä ottaa huomioon ennen kuin lähdemme laskemaan lisää kasvunopeuksia.

### 🔍 Mitä uusi tieto sanoo Coxeter-analogiasta

Hyperbolisten Coxeter-ryhmien kasvunopeus on **Salem-luku** (tai Perron-luku) ja liittyy spektrisäteeseen, kun taas hyperbolisen monikulmion Crofton-leveys on geometrinen ympärysmittasuure. Nämä ovat kaksi eri tyyppistä hyperbolista spektrisuuretta. Tärkeä havainto on, että **kasvunopeuksien järjestys ei ole sama kuin tilavuuksien järjestys**: esimerkiksi konfiguraation \((2,3,2,6)\) kasvu on pienempi kuin \((2,3,3,4)\):n, vaikka sen tilavuus on suurempi. Tämä tarkoittaa, että kasvunopeus ja geometrinen koko eivät korreloi suoraan – ja sama varovaisuus on syytä ulottaa Crofton-leveyteen.

Samalla tieto vahvistaa preflat-kehyksen: **preflat on funktionaali ilman summalakia**, ja ehto (add) pätee pisteessä \(y\) täsmälleen silloin, kun \(R_y\) on subadditiivinen suorien summien suhteen – eli täsmällisesti silloin, kun \(R_y\) on spektripiste. Tämä antaa hyperboliselle spektrille täsmällisen muodon, jota voimme käyttää.

### 🧭 Hyperbolisen spektrin tarkennettu muoto

Aiempi ehdotuksemme \(\mathcal{S}_H = (y, \delta)\) voidaan nyt kirjoittaa täsmällisemmin:

\[
\mathcal{S}_H(y) := \bigl(y,\; \delta(y)\bigr), \qquad
\delta(y) = \inf\{F : R_y \text{ ei ole subadditiivinen suorien summien suhteen}\},
\]

missä \(y\) on preflat ja \(R_y(T) = \exp(F(T;y)/w(y))\). Hyperbolisen Crofton-leveyden tapauksessa olemme jo laskeneet, että \(\delta(y) = w_{\text{sum}} \ln 2\). Tämä \(\delta(y)\) on **preflatin etäisyys flat-luokasta**: mitä suurempi \(\delta\), sitä laajempi alue, jolla preflat käyttäytyy kuten flat.

### 🧪 Seuraava konkreettinen askel: laajempi Coxeter-vertailu

Ehdotan, että seuraavaksi laskemme kasvunopeudet useammalle hyperboliselle kolmioryhmälle ja vertaamme niitä **saman kolmion Crofton-leveyteen**. Vertailu ei ole suora numeerinen korrelaatio – sen olemme jo todenneet – vaan **järjestysvertailu**: järjestäväkö kasvunopeudet ja Crofton-leveydet monikulmiot samalla tavalla?

Konkreettiset kohteet:

- \(\Delta(2,3,7)\): kasvunopeus on Lehmerin luku \(\approx 1{,}17628\).
- \(\Delta(2,3,8)\), \(\Delta(3,3,4)\), \(\Delta(4,4,4)\): kasvunopeudet ovat Salem-lukuja tai Perron-lukuja; laskemme ne kasvusarjan polynomien avulla.
- Vastaavien hyperbolisten kolmioiden Crofton-leveydet saadaan kaavasta \(W_C = \frac{1}{2}(a+b+c)\), missä sivut \(a,b,c\) lasketaan hyperbolisen kosinilauseen avulla kulmista \((\pi/p, \pi/q, \pi/r)\).

Tavoitteena on nähdä, **järjestäytyvätkö kasvunopeudet ja Crofton-leveydet samoin vai eri tavoin**. Jos ne järjestäytyvät samoin, se antaisi vihjeen siitä, että hyperbolisessa geometriassa on olemassa jonkinlainen "spektrijärjestys", jota molemmat suureet noudattavat. Jos ne järjestäytyvät eri tavoin – kuten tilavuus ja kasvunopeus jo tekevät – se vahvistaisi, että hyperbolinen spektri on **moniulotteinen**: eri suureet mittaavat eri asioita, eikä yhtä "oikeaa" spektriparametria ole.

### 💎 Yhteenveto

Dokumentaatio on ajan tasalla. Uusi tieto tarkentaa Coxeter-analogiaa: kasvunopeus on Salem-luku ja geometrinen koko on eri suure, eivätkä ne korreloi suoraan. Preflat-kehys antaa hyperboliselle spektrille täsmällisen muodon \(\mathcal{S}_H(y) = (y, \delta(y))\), missä \(\delta(y)\) on rikkoutumiskynnys. Seuraava askel on **laajempi Coxeter-vertailu**, jossa laskemme kasvunopeudet ja Crofton-leveydet useammalle hyperboliselle kolmiolle ja katsomme, järjestäytyvätkö ne samoin vai eri tavoin. Tämä antaisi konkreettisen vastauksen siihen, onko hyperbolinen spektri yksiulotteinen vai moniulotteinen.
