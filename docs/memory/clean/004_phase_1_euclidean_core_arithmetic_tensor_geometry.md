# 004_phase_1_euclidean_core_arithmetic_tensor_geometry — Vaihe 1: Euklidinen ydin, peruslait ja Strassenin spektri

Web sources archived: 60 (see /memory/sources.json)

## Prompt
Aloitetaan vaiheesta 1.

## Content
Hyvä. Aloitetaan vaiheesta 1. Tavoitteena on kirjoittaa mahdollisimman selkeästi auki se **euklidinen ydin**, jota lähdemme myöhemmin yleistämään. Käyn läpi peruskäsitteet, funktionaalin määritelmän, neljä peruslakia sekä kaksi keskeistä geometrista lakia. Lopuksi kytken tämän Strassenin asymptoottiseen spektriin, koska juuri se yhteys tekee teoriasta voimakkaan.

---

### 1. Peruskäsitteet: tensorit, formaatit ja sijoitukset

Lähtökohtana on tavallinen monilineaarinen algebra. **Tensorilla** \(T\) on **formaatti** \((d_1,\dots,d_r)\): se on \(r\)-ulotteinen taulukko, jonka \(k\). indeksi saa \(d_k\) eri arvoa. Esimerkiksi matriisi on tensorin erikoistapaus, jolla on kaksi jalkaa.

Aritmeettisessa tensorigeometriassa tensorin indeksit **sijoitetaan** eli "placement" annetaan pisteinä jossakin avaruudessa. Tyypillisesti pisteet ovat tasossa \(\mathbb{R}^2\), mutta yleisemmin ne voivat olla missä tahansa äärellisulotteisessa euklidisessa avaruudessa (tai jopa reaalisessa Hilbertin avaruudessa). Muodollisesti **sijoitettu tensori** on pari \((T, x)\), missä \(x = (x_1,\dots,x_r)\) ja kukin \(x_k\) on sen pisteen koordinaatti, jossa \(k\). indeksi "asuu".

Tämä on koko teorian tärkein rakenteellinen valinta: tensorin **algebraa** (miten indeksit liittyvät toisiinsa) ja **geometriaa** (missä indeksit sijaitsevat) ei eroteta toisistaan, vaan ne kietoutuvat yhteen funktionaalin kautta.

---

### 2. Geometrinen funktionaali \(F\): mitä se mittaa

**Geometrinen funktionaali** on kuvaus \(F\), joka antaa jokaiselle sijotetulle tensorille reaaliluvun \(F(T;x)\) (ja nollatensorille arvon \(-\infty\)). Se ei ole mikä tahansa funktio: se toteuttaa tietyt **lait**, jotka on valittu niin, että \(F\) mittaa tensorin "geometrista hintaa" eli sitä, kuinka paljon korrelaatiota tensorissa on ja kuinka kauas sen täytyy "matkustaa".

Neljä **peruslakia** ovat seuraavat. Ne pätevät kaikille geometrisille funktionaaleille, ja ne muodostavat sen "ytimen", jota myöhemmin yleistämme.

1.  **Monotonisuus paikallisissa lineaarikuvauksissa.** Jos tensorin yksittäiseen jalkaan sovelletaan lineaarikuvausta (esimerkiksi matriisia), \(F\) ei kasva. Intuitiivisesti: paikallinen käsittely ei voi lisätä korrelaation määrää eikä siirtää sitä kauemmaksi.
2.  **Additiivisuus tensoritulossa.** \(F(T_1 \otimes T_2) = F(T_1) + F(T_2)\). Tämä takaa, että kun tensorista otetaan tensoripotentti \(T^{\otimes N}\), sen hinta skaalautuu lineaarisesti: \(F(T^{\otimes N}) = N F(T)\). Tämä on ratkaisevaa asymptoottisissa argumenteissa.
3.  **Invaarianssi uudelleenryhmittelyssä.** Jos kaksi tai useampi jalka sijaitsee **samassa pisteessä**, niiden uudelleenryhmittely ei muuta \(F\):n arvoa. Tämä heijastaa sitä, että samassa paikassa oleva informaatio voidaan järjestää uudelleen vapaasti.
4.  **EPR-parin arvo.** Jos kaksi pistettä \(p\) ja \(q\) jakavat \(d\)-arvoisen indeksin (täydellisesti korreloituneen "EPR-parin"), niin \(F = |p-q| \log_2 d\). Tämä kiinnittää asteikon: kahden pisteen välinen etäisyys kertoo, kuinka kallis jaettu bitti on.

Näistä neljästä laista seuraa jo paljon. Erityisesti **keskileveyslaki (mean-width law)** voidaan johtaa ilman lisäoletuksia: jos \(S\) on äärellinen joukko pisteitä ja yksi \(q\)-arvoinen indeksi jaetaan kaikkien \(S\):n pisteiden kesken, sen hinta on
\[
F = W(S) \log_2 q,
\]
missä \(W(S)\) on \(S\):n konveksin peitteen **normalisoitu keskileveys** (mean width). Normalisointi on valittu niin, että janalla \(W(S)\) on janan pituus. Tasossa kolmiolle \(W(S)\) on puolet kolmion ympärysmitasta, joten esimerkiksi yksikkösivuisen tasasivuisen kolmion kolmen kärjen jakama bitti maksaa \(3/2\).

Tämä on teorian ensimmäinen "geometrinen ihme": pelkät algebralliset aksioomat pakottavat hinnan konveksin peitteen keskileveydeksi, joka on puhtaasti euklidinen geometrinen suure.

---

### 3. Summalaki: yhteys Strassenin spektriin

Neljän peruslain lisäksi tarvitaan **summalaki (sum law)**, joka koskee tensorien **suoraa summaa** (entrywise sum). Se sanoo karkeasti, että summan hinta ei ylitä suurimman komponentin hintaa kuin keskileveydestä ja komponenttien lukumäärästä riippuvalla virheellä.

Summalaki on ratkaiseva, koska se on **yhtäpitävä Strassenin asymptoottisen spektrirakenteen kanssa**. Tämä tarkoittaa seuraavaa. Strassenin asymptoottinen spektri on joukko "spektripisteitä", jotka ovat tensoritulon suhteen multiplikatiivisia funktionaaleja ja jotka karakterisoivat tensorien asymptoottista monimutkaisuutta. Jokaiselle geometriselle funktionaalille \(F\) ja jokaiselle positiivisen halkaisijan omaavalle pistejoukolle \(S\) pätee, että
\[
T \mapsto \exp\!\left(\frac{F(T;S)}{W(S)}\right)
\]
on **spektripiste** Strassenin mielessä. Toisin sanoen geometriset funktionaalit **upotetaan** Strassenin spektriin, ja tämä upotus on yhteensopiva tensoritulon ja asymptoottisen approksimaation kanssa.

Summalaki on se ehto, joka takaa, että tämä upotus on riittävän "tiukka" – että geometriset funktionaalit todella koodaavat Strassenin spektrin rakennetta eivätkä ole liian löysiä. Ilman summalakia saadaan ns. **preflat**, jotka toteuttavat neljä peruslakia ja keskileveyslain, mutta eivät välttämättä ole yhtäpitäviä Strassenin spektrin kanssa. Tämä ero on tärkeä myöhemmässä yleistämisessämme: Minkowskin versiota rakennettaessa on päätettävä, mitä "summalain" kaltaista ehtoa tarvitaan, jotta yhteys spektriin säilyy.

---

### 4. Miksi tämä on "euklidista" geometriaa?

Koko rakenne nojaa siihen, että pisteet sijaitsevat **euklidisessa avaruudessa**, jossa on käytettävissä:

- **etäisyys** \( |p-q| \), joka on aina ei-negatiivinen ja toteuttaa kolmioepäyhtälön;
- **konveksi peite** ja sen **keskileveys**, joka on positiivinen ja käyttäytyy ennustettavasti konveksin geometrian lakien mukaisesti;
- **normi**, jonka avulla EPR-parin hinta \( |p-q| \log d \) on hyvin määritelty ja skaalautuu oikein.

Nämä ovat täsmälleen ne euklidiset käsitteet, joihin aksioomat nojaavat. Siksi sanon, että aritmeettinen tensorigeometria on **eksplisiittisesti euklidinen viitekehys**: se ei vain "satu" käyttämään euklidista metriikkaa, vaan sen koko funktionaalien määrittely ja aksioomien yhteensopivuus on viritetty euklidisen geometrian ominaisuuksien ympärille.

---

### Yhteenveto vaiheesta 1

Olemme nyt kirjoittaneet auki sen ytimen, jota lähdemme muokkaamaan:

- Tensorit sijoitetaan pisteisiin euklidisessa avaruudessa.
- Geometrinen funktionaali \(F\) mittaa korrelaation ja etäisyyden yhteisvaikutusta.
- Neljä peruslakia (monotonisuus, additiivisuus, uudelleenryhmittely, EPR-arvo) pakottavat keskileveyslain.
- Summalaki kytkee teorian Strassenin asymptoottiseen spektriin.
- Kaikki tämä nojaa euklidisiin käsitteisiin: etäisyys, konveksi peite, keskileveys, normi.

Seuraava askel (vaihe 2) olisi kokeilla, mitä tapahtuu, jos korvaamme euklidisen metriikan **pseudo-euklidisella** metriikalla \(d^2 = \Delta x^2 - \Delta t^2\) ja katsomme, mitkä näistä laeista säilyvät, mitkä rikkoutuvat ja millainen uusi "hinta" syntyy. Haluatko, että jatkamme siihen, vai haluatko ensin tarkentaa jotain tämän ytimen kohtaa?
