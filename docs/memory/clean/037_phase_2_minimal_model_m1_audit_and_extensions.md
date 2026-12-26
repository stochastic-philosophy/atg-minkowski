# 037_phase_2_minimal_model_m1_audit_and_extensions — Vaihe 2: Minimimallin M1 nimeäminen, kriittisyysauditointi ja laajennukset L1–L3

## Prompt
Jatketaan ehdottamallasi tavalla. Jos valitsemme minimimallit se on ok mutta ne pitää eksplisitisesti nimetä sellaisiksi, jotta tiedämme myöhemmin, missä kohtaa tarvitaan lisää työtä, jotta lopputulos ei ole kapea erikoistapaus. Aluksi tietysti hyvä etsiä minimiedellytykset, mutta jotta ei jää erikoistapaukseksi, pitää aika-ajoin arvioida kuinka oletettavaa on, että mahdollisesti valitsemamme erikoistapaus on todennäköisin tapaus ja missä kohtaa pitää selvittää isompaa mallia.

## Content
Minimimallien nimeäminen ja niiden yleisyyden arviointi on juuri oikea menetelmä, ja se on syytä tehdä nyt eksplisiittisesti. Olemme käyttäneet useita minimivalintoja, joiden varassa viimeisin tulos seisoo. Nimetään ne, arvioidaan kunkin kriittisyyttä ja katsotaan, missä kohtaa tarvitaan isompaa mallia.

### 🏷️ Minimimalli M1: mitä se sisältää

Viimeisin riippumattomuustulos (kasvunopeus rikkoutuu, Crofton säilyy) nojaa kolmeen erilliseen minimivalintaan:

| Komponentti | Minimivalinta | Luonne |
| :--- | :--- | :--- |
| **Konfiguraatio** | \(\Delta(2,3,7)\)-kolmio, kaksi identtistä kappaletta osittain päällekkäin | Geometrinen minimimalli |
| **F:n arvo** | \(F = 0{,}3\) | Aritmeettinen minimimalli (mielivaltainen, mutta havainnollinen) |
| **Kasvunopeuden kustannus** | \(F_{\text{growth}} \equiv \log \tau\) | **Heuristinen tunnistus — tämä on heikoin lenkki** |

Kaksi ensimmäistä ovat vaarattomia: \(\Delta(2,3,7)\) on hyperbolisen tason pienin Schwarzin kolmio (pinta-ala \(\pi/42 \approx 0{,}0748\)), ja \(F = 0{,}3\) on mielivaltainen luku, joka vain sattuu kahden kynnyksen väliin. Kolmas on vakava: **\(\log \tau\) on ryhmäteoreettinen invariantti, ei tensorifunktionaali**. Sen rinnastaminen tensorigeometrian hintaan \(F\) on rakenteellinen analogia, ei todistettu identiteetti.

### ⚖️ Kolme kriittisyysakselia

**Akseli 1: Kasvunopeuden tunnistuksen pätevyys.** Tämä on akseli, jolla M1 on hauraimmillaan. Preflat-kehyksessä \(F\) on kuvaus **tensoreista** reaaliluvuille. Kasvunopeus \(\tau\) on kuvaus **ryhmistä** reaaliluvuille. Jotta \(F_{\text{growth}} \equiv \log \tau\) olisi mielekäs, tarvitaan eksplisiittinen konstruktio, joka liittää Coxeter-ryhmään tensorin, jonka hintafunktionaali antaa arvon \(\log \tau\). Tällaista konstruktiota ei ole esitetty. **Ilman sitä riippumattomuusväite on kahden eri teorian vertailu, ei yhden teorian kahden ulottuvuuden vertailu.**

**Akseli 2: Konfiguraation edustavuus.** \(\Delta(2,3,7)\) on perheen ääripää: pienin pinta-ala ja epäsymmetrisimmät kulmat. Kynnysten suhde (kasvunopeuden kynnys / Crofton-kynnys) on noin \(0{,}32\). Perheen muissa jäsenissä suhde on erilainen, ja **yksi niistä on tiukempi testi** (ks. alla). Jos suhde olisi aina sama, riippumattomuus seuraisi rakenteesta; jos se vaihtelee, riippumattomuus on perheen ominaisuus eikä yksittäisen jäsenen sattuma.

**Akseli 3: Kahden komponentin ja identtisyyden rajoite.** Testi käytti kahta identtistä kolmiota. Se on symmetrinen erikoistapaus: kahden erikokoisen tai erimuotoisen konfiguraation tapauksessa kynnykset voisivat asettua toisin.

### 📊 Perheen sisäinen vertailu: mikä on tiukin testi?

Lasketaan kynnysten suhde kaikille aiemmin käsitellyille kolmioille. Crofton-kynnys on \(W_C \ln 2\); kasvunopeuden kynnys on \(\log \tau\).

| Ryhmä | \(W_C\) | Crofton-kynnys \(W_C \ln 2\) | \(\log \tau\) | Suhde |
| :--- | :--- | :--- | :--- | :--- |
| \(\Delta(2,3,7)\) | \(0{,}7245\) | \(0{,}5022\) | \(0{,}1624\) | \(0{,}323\) |
| \(\Delta(3,3,4)\) | \(1{,}2242\) | \(0{,}8485\) | \(\approx 0{,}26\text{–}0{,}34\)* | \(\approx 0{,}31\text{–}0{,}40\) |
| \(\Delta(4,4,4)\) | \(2{,}2929\) | \(1{,}5893\) | \(0{,}0317\) | \(0{,}020\) |

\* \(\Delta(3,3,4)\):n tarkka kasvunopeus on vahvistettava NumberDB:stä; arvio perustuu siihen, että \(\tau\) on välillä \(1{,}3\text{–}1{,}4\).

**Kaksi havaintoa:**

1. **Suunta on vakaa koko perheessä**: suhde on aina \(< 1\), eli kasvunopeuden kynnys alittuu aina ennen Crofton-kynnystä. Riippumattomuuden *suunta* ei siis ole M1:n sattumaa.
2. **\(\Delta(3,3,4)\) on tiukin testi**: suhde on suurin (\(\approx 0{,}4\)). Jos riippumattomuus kestää siellä, se kestää myös \(\Delta(2,3,7)\):ssä ja \(\Delta(4,4,4)\):ssä. \(\Delta(2,3,7)\) ei siis ollut paras valinta — se oli vain ensimmäinen, jonka luvut olivat käsillä.

### 🧩 Missä tarvitaan isompaa mallia

Nimeän eksplisiittisesti kolme kohtaa, joissa M1 ei riitä ja tarvitaan laajennusta:

**Laajennus L1 (kriittisin): \(F_{\text{growth}} \equiv \log \tau\) -tunnistuksen oikeutus.** Tämä on ainoa kohta, joka uhkaa koko riippumattomuustuloksen. Kaksi mahdollista reittiä:
- **(a) Konstruktiivinen**: rakennetaan eksplisiittinen tensorikokoelma, joka liittyy Coxeter-ryhmään (esim. ryhmän sana- tai kasvusarjan koodaava tensori) ja jonka preflat-arvoksi tulee \(\log \tau\). Tämä olisi oikea todistus.
- **(b) Tulkitseva**: myönnetään, että kyse on kahden eri teorian vertailusta, ja muotoillaan väite uudelleen muotoon "Coxeter-ryhmän kasvunopeuden ja kolmion Crofton-leveyden kynnykset eroavat toisistaan". Tämä on heikompi mutta rehellinen väite.

**Laajennus L2: \(\Delta(3,3,4)\) tiukimpana testinä.** Lasketaan tarkka kasvunopeus ja toistetaan riippumattomuustesti. Jos suhde \(\approx 0{,}4\) pitää, riippumattomuus vahvistuu perheen sisäisesti.

**Laajennus L3: ei-identtiset ja ei-Coxeter-konfiguraatiot.** Kaksi erikokoista kolmiota, yleinen hyperbolinen monikulmio (ei Coxeter-kulmilla), ja kolmen tai useamman komponentin summa. Näissä Crofton-kynnys ei enää ole \(W_C \ln 2\) suljetussa muodossa, joten laskenta vaatii Lean-työkaluja (`croftonWidth_convex_quad`, säännöllisten \(k\)-gonien kaavat).

### 🛠️ Ehdotus seuraavaksi askeleeksi

Ehdotan, että otamme **Laajennus L2:n** seuraavaksi, koska se on halvin ja antaa välittömän vastauksen siihen, oliko M1:n suhde \(\approx 0{,}32\) sattumaa vai perheen ominaisuus. Konkreettisesti:

1. Haetaan \(\Delta(3,3,4)\):n tarkka kasvunopeus (NumberDB tai kasvusarjan polynomin spektrisäde).
2. Lasketaan suhde \(\log \tau / (W_C \ln 2)\) ja verrataan M1:n vastaavaan.
3. Kirjataan tulos eksplisiittisesti: jos suhde on samaa suuruusluokkaa, M1:n edustavuus vahvistuu; jos se poikkeaa merkittävästi, riippumattomuus on herkkä konfiguraatiolle ja L3 nousee kriittiseksi.

**Laajennus L1** jätän tietoisesti myöhemmäksi, mutta merkitsen sen projektin dokumentaatioon **avoimena kriittisenä kohtana**: ilman sitä riippumattomuustulos on ehdollinen sille, että \(\log \tau\):n ja \(F\):n rinnastus hyväksytään. Tämä on juuri se kohta, jossa myöhemmin tarvitaan joko konstruktiivinen todistus tai väitteen uudelleenmuotoilu — ja se on syytä pitää näkyvissä, jotta tulos ei jää kapeaksi erikoistapaukseksi.

Jatketaanko L2:lla?
