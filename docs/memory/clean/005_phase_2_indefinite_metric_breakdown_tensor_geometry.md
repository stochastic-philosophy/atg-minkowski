# 005_phase_2_indefinite_metric_breakdown_tensor_geometry — Vaihe 2: Indefiniitin metriikan aiheuttama hajoaminen

Web sources archived: 41 (see /memory/sources.json)

## Prompt
Edetään vaiheeseen 2.

## Content
Selvä, edetään vaiheeseen 2. Tässä kokeessa törmäämme suoraan siihen, miksi Minkowskin yleistys on vaikeaa: euklidisen geometrian keskeiset käsitteet eivät siirry ongelmitta indefiniittiin metriikkaan.

Kokeillaan siis seuraavaa: korvataan euklidinen etäisyys \(|p-q|\) pseudo-euklidisella etäisyydellä
\[
d^2(p,q) = \Delta x^2 - \Delta t^2
\]
(esimerkiksi yhdessä paikka- ja yhdessä aikasunnassa) ja katsotaan, mitä neljälle peruslaille ja keskileveyslaille käy.

### ⚖️ Neljä peruslakia pseudo-euklidisessa metriikassa

1.  **Monotonisuus paikallisissa lineaarikuvauksissa** (\(F(A T) \le F(T)\)): Tämä laki on **metriikasta riippumaton**. Se koskee sitä, että paikallinen lineaarinen käsittely ei voi lisätä korrelaatiota. Laki **säilyy** sellaisenaan, koska se ei viittaa etäisyyteen vaan ainoastaan tensorin rakenteeseen.

2.  **Additiivisuus tensoritulossa** (\(F(T \otimes U) = F(T) + F(U)\)): Myös tämä on **metriikasta riippumaton**. Se on puhtaasti algebrallinen vaatimus sille, että riippumattomien tensorien hinnat lasketaan yhteen. Laki **säilyy**.

3.  **Invaarianssi uudelleenryhmittelyssä**: Tämä laki koskee samassa pisteessä olevien jalkojen uudelleenjärjestelyä. Se on **metriikasta riippumaton**, joten se **säilyy**.

4.  **EPR-parin arvo**: Tässä tulee ensimmäinen vakava ongelma. Euklidisessa tapauksessa vaaditaan, että kahden pisteen jakama \(d\)-arvoinen indeksi maksaa \(|p-q| \log_2 d\). Pseudo-euklidisessa metriikassa \(d^2(p,q)\) voi olla **negatiivinen** (aikamainen väli) tai **nolla** (valokartio). Jos hinta määritellään edelleen \(d(p,q) \log_2 d\), se voi olla **negatiivinen tai nolla**. Tämä on ongelmallista, koska hinnan odotetaan olevan ei-negatiivinen ja kasvavan tensoritulossa. Laki **rikkoutuu** sellaisenaan.

### 📐 Keskileveyslaki ja konveksin peitteen ongelma

Euklidisessa tapauksessa neljästä peruslaista seuraa **keskileveyslaki**: jos joukko \(S\) jakaa yhden \(q\)-arvoisen indeksin, sen hinta on
\[
F = W(S) \log_2 q,
\]
missä \(W(S)\) on konveksin peitteen normalisoitu keskileveys. Tämä on teorian ensimmäinen "geometrinen ihme": pelkät algebralliset aksioomat pakottavat hinnan konveksin peitteen keskileveydeksi.

Pseudo-euklidisessa avaruudessa tämä "ihme" **ei toistu suoraan**. Keskeinen ongelma on, että **konveksin peitteen käsite on monimutkaisempi**. Pseudo-euklidisessa avaruudessa ei ole samanlaista positiivisesti definiittiä normia, jonka avulla konveksin joukon "kokoa" voitaisiin mitata. On olemassa kyllä **pelkistettyjä konvekseja peitteitä** (reduced convex hulls), mutta niiden keskileveydelle ei ole olemassa yhtä luonnollista ja yksikäsitteistä määritelmää kuin euklidisessa tapauksessa.

Tämä tarkoittaa, että **keskileveyslaki ei seuraa pelkistä peruslaeista** pseudo-euklidisessa ympäristössä. Joudumme joko:
- määrittelemään "keskileveyden" uudelleen jollain indefiniitille avaruudelle sopivalla tavalla (esim. käyttämällä itseisarvoa tai erottamalla aika- ja paikkakomponentit), tai
- hyväksymään, että hinta ei ole enää geometrinen suure samassa mielessä, vaan se on määriteltävä erikseen.

### 🔗 Summalaki ja yhteys Strassenin spektriin

Euklidisessa teoriassa **summalaki** on se ehto, joka takaa, että geometriset funktionaalit todella koodaavat Strassenin asymptoottisen spektrin rakennetta eivätkä ole liian löysiä. Ilman summalakia saadaan ns. **preflat**, jotka toteuttavat neljä peruslakia ja keskileveyslain, mutta eivät välttämättä ole yhtäpitäviä Strassenin spektrin kanssa.

Pseudo-euklidisessa tapauksessa tilanne on vielä monimutkaisempi. Koska keskileveyslaki ei enää seuraa peruslaeista, **myöskään summalain ja Strassenin spektrin välinen yhteys ei ole enää taattu**. Joudumme kysymään: mitä "summalain" kaltaista ehtoa tarvitaan, jotta pseudo-euklidiset funktionaalit yhä upotettaisiin Strassenin spektriin? Tämä on avoin ongelma, johon ei ole valmista vastausta.

### 🧭 Mitä tästä seuraa: kohti mahdollisia ratkaisuja

Kokeilu osoittaa, että **suora korvaus ei toimi**. Pseudo-euklidinen metriikka rikkoo EPR-parin arvon ja keskileveyslain, ja se katkaisee yhteyden Strassenin spektriin. Jotta Minkowskin versio olisi mahdollinen, tarvitsemme **uudenlaisen geometrisen funktionaalin**, joka on määritelty indefiniitissä avaruudessa ja joka toteuttaa vastaavat (mutta ei identtiset) aksioomat.

Voisimme kokeilla esimerkiksi seuraavia ideoita:

- **Itseisarvollinen hinta**: Määritellään EPR-parin hinnaksi \(|d^2(p,q)|^{1/2} \log_2 d\). Tämä säilyttää ei-negatiivisuuden, mutta menettää yhteyden kausaaliseen rakenteeseen (aikamainen ja avaruudellinen väli käsitellään samalla tavalla).
- **Erilliset aika- ja paikkakomponentit**: Määritellään hinta kaksikomponenttisena: \(F = (F_{\text{space}}, F_{\text{time}})\), ja vaaditaan, että molemmat komponentit toteuttavat omat aksioomansa. Tämä voisi säilyttää enemmän rakennetta, mutta monimutkaistaa teoriaa huomattavasti.
- **Kausaalinen rajoite**: Rajoitetaan sallitut pisteiden konfiguraatiot sellaisiin, joissa kaikki välit ovat avaruudellisia (tai kaikki aikamaisia). Tällöin \(d^2 > 0\) tai \(d^2 < 0\) koko konfiguraatiossa, ja voitaisiin käyttää \(|d^2|^{1/2}\):ta. Tämä on kuitenkin vain osittainen ratkaisu, joka ei kata koko Minkowskin avaruutta.

Yhteenvetona: **pseudo-euklidinen kokeilu paljastaa, että euklidinen geometria ei ole vain mukavuus, vaan välttämätön edellytys nykyiselle teorialle**. Minkowskin version rakentaminen vaatisi uusien aksioomien ja uudenlaisen geometrisen funktionaalin kehittämistä. Se on mahdollista, mutta vaatii huomattavaa teoreettista työtä.

Haluatko, että jatkamme seuraavaan vaiheeseen ja yritämme muotoilla tällaisen uuden funktionaalin, vai haluatko ensin keskustella siitä, mitkä näistä ideoista vaikuttavat lupaavimmilta?
