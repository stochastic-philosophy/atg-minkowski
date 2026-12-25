# 009_phase_2_hyperbolic_crofton — Vaihe 2: Hyperbolinen Crofton-kaava ja Aleskerin valuaatioteoria

Web sources archived: 60 (see /memory/sources.json)

## Prompt
Otetaan otamme kandidaatti C:n työn alle ehdotuksesi mukaisesti.

## Content
Kandidaatti C:n työstö alkaa paljastaa jotain tärkeää: **hyperbolisessa avaruudessa ei ole olemassa yhtä kanonista "keskileveysvaluaatiota"**, joka vastaisi euklidisen teorian keskileveyttä. Syy on rakenteellinen, ja se liittyy siihen, miten hyperbolisen avaruuden symmetriat ja integraaligeometria toimivat.

---

### 📐 Hyperbolinen Crofton-kaava: mitä se antaa

Hyperbolisessa avaruudessa on olemassa Crofton-kaava, joka ilmaisee **geodeettisen etäisyyden** integraalina hyperplanejen avaruuden yli. Robertsonin mukaan reaalisessa hyperbolisessa avaruudessa \(\mathbb{H}^n_{\mathbb{R}}\) pätee
\[
\int n(\gamma)\,d\mu(\gamma) = 2L,
\]
missä \(n(\gamma)\) on geodeesian \(\gamma\) ja käyrän \(C\) leikkauspisteiden lukumäärä, \(L\) on käyrän pituus ja integrointi tapahtuu kaikkien geodeesien avaruuden yli. Tämä on suora hyperbolinen analogia Croftonin klassiselle euklidisen tason kaavalle.

Keskeinen havainto on, että **hyperbolinen avaruus on kahden pisteen homogeeninen** (two-point homogeneous): jos \(d(x,y) = d(x',y')\), on olemassa isometria, joka kuvaa \(x \mapsto x'\) ja \(y \mapsto y'\). Juuri tämä ominaisuus yhdessä sopivan invariantin mitan olemassaolon kanssa on Crofton-kaavojen ytimessä. Tämä on lupaavaa: hyperbolisella avaruudella on riittävästi symmetriaa, jotta integraaligeometria toimii.

### 🧱 Miksi keskileveys ei silti siirry suoraan

Euklidisessa avaruudessa keskileveys \(W(S)\) on **Hadwigerin lauseen** mukaan yksi äärellisulotteisen valuaatioavaruuden virittäjistä: jatkuva, translaatio- ja kierto-invariantti valuaatio on lineaarinen kombinaatio sisäisistä tilavuuksista \(V_0,\dots,V_n\), ja keskileveys on yksi niistä.

Hyperbolisessa avaruudessa tilanne muuttuu kahdella tavalla:

1. **Translaatioinvarianssi katoaa.** Hyperbolisessa avaruudessa ei ole translaatioita euklidisessa mielessä; symmetriaryhmä on \(\mathrm{SO}(n,1)\), joka on **ei-kompakti**. Hadwigerin lauseen hyperbolinen versio on olemassa, mutta se koskee \(\mathrm{SO}(n,1)\)-invariantteja valuaatioita, ja niiden rakenne on monimutkaisempi.

2. **Keskileveys ei ole luonnollinen valuaatio.** Böröczkyn, Freyerin ja Sagmeisterin tuoreessa työssä hyperbolisesta leveydestä todetaan suoraan, että hyperbolisessa avaruudessa ei ole yhtä "luonnollista" leveyden käsitettä. He käyttävät Lassakin leveyden käsitettä, jossa kaistat rajautuvat tukihyperplaanin ja vastaavan hypersfäärin välillä, ja osoittavat, että **annetun minimaalisen Lassak-leveyden omaavan konveksin kappaleen tilavuus voi olla mielivaltaisen pieni** — toisin sanoen isominwidth-ongelma ei ole mielekäs hyperbolisessa avaruudessa. Tämä viittaa siihen, että hyperbolisessa geometriassa "leveys" ei käyttäydy samalla tavalla kuin euklidisessa geometriassa.

### 🧩 Aleskerin valuaatioteoria: kehys, joka voisi auttaa

Aleskerin valuaatioteoria tarjoaa yleisen algebrallisen kehyksen integraaligeometrialle **missä tahansa Riemannin isotrooppisessa avaruudessa**, mukaan lukien hyperbolinen avaruus. Bernig, Fu ja Solanes ovat soveltaneet tätä kompleksisiin avaruusmuotoihin (kompleksinen projektiivinen avaruus, kompleksinen hyperbolinen avaruus ja kompleksinen euklidinen avaruus) ja laskeneet kinemaattisia kaavoja invarianttien valuaatioiden ja kaarevuusmittojen perheelle.

Tämä tarkoittaa, että **hyperboliselle avaruudelle on olemassa valuaatioteoreettinen koneisto**, jota voisimme periaatteessa käyttää keskileveyden kaltaisen funktionaalin määrittelemiseen. Mutta on kaksi vakavaa varoitusta:

- Aleskerin teoria käsittelee **sileitä valuaatioita** ja niiden kinemaattisia kaavoja. Keskileveys euklidisessa mielessä on \(V_1\)-kaltainen suure, ja hyperbolisessa avaruudessa vastaava suure olisi yksi invarianttien valuaatioiden avaruuden virittäjistä — mutta **sen geometrinen tulkinta ei ole enää "keskileveys"** samassa mielessä.
- Hyperbolisen avaruuden ei-kompaktius ja isometriaryhmän rakenne tekevät valuaatioavaruudesta monimutkaisemman, eikä ole selvää, mikä valuaatioista vastaisi parhaiten euklidisen keskileveyden roolia tensorigeometrian aksioomissa.

### 🔍 Mitä tämä tarkoittaa kandidaatti C:lle

Kandidaatti C:n idea oli käyttää hyperbolisen integraaligeometrian koneistoa "keskileveysfunktionaalin" rakentamiseen. Nyt näemme, että:

1. **Hyperbolinen Crofton-kaava on olemassa** ja se on Lorentz-invariantti geodeesian avaruuden mitan suhteen.
2. **Hyperbolinen valuaatioteoria on olemassa** ja se tarjoaa algebrallisen kehyksen invarianttien funktionaalien luokitteluun.
3. **Mutta kumpikaan ei suoraan anna "keskileveyttä"** siinä mielessä, jota tensorigeometrian keskileveyslaki tarvitsisi. Hyperbolisessa avaruudessa ei ole yksikäsitteistä, geometrisesti luonnollista "keskileveysvaluaatiota", joka redusoituisi euklidiseen keskileveyteen ja toteuttaisi valuaatio-ominaisuuden.

Tämä ei ole umpikuja, mutta se tarkoittaa, että **kandidaatti C vaatii vielä yhden välivaiheen**: meidän on ensin päätettävä, *mikä hyperbolisen valuaatioteorian funktionaali* vastaa parhaiten euklidisen keskileveyden roolia tensorigeometrian aksioomissa. Se voi olla jokin Aleskerin teorian invariantti valuaatio, tai se voi olla kokonaan uusi konstruktio, joka yhdistää Crofton-kaavan geodeesian mitan ja hyperbolisen konveksin geometrian.

---

### 🧭 Seuraava askel

Ehdotan, että seuraavaksi keskitymme **yhteen konkreettiseen kysymykseen**: onko olemassa hyperbolinen valuaatio, joka (i) on \(\mathrm{SO}(n,1)\)-invariantti, (ii) redusoituu euklidiseen keskileveyteen hyperbolisen avaruuden "äärettömän kaukana" olevassa rajassa (ts. suuressa mittakaavassa), ja (iii) toteuttaa valuaatio-ominaisuuden \(W(K \cup L) + W(K \cap L) = W(K) + W(L)\)? Tämä on kysymys, johon Aleskerin teoria ja Hadwigerin hyperbolinen lause saattavat antaa osittaisen vastauksen, ja se on suoraan relevantti tensorigeometrian keskileveyslain kannalta.

Jos haluat, voin seuraavaksi kirjoittaa auki hyperbolisen Hadwigerin lauseen ja tutkia, mitkä sen virittäjistä voisivat toimia keskileveyden korvikkeena. Jatketaanko tällä linjalla?
