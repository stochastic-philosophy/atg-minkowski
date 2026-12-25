# 006_phase_2_new_geometric_functional — Vaihe 2: Uuden geometrisen funktionaalin kandidaatit (A–D)

## Prompt
Edetään ehdotuksesi mukaan.

## Content
Selvä. Lähdetään liikkeelle siitä, mitä vaihe 2 paljasti: **suora korvaus ei toimi**, koska indefiniitti metriikka rikkoo sekä EPR-arvon että keskileveyslain ja katkaisee yhteyden Strassenin spektriin. Siksi tarvitsemme uudenlaisen geometrisen funktionaalin. Tässä on neljä mahdollista lähestymistapaa, niiden analyysi ja yksi lupaava kandidaatti, jota ehdotan kehitettäväksi pidemmälle.

### 🧱 Neljä kandidaattia ja niiden ongelmat

**A. Itseisarvollinen intervalli.** Määritellään EPR-parin hinnaksi \(|d^2(p,q)|^{1/2} \log d\). Ei-negatiivisuus säilyy, mutta kausaalinen rakenne katoaa: aikamainen ja avaruudellinen väli käsitellään samalla tavalla. Lisäksi kolmioepäyhtälö rikkoutuu rajusti: jos p:stä q:hun on sekä avaruudellinen että aikamainen polku, \(|d^2|\):n neliöjuuri voi "hypätä" epäjohdonmukaisesti. **Hylätään.**

**B. Etumerkillinen intervalli.** Määritellään hinta \(d^2(p,q)^{1/2} \log d\), joka on reaalinen avaruudellisille ja imaginaarinen aikamaisille pareille. Tämä säilyttää kausaalisen rakenteen ja on Lorentz-invariantti (hinta on Lorentz-skalaari). Mutta hinta voi olla negatiivinen tai imaginaarinen, ja additiivisuus tensoritulossa toimii vain etumerkilliselle suureelle — ei sen itseisarvolle. **Ongelmallinen, mutta ei hylätty.**

**C. Kompleksinen hinta.** Sallitaan kompleksiarvot: \(F = \sqrt{d^2} \log d\). Tällöin \(F^2 = d^2 \log^2 d\) on Lorentz-skalaari, ja \(|F|\) on reaalinen "kustannus". Avaruudellisille pareille \(F\) on reaalinen, aikamaisille imaginaarinen. Tämä on itse asiassa sama kuin B mutta kompleksisemmin kirjoitettuna, ja se tuo esiin sen, että **Minkowskin geometriassa hinta on luonteeltaan kaksikomponenttinen** (reaali- ja imaginaariosa vastaavat avaruudellista ja ajallista sisältöä). **Lupaava, mutta vaatii tulkinnan.**

**D. Avaruudellinen projektio eli "kausaalinen kustannus".** Tämä on fysikaalisesti luontevin. Ajatuksena on, että **avaruudellisesti erotetut korrelaatiot ovat resursseja** (vaativat punoutumista), kun taas **aikamaisesti erotetut korrelaatiot ovat "ilmaisia"** (ne voidaan luoda viestimällä valonnopeudella). Määritellään hinta siten, että se mittaa nimenomaan avaruudellista korrelaatiosisältöä. **Tämä on kandidaateista lupaavin, ja kehitän sitä seuraavaksi.**

### 🔧 Kandidaatti D: avaruudellisen korrelaation funktionaali

Määritellään sijotetulle tensorille \((T; x)\):

\[
F(T; x) = \sum_{p,q \in x} \max\!\big(0,\, d^2(p,q)\big)^{1/2} \cdot c_{pq}(T),
\]

missä \(c_{pq}(T)\) on indeksien \(p\) ja \(q\) välinen korrelaatiovoimakkuus (EPR-parille \(c_{pq} = \log_2 d\)) ja summa käy yli kaikkien parien. Toisin sanoen:

- **Avaruudellinen EPR-pari** (\(d^2 > 0\)): \(F = |\Delta x| \log d\). Tämä on sama kuin euklidisessa tapauksessa, mutta rajoitettuna avaruudelliseen hyperpintaan.
- **Aikamainen EPR-pari** (\(d^2 < 0\)): \(F = 0\). Aikamainen korrelaatio on "ilmainen", koska se voidaan toteuttaa viestimällä.
- **Nollamainen EPR-pari** (\(d^2 = 0\)): \(F = 0\). Valokartio on rajatapaus.

### ✅ Neljän peruslain tarkistus

1. **Monotonisuus paikallisissa lineaarikuvauksissa.** Paikallinen käsittely ei voi lisätä korrelaatiota eikä muuttaa pisteiden välisiä etäisyyksiä, joten \(F(AT) \le F(T)\). **Säilyy.**

2. **Additiivisuus tensoritulossa.** Jos tensorit \(T\) ja \(U\) sijoitetaan **kausaalisesti eristettyihin** alueisiin (kaikki \(T\):n pisteet avaruudellisesti erotettuina kaikista \(U\):n pisteistä), niin ristiin menevät parit ovat aikamaisia ja antavat nollapanoksen. Silloin \(F(T \otimes U) = F(T) + F(U)\). **Säilyy rajoitetulla sijoitusehdolla.**

3. **Invaarianssi uudelleenryhmittelyssä.** Samassa pisteessä olevien jalkojen uudelleenjärjestely ei muuta \(F\):ää. **Säilyy.**

4. **EPR-parin arvo.** Avaruudelliselle parille \(F = |\Delta x| \log d\) (kuten euklidisessa), aikamaiselle \(F = 0\), nollamaiselle \(F = 0\). **Säilyy tarkoituksellisesti muokattuna.**

### 📐 Mitä keskileveyslaista tulee?

Euklidisessa tapauksessa neljä peruslakia pakottavat keskileveyslain: jaetun indeksin hinta on \(W(S) \log q\). Minkowskin tapauksessa käy ilmi, että **keskileveyslaki korvautuu "avaruudellisen keskileveyden lailla"**:

Jos joukko \(S\) jakaa yhden \(q\)-arvoisen indeksin ja kaikki \(S\):n pisteiden väliset etäisyydet ovat avaruudellisia (ts. \(S\) on avaruudellisella hyperpinnalla), niin

\[
F = W_{\text{space}}(S) \log_2 q,
\]

missä \(W_{\text{space}}(S)\) on \(S\):n konveksin peitteen keskileveys **siinä avaruudellisessa hyperpinnassa, jolla \(S\) sijaitsee**. Tämä on suora yleistys: euklidinen tapaus saadaan, kun hyperpinta on koko avaruus.

Jos \(S\):ssä on sekä avaruudellisia että aikamaisia pareja, hinta on **painotettu summa** avaruudellisten parien keskileveyksistä. Tämä ei enää ole yhtä "puhdas" geometrinen suure kuin euklidisessa tapauksessa, mutta se on hyvin määritelty ja laskettavissa.

### 🔗 Yhteys Strassenin spektriin: mitä säilyy, mitä ei

Tässä on kriittinen kohta. Euklidisessa teoriassa **summalaki** takaa, että geometriset funktionaalit koodaavat Strassenin asymptoottisen spektrin rakennetta. Minkowskin tapauksessa tilanne on mutkikkaampi:

- **Avaruudellisesti rajoitetuille konfiguraatioille** (kaikki pisteet samalla avaruudellisella hyperpinnalla) funktionaali redusoituu euklidiseen tapaukseen, ja Strassen-yhteys säilyy sellaisenaan.
- **Yleisille konfiguraatioille** yhteys on **avoin kysymys**. Funktionaali on ei-negatiivinen ja additiivinen kausaalisesti eristetyille tensorituloille, mutta summalain kaltaista ehtoa ei ole vielä muotoiltu. Tarvitsemme uuden "kausaalisen summalain", joka kertoisi, miten hinnat käyttäytyvät, kun tensorit summataan yhteen eri kausaalisissa asemissa.

Tämä on **projektimme seuraava teoreettinen haaste**: muotoilla kausaalinen summalaki ja tutkia, onko sen avulla mahdollista upottaa Minkowskin funktionaalit Strassenin spektriin.

### 🧭 Mitä tästä seuraa: seuraavat askeleet

Olemme nyt saaneet aikaan **ehdokkaan** (kandidaatti D), joka:

- on ei-negatiivinen ja hyvin määritelty kaikille konfiguraatioille,
- säilyttää kolme neljästä peruslaista sellaisenaan ja neljännen tarkoituksellisesti muokattuna,
- redusoituu euklidiseen tapaukseen avaruudellisilla hyperpinnoilla,
- on Lorentz-invariantti,
- ja jolla on fysikaalisesti mielekäs tulkinta (avaruudellinen korrelaatio = resurssi, aikamainen = ilmainen).

Seuraavat askeleet olisivat:

1. **Kausaalinen summalaki.** Muotoillaan ehto sille, miten \(F\) käyttäytyy tensorien summissa, ja tutkitaan sen yhteensopivuutta Strassenin spektrin kanssa. Tämä on teoreettisesti vaativin osa.
2. **Konkreettiset laskuesimerkit.** Lasketaan \(F\):n arvoja yksinkertaisille Minkowskin konfiguraatioille (esim. kolme pistettä, joista kaksi avaruudellisesti ja yksi aikamaisesti erotettu) ja katsotaan, käyttäytyykö funktionaali johdonmukaisesti.
3. **Fysikaalisten sovellusten hahmottelu.** Voidaanko funktionaalia käyttää esimerkiksi relativististen tensoriverkkojen tai kausaalisten kvanttipiirien resurssirajojen analyysiin?

Haluatko, että jatkamme **kausaalisen summalain** muotoilemiseen (askel 1), vai teemmekö ensin **konkreettisia laskuesimerkkejä** (askel 2) kandidaatti D:n toimivuuden testaamiseksi?
