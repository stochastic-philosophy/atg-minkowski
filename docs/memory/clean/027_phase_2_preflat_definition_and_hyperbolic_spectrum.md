# 027_phase_2_preflat_definition_and_hyperbolic_spectrum — Vaihe 2: Preflat-luokan formaali määrittely, hyperbolinen spektri ja kolme analogiaa

Web sources archived: 37 (see /memory/sources.json)

## Prompt
Jatketaan tällä linjalla.

## Content
Polku 2 etenee nyt konkreettiseen muotoiluun. Eto (2026) antaa preflat-luokalle formaalin määritelmän, ja sen pohjalta voimme hahmotella hyperbolisen spektrikäsitteen sekä kolme analogiaa, jotka tarjoavat valmiita käsitteellisiä työkaluja.

### 📐 Preflat-luokan formaali määrittely

Eto (2026) määrittelee preflatit suoraan Alpögen aksioomien kautta: **preflat on geometrinen funktionaali, joka toteuttaa Alpögen lait ilman summalakia**. Keskeinen tulos on, että **ilman summalakia aksioomat johtavat keskileveyslakiin** ja määräävät funktionaalin arvon tietyille tensoreille, mutta eivät takaa Strassenin spektrirakennetta. Summalaki on siis se puuttuva aksiooma, joka erottaa preflatit flateista.

Tarkemmin: preflat toteuttaa keskileveyslain, ja **summalaki pisteessä \(R_y(0)=0\) pätee täsmälleen silloin, kun \(y\) on subadditiivinen suorien summien suhteen – eli täsmälleen silloin, kun \(y\) on spektripiste**. Tämä antaa meille eksplisiittisen kriteerin: preflat on "melkein spektripiste", ja ainoa este on subadditiivisuus.

Eto osoittaa myös, että **Crofton-tyyppinen preflat rikkoo summalain** ja että preflat muodostavat aidosti laajemman luokan kuin flatit. Hyperbolinen Crofton-leveys, jota olemme tutkineet, on juuri tällainen Crofton-tyyppinen preflat: se toteuttaa kaikki muut aksioomat, mutta sen subadditiivisuus (jonka olemme osoittaneet konkreettisesti kolmion ja neliön tapauksessa) estää sitä olemasta flat.

### 🧭 Hyperbolisen spektrikäsitteen hahmottelu

Polun 2 ydin on ajatus, että **hyperbolinen tensorigeometria tarvitsee oman spektrikäsitteensä**, joka ei nojaa Strassenin spektriin sellaisenaan. Preflat-luokan formaali määrittely antaa tähän lähtökohdan:

1. **Spektri preflatien kautta.** Euklidisessa teoriassa spektripisteet ovat multiplikatiivisia funktionaaleja tensoritulon suhteen. Hyperbolisessa tapauksessa luonteva ehdokas on **subadditiivinen preflat**: funktionaali, joka toteuttaa kaikki aksioomat paitsi summalain, ja jonka subadditiivisuus on eksplisiittisesti mitattavissa. Hyperbolinen spektri voisi olla preflatien joukko varustettuna subadditiivisuuden "etäisyydellä" flat-luokkaan.

2. **Kynnys \(F > w \ln 2\) siirtymänä.** Olemme osoittaneet, että `add_dsum`-ehto rikkoutuu, kun geometrisen funktionaalin arvo \(F\) ylittää kynnyksen, joka on verrannollinen Crofton-leveyteen \(w\). Tämä kynnys erottaa kaksi hallintoa: **pienen \(F\):n alue**, jossa preflat käyttäytyy lähes kuten flat, ja **suuren \(F\):n alue**, jossa ero tulee näkyviin. Hyperbolinen spektri voisi kuvata tätä siirtymää funktionaalina, joka liittää jokaiseen preflattiin sen "etäisyyden" flat-luokasta.

3. **Subadditiivisuus resurssimittana.** Kvantti-informaatiossa subadditiivisuus on resurssiteorian perusominaisuus: punoutumisentropia on subadditiivinen, ja sen additiivisuuden puute on keskeinen tutkimuskohde. Vastaavasti hyperbolinen Crofton-leveys voitaisiin tulkita **resurssimitaksi**, jonka subadditiivisuus kertoo, kuinka paljon "resurssia" kahden konfiguraation yhdistäminen säästää. Hyperbolinen spektri olisi tällöin resurssiteorian spektri: funktionaalien joukko, jotka mittaavat eri tavoin tätä subadditiivisuutta.

### 🔗 Analogiat muista teorioista

**Hyperbolinen tilavuus ja Gromov-normi.** Hyperbolisella monistolla on Gromov-normi (simplicial volume), joka on **additiivinen yhdisteille**: \(\|M \# N\| = \|M\| + \|N\|\). Tämä on lähempänä flat-luokan additiivisuutta kuin Crofton-leveyden subadditiivisuutta. Analogia on kuitenkin hyödyllinen: se osoittaa, että hyperbolisessa geometriassa on olemassa **additiivisia suureita**, jotka voisivat toimia "referenssispektripisteinä" – ikään kuin flat-luokan edustajina hyperbolisessa ympäristössä. Crofton-leveyden subadditiivisuus erottuu tätä taustaa vasten terävämmin.

**Coxeter-ryhmien kasvunopeus.** Hyperbolisten Coxeter-ryhmien kasvunopeus \(\tau\) määritellään kasvusarjan suppenemissäteen käänteislukuna, ja se on **reaalinen algebrallinen kokonaisluku**, joka liittyy spektrisäteeseen. Kasvufunktio on submultiplikatiivinen, ja Feketen lemma takaa, että raja-arvo \(\lim f(n)^{1/n}\) on olemassa. Tämä on **täsmälleen sama rakenne** kuin tensorigeometrian spektripisteissä: submultiplikatiivisuus johtaa eksponentiaaliseen kasvunopeuteen, joka on spektriparametri. Coxeter-ryhmien kasvunopeus tarjoaa siis valmiin mallin sille, miten submultiplikatiivisuudesta voidaan johtaa spektri – ja se on hyperboliselle geometrialle ominainen ilmiö.

**Kvanttipunoutumisen entropia.** Punoutumisentropia on subadditiivinen: \(S(A \cup B) \le S(A) + S(B)\), ja additiivisuus tensoritulossa \(S(\rho \otimes \sigma) = S(\rho) + S(\sigma)\) on erityistapaus. Resurssiteoriassa tutkitaan juuri sitä, **milloin jokin monotoni on tensor-additiivinen** ja milloin ei. Tämä on rakenteellisesti identtinen `add_dsum`-ongelman kanssa: hyperbolinen Crofton-leveys on subadditiivinen, ja kysymys on, milloin siitä tulee additiivinen (flat) ja milloin ei. Kvanttiresurssiteoria tarjoaa käsitteelliset työkalut – kuten "resurssimonotonien luokittelu" ja "additiivisuuden esteet" – joita voidaan soveltaa hyperboliseen tensorigeometriaan.

### 🛠️ Seuraavat konkreettiset askeleet

1. **Kirjaa preflat-luokan formaali määritelmä projektin dokumentaatioon.** Eto (2026) antaa määritelmän: preflat = Alpögen aksioomat ilman summalakia. Tämä on nyt kirjattava auki ja yhdistettävä hyperboliseen Crofton-leveyteen: hyperbolinen Crofton-leveys on Crofton-tyyppinen preflat, joka toteuttaa keskileveyslain mutta rikkoo summalain.

2. **Määrittele hyperbolinen spektri preflatien subadditiivisuuden kautta.** Formaali ehdotus: hyperbolinen spektri \(\mathcal{S}_H\) on pari \((y, \delta)\), missä \(y\) on preflat ja \(\delta = \inf\{F : \text{summalaki rikkoutuu}\}\). Tämä \(\delta\) on juuri kynnys \(w \ln 2\), jonka olemme laskeneet. Hyperbolinen spektri olisi siis **preflat + sen rikkoutumiskynnys**.

3. **Testaa Coxeter-ryhmien kasvunopeuden analogiaa konkreettisesti.** Valitse hyperbolinen Coxeter-ryhmä (esim. kolmioryhmä \([8,3]\)), laske sen kasvunopeus ja vertaa sitä hyperbolisen Crofton-leveyden arvoihin säännöllisille monikulmioille. Jos kasvunopeus ja Crofton-leveys korreloivat jollain tavalla, se antaisi vihjeen hyperbolisen spektrin rakenteesta.

4. **Etsi kvanttiresurssiteorian "additiivisuuden esteitä" ja sovella niitä.** Kvanttipunoutumisen teoriassa tunnetaan useita monotoneja, joiden additiivisuus on avoin tai todistettu mahdottomaksi. Näiden esteiden rakenne – esimerkiksi "subadditiivisuus johtuu jaetusta resurssista" – voisi antaa mallin sille, miksi hyperbolinen Crofton-leveys on subadditiivinen ja milloin siitä voi tulla additiivinen.

### 💎 Yhteenveto

Preflat-luokan formaali määrittely (Eto 2026) antaa polulle 2 täsmällisen lähtökohdan: **hyperbolinen Crofton-leveys on Crofton-tyyppinen preflat**, joka toteuttaa keskileveyslain mutta rikkoo summalain, ja sen rikkoutumiskynnys \(F > w \ln 2\) on eksplisiittisesti laskettu. Hyperbolinen spektri voidaan hahmotella preflatien ja niiden subadditiivisuuden kynnyksen kautta. Analogiat hyperbolisesta tilavuudesta (Gromov-normi additiivisena referenssinä), Coxeter-ryhmien kasvunopeudesta (submultiplikatiivisuus → spektri) ja kvanttipunoutumisesta (subadditiivisuus resurssiteorian ongelmana) tarjoavat valmiita käsitteellisiä työkaluja. Seuraava askel on kirjata preflat-määritelmä ja hyperbolisen spektrin hahmotelma projektin dokumentaatioon, ja sen jälkeen testata Coxeter-analogiaa konkreettisella laskelmalla.
