# CURRENT_STATE — Aritmeettinen tensorigeometria Minkowskin metriikassa

**Päivitetty:** 2026-12-25 (merkinnät 001–028)
**Projekti:** `ARITHMETIC_TENSOR_GEOMETRY_IN_MINKOWSKI_METRIC`
**Repository:** `stochastic-philosophy/atg-minkowski`

## 1. Tutkimuskysymys ja nykyinen linjaus (Polku 2)
Alkuperäinen kysymys oli, voidaanko OpenAI:n (2026) euklidisen aritmeettisen tensorigeometrian (ATG) viitekehys — sijoitetut tensorit, geometrinen hintafunktionaali $F(T;x)$, keskileveyslaki ja yhteys Strassenin asymptoottiseen spektriin — yleistää indefiniittiin Minkowskin metriikkaan.

Merkinnöissä `025–026` tutkimus saavutti strategisen haarautumiskohdan ja **valitsi ensisijaiseksi linjaksi Polun 2 (tavoitteen uudelleenmuotoilu)**: sen sijaan, että hyperbolinen Crofton-leveys yritettäisiin pakottaa toteuttamaan Strassenin summalaki (`add_dsum`), hyväksytään sen *preflat*-luonne tutkimustuloksena ja kehitetään hyperboliselle tensorigeometrialle **itsenäinen preflat-spektri- ja resurssiteoria**. Polku 1 (Funk-geometria, pseudoriemannin Crofton-jakautumat, monotoniset Hadwiger-lauseet ja Ambartzumian–Pleijel-identiteetti) säilytetään avoimina paluupisteinä päätöspuussa.

## 2. Mitä on varmistettu, kartoitettu ja muotoiltu (001–028)
* **Vaihe 1 (004):** Euklidinen ydin ja neljä peruslakia (paikallinen monotonisuus, additiivisuus tensoritulossa, uudelleenryhmittelyinvarianssi, EPR-parin arvo) sekä keskileveyslaki ja summalaki (Strassen-yhteys) kirjattu auki.
* **Suora pseudo-euklidinen korvaus ei toimi (005):** Peruslait 1–3 ovat metriikasta riippumattomia ja säilyvät, mutta EPR-arvo, keskileveyslaki ja Strassen-yhteys rikkoutuvat $d^2 = \Delta x^2 - \Delta t^2$ -metriikassa.
* **Kandidaatti D kumottu (006–007):** Parien summaan perustuva avaruudellinen kustannusfunktionaali toimii 2 pisteelle, mutta antaa 3 kollineaariselle pisteelle $4\log_2 q$ (pitäisi olla $2\log_2 q$) ja tasasivuiselle kolmiolle $3$ (pitäisi olla $3/2$).
* **Rakenteellinen este (007–008):** Avaruudellisten yksikkösuuntien hyperboloidi $\mathbb{H}^n$ on ei-kompakti (Cauchyn integraali hajaantuu), kun taas kompaktit nollasuunnat eivät riitä määräämään $\ge 2$D-geometriaa.
* **Kurssinkorjaus hyperboliseen Crofton-leveyteen (009–012):** Hyperbolisessa Hadwigerin lauseessa (Knoerr 2026) quermassintegraali $W_1$ ei ole keskileveys. Sen sijaan hyperbolinen tensorigeometria (Lean 4: `smithian-rr/atg`, `Sekinal/atg-theory`) käyttää **Crofton-leveyttä** $W_C(S)$ Liouville–Santaló-mitalla (`croftonDist = dist`, $\mathrm{SL}_2(\mathbb{R})$-invariantti; kolmiolle puoliympärysmitta, neliölle $2L$).
* **Summalaki (`add_dsum`) on itsenäinen aksiooma (013–015):** Eto (2026) osoittaa, että Crofton-tyyppinen funktionaali on *preflat* muttei automaattisesti *flat* (rikkoo kahden alkuluvun estimaatin). Leanissa `CroftonSpectralSystem.add_dsum` vaatii ehdon `0 < croftonWidth`.
* **Polku A, hyperbolinen neliö ja geometrinen luokittelu (016–023):**
  * Hyperboliselle säännölliselle neliölle (`hypRegularSquare`, $s=600$, $L \approx 12{,}1007$, $D_{\text{diag}} \approx 12{,}7939$, $d^* = 356$) saadaan $W_C \approx 24{,}2014 > 0$.
  * Erillisille konvekseille peitteille $W_C$ on additiivinen ($W_{\text{sum}} = W_1 + W_2$); leikkaaville peitteille $W_C$ on subadditiivinen ($W_{\text{sum}} < W_1 + W_2$).
  * Säännöllisen hyperbolisen $k$-gonin Crofton-leveys on $W_C(k,\theta) = k \cosh^{-1}\!\left(\frac{\cos(\pi/k)}{\sin(\theta/2)}\right)$ ($4 \le k$ Leanissa; $k=3$ kautta `croftonWidth_triple`).
* **Päällekkäisen kolmion ja neliön rikkoutumislaskelma (024):** Yhtä suuren Crofton-leveyden konfiguraatioille ($w_1 = w_2 = 2$: kolmio $a = 4/3$, neliö $b = 1$) lähes päällekkäisellä sijoituksella ($w_{\text{sum}} = 2 + \varepsilon$) luonnoslaskelma antoi rikkoutumiskynnyksen $F \gtrsim 2\ln 2 \approx 1{,}386$. *(Tarkistushuomio: laskelmassa käytettiin suoran summan $\oplus$ kohdalla tensoritulon additiivisuutta $F(T_1 \oplus T_2) = F_1 + F_2$ ja likiarvoa $(2+\varepsilon)\ln 2$ tarkan kertoimen $\frac{2(2+\varepsilon)}{2-\varepsilon}\ln 2$ sijaan — varmennettava ennen lukitsemista.)*
* **Strateginen käänne Polulle 2 ja preflat-luokan formaali määrittely (025–027):**
  * **Preflat (Eto 2026):** Geometrinen funktionaali, joka toteuttaa Alpögen lait ilman summalakia. Jo preflat-lait pakottavat keskileveyslain ja kiinnittävät arvot tietyille neliötensoreille (mm. neljän kubitin klusteritila); summalaki pisteessä $R_y(0)=0$ pätee täsmälleen silloin, kun $y$ on subadditiivinen suorille summille (eli Strassenin spektripiste).
  * **Ehdotus hyperboliseksi spektriksi (027–028, spekulatiivinen konstruktio):** Pari $\mathcal{S}_H = (y, \delta(y))$, missä $y$ on preflat (esim. hyperbolinen Crofton-leveys) ja $\delta(y) = \inf\{F : \text{summalaki rikkoutuu funktionaalille } y\}$ on rikkoutumiskynnys, joka mittaa preflatin etäisyyttä flat-luokasta ja erottaa kaksi hallintoa (pienen $F$:n lähes-flat-alue vs. suuren $F$:n subadditiivinen alue).
* **Hyperboliset analogiat ja ensimmäinen Coxeter-testi (026–028):**
  * **Coxeter-ryhmien kasvunopeus:** Kasvufunktion submultiplikatiivisuus + Feketen lemma tuottavat spektrisäteeseen kytkeytyvän kasvunopeuden $\tau = 1/R$ (algebrallinen kokonaisluku). Testattu hyperbolisella kolmioryhmällä $\Delta(2,3,7)$ ($\tau \approx 1{,}17628$, pienin tunnettu Salem-luku): vertailu säännöllisten $k$-gonien Crofton-leveyksiin vahvisti, että analogia on **rakenteellinen** (submultiplikatiivisuus/subadditiivisuus → hyperbolinen spektriparametri), ei suora numeerinen verrannollisuus.
  * **Hyperbolinen tilavuus ja Gromov-normi:** Simplicial volume on additiivinen yhdistetyille summille ($\|M \# N\| = \|M\| + \|N\|$, "flat-referenssi") mutta aidosti subadditiivinen isometrisessä liimauksessa geodeettisia pintoja pitkin (Kuessner).
  * **Kvanttipunoutumisen resurssiteoria:** Punoutumisentropian subadditiivisuus $S(A\cup B) \le S(A)+S(B)$ ja resurssimonotonien additiivisuusesteet ovat rakenteellisesti suoraan rinnakkaisia `add_dsum`-kysymykselle.

## 3. Hylätyt ja kumotut linjat
* **006-A:** Itseisarvollinen intervalli $|d^2|^{1/2}\log d$ (rikkoo kausaalisuuden ja kolmioepäyhtälön).
* **006-D (kumottu 007:ssä):** Avaruudellisten parien summa (ei redusoidu euklidiseen keskileveyteen $\ge 3$ pisteelle).
* **007-a:** Kausaalinen timantti / rajaus (rikkoo Lorentz-invarianssin).
* **008-A & 008-B:** Avaruudellinen halkaisija (liian karkea) ja nollasuuntien $\sqrt{W_+ W_-}$ (kolmiolla $1{,}366 \neq 1{,}5$).
* **010-$W_1$ (korvattu 011:ssä):** Hyperbolinen quermassintegraali $W_1$ korvattiin kanonisella Crofton-leveydellä $W_C$.

## 4. Keskeiset lähteet ja formalisaatiot
* **Tokuhiro Eto (2026):** *The Integers We Thought We Knew: Arithmetic Tensor Geometry through the Proofs of Alpöge and OpenAI* (arXiv, Lean — preflat vs. flat -luokittelu).
* **smithian-rr/atg & smithian/atg (2026):** *Crofton Tensor Geometry: Hyperbolic Phase Shifts, Cut-Capacity Cones, and Modulo-$p^q$ Slice-Rank Rigidity in Lean 4*.
* **Sekinal/atg-theory (Chapter V):** *Hyperbolic Tensor Geometry* (yhtäaikainen Crofton-toteutus $\le 4$ pisteelle; koko taso avoin).
* **Knoerr (2026):** *Hadwiger's Theorem on hyperbolic space* & *Monotone Hadwiger Theorems on Spherical and Hyperbolic Convex Sets* (syyskuu 2026).
* **Bernig, Faifman & Solanes (2022):** *Crofton formulas in pseudo-Riemannian space forms* (Compositio Mathematica — jakautumat mittojen sijasta, signatuuririippumattomuus).
* **Funk-geometria (tammikuu 2026):** *Cauchy's Surface Area Formula in the Funk Geometry* (euklidinen, Minkowski, Hilbert ja hyperbolinen yhtenäisenä kehyksenä).
* **Kellerhals & Liechti (2023) / Howarth & Nagnibeda (2025):** Hyperbolisten Coxeter- ja kolmioryhmien kasvunopeudet, Salem-/Perron-luvut ja spektrisäteet.
* **Xu Binbin (2014/2026):** *On the Ambartzumian-Pleijel identity in hyperbolic geometry*.
* **hexagonmath.org (joulukuu 2026):** *Berger masses, Cayley–Menger determinants and cross-ratios in the geometry of tensor prices* (euklidinen keskileveys vs. hyperbolinen puoliympärysmitta).

## 5. Rinnakkaiset avoimet paluupisteet (katso `DECISION_TREE.md`)
* **Polku 1 (sivupolut paluupisteinä, jos Polku 2 ei tuota hedelmällistä teoriaa):**
  * **1a:** Funk-geometrian Crofton-kaava (yhtenäinen kehys euklidiselle ja Minkowskille).
  * **1b:** Pseudoriemannin Crofton-kaavat jakautumilla (Bernig–Faifman–Solanes 2022).
  * **1c:** Monotoniset Hadwiger-lauseet (syyskuu 2026).
  * **1d:** Hyperbolinen Ambartzumian–Pleijel-identiteetti.
* **Aiemmat avoimet haarat:** Kaksikomponenttinen/kompleksinen funktionaali $F=(F_{\text{space}}, F_{\text{time}})$ (006/007), Polku B (`CroftonSpectralSystem`-ehdolliset Strassen-rajat, 016), koko hyperbolisen tason hintafunktio $>4$ pisteelle (011), Eto (2026) -tyyppinen kahden alkuluvun rikkomus (018) sekä rajoitettu vain erillisten konfiguraatioiden / avaruudellisten hyperpintojen aliluokka (008/020).

## 6. Avoimet askeleet (seuraava istunto)
1. **Rikkoutumiskynnyksen $\delta(y)$ ja kohdan 024 formaali tarkistus (ensisijainen):** Ennen kuin hyperbolinen spektri $\mathcal{S}_H = (y, \delta(y))$ lukitaan, tarkistetaan tarkasti Eton (2026) ja OpenAI:n `main.tex`:n suoran summan ($\oplus$) sääntö erotettuna tensoritulon ($\otimes$) additiivisuudesta, ja testataan määritelmän hyvinmääriteltyisyys konkreettisella 3–4 pisteen konfiguraatiolla (tarvittaessa Python/Colab-laskelmalla).
2. **Coxeter-analogian laajennus ja spektrisuureiden järjestys (028:n suora jatko):** Lasketaan kasvunopeudet hyperbolisille ryhmille $\Delta(2,3,8)$, $\Delta(3,3,4)$ ja $\Delta(4,4,4)$ ja tutkitaan, tarjoavatko kasvunopeus, kombinatorinen kaarevuus tai kvanttiresurssiteorian additiivisuusesteet (esim. regularisoitu versio $E^\infty$) täsmällisemmän ehdokkaan hyperboliselle spektrille kuin pelkkä kynnysluku $\delta(y)$.
3. **Kaksikomponenttinen Minkowski-silta tai paluu Polulle 1 (ehto):** Jos $\mathcal{S}_H = (y, \delta)$ ei johda epätriviaaleihin alarajoihin tai vakaisiin algebrallisiin lakeihin, kokeillaan joko kvanttiresurssiteorian mukaista *regularisointia* ($\lim_{n\to\infty} \frac{1}{n} F(T^{\otimes n})$) tai palataan Polun 1a (Funk-geometria) / 1b (pseudoriemannin Crofton-jakautumat) kautta suoraan Minkowskin signatuuriin.

## 7. Työskentelyperiaate: Umpikujat, uudelleenmuotoilu ja uuden matematiikan luonnostelu
Tämä on tutkiva kehitysohjelma, ei pelkkä kirjallisuuskatsaus. Valmista, suoraan sovellettavaa matematiikkaa ei todennäköisesti ole vielä olemassa. Jos tutkimus törmää umpikujaan tai rakenteelliseen esteeseen (kuten tunnettujen aksioomien rikkoutumiseen), **älä pysähdy pelkkään "tämä on avoin ongelma" -toteamukseen**, vaan siirry tutkivaan ja konstruktiiviseen moodiin:

1. **Tavoitteen tai esitystavan uudelleenmuotoilu:** Arvioi, vaatiiko este nykyisen käsitteen (esim. Crofton-leveyden tai summalain) vaihtamista uuteen esitystapaan, heikennettyyn/muokattuun aksioomajoukkoon tai kokonaan uuden matemaattisen objektin määrittelemiseen.
2. **Rohkeat ja epäintuitiiviset kokeilut:** Ehdota avoimesti myös ratkaisuja, jotka eivät ensisilmäyksellä näytä intuitiivisesti oikeilta tai vakiintuneen teorian mukaisilta (esim. poikkeavat mitta-, allekirjoitus-, normalisointi- tai korvausrakenteet).
3. **Rakenneanalogiat muilta aloilta:** Hae aktiivisesti innovatiivisia analogioita sekä euklidisen ja hyperbolisen geometrian että lineaaristen ja epälineaaristen systeemien matemaattisista työkaluista (esim. integraaligeometria, kartio- ja operaattoriduaalisuus, tropikaalinen / max-plus-algebra, epälineaarinen analyysi, geodeettiset virtaukset, subadditiivinen ergoditeoria, termodynaaminen formalismi, faasisiirtymät ja renormalisointi).
4. **Episteeminen kuri ja testattavuus:** Erota aina selkeästi toisistaan *(a) vakiintunut/kirjallisuudesta löytyvä tulos* ja *(b) oma spekulatiivinen konstruktio tai analogia*. Liitä jokaiseen uuteen ehdotukseen vähintään yksi konkreettinen pienois- tai vastaesimerkki (esim. 2–4 pisteen konfiguraatio tai laskettava rajatapaus), jolla idea voidaan välittömästi testata tai kumota.
