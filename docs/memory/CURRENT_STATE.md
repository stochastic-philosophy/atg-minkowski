# CURRENT_STATE — Aritmeettinen tensorigeometria Minkowskin metriikassa

**Päivitetty:** 2026-12-29 (vuorot 001–057)
**Projekti:** `ARITHMETIC_TENSOR_GEOMETRY_IN_MINKOWSKI_METRIC`
**Repository:** `stochastic-philosophy/atg-minkowski`

## 1. Tutkimuskysymys ja nykyinen linjaus (Polku 2 — Puhdas hyperbolinen preflat-teoria)
Alkuperäinen kysymys on, voidaanko OpenAI:n (2026) euklidisen aritmeettisen tensorigeometrian (ATG) viitekehys — sijoitetut tensorit, geometrinen hintafunktionaali $F(T;x)$, keskileveyslaki ja yhteys Strassenin asymptoottiseen spektriin — yleistää indefiniittiin Minkowskin metriikkaan.

Vuoroissa `025–026` valittiin **Polku 2** (itsenäinen *preflat*-spektriteoria hyperboliselle Crofton-leveydelle). Vuoroissa `029–039` tutkittiin hyperbolisen spektrin moniulotteisuutta Coxeter-ryhmien kasvunopeuden kautta, mutta **L1-auditointi (`039`)** osoitti, että Coxeter-sillassa on skaala- ja summaoperaatioesteitä, joten *vahva väite* (kasvunopeus erillisenä tensoripreflatina) kirjattiin avoimeksi konjektuuriksi ja tutkimus keskitettiin **puhtaaseen hyperboliseen Crofton-preflat-kehykseen (`040–052`)**. Tässä kehyksessä saatiin **muodosta riippumaton yleinen preflat-teoreema (M0)** sekä **eksakti binäärientropiatarkennus $\kappa = 2^{-H_2(a)}$ (M2/M3)**.

Vuoroissa `053–057` (REX 0.2.0 -sykli: `KONTEKSTOI` → `TUTKI` → `KOETTELE` → `KIRJAA` → `VAIHDA KESKUSTELUA`) palattiin testaamaan **vahvaa väitettä ilman Coxeter-kasvunopeutta**: *onko olemassa hyperbolinen preflat, joka ei redusoidu Crofton-leveyteen $W_C$ ja jonka `add_dsum`-rikkoutumiskynnys eroaa Crofton-leveyden kynnyksestä?* Ensimmäinen vaihtoehtoinen kandidaatti (**V2 / I1: hyperbolinen keskileveys**) **kaatui vuorossa `055`** EPR-parin arvoon ja translaatioinvarianssin puutteeseen, mikä **vahvisti osittain väitettä V1** (Crofton-leveys on toistaiseksi ainoa tunnettu hyperbolinen preflat). Seuraavaksi erottavaksi testiksi asetettiin negatiivinen kontrolli **`KOETTELE V3`** (hyperbolinen tilavuus ja pinta-ala) ja sen jälkeen **Crofton-leveyden muunnelmien** kartoitus (`056–057`).

## 2. Keskeiset tulokset, itseoikaisut ja mallien kirjanpito (001–057)

### A. Perusta ja kurssinkorjaukset (`001–028`)
* **Vaihe 1 (`004`):** Euklidinen ydin, neljä peruslakia, keskileveyslaki ja summalaki (Strassen-yhteys) kirjattu auki.
* **Indefiniitin metriikan esteet (`005–008`):** Suora pseudo-euklidinen korvaus rikkoutuu; parien summan kandidaatti D kumottiin (`007`); avaruudellisten suuntien hyperboloidi $\mathbb{H}^n$ on ei-kompakti, kun taas nollasuunnat eivät määrää $\ge 2$D-geometriaa.
* **Hyperbolinen Crofton-leveys (`009–024`):** Quermassintegraalin $W_1$ tilalle nostettiin kanoninen hyperbolinen **Crofton-leveys** $W_C(S) = \tfrac{1}{2}\operatorname{perim}(\operatorname{conv}(S))$ (Liouville–Santaló-mitta, $\mathrm{SL}_2(\mathbb{R})$-invariantti; Lean 4: `smithian-rr/atg`). Eto (2026) osoittaa, että Crofton-funktionaali on *preflat*, ei automaattisesti *flat*, ja leikkaavilla peitteillä $W_C$ on aidosti subadditiivinen ($W_{\text{sum}} < W_1 + W_2$).

### B. Moniulotteinen spektri, minimimalli M1 ja L1–L2-auditointi (`029–039`)
* **Kolmen spektrisuureen vertailu (`029–031`):** Neljällä hyperbolisella kolmioryhmällä ($\Delta(2,3,7)$, $\Delta(2,3,8)$, $\Delta(3,3,4)$, $\Delta(4,4,4)$) geometriset suureet (Crofton-leveys $W_C$ ja pinta-ala $A = \pi(1 - \tfrac{1}{p} - \tfrac{1}{q} - \tfrac{1}{r})$) järjestyvät identtisesti, mutta Coxeter-ryhmän kasvunopeus $\tau$ järjestyy päinvastoin ($\Delta(4,4,4)$:llä pienin $\tau \approx 1{,}0322$ mutta suurin $W_C \approx 2{,}2929$).
* **Vektorimuotoinen `add_dsum` ja M1-auditointi (`032–038`):** L2-testissä haettiin $\Delta(3,3,4)$:n tarkka kasvunopeus NumberDB:stä ($\tau \approx 1{,}401268$, $\log\tau \approx 0{,}3374$; suhde $\log\tau/(W_C\ln 2) \approx 0{,}398$).
* **L1-auditointi ja keskeiset korjaukset (`039`):**
  1. **Korjaus suoraan tuloon:** Vakiomuotoisella sanamitalla $\tau(G_1 \times G_2) = \max(\tau_1, \tau_2)$ (ei $\tau_1\tau_2$, kuten vuorossa `034` oletettiin), jolloin subadditiivisuus ei rikkoudu suorassa tulossa koskaan; sen sijaan vapaa tulo rikkoo ($\tau(\mathbb{Z}*\mathbb{Z}) = 3 > 1+1$).
  2. **Kokonaislukuarvoisen $q$:n rajoite:** Vuoron `036` esimerkki $F=0{,}3$ ei ole toteutettavissa kokonaisluvulla $q \ge 2$ ($\Delta(2,3,7)$:llä $q=2 \implies F \approx 0{,}502$).
  3. **Väitteen jako:** *Vahva väite* (toinen, Crofton-leveydestä riippumaton hyperbolinen tensoripreflat) on avoin konjektuuri; *heikko väite* (riippuvuus suhteellisesta koosta ja päällekkäisyydestä puhtaassa Crofton-kehyksessä) on todistettavissa.

### C. Puhdas Crofton-kehys: kolme aluetta, $\kappa = 2^{-H_2(a)}$ ja yleinen teoreema M0 (`040–052`)
Olkoot kahden konfiguraation Crofton-leveydet $w_1 \le w_2$ ja yhdisteen leveys $w_{\text{sum}} \in [w_2, w_1+w_2]$, ja määritellään $a = w_1/w_{\text{sum}}$, $b = w_2/w_{\text{sum}}$, $s = a+b \ge 1$. Kanta-2-spektripisteelle `add_dsum`-ehto pelkistyy muotoon $g(q_1, q_2) := \frac{q_1^a q_2^b}{q_1 + q_2} \le 1$ (`042`, korjasi myös vuorojen `040–041` $w_{\text{sum}}$-taulukkosekaannuksen):

* **Kolmen alueen luokittelu (`042–044`):**
  * **Alue A ($s = 1$, erilliset peitteet):** Puhdas subadditiivisuus — `add_dsum` pätee aina (AM–GM).
  * **Alue B ($s > 1, b < 1$, osittainen päällekkäisyys ilman sisältymistä):** Rikkoutuminen on väistämättä **ikkunoitua** äärellisellä välillä $[q_2^-, q_2^+]$, kun $q_1 > q_1^* = [b^b(1-b)^{1-b}]^{-1/(s-1)}$. Pysyvää rikkoutumista ei esiinny, koska $g(q_2) \to 0$ molemmissa päissä (`044`). Symmetrinen ehto $q_1=q_2=q$ rikkoutuu heti, kun $q > 2^{1/(s-1)}$.
  * **Alue C ($b = 1$, sisältyminen $w_{\text{sum}} = w_2$):** Ainoa **pysyvän rikkoutumisen** tapaus ($q_2 > q_1/(q_1^a - 1)$).
* **Uniformin vakion divergenssi (`045`):** Homogeenisuuden $g(\lambda q_1, \lambda q_2) = \lambda^{s-1} g(q_1, q_2)$ vuoksi äärellistä uniformia weak-subadditiivisuusvakiota $C_{\min}(a,b) = \sup_{q_1,q_2\ge 2} g$ **ei ole olemassa** ($C_{\min} = \infty$ aina, kun $s > 1$).
* **Eksakti skaalauslaki ja binäärientropiavakio $\kappa$ (`046–047`):** Rajoitetulle aakkoskoolle $q_i \le Q$ saadaan **korjattu eksakti tulos (`047`, korjasi vuoron `046` kaavan $h(b)$)**:
  $$C_{\min}(a,b;Q) = \kappa\, Q^{s-1}, \qquad \kappa = h(a) = a^a(1-a)^{1-a} = 2^{-H_2(a)},$$
  joka pätee **eksaktisti** kaikilla $Q \ge Q_0 = 2(1-a)/a$ (varmennettu numeerisesti $\Delta(2,3,7) + \Delta(3,3,4)$ -parilla seitsemällä päällekkäisyysasteella).
* **Ei-Coxeter-monikulmiot ja muodosta riippumattomuus (`048–050`):** Hyperbolisen suorakulmion mahdottomuus korjattiin (`049`, kulmasumma $< 2\pi$); Sommervillen kaavoilla rakennetuilla kahdella eri muotoisella hyperbolisella **suorakulmaisella viisikulmiolla** ($w \approx 2{,}70$, $a = 2/3$) saatiin identtinen $\kappa \approx 0{,}529$, mikä osoittaa $\kappa$:n riippuvan vain suhteellisesta leveydestä $a$.
* **Yleinen preflat-teoreema M0 ja $\kappa$-vertailu (`051–052`):** Kirjallisuuden preflat-teoria (Eto 2026, Proposition 3.7) antaa kaikille preflateille (muodosta riippumatta) heikennetyn summalain
  $$R_y(S+T) \le 2\max\bigl(R_y(S), R_y(T)\bigr) \iff F(S+T; y) \le \max\bigl(F(S;y), F(T;y)\bigr) + w(y)\log 2.$$
  Konkreettisessa vertailussa (`052`, $\Delta(2,3,7)$ + suorakulmainen viisikulmio, $W_{\text{sum}} = 2{,}8$, $q=4$) yleinen M0-raja antaa löysän ylärajan $8{,}191$ (todellinen $5{,}6$), kun taas $\kappa$-tarkennus antaa $C_{\min}(4) \approx 0{,}77 < 1$ ja eksplisiittisen kynnyksen.

### D. Vahvan väitteen koettelu Crofton-leveyden ulkopuolelta (`053–057`, REX 0.2.0)
* **Tutkimuskysymyksen rajaus (`053`):** Testattiin, onko olemassa hyperbolista preflatia, joka ei redusoidu Crofton-leveyteen $W_C$ ja jonka `add_dsum`-rikkoutumiskynnys eroaa Crofton-leveyden kynnyksestä (Coxeter-kasvunopeus suljettu pois L1-auditoinnin `039` perusteella). Samalla selkeytettiin, etteivät M0 (universaali yläraja $+ w\log 2$) ja M2/M3 (Crofton-spesifinen eksakti tarkennus $\kappa = 2^{-H_2(a)}$) ole keskenään ristiriidassa.
* **Kandidaattien kartoitus (`054`):** Eton (2026) mainitsema *Grothendieck-funktionaali* osoittaa preflat-luokan ulottuvan Crofton-tyyppisten funktionaalien ulkopuolelle **aritmeettisessa** kontekstissa, mutta ei tarjoa suoraan hyperbolista preflatia. Muodostettiin alustavat väitteet **V1** (ei tunneta muuta hyperbolista preflatia kuin $W_C$), **V2 / I1** (hyperbolinen keskileveys kandidaattina) ja **V3 / I2** (hyperbolinen tilavuus ja pinta-ala negatiivisena kontrollina) sekä sivupolku **Grothendieck-tyyppisestä hyperbolisesta preflatista**.
* **V2:n hylkäys (`055`, `KOETTELE V2`):** Hyperbolinen keskileveys (*mean width*) **kaatui EPR-parin arvoon ja translaatioinvarianssin puutteeseen**. Preflat-aksioomat on muotoiltu Eto (2026):ssa euklidiselle tasolle $\mathbb{R}^2$; hyperbolisessa avaruudessa suuntien yli integrointi ei ole translaatioinvarianttia, ja hyperbolisessa geometriassa on useita keskenään yhteensopimattomia leveyskäsitteitä (Santaló, Fillmore, Lassak, Leichtweiss — esim. Santalón leveys määritellään pistekohtaisesti tukihyperplaanin ja ortogonaalisen hyperplaanin etäisyytenä). Kahden pisteen konfiguraatiolle hyperbolinen keskileveys ei anna yhdenmukaisesti EPR-parin arvoa $d_{\mathbb{H}}(p,q)\log q$.
* **Kirjaus ja jatkoasetelma (`056–057`):** V2:n kaatuminen **vahvistaa osittain väitettä V1** (keskileveyden osalta). V3 (tilavuus/pinta-ala) on vielä testaamatta, ja seuraavaksi erottavaksi kysymykseksi nostettiin, onko olemassa **Crofton-leveyden muunnelmia** (eri painotuksilla tai mittakentillä), jotka toteuttavat preflat-aksioomat eri kynnyksellä. Grothendieck-tyyppisen hyperbolisen preflatin paluuehto täsmennettiin: aktivoituu vasta, jos V3 pitää eikä Crofton-muunnelmia löydy.

### E. Minimimallien ja REX-väitteiden kirjanpito (`001–057`)
| Tunnus | Määritelmä ja oletukset | Tila & kattavuus (`057`) |
| :--- | :--- | :--- |
| **M0 (yleinen preflat)** | $F(S+T;y) \le \max(F(S;y),F(T;y)) + w(y)\log 2$ | **Yleinen, muodosta riippumaton** tulos kaikille preflateille (`051`, Eto Prop. 3.7). |
| **M1 (Coxeter-riippumattomuus)** | $\Delta(2,3,7)$, $F=0{,}3$, $F_{\text{growth}} \equiv \log\tau$ | **Auditoitu & rajattu (`037–039`):** $F=0{,}3$ ei kokonaisluku-$q$; Coxeter-silta suljettu pois vahvasta väitteestä. |
| **M2 (rajoitettu aakkoskoko)** | Puhdas Crofton, 2 komponenttia, $2 \le q_i \le Q$ | **Eksakti (`045, 047`):** $C_{\min}(Q) = \kappa Q^{s-1}$ kaikilla $Q \ge Q_0 = 2(1-a)/a$. |
| **M3 (normalisoitu $\kappa$)** | $\kappa = h(a) = 2^{-H_2(a)}$, $a = w_1/w_{\text{sum}}$ | **Eksakti M2:n sisällä (`047–050`);** muodosta riippumaton, riippuu vain $a$:sta. |
| **V1 (Croftonin ainutlaatuisuus)** | Ei tunneta muuta hyperbolista preflatia kuin $W_C$ | **Osittain vahvistettu (`055–057`):** keskileveys ei kelpaa; V3 ja Crofton-muunnelmat yhä avoimia. |
| **V2 / I1 (hyp. keskileveys)** | Hyperbolinen keskileveys erillisenä preflatina | **Kaatunut (`055`):** ei translaatioinvarianssia eikä EPR-parin arvoa $d_{\mathbb{H}}(p,q)\log q$. |
| **V3 / I2 (tilavuus & pinta-ala)** | Hyperbolinen tilavuus ja pinta-ala eivät toteuta preflat-aksioomia | **Testaamatta (`054, 056–057`):** seuraava negatiivinen kontrolli (`KOETTELE V3`). |

## 3. Hylätyt, kumotut ja korjatut linjat
* **006-A:** Itseisarvollinen intervalli $|d^2|^{1/2}\log d$ (rikkoo kausaalisuuden ja kolmioepäyhtälön).
* **006-D (kumottu `007`):** Avaruudellisten parien summa (ei redusoidu euklidiseen keskileveyteen $\ge 3$ pisteelle).
* **007-a:** Kausaalinen timantti / rajaus (rikkoo Lorentz-invarianssin).
* **008-A & 008-B:** Avaruudellinen halkaisija (liian karkea) ja nollasuuntien $\sqrt{W_+ W_-}$ (kolmiolla $1{,}366 \neq 1{,}5$).
* **010-$W_1$ (korvattu `011`):** Hyperbolinen quermassintegraali $W_1$ korvattiin kanonisella Crofton-leveydellä $W_C$.
* **034/036 (korjattu `039`):** Oletus $\tau(G_1\times G_2)=\tau_1\tau_2$ kumottu (oikea: $\max(\tau_1,\tau_2)$); $F=0{,}3$ ei toteudu kokonaisluku-$q$:lla.
* **040–041 (korjattu `042`):** L3-taulukon $w_{\text{sum}}=1{,}5$ vs. $1{,}25$ -laskuvirhe korjattu yleisellä kaavalla.
* **045:** Äärellinen uniformi $C_{\min}$ rajoittamattomille $q$:ille mahdoton ($C_{\min} = \infty$ aina, kun $s>1$).
* **046 (korjattu `047`):** $\kappa = h(b)$ korjattu muotoon $\kappa = h(a)$ ($a = w_1/w_{\text{sum}}$).
* **048 (korjattu `049`):** Hyperbolista 4-kulmaista suorakulmiota ei ole olemassa; korvattu suorakulmaisella viisikulmiolla.
* **054–055 (V2 / I1 kaatunut `055`):** Hyperbolinen keskileveys (*mean width*; Santaló, Fillmore, Lassak, Leichtweiss) ei kelpaa erilliseksi hyperboliseksi preflatiksi, koska se ei ole translaatioinvariantti eikä toteuta EPR-parin arvoa $d_{\mathbb{H}}(p,q)\log q$.

## 4. Keskeiset lähteet ja formalisaatiot
* **Tokuhiro Eto (2026):** *The Integers We Thought We Knew: Arithmetic Tensor Geometry through the Proofs of Alpöge and OpenAI* (arXiv:2612.39031, Lean — preflat vs. flat, Proposition 3.7 heikennetyt summalait, aritmeettinen Grothendieck-funktionaali).
* **smithian-rr/atg & smithian/atg (2026):** *Crofton Tensor Geometry: Hyperbolic Phase Shifts, Cut-Capacity Cones, and Modulo-$p^q$ Slice-Rank Rigidity in Lean 4*.
* **Sekinal/atg-theory (Chapter V):** *Hyperbolic Tensor Geometry* ($\le 4$ pistettä; koko taso avoin).
* **Knoerr (2026):** *Hadwiger's Theorem on hyperbolic space* & *Monotone Hadwiger Theorems on Spherical and Hyperbolic Convex Sets*.
* **Bernig, Faifman & Solanes (2022):** *Crofton formulas in pseudo-Riemannian space forms* (Compositio Mathematica — jakautumat, signatuuririippumattomuus).
* **Hyperboliset leveyskäsitteet (Santaló, Fillmore, Lassak, Leichtweiss; Böröczky ym. 2025):** Hyperbolisen avaruuden leveysfunktioiden epäyhtenäisyys ja translaatioinvarianssin puute (`009–010`, `055`).
* **Funk-geometria (tammikuu 2026):** *Cauchy's Surface Area Formula in the Funk Geometry*.
* **NumberDB / Kellerhals & Liechti (2023) / Howarth & Nagnibeda (2025):** Hyperbolisten Coxeter-kolmioryhmien kasvunopeudet ($\Delta(2,3,7)$ Lehmerin luku, $\Delta(3,3,4) \approx 1{,}401268$).
* **Sommerville / hyperbolinen trigonometria:** Suorakulmaisten hyperbolisten viisikulmioiden sivukaavat.
* **hexagonmath.org (joulukuu 2026):** *Berger masses, Cayley–Menger determinants and cross-ratios in the geometry of tensor prices*.

## 5. Rinnakkaiset avoimet paluupisteet (katso `DECISION_TREE.md`)
* **Polku 1 (sivupolut):** **1a** Funk-geometrian Crofton-kaava; **1b** pseudoriemannin Crofton-jakautumat (Bernig–Faifman–Solanes 2022); **1c** monotoniset Hadwiger-lauseet; **1d** hyperbolinen Ambartzumian–Pleijel-identiteetti.
* **Alaprojektit Polun 2 varrella:** Grothendieck-tyyppinen hyperbolinen preflat (paluuehto vuorosta `057`: aktivoituu vasta, jos V3 pitää eikä Crofton-muunnelmia löydy), L1 reitti (a) (Coxeter-konjektuuri, `039`), pinta-alakynnyksen lasku (`033`), Gromov-normi & kvanttiresurssiteoria (`027`), ei-konveksit joukot / painotetut mitat (`044`), kaksikomponenttinen Minkowski-funktionaali $F=(F_{\text{space}}, F_{\text{time}})$ (`006/007`), Polku B (`016`), koko hyperbolinen taso $>4$ pistettä (`011`).

## 6. Avoimet askeleet (seuraava keskustelu)
1. **Välitön jatko — `KOETTELE V3` ja Crofton-leveyden muunnelmat (`056–057`):**
   * Tarkistetaan negatiivinen kontrolli **V3**: toteuttavatko hyperbolinen tilavuus ja pinta-ala EPR-parin arvon $F = d_{\mathbb{H}}(p,q)\log q$ ja additiivisuuden tensoritulossa (odotettu tulos: eivät toteuta, mikä rajaa kandidaattijoukkoa).
   * Kartoitetaan sen jälkeen **Crofton-leveyden muunnelmat** (eri painotuksilla tai mittakentillä): toteuttaako jokin muunnelma preflat-aksioomat niin, että sen `add_dsum`-kynnys eroaa kanonisesta Crofton-leveydestä $W_C$? Jos ei, aktivoidaan paluuehdon mukaisesti **Grothendieck-tyyppisen hyperbolisen preflatin** tarkastelu.
2. **Koneellinen ja formaali yhteismitallisuustarkistus (`042–052`, Colab/Python):**
   * Tarkistetaan M0-teoreeman ($F(S+T) \le \max(F_1,F_2) + W_{\text{sum}}\log 2$; erotettava operaatiot $+$ ja $\oplus$ sekä Eton Proposition 3.7:n tarkat lisäehdot) ja M2/M3-mallin ($g = q_1^a q_2^b/(q_1+q_2)$, joka olettaa $F_{\text{sum}} = F_1 + F_2$) välinen tarkka suhde, sekä selkeytetään vuoron `052` merkintä ($Q_0 = 2(1-a)/a$ eksaktiuskynnyksenä vs. $Q_{\text{crit}} = \kappa^{-1/(s-1)}$ rikkoutumiskynnyksenä).
   * Lasketaan Pythonilla/Colabissa todellinen hyperbolisen yhdisteen $\operatorname{conv}(P_1 \cup P_2)$ ympärysmitta ja $W_{\text{sum}}$ konkreettisille päällekkäisille kärkipisteille (tähän asti $W_{\text{sum}}$ on valittu havainnollisena parametrina kuten $1{,}5$ tai $2{,}8$).
3. **Yleistys $N \ge 3$ komponenttiin:** Tutkitaan, miten kolmijako (Alueet A, B, C) ja entropiavakio $\kappa = 2^{-H_2(a)}$ yleistyvät $N$ päällekkäiselle hyperboliselle konfiguraatiolle (Shannonin $N$-osainen entropia $2^{-H(a_1,\dots,a_N)}$?).
4. **Sillan rakentaminen takaisin Minkowskin metriikkaan (Vaihe 3 tai Polku 1a/1b):** Tutkitaan joko (i) siirtyykö M0-tyyppinen heikennetty preflat-summalaki **Funk-geometriaan (Polku 1a)** tai **pseudoriemannin Crofton-jakautumiin (Polku 1b)**, tai (ii) miten aikamainen komponentti $F_{\text{time}}$ kytketään rinnalle kaksikomponenttisessa Minkowskin teoriassa.

## 7. Työskentelyperiaate: Umpikujat, uudelleenmuotoilu ja uuden matematiikan luonnostelu
Tämä on tutkiva kehitysohjelma, ei pelkkä kirjallisuuskatsaus. Valmista, suoraan sovellettavaa matematiikkaa ei todennäköisesti ole vielä olemassa. Jos tutkimus törmää umpikujaan tai rakenteelliseen esteeseen (kuten tunnettujen aksioomien rikkoutumiseen), **älä pysähdy pelkkään "tämä on avoin ongelma" -toteamukseen**, vaan siirry tutkivaan ja konstruktiiviseen moodiin:

1. **Tavoitteen tai esitystavan uudelleenmuotoilu:** Arvioi, vaatiiko este nykyisen käsitteen (esim. Crofton-leveyden tai summalain) vaihtamista uuteen esitystapaan, heikennettyyn/muokattuun aksioomajoukkoon tai kokonaan uuden matemaattisen objektin määrittelemiseen.
2. **Rohkeat ja epäintuitiiviset kokeilut:** Ehdota avoimesti myös ratkaisuja, jotka eivät ensisilmäyksellä näytä intuitiivisesti oikeilta tai vakiintuneen teorian mukaisilta (esim. poikkeavat mitta-, allekirjoitus-, normalisointi- tai korvausrakenteet).
3. **Rakenneanalogiat muilta aloilta:** Hae aktiivisesti innovatiivisia analogioita sekä euklidisen ja hyperbolisen geometrian että lineaaristen ja epälineaaristen systeemien matemaattisista työkaluista (esim. integraaligeometria, kartio- ja operaattoriduaalisuus, tropikaalinen / max-plus-algebra, epälineaarinen analyysi, geodeettiset virtaukset, subadditiivinen ergoditeoria, termodynaaminen formalismi, faasisiirtymät ja renormalisointi).
4. **Episteeminen kuri ja testattavuus:** Erota aina selkeästi toisistaan *(a) vakiintunut/kirjallisuudesta löytyvä tulos* ja *(b) oma spekulatiivinen konstruktio tai analogia*. Liitä jokaiseen uuteen ehdotukseen vähintään yksi konkreettinen pienois- tai vastaesimerkki (esim. 2–4 pisteen konfiguraatio tai laskettava rajatapaus), jolla idea voidaan välittömästi testata tai kumota.
