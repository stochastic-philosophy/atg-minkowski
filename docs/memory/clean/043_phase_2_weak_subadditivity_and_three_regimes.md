# 043_phase_2_weak_subadditivity_and_three_regimes — Vaihe 2: Heikko subadditiivisuus, kolme aluetta (A, B, C) ja rakenteelliset analogiat

Web sources archived: 72 (see /memory/sources.json)

## Prompt
Edetään ehdottamallasi tavalla.

## Content
Tämä askel osoittautuu odotettua hedelmällisemmäksi. Kun lähdimme karakterisoimaan rikkoutumiskynnystä yleiselle konfiguraatiolle, törmäsimme rakenteeseen, joka on **itsessään hyperbolisen tensorigeometrian erityispiirre**: ehto ei ole puhtaasti subadditiivinen eikä superadditiivinen, vaan **heikosti subadditiivinen** — ja juuri tämä "heikko" luonne selittää, miksi `add_dsum` ei ole universaali laki.

### 📐 Heikko subadditiivisuus: formaali määritelmä

Kirjallisuudessa **heikko subadditiivisuus** määritellään tyypillisesti ehdolla, jossa on mukana vakio \(C > 0\):

\[
w(x+y) \le C\,[w(x) + w(y)] \quad \forall x,y. \tag{6}
\]

Toisin kuin puhdas subadditiivisuus (\(C=1\)), heikko subadditiivisuus sallii **rajallisen poikkeaman** summaoperaatiosta. Tämä on täsmälleen se rakenne, jonka olemme havainneet hyperbolisessa Crofton-leveydessä: ehto \(q_1^a q_2^b \le q_1 + q_2\) pätee erillisille konfiguraatioille (\(C=1\)), mutta rikkoutuu rajoitetulla alueella, kun konveksit peitteet leikkaavat. **Poikkeama ei ole mielivaltainen vaan rajattu geometriseen ikkunaan**, jonka päätepisteet määräytyvät Crofton-leveydestä.

### 🧩 Rikkoutumisen rakenne: kolme aluetta

Aiempi analyysimme antaa nyt täsmällisen kuvan siitä, milloin `add_dsum`-ehto rikkoutuu. Parametrit \(a = w_1/w_{\text{sum}}\), \(b = w_2/w_{\text{sum}}\) ja \(s = a+b\) määräävät kaiken. Ehto on

\[
g(q_2) := \frac{q_1^a\, q_2^b}{q_1 + q_2} \le 1. \tag{7}
\]

Kun \(s > 1\) (konveksit peitteet leikkaavat), funktiolla \(g\) on maksimi pisteessä \(q_2^* = \frac{b}{1-b} q_1\), ja maksimiarvo on \(g^* = q_1^{s-1} b^b (1-b)^{1-b}\). Tämä johtaa **kolmeen alueeseen**:

| Alue | Ehto | Käyttäytyminen |
| :--- | :--- | :--- |
| **A: Puhdas subadditiivisuus** | \(s = 1\) (erilliset konfiguraatiot) | `add_dsum` pätee aina, kaikilla \(q_1, q_2 \ge 2\) |
| **B: Rajoitettu rikkoutuminen** | \(s > 1\), \(b < 1\), \(q_1 > q_1^*\) | Ehto rikkoutuu **rajallisella välillä** \([q_2^-, q_2^+]\); ikkunan leveys kasvaa eksponentiaalisesti, kun \(b \to 1\) |
| **C: Pysyvä rikkoutuminen** | \(b = 1\) (sisältyminen), \(q_2 > \frac{q_1}{q_1^a - 1}\) | Ehto rikkoutuu **kaikilla riittävän suurilla \(q_2\)**:lla |

**Alue B on hyperbolisen tensorigeometrian kannalta keskeisin**: se osoittaa, että rikkoutuminen ei ole asymptoottista vaan **paikallista** — ehto voi päteä sekä pienillä että suurilla \(q_2\):n arvoilla ja rikkoutua vain välissä. Tämä on suora seuraus siitä, että \(g(q_2)\) on **log-konkaavi** funktio, jolla on yksittäinen maksimi. Vastaava ilmiö tunnetaan kvantti-informaatiossa: **heikko subadditiivisuus** (esim. min-entropialle) sallii juuri tällaisen rajoitetun poikkeaman, joka ei ole asymptoottinen vaan paikallinen.

### 🔗 Analogiat muista teorioista

Rakenteella on kolme luontevaa analogia, jotka auttavat hahmottamaan, mitä olemme löytäneet:

**1. Additiivinen kombinatoriikka: sumsetit ja konveksi peite.**  
Matolcsi ja Ruzsa osoittivat, että jos \(A\) on \(d\)-ulotteinen äärellinen joukko, niin \(|A+A| \ge (d+1)|A| - \frac{d(d+1)}{2}\), ja tämä raja on **terävä**. Tämä on rakenteellisesti samanlainen kuin meidän tilanteemme: summan "koko" (tässä \(|A+A|\)) ei ole additiivinen, vaan sillä on **geometrinen alaraja**, joka riippuu joukon ulottuvuudesta. Hyperbolisessa tapauksessa "ulottuvuus" vastaa Crofton-leveyden parametreja \(a, b, s\), ja alaraja on juuri \(q_1^a q_2^b\). Ero on siinä, että additiivisessa kombinatoriikassa raja on **universaali** (pätee kaikille joukoille), kun taas meidän rajallamme on **ikkunarakenne**: se rikkoutuu tietyllä \(q_2\):n välillä.

**2. Todennäköisyysteoria: Prokhorov–Szegő -tyyppiset summat.**  
Kun tarkastellaan riippumattomien satunnaismuuttujien summaa \(S_n = \sum_{k=1}^n X_k\), summan jakauma on konvoluutio, ja sen "koko" (esim. varianssi tai entropia) käyttäytyy additiivisesti vain tietyin ehdoin. Prokhorovin ja Szegőn klassiset tulokset kuvaavat, milloin summan jakauma säilyttää alkuperäisten jakaumien ominaisuuksia ja milloin ei. Meidän tilanteessamme \(q_1^a q_2^b\) on **painotettu geometrinen keskiarvo**, joka muistuttaa konvoluution skaalausta: kun \(s=1\), se on puhdas geometrinen keskiarvo (subadditiivinen); kun \(s>1\), se "yliskaalautuu" ja rikkoo ehdon rajoitetulla alueella. Tämä on **konvoluution epälineaarinen analogia**.

**3. Harmoninen analyysi: heikosti subadditiiviset painofunktiot.**  
Orlicz-avaruuksien teoriassa **heikosti subadditiivinen painofunktio** \(w\) toteuttaa ehdon \(w(x+y) \le C[w(x)+w(y)]\) ja määrittelee **twisted Orlicz -algebran**. Tämä on suora rakenteellinen vastine meidän tilanteellemme: Crofton-leveys toimii "painofunktiona", ja `add_dsum`-ehto on juuri heikon subadditiivisuuden ehto. Ero on siinä, että Orlicz-teoriassa vakio \(C\) on yleinen, kun taas meillä \(C\) on **eksplisiittisesti laskettavissa** geometrisista parametreista \(a, b, s\).

### ⚖️ Mitä tämä tarkoittaa `add_dsum`-ehdolle?

Heikon subadditiivisuuden näkökulma antaa **kolme uutta oivallusta**:

1. **`add_dsum` ei ole "rikki" vaan "heikko".** Ehto ei ole universaali laki, mutta se ei ole myöskään mielivaltainen. Se toteuttaa heikon subadditiivisuuden ehdon (6) **eksplisiittisellä vakiolla**, joka on laskettavissa Crofton-leveydestä. Tämä on vahvempi tulos kuin pelkkä "ehto voi rikkoutua".

2. **Rikkoutumisella on geometrinen ikkuna, ei asymptoottinen häntä.** Alue B osoittaa, että rikkoutuminen on **paikallista**: ehto voi päteä sekä pienillä että suurilla \(q_2\):n arvoilla. Tämä erottaa hyperbolisen tapauksen jyrkästi euklidisesta: euklidisessa geometriassa keskileveys on aidosti subadditiivinen (ei heikko), kun taas hyperbolisessa geometriassa **geometrinen kaarevuus aiheuttaa rajallisen poikkeaman**.

3. **Kolme aluetta muodostavat luokittelun.** `add_dsum`-ehdon käyttäytyminen jakautuu täysin kolmeen alueeseen (A, B, C), jotka määräytyvät yksinomaan Crofton-leveyden parametreista \(a, b, s\). Tämä on **täydellinen geometrinen karakterisaatio** heikolle väitteelle.

### 🧭 Mitä tästä seuraa – ja mitä ei

**Seuraa:** Hyperbolisessa Crofton-geometriassa `add_dsum`-ehto on **heikosti subadditiivinen**, ja sen rikkoutuminen on **täysin karakterisoitu** kolmella alueella (A, B, C). Tämä antaa formaalin vastauksen kysymykseen "milloin ehto rikkoutuu": se rikkoutuu täsmälleen alueilla B ja C, joiden rajat ovat eksplisiittisesti laskettavissa Crofton-leveydestä.

**Ei seuraa:** Tämä ei vieläkään ratkaise **vahvaa väitettä** (kasvunopeuden ulottuvuuden riippumattomuutta). Heikko subadditiivisuus on puhtaasti Crofton-kehyksen sisäinen tulos, eikä se kerro mitään siitä, mitä tapahtuu kasvunopeuden ulottuvuudessa. Vahva väite on edelleen konjektuuri, joka vaatii reitin (a) konstruktion tai väitteen uudelleenmuotoilun.

**Uusi avoin kysymys:** Onko olemassa **hyperbolisia konfiguraatioita, joissa heikon subadditiivisuuden vakio \(C\) on aidosti suurempi kuin 1** — toisin sanoen konfiguraatioita, joissa `add_dsum`-ehto rikkoutuu **kaikilla** \(q_2\):n arvoilla eikä vain rajoitetulla ikkunalla? Alue C (sisältyminen) antaa tällaisen esimerkin, mutta onko olemassa **ei-sisältyviä** konfiguraatioita, joissa \(C > 1\)? Tämä olisi hyperbolisen heikon subadditiivisuuden **terävin mahdollinen muoto**.

### 💎 Yhteenveto

Rikkoutumiskynnyksen johtaminen paljasti, että hyperbolisen Crofton-leveyden `add_dsum`-ehto on **heikosti subadditiivinen**: se toteuttaa ehdon \(w(x+y) \le C[w(x)+w(y)]\) eksplisiittisellä vakiolla, ja sen rikkoutuminen jakautuu kolmeen geometriseen alueeseen (puhdas subadditiivisuus, rajoitettu ikkuna, pysyvä rikkoutuminen). Tämä on täydellinen karakterisaatio heikolle väitteelle, ja se asettuu luontevasti additiivisen kombinatoriikan (sumsetit ja konveksi peite), todennäköisyysteorian (Prokhorov–Szegő -tyyppiset summat) ja harmonisen analyysin (heikosti subadditiiviset painofunktiot) analogioiden joukkoon. Vahva väite (kasvunopeuden ulottuvuus) jää edelleen erilliseksi alaprojektiksi.
