# 014_phase_2_lean_crofton_add_dsum_hyperbolic_sum_law — Vaihe 2: Lean-formalisaation CroftonSpectralSystem.add_dsum -ehto

Web sources archived: 36 (see /memory/sources.json)

## Prompt
Jatketaan ehdottamallasi linjalla.

## Content
Jatketaan siis ehdottamallasi linjalla. Syvennymme nyt siihen, mitä Lean-formalisaation `CroftonSpectralSystem.add_dsum` -rakenne itse asiassa vaatii ja mitä se paljastaa hyperbolisen summalain tilasta. Löydökset ovat valaisevia: ne vahvistavat, että summalaki on aidosti itsenäinen aksiooma, jonka toteutuminen hyperboliselle Crofton-leveydelle on avoin ja osin ongelmallinen kysymys.

### 🔍 Mitä `add_dsum` itse asiassa vaatii?

Lean-formalisaation lähdekoodi paljastaa, että `CroftonSpectralSystem.add_dsum` -ehto ei ole mikä tahansa subadditiivisuusvaatimus, vaan siihen liittyy olennainen **positiivisuusehto**. Repositorion mukaan ehto edellyttää, että `0 < croftonWidth (Finset.univ.map emb)`, toisin sanoen **konfiguraation Crofton-leveyden on oltava aidosti positiivinen**. Tämä johtuu siitä, että yksipisteinen `add_dsum` (jossa leveys on nolla) on ristiriidassa monotonisuusehdon `mono_restrict` kanssa: triviaali tapaus `[1]` vs. `[1, 1]` rikkoisi teorian johdonmukaisuuden.

Tämä tarkoittaa, että `add_dsum` ei ole universaali laki, joka pätisi kaikille konfiguraatioille, vaan **ehdollinen vaatimus**, joka edellyttää, että konfiguraatiolla on ei-triviaali geometrinen leveys. Toisin sanoen: summalaki ei ole automaattinen seuraus muista aksioomista, vaan se on **erillinen ehto**, joka on täytettävä, jotta Crofton-leveydestä tulisi Strassenin mielessä "spektripiste".

### 🧩 Summalaki on aidosti itsenäinen aksiooma

Tämä Lean-formalisaation yksityiskohta vahvistaa sen, mitä aiempi teoreettinen analyysimme jo ennakoi: **summalaki ei seuraa muista aksioomista**. Tuore katsaus (Eto 2026) toteaa suoraan, että Crofton-tyyppinen funktionaali toteuttaa kaikki muut aksioomat paitsi summalain, ja että "kahden alkuluvun" estimaatti rikkoutuu juuri summalain puuttuessa. Toisin sanoen:

- **Ilman summalakia** aksioomat johtavat keskileveyslakiin ja määräävät funktionaalin arvon tietyille tensoreille, mutta eivät takaa Strassenin spektrirakennetta.
- **Summalaki on se puuttuva palanen**, joka nostaa Crofton-leveyden "preflat"-luokasta "flat"-luokkaan eli varsinaiseksi spektripisteeksi.

Näin ollen `add_dsum`-ehto Lean-formalisaatiossa on suora formalisointi tästä teoreettisesta vaatimuksesta: sen on pakotettava Crofton-leveys toteuttamaan summalaki, jotta sitä voidaan käyttää Strassenin spektrin kaltaisena rajoittavana funktionaalina.

### 🧭 Hyperbolisen kontekstin erityispiirteet

Hyperbolisessa tapauksessa tilanne on vielä mutkikkaampi. Kuten aiemmin totesimme, hyperbolinen Crofton-leveys on **kanoninen ja hyvin kalibroitu** geometrinen funktionaali (esim. `hyp_croftonDist_eq_dist` takaa eksaktin etäisyyskalibroinnin). Se toteuttaa kaikki muut aksioomat, mutta **summalaki ei seuraa hyperbolisesta geometriasta automaattisesti**. Lean-formalisaatiossa `add_dsum` on erikseen lisätty ehto, joka vaatii positiivisen leveyden – ja tämä ehto on hyperbolisessa avaruudessa erityisen merkityksellinen, koska hyperbolisessa geometriassa ei ole translaatioinvarianssia, ja "kausaalisesti eristetty" konfiguraatio on monimutkaisempi käsite kuin euklidisessa avaruudessa.

Toisin sanoen: **hyperbolinen Crofton-leveys on olemassa ja kalibroitu, mutta sen summalaki on aidosti avoin ongelma**. Se ei ole tekninen yksityiskohta, vaan koko hyperbolisen tensorigeometrian kannalta keskeinen kysymys: jos `add_dsum` ei toteudu hyperbolisille konfiguraatioille, Crofton-leveys ei ole Strassenin spektripiste, eikä se voi toimia samanlaisena asymptoottisen monimutkaisuuden rajoittajana kuin euklidisessa tapauksessa.

### 💎 Yhteenveto ja seuraava askel

Olemme nyt selvittäneet, että:

1.  `add_dsum` on **positiivisuusehdon** kautta muotoiltu vaatimus, joka ei ole triviaali ja joka on ristiriidassa joidenkin rajatapausten kanssa.
2.  Summalaki on **aidosti itsenäinen aksiooma**, joka tarvitaan erikseen, jotta Crofton-leveydestä tulisi spektripiste.
3.  Hyperbolisessa kontekstissa tämä ehto on **avoin ongelma**: Crofton-leveys on olemassa ja kalibroitu, mutta sen summalaki ei seuraa geometriasta.

Seuraava konkreettinen askel olisi tutkia, **mitkä hyperboliset konfiguraatiot toteuttavat `add_dsum`-ehdon** ja mitkä eivät. Tämä voitaisiin tehdä Lean-formalisaation avulla: etsimällä konfiguraatioita, joissa `croftonWidth > 0` ja summalaki pätee, ja toisaalta etsimällä vastaesimerkkejä, joissa se rikkoutuu. Tämä antaisi suoran vastauksen siihen, onko hyperbolinen summalaki **mahdollinen** vai **väistämättä rikkoutuva** – ja jos se on mahdollinen, millaisissa geometrisissa olosuhteissa se toteutuu.

Jatketaanko tällä linjalla?
