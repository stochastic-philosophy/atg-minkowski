# 012_phase_2_definition_of_crofton_width_in_the_hyperbolic_plane — Vaihe 2: Crofton-leveyden määritelmä hyperbolisessa tasossa ja esimerkit

Web sources archived: 48 (see /memory/sources.json)

## Prompt
Edetään ehdotuksesi mukaan.

## Content
Crofton-leveyden määritelmä hyperbolisessa tasossa osoittautuu yllättävän suoraviivaiseksi, ja se ratkaisee aiemman ongelmamme: **hyperbolisessa tensorigeometriassa ei tarvita quermassintegraalia \(W_1\):tä, vaan Crofton-leveys on itsessään se kanoninen geometrinen funktionaali, joka korvaa euklidisen keskileveyden.** Se on määritelty hyperbolisen tason yläpuoliskon mallissa \(\mathbb{H}^2 = \{z \in \mathbb{C} : \operatorname{Im} z > 0\}\) Liouville–Santaló-geodeettisen mitan \(2(v-u)^{-2}\,du\,dv\) avulla, ja Lean-formalisoinnissa sen on todistettu toteuttavan eksaktin kalibroinnin `croftonDist = dist` sekä täyden \(\mathrm{SL}_2(\mathbb{R})\)-Möbius-invarianssin.

### 📐 Crofton-leveyden määritelmä

Hyperbolisessa tasossa Crofton-leveys \(W_C(S)\) määritellään **niiden geodeettisten viivojen mitan puolikkaana, jotka leikkaavat annettua pistejoukkoa \(S\)** (tai yhtäpitävästi: jotka erottavat \(S\):n pisteitä toisistaan). Geodeettisten viivojen avaruudessa käytetään Liouville–Santaló-mittaa, ja kalibrointi on valittu niin, että kahden pisteen tapauksessa mitta on suoraan verrannollinen niiden hyperboliseen etäisyyteen. Lean-todistuksessa tämä kalibrointi on eksakti: `croftonDist = dist`, eli Crofton-etäisyys on **täsmälleen** hyperbolinen etäisyys.

Käytännössä \(W_C(S)\) on **hyperbolisen konveksin peitteen puoliympärysmitta**: repositorion kuvauksessa puhutaan suoraan "convex-hull half-perimeter \(\Delta(I)\)" -suureesta, joka skaalataan kertoimella \(\log_2 d\). Tämä on täsmälleen sama rakenne kuin euklidisessa keskileveyslaissa: jaetun indeksin hinta on puoli konveksin peitteen ympärysmittaa kertaa \(\log_2 q\).

### 🧪 Kolme perusesimerkkiä

**1. Kaksi pistettä \(p, q\).** Olkoon niiden hyperbolinen etäisyys \(d(p,q)\). Janan "ympärysmitta" on \(2d(p,q)\), joten puoliympärysmitta on \(d(p,q)\). Näin ollen
\[
W_C(\{p,q\}) = d(p,q).
\]
Tämä vastaa täsmälleen `croftonDist = dist` -kalibrointia. Kahden pisteen jakama \(q\)-arvoinen indeksi maksaa siis \(d(p,q)\log_2 q\) — identtinen euklidisen EPR-säännön kanssa, mutta hyperbolisella etäisyydellä.

**2. Kolme pistettä \(p, q, r\).** Hyperbolisen kolmion sivunpituudet ovat \(d(p,q)\), \(d(q,r)\), \(d(r,p)\). Konveksin peitteen ympärysmitta on sivujen summa, joten
\[
W_C(\{p,q,r\}) = \frac{d(p,q) + d(q,r) + d(r,p)}{2}.
\]
Tämä on hyperbolisen kolmion **puoliympärysmitta**. Repositorion `croftonWidth_triple` -identiteetti vahvistaa juuri tämän rakenteen kolmen pisteen tapaukselle.

**3. Tasasivuinen kolmio.** Olkoon sivun pituus \(L\). Tällöin
\[
W_C = \frac{3L}{2}.
\]
Tämä on suora hyperbolinen vastine euklidiselle tulokselle \(W = \frac{3}{2}L\) tasasivuiselle kolmiolle, jonka sivu on \(L\). Ero euklidiseen tapaukseen on vain siinä, että \(L\) on **hyperbolinen** eikä euklidinen pituus.

### 🧭 Mitä tämä ratkaisee

Aiempi ongelmamme oli, että hyperbolisessa avaruudessa ei ole yksikäsitteistä quermassintegraalia, joka vastaisi euklidista keskileveyttä. Crofton-leveys ohittaa tämän ongelman kokonaan: se **ei ole** quermassintegraali vaan suora integraaligeometrinen konstruktio, joka on kanoninen (Liouville–Santaló-mitta) ja joka toteuttaa keskileveyslain kaltaisen suhteen \(F = W_C(S)\log_2 q\) johdonmukaisesti kaikille kolmelle perusesimerkille. Näin ollen hyperbolinen tensorigeometria **ei tarvitse \(W_1\):tä** — Crofton-leveys itsessään on se geometrinen funktionaali, jota teoria käyttää.

### 🔭 Seuraava askel

Nyt kun keskileveyden korvike on löytynyt ja kalibroitu, jäljellä on enää **kausaalisen summalain** muotoileminen hyperbolisessa kontekstissa. Aiemmin totesimme, että skalaarinen summalaki ei toimi, koska aikamaiset korrelaatiot ovat "ilmaisia". Hyperbolisessa Crofton-kehyksessä tämä kysymys voidaan kuitenkin muotoilla uudelleen: **miten Crofton-leveys käyttäytyy, kun tensorit summataan yhteen eri hyperbolisissa sijainneissa?** Erityisesti: onko olemassa hyperbolinen versio subadditiivisuudesta \(\varphi(T_1 + T_2) \le \varphi(T_1) + \varphi(T_2)\), ja jos on, miten se suhtautuu Strassenin asymptoottiseen spektriin?

Jos haluat, voin seuraavaksi hahmotella tämän kysymyksen formalaation ja tutkia, mitä hyperbolisen Crofton-leveyden summaominaisuudet voisivat tarkoittaa tensorien yhteenlaskun kannalta.
