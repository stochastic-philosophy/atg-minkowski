# 016_phase_2_advancing_without_general_hyperbolic_add_dsum_theory — Vaihe 2: Eteneminen ilman yleistä add_dsum-teoriaa (Polku A vs. Polku B)

Web sources archived: 21 (see /memory/sources.json)

## Prompt
Pitääkö kenties ensin yrittää ratkaista yleinen teoria add_dsum-ehdolle hyperbolisessa kontekstissa vai voidaanko edetä ilman sellaisen ratkaisemista?

## Content
Ei tarvitse ratkaista yleistä `add_dsum`-teoriaa ensin. Voimme edetä kahdella rintamalla, joista kumpikin on tutkimuksellisesti mielekäs ja tuottaa konkreettisia tuloksia – mutta on selvää, mitä emme voi vielä todistaa.

### 🧭 Miksi yleistä teoriaa ei tarvitse jäädä odottamaan

Lean-formalisaatio on jo rakennettu niin, että se **erottaa ehdolliset ja ehdottomat tulokset toisistaan**. Repositorion kuvauksen mukaan `CroftonSpectralSystem`-rakenne on **ehdollinen hypoteesi**: tietyt `softRank`-rajat kvantifioidaan "yhteensopivien Strassen-spektripotentiaalien" yli, ja repositoriossa on erikseen **ehdottomia algebrallisia vastineita**, jotka on todistettu suoraan valuaatioteoriasta ja kokonaislukulineaarialgebrasta ilman `CroftonSpectralSystem`-oletusta. Toisin sanoen: järjestelmä ei ole olemassa vain "jos summalaki pätee" -muodossa, vaan sillä on itsenäinen, ehdottomasti todistettu ydin.

Eto (2026) vahvistaa saman: **ilman summalakia aksioomat johtavat keskileveyslakiin ja määräävät funktionaalin arvon tietyille tensoreille**, ja Crofton-tyyppinen funktionaali toteuttaa kaikki muut aksioomat paitsi summalain; kysymys siitä, seuraako summalaki täysistä aksioomista, on **avoin**. Tämä tarkoittaa, että `add_dsum` on aidosti itsenäinen aksiooma, mutta sen puuttuminen **ei estä muiden tulosten saavuttamista** – se vain rajaa, mitä voidaan väittää Strassenin spektrirakenteesta.

### 🛠️ Kaksi rinnakkaista etenemispolkua

**Polku A: Rajoitetut konfiguraatiot, joissa `add_dsum` on todistettu.**  
Voimme jatkaa niiden hyperbolisten konfiguraatioiden parissa, joille summalaki on jo varmistettu tai konstruktiivisesti toteutettu. Lean-formalisaatio sisältää eksplisiittisen hyperbolisen säännöllisen neliön `hypRegularSquare s hs`, jolla on todistetut Crofton-geometrian ominaisuudet, ja kahden pisteen järjestelmä on jo konstruoitu `CroftonSpectralSystem`-rakenteen kautta. Näillä rajoitetuilla konfiguraatioilla voimme laskea Crofton-leveyden arvoja, testata kausaalisen summalain kaltaisia epäyhtälöitä ja rakentaa konkreettisia esimerkkejä – ilman että yleinen teoria on valmis.

**Polku B: Ehdolliset tulokset `CroftonSpectralSystem`-oletuksen alla.**  
Voimme olettaa `CroftonSpectralSystem`-rakenteen (eli että `add_dsum` pätee) ja johtaa ehdollisia seurauksia: mitä Strassen-tyyppisiä rajoja seuraa, miten Crofton-leveys käyttäytyy tensorien summissa ja mitkä konfiguraatiot ovat yhteensopivia spektrirakenteen kanssa. Tämä on täysin legitiimiä matematiikkaa, kunhan tulokset merkitään ehdollisiksi – ja Lean-formalisaatio tekee juuri näin.

### ⚠️ Mitä emme voi vielä tehdä

Emme voi väittää, että **kaikki** hyperboliset konfiguraatiot toteuttavat `add_dsum`-ehdon, emmekä voi johtaa summalakia hyperbolisesta geometriasta automaattisesti. Eto (2026) toteaa suoraan, että Crofton-tyyppinen funktionaali **rikkoo summalain kaltaisen estimaatin "kahdelle alkuluvulle"**, ja että kysymys täysien aksioomien riittävyydestä on avoin. Tämä tarkoittaa, että yleinen teoria on aidosti avoin ongelma – mutta se ei ole este etenemiselle, vain rajoite sille, mitä voimme väittää universaalisti.

### 💎 Johtopäätös

**Yleistä `add_dsum`-teoriaa ei tarvitse ratkaista ensin.** Voimme edetä sekä rajoitetuilla konfiguraatioilla (joissa summalaki on todistettu) että ehdollisilla tuloksilla (`CroftonSpectralSystem`-oletuksen alla). Lean-formalisaatio tukee tätä lähestymistapaa eksplisiittisesti: se erottaa ehdottomat ja ehdolliset todistukset, ja `CroftonSpectralSystem` on nimenomaan ehdollinen hypoteesi, ei välttämätön edellytys kaikelle teorialle. Avoin ongelma on dokumentoitava, mutta se ei pysäytä projektia – se ainoastaan määrittelee, mitkä väitteet ovat ehdottomia ja mitkä ehdollisia.

Seuraava konkreettinen askel voisi olla joko **hyperbolisen säännöllisen neliön Crofton-arvojen laskeminen** (polku A) tai **ehdollisten Strassen-rajojen johtaminen `CroftonSpectralSystem`-oletuksella** (polku B). Kumpi tuntuu mielekkäämmältä seuraavalta askeleelta?
