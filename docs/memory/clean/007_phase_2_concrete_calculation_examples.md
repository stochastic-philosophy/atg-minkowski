# 007_phase_2_concrete_calculation_examples — Vaihe 2: Laskuesimerkit, kandidaatti D:n kumoutuminen ja kolme avointa ongelmaa

## Prompt
Jatketaan ehdotuksesi mukaisesti.

## Content
Selvä. Tehdään ensin **konkreettiset laskuesimerkit**, koska ne paljastavat kandidaatti D:n heikkouden nopeammin kuin aksioomien pyörittely. Sen jälkeen korjaamme määritelmän ja yritämme muotoilla kausaalisen summalain. Käytän 1+1-ulotteista Minkowskin avaruutta, jossa allekirjoitus on \((+,-)\) ja \(d^2 = \Delta x^2 - \Delta t^2\). Tämä on omaa tutkimuksellista luonnosteluamme, ei vakiintunutta tulosta.

---

### 1. Konkreettiset esimerkit

**Esimerkki 1 — kaksi avaruudellisesti erotettua pistettä.** \(p=(0,0)\), \(q=(L,0)\). \(d^2 = L^2 > 0\), joten \(F = L \log_2 q\). Tämä on identtinen euklidisen tapauksen kanssa. ✅

**Esimerkki 2 — kaksi aikamaisesti erotettua pistettä.** \(p=(0,0)\), \(q=(0,T)\). \(d^2 = -T^2 < 0\), joten \(F = 0\). Kausaalinen tulkinta: korrelaatio voidaan toteuttaa viestimällä, joten se ei maksa "avaruudellista resurssia". ✅

**Esimerkki 3 — valokartio.** \(p=(0,0)\), \(q=(L,L)\). \(d^2 = 0\), \(F = 0\). Rajatapaus käyttäytyy jatkuvasti. ✅

**Esimerkki 4 — kolme pistettä samalla avaruudellisella viivalla.** \(p=(0,0)\), \(q=(1,0)\), \(r=(2,0)\), ja kaikki jakavat yhden \(q\)-arvoisen indeksin.

Tässä törmätään ongelmaan. Kandidaatti D antaisi parien summana
\[
F_{\text{pari}} = \big(d(p,q) + d(q,r) + d(p,r)\big)\log_2 q = (1+1+2)\log_2 q = 4\log_2 q.
\]
Euklidinen keskileveyslaki antaa sen sijaan janan \([0,2]\) normalisoiduksi keskileveydeksi \(W = 2\) (janan pituus), joten
\[
F_{\text{keskileveys}} = 2 \log_2 q.
\]
Ero on tekijä 2. Tasasivuisella kolmiolla (sivu 1) ero on vielä pahempi: parien summa \(= 3\), keskileveys \(=\) puolet ympärysmitasta \(= 3/2\).

**Johtopäätös:** kandidaatti D **ei redusoidu euklidiseen keskileveyslakiin** yli kahden pisteen konfiguraatioissa. Se on siis väärä määritelmä, ei vain epätäydellinen. Hyvä että testasimme — tämä olisi muuten jäänyt huomaamatta.

---

### 2. Korjattu määritelmä ja sen todellinen este

Oikea yleistys ei ole parien summa vaan **keskileveys sellaisenaan**, rajoitettuna avaruudellisiin suuntiin. Euklidisessa avaruudessa pätee Cauchyn kaava:
\[
W(S) = \frac{1}{|S^{n-1}|} \int_{S^{n-1}} \operatorname{width}_u(S)\, du,
\]
missä integroidaan yksikköpallon yli ja \(\operatorname{width}_u\) on projektion leveys suunnassa \(u\). Tämä on koko keskileveyslaitoksen geometrinen sydän: **keskiarvo yli kaikkien suuntien kompaktissa avaruudessa**.

Minkowskin avaruudessa avaruudellisten yksikkösuuntien joukko ei ole pallo vaan **hyperboloidi** \(\mathbb{H}^n = \{u : \eta(u,u) = 1\}\), joka on **ei-kompakti**. Siksi integraali
\[
\int_{\mathbb{H}^n} \operatorname{width}_u(S)\, d\mu(u)
\]
**hajaantuu** — ei ole olemassa kanonista äärellistä mittaa, joka jakaisi hyperboloidin tasaisesti. Tämä on koko yrityksen keskeinen matemaattinen este, ja se on rakenteellinen, ei tekninen: euklidisen teorian keskileveyslaki nojaa suuntien kompaktisuuteen, jota Minkowskin avaruudessa ei ole.

**Kaksi mahdollista ulospääsyä:**

**(a) Kompaktisuus pakotetaan rajauksella.** Rajoitetaan tarkastelu **kausaaliseen timanttiin** tai muuhun rajoitettuun alueeseen, jolloin suunnat rajautuvat kompaktiksi joukoksi ja integraali suppenee. Tämä säilyttää keskileveyden rakenteen mutta rikkoo Lorentz-invarianssin: tulos riippuu valitusta timantista.

**(b) Korvataan keskileveys invariantilla surrogaatilla.** Määritellään
\[
W_\perp(S) := \max\{\, \sqrt{d^2(p,q)} \;:\; p,q \in S,\ d^2(p,q) > 0 \,\},
\]
eli \(S\):n **avaruudellinen halkaisija**. Tämä on aidosti Lorentz-invariantti (se on maksimi invariantista suureesta), mutta karkea: se unohtaa konfiguraation sisärakenteen. Esimerkiksi kolme kollineaarista pistettä ja kaksi ääripistettä antavat saman arvon, vaikka niiden sisäinen rakenne eroaa. Euklidiseen tapaukseen se redusoituu vain kaksiulotteisille konfiguraatioille.

Kumpikaan ei ole tyydyttävä. Tämä on rehellinen välitulos: **emme tiedä, mikä Minkowskin keskileveyden oikea korvike on.** Se on avoin ongelma, ja luultavasti koko projektin vaikein kohta.

---

### 3. Yritys: kausaalinen summalaki

Euklidisessa teoriassa summalaki voidaan kirjoittaa spektripisteelle \(\varphi(T) = \exp(F(T)/W(S))\) muodossa
\[
\varphi(T_1 + T_2) \le \varphi(T_1) + \varphi(T_2),
\]
eli \(\varphi\) on subadditiivinen. Tämä on se ehto, joka takaa upotuksen Strassenin asymptoottiseen spektriin.

Yritetään samaa Minkowskissa. Heti törmätään **uuteen ongelmaan**: koska aikamaisille pareille \(F = 0\), saamme \(\varphi = \exp(0) = 1\) jokaiselle aikamaisesti sijoitetulle tensorille. Jos nyt summaamme \(N\) aikamaisesti eristettyä tensorin kopiota, saamme
\[
\varphi(T_1 + \dots + T_N) \le N,
\]
eli hinta kasvaa **logaritmisesti** summattujen termien lukumäärässä. Tämä on liian löysä: funktionaali ei enää rajoita tehokkaasti laskennallista monimutkaisuutta, koska "ilmaisia" aikamaisia termejä voi pinota rajatta. Kausaalinen rakenne tekee funktionaalista **liian sallivan**.

Tästä seuraa mielestäni tärkeä havainto: **Minkowskin versio ei voi olla yksikomponenttinen skalaari.** Aikamainen informaatio ei ole ilmaista — se vain maksaa eri valuutassa (peräkkäiset operaatiot, aika), kun taas avaruudellinen informaatio maksaa punoutumisena. Luonteva muoto olisi **vektoriarvoinen tai kompleksiarvoinen funktionaali**
\[
F = (F_{\text{space}}, F_{\text{time}}) \in \mathbb{R}^2 \quad \text{tai} \quad F \in \mathbb{C},
\]
jossa \(F_{\text{space}}\) on avaruudellinen korrelaatiokustannus ja \(F_{\text{time}}\) on peräkkäisen laskennan kustannus. Summalaki pitäisi silloin muotoilla komponenteittain — ja juuri \(F_{\text{time}}\)-komponentti estäisi sen, että aikamaiset termit olisivat ilmaisia.

Tämä on kiehtovaa, koska se palaa aiempaan kandidaatti C:hen (kompleksinen hinta), mutta nyt **perustellusti**: kompleksisuus ei ole matemaattinen kikka vaan seurausta siitä, että Minkowskin geometriassa on kaksi laadullisesti erilaista suuntaa.

---

### 4. Missä olemme nyt

| Vaihe | Tulos |
|---|---|
| Peruslait 1–3 | Säilyvät sellaisenaan (metriikasta riippumattomia) |
| EPR-arvo | Muokattu: avaruudellinen \(\sqrt{d^2}\log d\), aikamainen \(0\) |
| Keskileveyslaki | **Ei seuraa** — Cauchyn kaava hajaantuu hyperboloidilla |
| Summalaki | **Ei toimi skalaarilla** — aikamaiset termit ovat ilmaisia |
| Johtopäätös | Tarvitaan **vektoriarvoinen/kompleksinen** funktionaali ja uusi keskileveyden korvike |

### 5. Avoimet ongelmat, jotka meidän on ratkaistava

1. **Minkowskin keskileveyden määritelmä.** Onko olemassa Lorentz-invarianttia funktionaalia, joka (i) redusoituu euklidiseen keskileveyteen avaruudellisilla hyperpinnoilla ja (ii) toteuttaa Cauchyn kaavan kaltaisen additiivisuuden? Kandidaatteja: rajattu timantti + normalisointi, "painotettu keskileveys" kausaalisen rakenteen mukaan, tai kokonaan uusi invariantti.
2. **Kaksikomponenttisen summalain muotoilu.** Miten \(\varphi = \exp(F/W)\) yleistyy, kun \(F \in \mathbb{C}\)? Onko olemassa kompleksinen "spektripiste" Strassenin spektrin kompleksisessa laajennuksessa?
3. **Strassen-yhteyden säilyttäminen.** Jos funktionaali on kompleksiarvoinen, mitä "upotus spektriin" edes tarkoittaa? Tarvitaanko Strassenin spektrin kompleksinen tai vektoriarvoinen versio?

Kaksi ensimmäistä ovat geometrian ja funktionaalianalyysin ongelmia, kolmas on puhtaasti kompleksisuusteorian ongelma.

**Seuraava askel:** Ehdotan, että keskitymme ongelmaan 1, koska se on koko rakennelman kulmakivi — ilman toimivaa keskileveyden korviketta mikään muu ei etene. Voin seuraavaksi hahmotella kolme konkreettista kandidaattia Minkowskin keskileveydeksi ja testata niitä samoilla laskuesimerkeillä, joilla kandidaatti D kaatui. Jatketaanko tällä linjalla?
