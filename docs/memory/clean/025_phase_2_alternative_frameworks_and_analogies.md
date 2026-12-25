# 025_phase_2_alternative_frameworks_and_analogies — Vaihe 2: Vaihtoehtoiset kehykset ja analogiat (Funk-geometria, pseudoriemannin Crofton, preflat-spektri)

Web sources archived: 42 (see /memory/sources.json)

## Prompt
Kokosin projektikansion Githubiin ja Github Pagesiin: https://stochastic-philosophy.github.io/atg-minkowski/index.html sieltä näkee mistä projekti alkoi, ja miten se on kehittynyt ja missä tällä hetkellä ollaan jos siitä on apua. Eli jatketaan projektia tai jos olemme umpikujassa kenties pitää pohtia pitääkö vaihtaa prohektiin tavoitteeksi esimerkiksi Croftonin uudelle esitystavalle tai swen tilanne kokonan uudenlaisen matematiikan keksimistä tässä ongelmassa. Varmaankaan valmista matematiikkaa ei ole, mutta siinä kohdassa kun ei ole, kiinnostaa pystytkö mielikuvittelemaan innovatiivisia ratkaisuja analogioita muuntyyppisten hyperbolisten ongemien parista tai eukleideen geometrian ja hyberbolisen geometrian alueelta.

## Content
Projektisi ei ole umpikujassa – se on saavuttanut pisteen, jossa yksi keskeinen aksiooma (`add_dsum`) on osoittautunut itsenäiseksi ja geometrisesti ehdolliseksi. Tämä ei ole epäonnistuminen, vaan **tutkimuksellinen tulos**, joka avaa useita uusia suuntia. Alla on innovatiivisia analogioita ja vaihtoehtoisia polkuja, joita voimme lähteä kehittämään joko nykyisen tavoitteen sisällä tai sitä tarvittaessa muokaten.

### 🧭 Tilannekuva: missä olemme

Projektin `CURRENT_STATE.md` vahvistaa, että olemme edenneet johdonmukaisesti: euklidinen ydin on kirjattu auki, suora pseudo-euklidinen korvaus on kumottu, ja kurssi on korjattu hyperboliseen Crofton-leveyteen. Kriittinen löydös on, että **`add_dsum`-ehto on itsenäinen aksiooma**, joka vaatii positiivisen Crofton-leveyden (`0 < croftonWidth`) eikä seuraa muista aksioomista. Eto (2026) vahvistaa, että Crofton-tyyppinen funktionaali on *preflat* muttei automaattisesti *flat*. Olemme myös osoittaneet konkreettisesti, että ehto voi rikkoutua, kun konveksit peitteet leikkaavat (esim. kolmio ja neliö lähes päällekkäin). Tämä on arvokas negatiivinen tulos, joka rajaa teorian mahdollisuuksia – mutta se ei sulje kaikkia ovia.

### 💡 Analogioita ja innovatiivisia suuntia

#### 1. Funk-geometria yleisenä kehyksenä

Tuore tulos (tammikuu 2026) osoittaa, että **Funk-geometria** tarjoaa yhtenäisen kehyksen, jossa euklidinen, Minkowskin, Hilbertin ja hyperbolinen geometria ovat rajatapauksia tai erikoistapauksia. Cauchy'n pinta-alakaavalle on johdettu Funk-geometrian analogia, ja Crofton-kaava yleistyy siihen. Tämä on erittäin lupaavaa: voisimme yrittää muotoilla tensorigeometrian hintafunktionaalin **Funk-geometrian kielellä**. Se saattaisi sallia sellaisen keskileveyden korvikkeen, joka toimii yhtenäisesti sekä euklidisessa että Minkowskin avaruudessa – ja mahdollisesti myös kaarevassa aika-avaruudessa. Tämä olisi luonteva "seuraava vaihe" hyperbolisen Crofton-leveyden jälkeen.

#### 2. Pseudoriemannin Crofton-kaavat ja jakautumat mitan sijasta

Bernig, Faifman ja Solanes (2022) kehittivät Crofton-kaavojen kehyksen, jossa **mitat korvataan jakautumilla** (distributions) ja jonka ytimessä on Aleskerin Radon-muunnos valuaatioille. He sovelsivat sitä kaikkiin isometria-invariantteihin valuaatioihin pseudosfääreillä, pseudo-euklidisissa ja pseudohyperbolisissa avaruuksissa, ja havaitsivat, että Crofton-kaavat ovat **muodollisesti riippumattomia signatuurista**. Tämä on suoraan relevanttia Minkowskin avaruudelle: voisimme tutkia, miten heidän jakautumateoriaansa voitaisiin soveltaa tensorigeometrian hintafunktionaaliin. Erityisesti "signatuurista riippumattomuus" antaa toivoa siitä, että Minkowskin tapaus ei ole täysin erillinen euklidisesta – se on yksi signatuuri muiden joukossa.

#### 3. Monotoniset Hadwiger-lauseet pallomaisilla ja hyperbolisilla joukoilla

Tuore tulos (syyskuu 2026) käsittelee **monotonisia Hadwiger-lauseita** pallomaisilla ja hyperbolisilla konvekseilla joukoilla. Monotonisuus on valuaatioiden ominaisuus, joka liittyy suoraan `add_dsum`-ehdon kaltaisiin subadditiivisuusvaatimuksiin. Voisimme tutkia, onko olemassa monotonisia valuaatioita, jotka toteuttavat hyperbolisen Crofton-leveyden ehdot tai jotka tarjoavat vaihtoehtoisen tavan määritellä "hinta" hyperbolisessa kontekstissa.

#### 4. Ambartzumian-Pleijel-identiteetti hyperbolisessa geometriassa

Hyperbolisen Ambartzumian-Pleijel-identiteetin on osoitettu johtavan hyperboliseen Crofton-kaavaan ja hyperboliseen isoperimetriseen epäyhtälöön. Tämä identiteetti tarjoaa **vaihtoehtoisen reitin Crofton-leveyden rakentamiseen** – sellaisen, joka ei nojaa suoraan geodeettisten viivojen leikkausmittoihin vaan identiteetin kautta johdettuun rakenteeseen. Voisimme tutkia, tuottaako tämä identiteetti erilaisen Crofton-leveyden, joka käyttäytyy paremmin `add_dsum`-ehdon suhteen.

#### 5. "Preflat"-teorian hyväksyminen ja vaihtoehtoiset spektrikäsitteet

Yksi radikaaleimmista mutta ehkä hedelmällisimmistä vaihtoehdoista on **hyväksyä, että hyperbolinen Crofton-leveys on luonteeltaan preflat**, ei flat. Tämä tarkoittaa, että se ei toteuta Strassenin spektrirakennetta sellaisenaan, mutta sillä voi olla oma, hyperboliselle geometrialle ominainen "spektri"-käsitteensä. Voisimme etsiä **hyperbolista spektriä**, joka perustuu esimerkiksi Crofton-leveyden subadditiivisuuteen tai kausaaliseen rakenteeseen, ja rakentaa teorian, joka ei vaadi `add_dsum`-ehtoa lainkaan. Tämä olisi projektin tavoitteen uudelleenmuotoilu: ei "Strassenin spektrin yleistys", vaan "hyperbolisen tensorigeometrian itsenäinen spektriteoria".

### 🧩 Johtopäätös: ei umpikuja, vaan haarautumiskohta

Olemme tilanteessa, jossa on kaksi selvää polkua:

- **Polku 1 (nykyisen tavoitteen sisällä):** Jatkamme `add_dsum`-ehdon geometristen ehtojen kartoittamista ja etsimme Funk-geometrian, pseudoriemannin Crofton-kaavojen tai Ambartzumian-Pleijel-identiteetin kautta uusia tapoja määritellä hinta, joka toteuttaisi ehdon laajemmin.
- **Polku 2 (tavoitteen uudelleenmuotoilu):** Hyväksymme, että hyperbolinen tensorigeometria on oma lajinsa, ja kehitämme sille itsenäisen spektri- ja hintateorian, joka ei nojaa Strassenin spektriin. Tämä voisi olla jopa hedelmällisempää, koska se vapauttaisi meidät euklidisen teorian rajoitteista.

Kumpikin polku on innovatiivinen ja perustuu olemassa olevaan matematiikkaan. Seuraava konkreettinen askel voisi olla **Funk-geometrian Crofton-kaavan syvempi tarkastelu** ja sen soveltaminen tensorigeometrian hintafunktionaaliin. Tämä tarjoaisi luontevan sillan euklidisen ja Minkowskin tapauksen välille ja saattaisi paljastaa, onko olemassa sellainen keskileveyden korvike, joka toimii molemmissa – ja joka mahdollisesti toteuttaa `add_dsum`-ehdon laajemmin kuin nykyinen hyperbolinen Crofton-leveys.
