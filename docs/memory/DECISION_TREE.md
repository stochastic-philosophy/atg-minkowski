# DECISION TREE — ARITHMETIC_TENSOR_GEOMETRY_IN_MINKOWSKI_METRIC

**Kattavuus:** 001–057

Tilat: `chosen` (valittu), `unexplored` (avoin paluupiste), `dead_end` (hylätty/este), `superseded` (kumottu/korvattu).

## [006] Uuden geometrisen funktionaalin kandidaatit (A–D) (`clean/006.md`)
- **[dead_end] A:** Itseisarvollinen intervalli |d²|^(1/2) log d — *Kausaalinen rakenne katoaa ja kolmioepäyhtälö rikkoutuu rajusti*
- **[unexplored] B:** Etumerkillinen intervalli (reaalinen/imaginaarinen) — *Lorentz-skalaari, mutta additiivisuus ei siirry itseisarvolle*
- **[unexplored] C:** Kompleksinen / kaksikomponenttinen hinta F ∈ C tai (F_space, F_time) — *Lupaava; palaa esiin kohdassa 007 summalain vaatimuksena*
- **[superseded] D:** Avaruudellinen projektio / parien summa (kausaalinen kustannus) → `#007` — *Valittiin testattavaksi; kumottiin kohdassa 007 (≥3 pistettä ei redusoidu euklidiseen)*

## [007] D kaatuu laskuesimerkeillä → kolme avointa pääongelmaa (`clean/007.md`)
- **[chosen] Ongelma 1:** Minkowskin keskileveyden korvike (Lorentz-invariantti, euklidinen reduktio) → `#008` — *Koko rakennelman kulmakivi*
- **[unexplored] Ongelma 2:** Kaksikomponenttisen / kompleksisen summalain muotoilu — *Aikamainen komponentti tarvitaan estämään ilmaisten termien pinoaminen*
- **[unexplored] Ongelma 3:** Strassenin spektrin kompleksinen tai vektoriarvoinen laajennus — *Kompleksisuusteorian kysymys; odottaa ongelmia 1–2*
- **[dead_end] Timantti (a):** Kompaktisuus rajauksella (kausaalinen timantti) — *Rikkoo Lorentz-invarianssin: tulos riippuu valitusta timantista*

## [008] Minkowskin keskileveyden kandidaatit (A–D) + varasuunnitelma (`clean/008.md`)
- **[dead_end] A:** Avaruudellinen halkaisija max √d² — *Liian karkea: ei erota kollineaarisia ja ei-kollineaarisia konfiguraatioita*
- **[dead_end] B:** Nollasuuntien geometrinen keskiarvo √(W_+ W_-) — *Antaa kolmiolle 1,366 (euklidinen 1,5); nollasuunnat eivät määrää ≥2D-geometriaa*
- **[chosen] C:** Hyperbolinen integraaligeometria (Crofton-kaava & valuaatioteoria) → `#009` — *Ainoa Lorentz-invariantti ja geometrisesti rikas kandidaatti*
- **[unexplored] D:** Lepokoordinaatisto (T^μν) + euklidinen keskileveys — *Hajoaa degeneroituneissa tapauksissa; vain rajoitettuun käyttöön*
- **[unexplored] Varapolku:** Rajoitettu teoria (vain avaruudelliset hyperpinnat) — *Pragmaattinen varasuunnitelma (esim. holografiset siivut)*

## [010] Hyperbolinen Hadwigerin lause → virittäjien valinta (`clean/010.md`)
- **[superseded] W₁:** Ensimmäinen hyperbolinen quermassintegraali W₁ → `#011` — *Valittiin testattavaksi; kohdassa 011 todettiin Crofton-leveyden korvaavan W₁:n*
- **[dead_end] W_k / χ:** Muut quermassintegraalit (W_{n-1}) ja Eulerin karakteristika χ — *χ ei skaalaudu; kaarevuustermit dominoivat pienessä mittakaavassa*

## [011] Kurssinkorjaus: olemassa oleva hyperbolinen Crofton-leveys (Lean 4) (`clean/011.md`)
- **[chosen] Crofton W_C:** Hyperbolinen Crofton-leveys Liouville–Santaló-mitalla (SL₂(R)-invariantti) → `#012` — *Eksakti kalibrointi croftonDist = dist; todistettu ≤4 pisteelle*
- **[unexplored] Koko taso:** Kokonaisen hyperbolisen tason hintafunktion olemassaolo (>4 pistettä) — *Avoin ongelma Sekinal/atg-theory Chapter V:ssä*

## [013] Kausaalinen summalaki hyperbolisessa Crofton-kehyksessä (`clean/013.md`)
- **[chosen] add_dsum:** Lean-formalisaation CroftonSpectralSystem.add_dsum -rakenteen analyysi → `#014` — *Selvittää positiivisuusehdon ja summalain itsenäisyyden*
- **[unexplored] Kaus. konveks.:** Kausaalinen konveksisuus ja valuaatio-ominaisuus ilman translaatioinvarianssia — *Avoin lisärakenne-ehdokas summalain kytkemiseksi Crofton-mittaan*

## [016] Eteneminen ilman yleistä add_dsum-teoriaa: Polku A vs. Polku B (`clean/016.md`)
- **[chosen] Polku A:** Rajoitetut konfiguraatiot, joissa add_dsum todistettu (hypRegularSquare, 2 pistettä) → `#017` — *Valittu kohdassa 017: konkreettiset, tarkistettavat tulokset ensin*
- **[unexplored] Polku B:** Ehdolliset Strassen-rajat CroftonSpectralSystem-oletuksen alla — *Rinnakkainen linja; rakentuu Polun A tulosten päälle*
- **[unexplored] Yleinen teoria:** Yleinen karakterisaatio kaikille add_dsum-konfiguraatioille (Eto 2026) — *Aidosti avoin ongelma; dokumentoitu muttei pysäytä etenemistä*

## [018] Hyperbolinen neliö (s=600) läpäisee symmetrisen testin → epäsymmetriset testit (`clean/018.md`)
- **[chosen] Epäsymm. testi:** Epäsymmetrinen add_dsum-testi (kolmio + neliö) ja subadditiivisuuden analyysi → `#019` — *Toteutettu kohdissa 019–020: paljasti erillisten ja leikkaavien peitteiden jaon*
- **[unexplored] Alkulukurikkomus:** Eto (2026) -tyyppisen kahden alkuluvun rikkomuksen etsiminen hyperbolisissa konfiguraatioissa — *Testaa preflat- ja flat-luokkien rajaa hyperbolisella tasolla*

## [020] Geometrinen luokittelu: erilliset (additiivinen) vs. leikkaavat (subadditiivinen) peitteet (`clean/020.md`)
- **[chosen] Lean & k-gonit:** Numeerinen Lean-kartoitus ja säännölliset k-gonit (k=3–6) → päällekkäistesti → `#021` — *Toteutettu kohdissa 021–024; johti eksplisiittiseen rikkoutumiskynnykseen kohdassa 024*
- **[unexplored] Vain erilliset:** Rajoitettu hyperbolinen spektri vain erillisille (additiivisille) konfiguraatioille — *Turvallinen aliluokka, jossa W_C on additiivinen ja add_dsum toteutuu*

## [024] Päällekkäinen kolmio + neliö (w=2): rikkoutumiskynnys → strateginen tarkastelu (`clean/024.md`)
- **[chosen] Uusi suunta:** Vaihtoehtoisten kehysten ja tavoitteen uudelleenmuotoilun kartoitus → `#025` — *Käynnistetty kohdassa 025 GitHub Pages -arkiston julkaisun jälkeen*
- **[unexplored] Kaus. eristys:** Kausaalinen eristysehto tai rajoitettu leikkaus add_dsum-ehdon pelastamiseksi — *Tutkii, riittääkö kausaalinen eristys fysikaalisesti mielekkääseen hyperboliseen spektriin*
- **[unexplored] Vaihe 3: 2-komp.:** Paluu kaksikomponenttiseen Minkowskin funktionaaliin F = (F_space, F_time) — *Kytkee hyperbolisen avaruudellisen sektorin aikamaiseen komponenttiin*

## [025] Strateginen haarautuma: Polku 1 (uudet geometriat) vs. Polku 2 (preflat-spektri) (`clean/025.md`)
- **[chosen] Polku 2:** Tavoitteen uudelleenmuotoilu: itsenäinen preflat-spektriteoria ilman Strassenin add_dsum-ehtoa → `#026` — *Valittu kohdassa 026 ensisijaiseksi linjaksi; este tulkitaan hyperbolisen teorian ominaispiirteeksi*
- **[unexplored] Polku 1a: Funk:** Funk-geometria yhtenäisenä kehyksenä (euklidinen, Minkowski, Hilbert, hyperbolinen) — *Sivupolku (paluupiste 1): tammikuu 2026 Cauchy–Crofton-kaava Funk-geometriassa*
- **[unexplored] Polku 1b: Jakaut.:** Pseudoriemannin Crofton-kaavat jakautumilla (Bernig–Faifman–Solanes 2022) — *Sivupolku (paluupiste 2): muodollisesti signatuurista riippumaton Aleskerin Radon-muunnos*
- **[unexplored] Polku 1c: Monot.:** Monotoniset Hadwiger-lauseet hyperbolisilla konvekseilla joukoilla (syyskuu 2026) — *Sivupolku: monotonisten valuaatioiden kytkentä subadditiivisuuteen*
- **[unexplored] Polku 1d: A–P:** Hyperbolinen Ambartzumian–Pleijel-identiteetti vaihtoehtoisena Crofton-rakenteena — *Sivupolku: vaihtoehtoinen reitti Crofton-kaavaan ja isoperimetriseen epäyhtälöön*

## [027] Polku 2: Preflat-spektri S_H = (y, δ) ja kolme hyperbolista analogiaa (`clean/027.md`)
- **[chosen] Coxeter-testi:** Hyperbolisten Coxeter-ryhmien kasvunopeusanalogia (Δ(2,3,7) → 4 kolmioryhmää) → `#028` — *Laajennettu kohdissa 028–031: kasvunopeus τ ja geometrinen koko (W_C, A) järjestyvät eri tavoin*
- **[unexplored] Gromov-normi:** Hyperbolinen tilavuus ja Gromov-normi additiivisena referenssipisteenä — *Yhdisteille additiivinen (||M#N|| = ||M||+||N||), isometrisessä liimauksessa subadditiivinen (Kuessner)*
- **[unexplored] Kvanttiresurssi:** Kvanttipunoutumisen subadditiivisuus ja additiivisuuden esteet resurssiteoriassa — *Suora rakenteellinen yhteys: tensor-additiiviset vs. subadditiiviset resurssimonotonit*
- **[unexplored] Berger/Cayley:** Berger-massat ja Cayley–Menger-determinantit (euklidinen W vs. hyperbolinen puoliympärysmitta) — *Kirjallisuusvihje kohdan 027 lähteistä (hexagonmath.org, joulukuu 2026)*

## [032] Moniulotteinen spektri → vektorimuotoinen add_dsum ja riippumattomuustesti (`clean/032.md`)
- **[chosen] M1: Δ(2,3,7):** Kasvunopeus vs. Crofton-kynnys: eksplisiittinen minimimalli M1 (033–037) → `#033` — *Johti M1-auditointiin ja laajennusten L1–L3 nimeämiseen kohdassa 037*
- **[unexplored] Pinta-alakynnys:** Pinta-alan ulottuvuuden eksakti rikkoutumiskynnys hyperbolisille konfiguraatioille — *Jäi sivuhaaraksi kohdasta 033 (pinta-ala korreloi W_C:n kanssa mutta skaalautuu eri tavoin)*

## [037] Minimimallin M1 auditointi → laajennukset L1, L2 ja L3 (`clean/037.md`)
- **[chosen] L2: Δ(3,3,4):** Tiukin perhetesti: Δ(3,3,4):n tarkka kasvunopeus τ ≈ 1,4013 (suhde 0,398) → `#038` — *Toteutettu kohdassa 038: vahvisti riippumattomuussuunnan perheessä, jätti L1:n avoimeksi*
- **[superseded] M1 (F=0,3):** Arvo F = 0,3 Δ(2,3,7)-kolmiolle kokonaislukuindekseillä → `#039` — *Kohdassa 039 osoitettiin, ettei F = 0,3 toteudu kokonaislukuarvoisella q ≥ 2 (q=2 → F ≈ 0,502)*

## [038] L2 valmis → valinta kriittisen L1:n ja L3:n välillä (`clean/038.md`)
- **[chosen] L1 (kriittisin):** F_growth ≡ log τ -tunnistuksen ja Coxeter-sillan auditointi (reitit a ja b) → `#039` — *Valittu kohdassa 039: paljasti skaalaepäsopivuuden ja summaoperaation epämääräisyyden*
- **[superseded] L3 (suoraan):** Ei-identtiset ja ei-Coxeter-konfiguraatiot ilman L1-tarkistusta → `#040` — *Siirrettiin L1:n jälkeen puhtaaseen Crofton-muotoon kohdassa 040*

## [039] L1-auditointi: korjaus τ(G₁×G₂)=max → vahva konjektuuri vs. heikko väite (`clean/039.md`)
- **[chosen] Reitti (b) + L3:** Heikko väite puhtaassa Crofton-kehyksessä ilman Coxeter-siltaa (040–044) → `#040` — *Johti yleiseen rikkoutumiskynnykseen (042) ja kolmen alueen luokitteluun (043–044)*
- **[unexplored] Reitti (a): Coxeter:** Vahva väite (avoin konjektuuri): tensorisilta log τ:lle & summaoperaatio (× vs. *) — *Erillinen alaprojekti: suorassa tulossa τ=max (ei rikkoudu), vapaassa tulossa τ(Z*Z)=3>2; vahva väite testattiin muille funktionaaleille vuoroissa 053–057*
- **[dead_end] log τ additiiv.:** Oletus τ(G₁ × G₂) = τ₁ τ₂ suoran tulon sanamitalla — *Kumottu kohdassa 039: vakiomuotoisella sanamitalla τ(G₁ × G₂) = max(τ₁, τ₂)*

## [044] Kolmijako (A, B, C): ei pysyvää rikkoutumista ilman sisältymistä (b < 1) (`clean/044.md`)
- **[chosen] Uniformi C?:** Voidaanko ei-sisältyville konfiguraatioille konstruoida tasainen vakio C > 1? → `#045` — *Testattu kohdassa 045: homogeenisuus pakottaa C_min = ∞ kaikilla s > 1*
- **[unexplored] Ei-konveksit:** Crofton-rajoitteen ylitys ei-konvekseilla joukoilla tai painotetuilla mitoilla — *Avoin suunta, jos pysyvää rikkoutumista haetaan ilman sisältymistä*

## [045] Uniformi C_min = ∞ aina kun s > 1 → siirtymä malleihin M2 ja M3 (`clean/045.md`)
- **[chosen] M2 + M3 (κ):** Rajoitettu aakkoskoko q_i ≤ Q (M2) ja normalisoitu binäärientropiavakio κ (M3) → `#046` — *Johti eksaktiin skaalauslakiin C_min(Q) = κ Q^(s-1) ja korjaukseen κ = h(a) kohdassa 047*
- **[dead_end] Uniformi C:** Äärellinen uniformi weak-subadditiivisuusvakio rajoittamattomille q ≥ 2 — *Mahdoton aina kun s > 1 homogeenisuuden g(λq₁, λq₂) = λ^(s-1)g vuoksi*

## [047] Korjaus κ = h(a) = 2^(-H₂(a)) (eksakti Q ≥ Q₀) → ei-Coxeterit ja yleinen teoreema (`clean/047.md`)
- **[chosen] Ei-Coxeter → M0:** Suorakulmaiset viisikulmiot (048–050), yleinen preflat-teoreema M0 (051) ja vertailu (052) → `#048` — *Vahvisti κ:n muodosta riippumattomuuden ja yleisen M0-rajan F(S+T) ≤ max(F₁,F₂) + w log 2*
- **[superseded] κ = h(b):** Kohdan 046 kaava suuremman osuuden b funktiona → `#047` — *Korjattu kohdassa 047: rajoite q_i ≤ Q pakottaa optimin pienemmän osuuteen a = w₁/w_sum*
- **[dead_end] Hyp. suorakulmio:** Neljän suoran kulman hyperbolinen suorakulmio (ehdotettu 048:ssa) — *Korjattu kohdassa 049: hyperbolisen nelikulmion kulmasumma < 2π → korvattiin viisikulmiolla*

## [052] Yleinen preflat-raja M0 (+ w log 2) vs. κ-tarkennus (0,77 < 1) → REX-jatkokysymys (`clean/052.md`)
- **[chosen] Vahva väite (REX):** Onko olemassa toista hyperbolista preflatia Crofton-leveyden ulkopuolelta (ilman Coxeter-kasvunopeutta)? → `#053` — *Valittu vuorossa 053 (REX 0.2.0 KONTEKSTOI) testaamaan hyperbolisen spektrin moniulotteisuutta*
- **[unexplored] Colab/Lean-audit:** M0 vs. M2/M3 -mallien yhteismitallisuuden ja numeeristen arvojen (042–052) verifiointi — *Tarkistaa suoran summan F_sum-määritelmän (w_sum log q vs. F₁+F₂) sekä eksaktit hyperboliset ympärysmitat Colabissa*
- **[unexplored] Minkowski / Vaihe 3:** M0-teoreeman ja κ-tarkennuksen laajennus Minkowskin signatuuriin (2-komponenttinen F) — *Kytkee saavutetun hyperbolisen preflat-teorian takaisin projektin alkuperäiseen Minkowski-tavoitteeseen*
- **[unexplored] Polku 1a/1b:** Paluu Funk-geometriaan tai pseudoriemannin Crofton-jakautumiin M0-rajan valossa — *Testaa, siirtyykö heikennetty preflat-summalaki (+ w log 2) suoraan Funk- tai pseudoriemannin kehykseen*
- **[unexplored] N ≥ 3 komponenttia:** Heikon subadditiivisuuden ja κ-vakion yleistys kolmen tai useamman konfiguraation summalle — *Purkaa minimimallien M2/M3 kahden komponentin rajoitteen*

## [054] REX TUTKI (053–054): Vaihtoehtoisten hyperbolisten preflat-kandidaattien kartoitus (V1–V3) (`clean/054.md`)
- **[superseded] V2 / I1: Keskileveys:** Hyperbolinen keskileveys (mean width) erillisenä hyperbolisena preflatina → `#055` — *Valittiin koeteltavaksi vuorossa 054; kaatui vuorossa 055 EPR-parin arvoon ja translaatioinvarianssin puutteeseen*
- **[unexplored] V3 / I2: Tilavuus/ala:** Hyperbolinen tilavuus ja pinta-ala negatiivisena kontrollina (EPR-ehto & tensoritulo) — *Jäi testaamatta vuorossa 054; nostettu seuraavaksi erottavaksi testiksi vuoroissa 056–057 (KOETTELE V3)*
- **[unexplored] Grothendieck-sivu:** Grothendieck-tyyppinen hyperbolinen preflat (heräte Eto 2026:n aritmeettisesta funktionaalista) — *Paluuehto tarkennettu vuorossa 057: aktivoituu vain, jos V3 pitää eikä Crofton-leveyden muunnelmia löydy*

## [055] REX KOETTELE V2: Hyperbolinen keskileveys kaatuu EPR-parin arvoon → V1 vahvistuu osittain (`clean/055.md`)
- **[dead_end] V2 / I1 kaatunut:** Hyperbolinen keskileveys (Santaló, Fillmore, Lassak, Leichtweiss) preflat-kandidaattina — *Ei translaatioinvarianssia eikä yhdenmukaista EPR-parin arvoa d_H(p,q) log q kahdelle pisteelle*
- **[chosen] Kirjaus & jatko:** V1 osittain vahvistettu → REX-tietue (056) ja keskustelun vaihto (057) → `#056` — *Erottaa testatun V2:n testaamattomasta V3:sta ja avaa kysymyksen Crofton-leveyden muunnelmista*

## [057] REX KIRJAA & VAIHDA KESKUSTELUA (056–057): Seuraavat erottavat testit vahvalle väitteelle (`clean/057.md`)
- **[unexplored] KOETTELE V3:** Negatiivinen kontrolli: toteuttavatko hyperbolinen tilavuus ja pinta-ala EPR-ehdon ja tensoritulon additiivisuuden? — *Nimetty seuraavaksi aloituspromptiksi vuorossa 057*
- **[unexplored] Crofton-muunnelmat:** Crofton-leveyden muunnelmat (eri painotukset tai mittakentät) preflat-aksioomilla — *Testataan V3:n jälkeen; jos eri kynnyksen muunnelma löytyy, vahva väite saa ensimmäisen kandidaatin*
- **[unexplored] Grothendieck-preflat:** Grothendieck-tyyppinen hyperbolinen preflat (tensorinormit & Grothendieckin epäyhtälö) — *Paluuehto (057): aktivoituu vasta, jos V3 pitää eikä Crofton-muunnelmia löydy*
