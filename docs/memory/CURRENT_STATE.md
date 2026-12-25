# CURRENT_STATE — Aritmeettinen tensorigeometria Minkowskin metriikassa

**Päivitetty:** 2026-12-25 (merkinnät 001–024)
**Projekti:** `ARITHMETIC_TENSOR_GEOMETRY_IN_MINKOWSKI_METRIC`
**Repository:** `stochastic-philosophy/atg-minkowski`

## 1. Tutkimuskysymys
Voidaanko OpenAI:n (2026) euklidisen aritmeettisen tensorigeometrian (ATG) viitekehys — sijoitetut tensorit, geometrinen hintafunktionaali $F(T;x)$, keskileveyslaki ja yhteys Strassenin asymptoottiseen spektriin — yleistää indefiniittiin Minkowskin metriikkaan (ja mahdollisesti kaarevaan aika-avaruuteen / yleisen suhteellisuusteorian sovelluksiin)?

## 2. Mitä on varmistettu (001–024)
* **Vaihe 1 (004):** Euklidinen ydin ja neljä peruslakia (paikallinen monotonisuus, additiivisuus tensoritulossa, uudelleenryhmittelyinvarianssi, EPR-parin arvo) sekä keskileveyslaki ja summalaki (Strassen-yhteys) kirjattu auki.
* **Suora pseudo-euklidinen korvaus ei toimi (005):** Peruslait 1–3 ovat metriikasta riippumattomia ja säilyvät, mutta EPR-arvo, keskileveyslaki ja Strassen-yhteys rikkoutuvat $d^2 = \Delta x^2 - \Delta t^2$ -metriikassa.
* **Kandidaatti D kumottu (006–007):** Parien summaan perustuva avaruudellinen kustannusfunktionaali toimii 2 pisteelle, mutta antaa 3 kollineaariselle pisteelle $4\log_2 q$ (pitäisi olla $2\log_2 q$) ja tasasivuiselle kolmiolle $3$ (pitäisi olla $3/2$).
* **Rakenteellinen este (007–008):** Avaruudellisten yksikkösuuntien hyperboloidi $\mathbb{H}^n$ on ei-kompakti (Cauchyn integraali hajaantuu), kun taas kompaktit nollasuunnat eivät riitä määräämään $\ge 2$D-geometriaa.
* **Kurssinkorjaus hyperboliseen Crofton-leveyteen (009–012):** Hyperbolisessa Hadwigerin lauseessa (Knoerr 2026) quermassintegraali $W_1$ ei ole keskileveys. Sen sijaan hyperbolinen tensorigeometria (Lean 4: `smithian-rr/atg`, `Sekinal/atg-theory`) käyttää **Crofton-leveyttä** $W_C(S)$ Liouville–Santaló-mitalla (`croftonDist = dist`, $\mathrm{SL}_2(\mathbb{R})$-invariantti; kolmiolle puoliympärysmitta, neliölle $2L$).
* **Summalaki (`add_dsum`) on itsenäinen aksiooma (013–015):** Eto (2026) osoittaa, että Crofton-tyyppinen funktionaali on *preflat* muttei automaattisesti *flat* (rikkoo kahden alkuluvun estimaatin). Leanissa `CroftonSpectralSystem.add_dsum` vaatii ehdon `0 < croftonWidth`.
* **Polku A ja hyperbolinen säännöllinen neliö (016–018):** Hyperboliselle säännölliselle neliölle (`hypRegularSquare`, $s=600$, $L \approx 12{,}1007$, $D_{\text{diag}} \approx 12{,}7939$, $d^* = 356$) saadaan $W_C \approx 24{,}2014 > 0$, ja kahden identtisen kausaalisesti eristetyn neliön tapauksessa `add_dsum` toteutuu triviaalisti ($\varphi_H(T) \le 2\varphi_H(T)$).
* **Geometrinen luokittelu erillisiin vs. leikkaaviin peitteisiin (019–022):** Epäsymmetrinen testi (kolmio $1{,}5L$ + neliö $2L$) ja Lean-kartoitus osoittavat, että `add_dsum`-ehdon käyttäytyminen määräytyy konveksien peitteiden keskinäisestä suhteesta:
  * **Luokka 1 (erilliset / additiiviset peitteet):** $W_C(T_1 \oplus T_2) = W_1 + W_2$ → `add_dsum` toteutuu.
  * **Luokka 2 (leikkaavat peitteet):** Crofton-leveys on aidosti subadditiivinen ($W_C < W_1 + W_2$), koska päällekkäisen alueen geodeettiset viivat lasketaan vain kerran.
* **Säännölliset hyperboliset $k$-gonit (023):** Kaava $W_C(k,\theta) = k \cosh^{-1}\!\left(\frac{\cos(\pi/k)}{\sin(\theta/2)}\right)$ osoittaa, että hyperbolinen kaarevuus $-1$ hidastaa Crofton-leveyden kasvua $k$:n myötä suhteessa euklidiseen tasoon. Suuremman $k$:n pyöreämmät monikulmiot ovat alttiimpia päällekkäisyyden subadditiivisuudelle.
* **Eksplisiittinen päällekkäisyysrikkomuksen kynnyslaskelma (024):** Tasasivuiselle kolmiolle ($a = 4/3 \Rightarrow W_C = 2$) ja neliölle ($b = 1 \Rightarrow W_C = 2$) lähes päällekkäisessä sijoituksessa ($w_{\text{sum}} = 2 + \varepsilon$) malliepäyhtälö $\exp(2F/(2+\varepsilon)) \le 2\exp(F/2)$ rikkoutuu rajan $\varepsilon \to 0$ kynnyksellä $F > 2\ln 2 \approx 1{,}386$.

### Huomioitava tarkistuskohde merkinnästä 024
Merkinnän `024` kynnyslaskelma vaatii kaksi täsmällistä tarkistusta ennen kuin sitä pidetään lopullisena vastaesimerkkinä:
1. **Suora summa ($\oplus$) vs. tensoritulo ($\otimes$):** Laskelmassa oletettiin $F(T_1 \oplus T_2) = F_1 + F_2$, vaikka additiivisuus kuuluu perusaksioomissa tensoritulolle $F(T_1 \otimes T_2) = F_1 + F_2$. Aidon suoran summan (ja Leanin `add_dsum`-ehdon) tarkka määritelmä on tarkistettava suoraan `smithian/atg`-koodista ja Eto (2026):sta.
2. **Eksakti algebrallinen kynnys arvolla $\varepsilon > 0$:** Epäyhtälö $\exp\!\left(\frac{2F}{2+\varepsilon}\right) > 2\exp\!\left(\frac{F}{2}\right)$ antaa eksaktiksi kynnykseksi $F > \frac{2(2+\varepsilon)}{2-\varepsilon}\ln 2$ (mikä suppenee arvoon $2\ln 2$, kun $\varepsilon \to 0$, mutta kasvaa nopeammin kuin tekstin likiarvo $(2+\varepsilon)\ln 2$, ja $\varepsilon \ge 2$ ei riko epäyhtälöä millään $F > 0$).

## 3. Hylätyt ja kumotut linjat
* **006-A:** Itseisarvollinen intervalli $|d^2|^{1/2}\log d$ (rikkoo kausaalisuuden ja kolmioepäyhtälön).
* **006-D (kumottu 007:ssä):** Avaruudellisten parien summa (ei redusoidu euklidiseen keskileveyteen $\ge 3$ pisteelle).
* **007-a:** Kausaalinen timantti / rajaus (rikkoo Lorentz-invarianssin).
* **008-A & 008-B:** Avaruudellinen halkaisija (liian karkea) ja nollasuuntien $\sqrt{W_+ W_-}$ (kolmiolla $1{,}366 \neq 1{,}5$).
* **010-W₁ (korvattu 011:ssä):** Hyperbolinen quermassintegraali $W_1$ korvattiin kanonisella Crofton-leveydellä $W_C$.

## 4. Keskeiset lähteet ja formalisaatiot
* **Tokuhiro Eto (2026):** *The Integers We Thought We Knew: Arithmetic Tensor Geometry through the Proofs of Alpöge and OpenAI* (arXiv:2612.39031, Lean).
* **smithian-rr/atg & smithian/atg (2026):** *Crofton Tensor Geometry: Hyperbolic Phase Shifts, Cut-Capacity Cones, and Modulo-$p^q$ Slice-Rank Rigidity in Lean 4* (8 `sorry`-vapaata moduulia, `hypRegularSquare`, `croftonWidth_triple`, `croftonWidth_convex_quad`, `idealCWThreshold k = k^k - k + 1`).
* **Sekinal/atg-theory (Chapter V):** *Hyperbolic Tensor Geometry* (yhtäaikainen Crofton-toteutus $\le 4$ pisteelle; koko taso avoin).
* **Knoerr (2026):** *Hadwiger's Theorem on hyperbolic space*.

## 5. Rinnakkaiset avoimet paluupisteet
Katso `DECISION_TREE.md`: mm. kaksikomponenttinen/kompleksinen funktionaali $F=(F_{\text{space}}, F_{\text{time}})$ (006/007), Polku B (`CroftonSpectralSystem`-ehdolliset Strassen-rajat, 016), koko hyperbolisen tason hintafunktio $>4$ pisteelle (011), Eto (2026) -tyyppinen kahden alkuluvun rikkomus (018) sekä rajoitettu avaruudellisten hyperpintojen varapolku (008).

## 6. Avoimet askeleet (seuraava istunto)
1. **Merkinnän 024 tiukka tarkistus ($\oplus$ vs. $\otimes$):** Tarkistetaan aidon suoran summan $T_1 \oplus T_2$ (samassa sijoituksessa $y$ vs. eri sijoituksissa) käyttäytyminen Crofton-tyyppisellä preflat-funktionaalilla ja toistetaan Eton (2026) kahden alkuluvun rikkomus tai eksplisiittinen päällekkäisyyslaskelma täsmällisellä algebralla / Python-koodilla Colabissa.
2. **Säännöllisten $k$-gonien kynnysarvot:** Verrataan Lean 4:n `idealCWThreshold k = k^k - k + 1` -tulosta ja hyperbolisten $k$-gonien ($k=3,4,5,6$) geometrisia kynnyksiä numeerisesti.
3. **Siirtymä Vaiheeseen 3 (kaksikomponenttinen Minkowskin funktionaali):** Kun hyperbolisen avaruudellisen sektorin (`Crofton` + `add_dsum`) rajat ovat tarkasti lukittu, palataan aikamaisen komponentin $F_{\text{time}}$ muotoiluun ja Lorentz-kovarianttiin kokonaisteoriaan.
