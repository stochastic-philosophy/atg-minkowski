# 008_phase_2_minkowski_analog_of_mean_width — Vaihe 2: Minkowskin keskileveyden korvike (kandidaatit A–D)

## Prompt
Keskityteen seuraavaksi ensin ongelmaan 1.

## Content
Selvä. Keskitytään ongelmaan 1: **mikä on Minkowskin keskileveyden oikea korvike?** Tämä on koko rakennelman kulmakivi, ja rehellinen vastaus on, että kukaan ei tiedä — mutta voimme kartoittaa kandidaatit, niiden kompromissit ja ydinosittimen, joka selittää miksi ongelma on vaikea.

### 🎯 Mitä korvikkeelta vaaditaan

Euklidisen teorian keskileveys \(W(S)\) toteuttaa neljä ominaisuutta, jotka tekevät keskileveyslaista toimivan:

1. **Lorentz-invarianssi** (Minkowskin tapauksessa) tai kierto-invarianssi.
2. **Homogeenisuus**: \(W(\lambda S) = \lambda W(S)\).
3. **Valuaatio-ominaisuus**: \(W(K \cup L) + W(K \cap L) = W(K) + W(L)\) konvekseille joukoille. Tämä on se ehto, joka tekee keskileveyslaista additiivisen tensorien summien suhteen.
4. **Reduktio**: avaruudellisella hyperpinnalla \(W_M\) redusoituu euklidiseen keskileveyteen.

Euklidisessa tapauksessa Hadwigerin teoreema takaa, että nämä ehdot määräävät keskileveyden yksikäsitteisesti (skaalatekijää vaille). Minkowskissa Poincaré-ryhmä on ei-kompakti, joten yksikäsitteisyysargumentti ei enää toimi — ja juuri siksi kandidaatteja on useita.

### 🧪 Neljä kandidaattia

**Kandidaatti A: avaruudellinen halkaisija.** \(W_M(S) = \max\{\sqrt{d^2(p,q)} : d^2(p,q) > 0\}\). Lorentz-invariantti ja äärellinen, mutta liian karkea: kollineaariset ja ei-kollineaariset konfiguraatiot saavat saman arvon. **Hylätty.**

**Kandidaatti B: nollasuuntien geometrinen keskiarvo.** 1+1-ulotteisessa Minkowskissa on kaksi nollasuuntaa \(u_+ = (1,1)\) ja \(u_- = (1,-1)\). Määritellään \(W_+(S)\) ja \(W_-(S)\) projektioleveyksinä näihin suuntiin ja asetetaan
\[
W_M(S) = \sqrt{W_+(S)\, W_-(S)}.
\]
Tämä on Lorentz-invariantti (buusti skaalaa \(W_+\) ja \(W_-\) käänteisesti) ja antaa oikeat arvot segmenteille: avaruudelliselle \(L\), aikamaiselle \(T\), nollamaiselle \(0\). Mutta kolmiolle se antaa \(1{,}366\), kun euklidinen keskileveys on \(1{,}5\). Yleisemmin: **nollasuunnat eivät määrää kaksi- tai useampiulotteisen konfiguraation geometriaa**, joten kaksi eri kolmiota voi saada saman \(W_M\):n eri keskileveyksillä. **Liian köyhä.**

**Kandidaatti C: hyperbolisen integraaligeometrian kautta.** Euklidinen keskileveys on \(\frac{1}{|S^{n-1}|}\int_{S^{n-1}} \operatorname{width}_u(S)\,du\). Minkowskissa avaruudelliset yksikkösuunnat muodostavat hyperboloidin \(\mathbb{H}^n\), joka on ei-kompakti — ja **kaikki hyperboloidin Lorentz-invariantit mitat ovat äärettömiä**. Tämä on koko ongelman ydin. Ratkaisuyritys: korvata suunnat **geodesiavaruudella** (hyperbolisen geometrian Crofton-kaava), joka on kompakti: avaruudelliset geodesiat ovat parametrisoituja \(S^{n-1} \times S^{n-1} \setminus \Delta\):lla, ja tällä on äärellinen luonnollinen mitta. Tämä on **teknisesti syvin ja lupaavin** kandidaatti, mutta vaatii hyperbolisen integraaligeometrian koneiston (Alesker, Bernig, Hug-Schneider) soveltamista. **Avoin, mutta ei umpikuja.**

**Kandidaatti D: lepokoordinaatisto + euklidinen keskileveys.** Määritellään pistejoukon "jännitys-energia" \(T^{\mu\nu} = \sum_i p_i^\mu p_i^\nu\) ja etsitään sen aikamainen ominaisvektori. Jos sellainen on yksikäsitteinen, projisoidaan ortogonaaliselle avaruudelliselle hyperpinnalle ja lasketaan euklidinen keskileveys siellä. Tämä on Lorentz-kovariantti ja redusoituu oikein, mutta **hajoaa degeneroituneissa tapauksissa** (esim. kaksi pistettä, joilla \(T\):llä on nollaominaisarvo) ja on epäselvä, kun aikamainen ja avaruudellinen hajonta ovat samaa suuruusluokkaa. **Käyttökelpoinen vain rajoitetuissa tapauksissa.**

### 🧱 Ydinositin

Kaikki kandidaatit törmäävät samaan rakenteelliseen esteeseen:

> **Avaruudelliset suunnat ovat ei-kompakteja, mutta kompaktit nollasuunnat eivät riitä määräämään geometriaa.**

Euklidisessa avaruudessa keskileveys toimii, koska suunnat muodostavat **kompaktin pallon**, jolla on yksikäsitteinen tasainen mitta. Minkowskissa tämä kompaktisuus katoaa kahdella vastakkaisella tavalla: joko integroidaan ei-kompaktin hyperboloidin yli (hajaantuu) tai rajoitutaan kompaktiin nollasuuntien joukkoon (menetetään informaatiota). Tämä ei ole tekninen vaan **geometrinen** ongelma, ja se selittää, miksi mikään yksinkertainen kandidaatti ei ole toiminut.

### 🧭 Suositus etenemisestä

Näkemykseni on, että kaksi kandidaattia ansaitsee jatkotyön:

1. **Kandidaatti C (hyperbolinen Crofton)** on ainoa, joka säilyttää sekä Lorentz-invarianssin että geometrisen rikkauden. Se vaatii kuitenkin syvällistä perehtymistä hyperbolisen avaruuden integraaligeometriaan. Konkreettinen ensimmäinen askel: selvittää, onko hyperbolisella Crofton-kaavalla olemassa **"keskileveysversio"**, joka toteuttaa valuaatio-ominaisuuden ja redusoituu euklidiseen tapaukseen hyperboloidin "äärettömän kaukana" olevassa rajassa.

2. **Rajoitettu teoria (spacelike hyperpinnat)** on pragmaattinen varasuunnitelma: rajoitetaan tarkastelu konfiguraatioihin, jotka ovat kokonaan avaruudellisella hyperpinnalla, jolloin teoria redusoituu suoraan euklidiseen tapaukseen. Tämä ei ole koko Minkowskin avaruus, mutta se kattaa fysikaalisesti luontevan luokan (esim. holografisten tensoriverkkojen avaruudelliset siivut) ja antaa toimivan teorian, jota voi laajentaa myöhemmin.

**Seuraava askel:** Ehdotan, että otamme kandidaatti C:n työn alle ja selvitämme, mitä hyperbolisen integraaligeometrian koneistoa tarvitaan. Konkreettisesti: kirjoitan auki hyperbolisen Crofton-kaavan ja tutkin, voidaanko siitä johtaa "keskileveysfunktionaali", joka toteuttaa ehdot 1–4. Jos tämä osoittautuu liian vaikeaksi, siirrymme rajoitettuun teoriaan. Jatketaanko tällä linjalla?
