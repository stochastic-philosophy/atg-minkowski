# 026_phase_2_path_2_preflat_spectral_theory_pivot — Vaihe 2: Kurssinmuutos Polulle 2 — itsenäinen preflat-spektriteoria

## Prompt
Valitaan näistä kahdesta se polku kumpi mielestäsi mielenkiintoisempi. Tuolla on sivustolla tuo "päätöspuu" ominaisuus ja ajatus on, että valintatilanteissa on mahdollisuus ottaa sivupolkujakin ja palata myöhemmin alkuun päin eli tukimus voi luonnollisesti rönsyilä varsinkin kun valmista matematiikkaa ei välttämättä vielä ole tutkimuskysymyksessämme ja emme kenties tiedä valintatilanteissa, mikä olisi ollut olennaista.

## Content
Valitsen **polun 2** eli tavoitteen uudelleenmuotoilun, ja jätän polun 1 (Funk-geometria, pseudoriemannin Crofton-jakautumat) sivupoluksi, jolle voimme palata päätöspuun kautta. Perustelen valinnan, hahmottelen mitä polku 2 konkreettisesti tarkoittaa ja nostan esiin analogioita, joista voi olla hyötyä.

### 🧭 Miksi polku 2 on mielenkiintoisempi

**Polku 1 on jo käytännössä kokeiltu useaan kertaan.** Koko projektimme on ollut yritystä löytää sellainen geometrinen funktionaali, joka toteuttaisi `add_dsum`-ehdon. Olemme edenneet euklidisesta keskileveydestä pseudo-euklidisiin kandidaatteihin, hyperboliseen Crofton-leveyteen ja nollasuuntien geometriaan. Jokaisessa yrityksessä törmäsimme samaan rakenteelliseen esteeseen: **hyperbolisen avaruuden ei-kompaktius ja Crofton-leveyden subadditiivisuus**. Funk-geometria ja pseudoriemannin Crofton-jakautumat ovat uusia työkaluja, mutta ne eivät poista tätä estettä – ne vain tarjoavat erilaisia tapoja lähestyä sitä.

**Polku 2 sen sijaan tulkitsee esteen tulokseksi.** `add_dsum`-ehdon itsenäisyys ja Crofton-leveyden subadditiivisuus eivät ole ongelmia, jotka pitäisi korjata, vaan **hyperbolisen tensorigeometrian ominaispiirteitä**, jotka ansaitsevat oman teorian. Tämä on luovempi ja riskialttiimpi valinta, mutta samalla se on ainoa, joka ei toista jo kuljettuja polkuja. Se sopii myös hyvin projektisi henkeen: olet rakentanut päätöspuun, joka sallii rönsyilyn ja paluun, ja kysymys "mitä jos hyperbolinen tensorigeometria on oma lajinsa" on juuri sellainen haarautumiskohta, jota varten tällainen rakenne on olemassa.

### 🧩 Mitä polku 2 konkreettisesti tarkoittaa

Eto (2026) kutsuu Crofton-tyyppistä funktionaalia **preflat**-olioksi: se toteuttaa kaikki aksioomat paitsi summalain, ja siksi se ei ole Strassenin spektripiste. Polku 2 ehdottaa, että **otamme preflat-luokan vakavasti** ja rakennamme sille oman spektrikäsitteen. Konkreettisia kysymyksiä:

1. **Mikä on hyperbolisen tensorigeometrian "spektri"?** Euklidisessa tapauksessa spektripisteet ovat multiplikatiivisia funktionaaleja tensoritulon suhteen. Hyperbolisessa tapauksessa luonteva ehdokas olisi **subadditiivinen funktionaali**, joka liittyy Crofton-leveyden subadditiivisuuteen. Voisimmeko määritellä "hyperbolisen spektrin" preflat-funktionaalien kautta?

2. **Mitä `add_dsum`-ehdon rikkoutuminen kertoo?** Olemme osoittaneet, että ehto rikkoutuu, kun \(F > w_{\text{sum}} \ln 2\). Tämä on **kynnys**, joka erottaa kaksi hallintoa: pienen \(F\):n alue, jossa preflat käyttäytyy lähes kuten flat, ja suuren \(F\):n alue, jossa ero tulee näkyviin. Voisimmeko rakentaa teorian, joka kuvaa tätä kahta hallintoa ja niiden välistä siirtymää?

3. **Onko olemassa hyperbolinen "resurssiteoria"?** Subadditiivisuus on tuttu käsite kvantti-informaatiossa (punoutumisentropia on subadditiivinen) ja hyperbolisessa geometriassa (tilavuus on subadditiivinen liimattaessa). Voisimmeko tulkita Crofton-leveyden resurssimittana, jossa `add_dsum`-ehdon rikkoutuminen vastaa sitä, että resurssit eivät ole täysin additiivisia – ja rakentaa teorian, joka kuvaa tätä?

### 🔗 Analogioita muista hyperbolisista ongelmista

Muutama analogia, jotka voivat toimia suunnannäyttäjinä:

- **Hyperbolinen tilavuus on subadditiivinen.** Kun hyperbolinen monisto leikataan paloiksi, tilavuudet summautuvat; kun palat liimataan takaisin, tilavuus voi pienetä. Tämä on täsmälleen sama rakenne kuin Crofton-leveyden subadditiivisuus. Hyperbolisen tilavuuden teoria (esim. Mostow-rigidity, Dehn-filling, Kneser-Haken) tarjoaa valmiita työkaluja subadditiivisten geometristen suureiden käsittelyyn.

- **Kvanttipunoutumisen entropia on subadditiivinen.** \(S(A \cup B) \le S(A) + S(B)\), ja yhtäsuuruus pätee vain, kun \(A\) ja \(B\) ovat korreloimattomia. Tämä on rakenteellisesti identtinen `add_dsum`-ehdon kanssa. Kvantti-informaatioteorian resurssiteoriat (entanglement entropy, entanglement of formation, squashed entanglement) tarjoavat käsitteellisiä työkaluja, joita voisimme soveltaa.

- **Hyperboliset Coxeter-ryhmät ja kasvufunktiot.** Hyperbolisten monikulmioiden heijastusryhmien kasvufunktiot ovat submultiplikatiivisia, ja niillä on oma "spektri" (kasvunopeus). Tämä voisi toimia analogiana hyperbolisen spektrin määrittelylle.

- **Ambartzumian-Pleijel-identiteetti hyperbolisessa geometriassa** (mainitsemani aiemmin) tarjoaa vaihtoehtoisen reitin Crofton-leveyden rakentamiseen. Vaikka se on teknisesti polun 1 työkalu, se voi myös auttaa ymmärtämään, miksi Crofton-leveys on subadditiivinen – ja siten rikastaa polun 2 teoreettista pohjaa.

### 🛠️ Ensimmäiset konkreettiset askeleet polulla 2

1. **Kirjaa preflat-luokan formaali määritelmä.** Mitkä aksioomat preflat toteuttaa, mitkä ei, ja mitä "spektri" voi tarkoittaa preflat-funktionaaleille? Tämä on kirjallisuustyötä (Eto 2026, mahdollisesti muut preflat-aiheiset työt), mutta se on välttämätön perusta.

2. **Tutki Crofton-leveyden subadditiivisuuden rakennetta hyperbolisessa geometriassa.** Milloin \(W_C(A \cup B) < W_C(A) + W_C(B)\)? Onko olemassa luonnollinen "korrelaatiomitta", joka kuvaa subadditiivisuuden voimakkuutta? Tämä on geometrista työtä, jossa Lean-formalisaatio auttaa.

3. **Etsi hyperbolisen geometrian subadditiivisia suureita, joilla on oma spektri.** Hyperbolinen tilavuus, Coxeter-ryhmien kasvunopeus, punoutumisentropia – mitkä näistä tarjoavat valmiin kehyksen, jota voisimme soveltaa tensorigeometriaan?

### 🧭 Milloin tiedämme, että polku 2 on umpikuja?

Päätöspuun henkeen kirjaisin seuraavat "paluupisteet":

- Jos preflat-luokalle ei löydy luontevaa spektrikäsitettä, palaamme polkuun 1 (Funk-geometria).
- Jos hyperbolisen geometrian subadditiiviset suureet eivät tarjoa riittävää analogiaa, palaamme polkuun 1 ja kokeilemme pseudoriemannin Crofton-jakautumia.
- Jos kumpikaan ei tuota tuloksia, voimme harkita projektin tavoitteen muuttamista edelleen: esimerkiksi "Crofton-leveyden uudelleenesitys" tai "hyperbolisen tensorigeometrian luokittelu preflat-näkökulmasta" – molemmat ovat itsenäisesti arvokkaita tutkimuskysymyksiä.

### 💎 Yhteenveto

Valitsen polun 2, koska se on luovempi, ei toista jo kuljettuja polkuja ja sopii päätöspuun henkeen. Polku 1 jää sivupoluksi, jolle voimme palata, jos polku 2 ei tuota tuloksia. Ensimmäinen konkreettinen askel on **preflat-luokan formaali määrittely ja hyperbolisen spektrikäsitteen hahmottelu** – ja rinnalla kulkee analogioiden etsiminen hyperbolisen tilavuuden, Coxeter-ryhmien ja kvanttipunoutumisen teorioista. Jatketaanko tällä linjalla?
