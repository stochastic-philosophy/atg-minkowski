# CURRENT_STATE (2) — CURRENT STATE (2)

## Content
# CURRENT_STATE — Aritmeettinen tensorigeometria Minkowskin metriikassa

**Päivitetty:** 2026-12-25 (merkinnät 001–024)
**Projekti:** `ARITHMETIC_TENSOR_GEOMETRY_IN_MINKOWSKI_METRIC`
**Repository:** `stochastic-philosophy/atg-minkowski`

## 1. Tutkimuskysymys
Voidaanko OpenAI:n (2026) euklidisen aritmeettisen tensorigeometrian (ATG) viitekehys — sijoitetut tensorit, geometrinen hintafunktionaali $F(T;x)$, keskileveyslaki ja yhteys Strassenin asymptoottiseen spektriin — yleistää indefiniittiin Minkowskin metriikkaan (ja mahdollisesti kaarevaan aika-avaruuteen / yleisen suhteellisuusteorian sovelluksiin)?

## 2. Mitä on varmistettu ja kartoitettu (001–024)
* **Vaihe 1 (004):** Euklidinen ydin ja neljä peruslakia (paikallinen monotonisuus, additiivisuus tensoritulossa, uudelleenryhmittelyinvarianssi, EPR-parin arvo) sekä keskileveyslaki ja summalaki (Strassen-yhteys) kirjattu auki.
* **Suora pseudo-euklidinen korvaus ei toimi (005):** Peruslait 1–3 ovat metriikasta riippumattomia ja säilyvät, mutta EPR-arvo, keskileveyslaki ja Strassen-yhteys rikkoutuvat $d^2 = \Delta x^2 - \Delta t^2$ -metriikassa.
* **Kandidaatti D kumottu (006–007):** Parien summaan perustuva avaruudellinen kustannusfunktionaali toimii 2 pisteelle, mutta antaa 3 kollineaariselle pisteelle $4\log_2 q$ (pitäisi olla $2\log_2 q$) ja tasasivuiselle kolmiolle $3$ (pitäisi olla $3/2$).
* **Rakenteellinen este (007–008):** Avaruudellisten yksikkösuuntien hyperboloidi $\mathbb{H}^n$ on ei-kompakti (Cauchyn integraali hajaantuu), kun taas kompaktit nollasuunnat eivät riitä määräämään $\ge 2$D-geometriaa.
* **Kurssinkorjaus hyperboliseen Crofton-leveyteen (009–012):** Hyperbolisessa Hadwigerin lauseessa (Knoerr 2026) quermassintegraali $W_1$ ei ole keskileveys. Sen sijaan hyperbolinen tensorigeometria (Lean 4: `smithian-rr/atg`, `Sekinal/atg-theory`) käyttää **Crofton-leveyttä** $W_C(S)$ Liouville–Santaló-mitalla (`croftonDist = dist`, $\mathrm{SL}_2(\mathbb{R})$-invariantti; kolmiolle puoliympärysmitta, neliölle $2L$).
* **Summalaki (`add_dsum`) on itsenäinen aksiooma (013–015):** Eto (2026) osoittaa, että Crofton-tyyppinen funktionaali on *preflat* muttei automaattisesti *flat* (rikkoo kahden alkuluvun estimaatin). Leanissa `CroftonSpectralSystem.add_dsum` vaatii ehdon `0 < croftonWidth`.
* **Polku A ja hyperbolinen neliö (016–018):** Hyperboliselle säännölliselle neliölle (`hypRegularSquare`, $s=600$, $L \approx 12{,}1007$, $D_{\text{diag}} \approx 12{,}7939$, $d^* = 356$) saadaan $W_C \approx 24{,}2014 > 0$, ja kahden identtisen erillisen neliön tapauksessa `add_dsum` toteutuu triviaalisti.
* **Epäsymmetrinen testi ja geometrinen luokittelu (019–022):** Epäsymmetrinen testi (hyperbolinen kolmio + neliö) ja Lean-työkalujen kartoitus jakoivat konfiguraatiot kahteen luokkaan:
  1. *Erilliset konveksit peitteet:* $W_C$ on additiivinen ($W_{\text{sum}} = W_1 + W_2$) ja `add_dsum` toteutuu.
  2. *Leikkaavat konveksit peitteet:* $W_C$ on subadditiivinen ($W_{\text{sum}} < W_1 + W_2$, koska molempia leikkaava geodeettinen viiva lasketaan vain kerran), mikä voi rikkoa eksponentiaalisen spektripisteen subadditiivisuuden.
* **Säännölliset $k$-gonit (023):** Hyperbolisen säännöllisen $k$-gonin Crofton-leveys on $W_C(k,\theta) = k \cosh^{-1}\!\left(\frac{\cos(\pi/k)}{\sin(\theta/2)}\right)$ ($4 \le k$ formalisoitu Leanissa; $k=3$ kautta `croftonWidth_triple`). Hyperbolinen kaarevuus $-1$ hidastaa $W_C$:n kasvua suhteessa euklidiseen tapaukseen, mutta suuremman $k$:n "pyöreämmät" monikulmiot ovat alttiimpia päällekkäisten peitteiden subadditiivisuudelle.
* **Osittain päällekkäisen kolmion ja neliön rikkoutumislaskelma (024):** Yhtä suuren Crofton-leveyden konfiguraatioille ($w_1 = w_2 = 2$: tasasivuinen kolmio $a = 4/3$, neliö $b = 1$) lähes päällekkäisellä sijoituksella ($w_{\text{sum}} = 2 + \varepsilon$) `add_dsum`-rikkoutuminen syntyy jo äärellisellä kynnyksellä $F \gtrsim 2\ln 2 \approx 1{,}386$. *(Tarkistushuomio seuraavaan istuntoon: kohdan 024 luonnoslaskelmassa käytettiin suoran summan $\oplus$ kohdalla additiivisuutta $F(T_1 \oplus T_2) = F_1 + F_2$ — joka varsinaisissa aksioomissa kuuluu tensoritulolle $\otimes$ — sekä likiarvoa $(2+\varepsilon)\ln 2$ tarkan kertoimen $\frac{2(2+\varepsilon)}{2-\varepsilon}\ln 2$ sijaan; nämä on syytä verifioida tarkasti ennen johtopäätösten lukitsemista.)*

## 3. Hylätyt ja kumotut linjat
* **006-A:** Itseisarvollinen intervalli $|d^2|^{1/2}\log d$ (rikkoo kausaalisuuden ja kolmioepäyhtälön).
* **006-D (kumottu 007:ssä):** Avaruudellisten parien summa (ei redusoidu euklidiseen keskileveyteen $\ge 3$ pisteelle).
* **007-a:** Kausaalinen timantti / rajaus (rikkoo Lorentz-invarianssin).
* **008-A & 008-B:** Avaruudellinen halkaisija (liian karkea) ja nollasuuntien $\sqrt{W_+ W_-}$ (kolmiolla $1{,}366 \neq 1{,}5$).
* **010-$W_1$ (korvattu 011:ssä):** Hyperbolinen quermassintegraali $W_1$ korvattiin kanonisella Crofton-leveydellä $W_C$.

## 4. Keskeiset lähteet ja formalisaatiot
* **Tokuhiro Eto (2026):** *The Integers We Thought We Knew: Arithmetic Tensor Geometry through the Proofs of Alpöge and OpenAI* (arXiv, Lean).
* **smithian-rr/atg & smithian/atg (2026):** *Crofton Tensor Geometry: Hyperbolic Phase Shifts, Cut-Capacity Cones, and Modulo-$p^q$ Slice-Rank Rigidity in Lean 4*.
* **Sekinal/atg-theory (Chapter V):** *Hyperbolic Tensor Geometry* (yhtäaikainen Crofton-toteutus $\le 4$ pisteelle; koko taso avoin).
* **Knoerr (2026):** *Hadwiger's Theorem on hyperbolic space*.

## 5. Rinnakkaiset avoimet paluupisteet
Katso `DECISION_TREE.md`: mm. kaksikomponenttinen/kompleksinen funktionaali $F=(F_{\text{space}}, F_{\text{time}})$ (006/007), Polku B (`CroftonSpectralSystem`-ehdolliset Strassen-rajat, 016), koko hyperbolisen tason hintafunktio $>4$ pisteelle (011), Eto (2026) -tyyppinen kahden alkuluvun rikkomus (018) sekä rajoitettu vain erillisten konfiguraatioiden / avaruudellisten hyperpintojen aliluokka (008/020).

## 6. Avoimet askeleet (seuraava istunto)
1. **Kohdan 024 tarkistus ja formalisointi (kriittinen välitarkistus):** Tarkistetaan tarkasti, miten suoran summan $T_1 \oplus T_2$ sijoitus (yhteinen $y$ vs. yhdistetty pistejoukko) ja `CroftonSpectralSystem.add_dsum` on määritelty Leanissa ja Eto (2026):ssa, ja erotetaan $F$:n tensoritulo-additiivisuus ($\otimes$) suoran summan ($\oplus$) käyttäytymisestä. Samalla voidaan laskea numeerisesti eksakti hyperbolinen yhdisteen ympärysmitta Colabissa / Pythonissa.
2. **Alkulukurikkomuksen kartoitus:** Selvitetään, miten Eton (2026) kahden alkuluvun rikkomus liittyy geometriseen päällekkäisyyteen tai Crofton-leikkausrank-integraaliin.
3. **Kaksikomponenttisen Minkowskin funktionaalin paluu (Vaihe 3):** Nyt kun hyperbolisen avaruudellisen sektorin (`Crofton` + `add_dsum`) rajoite on tunnistettu, palataan kysymykseen aikamaisesta komponentista $F_{\text{time}}$ ja kausaalisen eristyksen roolista täydessä Lorentz-kovariantissa teoriassa.

## 7. Työskentelyperiaate: Umpikujat, uudelleenmuotoilu ja uuden matematiikan luonnostelu

Tämä on tutkiva kehitysohjelma, ei pelkkä kirjallisuuskatsaus. Valmista, suoraan sovellettavaa matematiikkaa ei todennäköisesti ole vielä olemassa. Jos tutkimus törmää umpikujaan tai rakenteelliseen esteeseen (kuten tunnettujen aksioomien rikkoutumiseen), **älä pysähdy pelkkään "tämä on avoin ongelma" -toteamukseen**, vaan siirry tutkivaan ja konstruktiiviseen moodiin:

1. **Tavoitteen tai esitystavan uudelleenmuotoilu:** Arvioi, vaatiiko este nykyisen käsitteen (esim. Crofton-leveyden tai summalain) vaihtamista uuteen esitystapaan, heikennettyyn/muokattuun aksioomajoukkoon tai kokonaan uuden matemaattisen objektin määrittelemiseen.
2. **Rohkeat ja epäintuitiiviset kokeilut:** Ehdota avoimesti myös ratkaisuja, jotka eivät ensisilmäyksellä näytä intuitiivisesti oikeilta tai vakiintuneen teorian mukaisilta (esim. poikkeavat mitta-, allekirjoitus-, normalisointi- tai korvausrakenteet).
3. **Rakenneanalogiat muilta aloilta:** Hae aktiivisesti innovatiivisia analogioita sekä euklidisen ja hyperbolisen geometrian että lineaaristen ja epälineaaristen systeemien matemaattisista työkaluista (esim. integraaligeometria, kartio- ja operaattoriduaalisuus, tropikaalinen / max-plus-algebra, epälineaarinen analyysi, geodeettiset virtaukset, subadditiivinen ergoditeoria, termodynaaminen formalismi, faasisiirtymät ja renormalisointi).
4. **Episteeminen kuri ja testattavuus:** Erota aina selkeästi toisistaan *(a) vakiintunut/kirjallisuudesta löytyvä tulos* ja *(b) oma spekulatiivinen konstruktio tai analogia*. Liitä jokaiseen uuteen ehdotukseen vähintään yksi konkreettinen pienois- tai vastaesimerkki (esim. 2–4 pisteen konfiguraatio tai laskettava rajatapaus), jolla idea voidaan välittömästi testata tai kumota.
