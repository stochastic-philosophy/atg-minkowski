# 010_phase_2_hyperbolic_valuation — Vaihe 2: Hyperbolinen Hadwigerin lause ja quermassintegraalit

Web sources archived: 94 (see /memory/sources.json)

## Prompt
Edetään ehdotuksesi mukaan.

## Content
Hyperbolisen Hadwigerin lauseen auki kirjoittaminen paljastaa jotain ratkaisevaa: **hyperbolisessa avaruudessa ei ole olemassa yhtä kanonista valuaatiota, joka vastaisi euklidisen teorian keskileveyttä.** Sen sijaan on olemassa kokonainen perhe hyperbolisia quermassintegraaleja, joista jokainen on itsessään luonnollinen geometrinen suure – mutta mikään niistä ei peri euklidisen keskileveyden roolia sellaisenaan.

---

### 1. Hyperbolinen Hadwigerin lause: mitä se sanoo

Euklidisessa avaruudessa Hadwigerin lause kuuluu: jos \(\mu\) on jatkuva, translaatio- ja \(\mathrm{SO}(n)\)-invariantti valuaatio konvekseille kappaleille \(\mathbb{R}^n\):ssä, niin \(\mu\) on lineaarinen kombinaatio sisäisistä tilavuuksista \(V_0,\dots,V_n\).

Hyperbolisessa avaruudessa \(\mathbb{H}^n\) vastaava tulos on hiljattain todistettu (Knoerr 2026): **jatkuvat isometria-invariantit valuaatiot hyperbolisen avaruuden polytopeille ovat lineaarinen kombinaatio sisäisistä tilavuuksista**. Toisin sanoen hyperbolisella avaruudella on oma "intrinsic volume" -perheensä, ja ne virittävät invarianttien valuaatioiden avaruuden täsmälleen kuten euklidisessa tapauksessa.

Monotonisuuden näkökulmasta tulos on vielä konkreettisempi: **isometria-invariantti reaaliarvoinen valuaatio hyperbolisen avaruuden kompakteille konvekseille joukoille on jatkuva jos ja vain jos se on Eulerin karakteristikan ja hyperbolisten quermassintegraalien lineaarinen kombinaatio**. Representaatio on yksikäsitteinen, ja monotonisuus vastaa ei-negatiivisia kertoimia. Tämä on hyperbolinen vastine euklidisen teorian Hadwiger-lauseelle: siinä missä euklidisessa tapauksessa virittäjinä ovat \(V_0,\dots,V_n\), hyperbolisessa tapauksessa virittäjinä ovat \(\chi\) (Eulerin karakteristika) ja hyperboliset quermassintegraalit \(W_0,\dots,W_{n-1}\).

### 2. Hyperboliset quermassintegraalit: mitä ne ovat

Hyperboliset quermassintegraalit \(W_k(K)\) voidaan määritellä usealla yhtenevällä tavalla. Integraaligeometrinen määritelmä on suora yleistys euklidisesta:

\[
W_k(K) \propto \int_{\mathcal{L}_k} \chi(L_k \cap K)\, dL_k,
\]

missä integroidaan \(k\)-ulotteisten täysgeodeesisten aliavaruuksien \(\mathcal{L}_k\) yli ja \(\chi\) on Eulerin karakteristika. Induktiivinen määritelmä puolestaan lähtee tilavuudesta ja reunasta: \(W_0(\Omega) = |\Omega|\), \(W_1(\Omega) = \frac{1}{n+1}|M|\), ja korkeammat \(W_k\):t määritellään normitettujen keskikaarevuuksien kautta.

Tärkeä ero euklidiseen tapaukseen: **hyperboliset quermassintegraalit eivät ole pelkkiä euklidisten vastineidensa "käyrän korjauksia"** – niiden kaarevuusintegraalien lausekkeet sisältävät ylimääräisiä alemman kertaluvun termejä, jotka tulevat ympäristön kaarevuudesta. Tämä tarkoittaa, että hyperbolinen quermassintegraali \(W_1\) ei ole suoraan "hyperbolinen keskileveys" vaan pikemminkin keskimääräiseen kaarevuuteen liittyvä suure, joka sisältää hyperbolisen avaruuden kaarevuuden \(-1\) vaikutuksen.

### 3. Mikä quermassintegraali voisi korvata keskileveyden?

Euklidisessa avaruudessa keskileveys on **suoraan verrannollinen ensimmäiseen sisäiseen tilavuuteen \(V_1\)**: \(W = \text{vakio} \cdot V_1\). Kysymys kuuluu: mikä hyperbolisista virittäjistä vastaa parhaiten \(V_1\):n roolia?

Vertailtaessa ehdokkaita euklidisen keskileveyden vaatimuksiin (Lorentz-invarianssi, homogeenisuus, valuaatio-ominaisuus, reduktio euklidiseen rajaan) tilanne on seuraava:

- **\(W_1\) (ensimmäinen quermassintegraali)** on lähin vastine \(V_1\):lle, mutta sen geometrinen tulkinta on keskimääräinen kaarevuus, ei keskileveys. Suuressa mittakaavassa (kun kappale on paljon suurempi kuin kaarevuussäde 1) \(W_1\) kyllä skaalautuu kuten keskileveys, mutta pienessä mittakaavassa hyperbolisen kaarevuuden termit dominoivat.
- **\(W_{n-1}\) (viimeinen quermassintegraali)** on suhteessa keskimääräiseen kaarevuusintegraaliin ja käyttäytyy eri tavalla.
- **Eulerin karakteristika \(\chi\)** on topologinen invariantti, ei geometrinen leveys – se ei skaalaudu lainkaan.

Kriittinen havainto on, että **hyperbolisessa avaruudessa on olemassa useita keskenään yhteensopimattomia "leveyden" käsitteitä** (Santalo, Lassak, Leichtweiss, jne.), ja ne antavat eri arvoja samoille kappaleille. Tämä ei ole sattumaa: se heijastaa sitä, että hyperbolisessa geometriassa ei ole olemassa yhtä symmetriaryhmän kiinnittämää "luonnollista" leveysfunktionaalia, joka toteuttaisi kaikki euklidisen keskileveyden ominaisuudet. Euklidisessa tapauksessa kierto- ja translaatioinvarianssi yhdessä valuaatio-ominaisuuden kanssa pakottavat keskileveyden yksikäsitteisesti; hyperbolisessa tapauksessa symmetriaryhmä \(\mathrm{SO}^+(1,n)\) on ei-kompakti, eikä vastaavaa yksikäsitteisyysargumenttia ole.

### 4. Mitä tämä tarkoittaa kandidaatti C:lle

Kandidaatti C:n alkuperäinen idea oli käyttää hyperbolisen integraaligeometrian koneistoa keskileveysfunktionaalin rakentamiseen. Nyt näemme tarkemmin, mihin kohtaan se pysähtyy:

1. **Hyperbolinen Hadwigerin lause on olemassa** ja antaa täydellisen luokittelun invariantteista valuaatioista: ne ovat Eulerin karakteristikan ja quermassintegraalien lineaarikombinaatioita.
2. **Mikään näistä virittäjistä ei ole "keskileveys"** siinä mielessä, jota tensorigeometrian keskileveyslaki tarvitsisi. \(W_1\) on lähimpänä, mutta sen geometrinen sisältö on keskimääräinen kaarevuus, ei keskileveys.
3. **Hyperbolisessa avaruudessa on useita keskenään ristiriitaisia leveyskäsitteitä**, mikä vahvistaa, että ongelma ei ole tekninen vaan rakenteellinen: hyperbolisen geometrian symmetriat eivät pakota yhtä kanonista leveysfunktionaalia.

Tämä ei tarkoita, että kandidaatti C olisi umpikuja. Se tarkoittaa, että **keskileveyden korvikkeen valinta on tehtävä eksplisiittisesti** – emme voi johtaa sitä aksioomista, vaan meidän on päätettävä, minkä hyperbolisen valuaation katsomme parhaiten palvelevan tensorigeometrian tarpeita. Luontevin kandidaatti on \(W_1\) (tai sen skaalattu versio), koska se on ainoa quermassintegraali, joka on homogeeninen asteen 1 suhteen ja redusoituu euklidiseen \(V_1\):een suuressa mittakaavassa. Mutta tämä valinta on **perusteltava erikseen** – se ei seuraa geometriasta automaattisesti.

### 5. Seuraava askel

Ehdotan, että seuraavaksi tutkimme **\(W_1\):n käyttäytymistä tensorigeometrian kannalta**. Konkreettisesti: otamme hyperbolisen \(W_1\):n, testaamme sitä samoilla laskuesimerkeillä, joilla kandidaatti D kaatui (kaksi pistettä, kolme pistettä avaruudellisella viivalla, tasasivuinen kolmio hyperbolisessa tasossa), ja katsomme, toteutuuko keskileveyslain kaltainen suhde \(F = W_1(S) \log q\) johdonmukaisesti. Jos \(W_1\) ei toimi, siirrymme muihin quermassintegraaleihin tai harkitsemme eksplisiittistä uutta konstruktiota, joka yhdistää hyperbolisen geometrian ja tensorigeometrian aksioomat.

Jatketaanko tällä linjalla?
