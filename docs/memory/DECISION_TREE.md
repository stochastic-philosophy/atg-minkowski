# DECISION_TREE — Tutkimuspolku ja haarautumiskohdat

Lähde: `decision_tree.json`. Tila: `[VALITTU]`, `[TUTKIMATTA]`, `[UMPIKUJA]`, `[KUMOTTU]`.

## 006 (006_phase_2_new_geometric_functional.md) — Uuden geometrisen funktionaalin kandidaatit (A–D)
  ├── [UMPIKUJA] A: Itseisarvollinen intervalli |d²|^(1/2) log d (Kausaalinen rakenne katoaa ja kolmioepäyhtälö rikkoutuu rajusti)
  ├── [TUTKIMATTA] B: Etumerkillinen intervalli (reaalinen/imaginaarinen) (Lorentz-skalaari, mutta additiivisuus ei siirry itseisarvolle)
  ├── [TUTKIMATTA] C: Kompleksinen / kaksikomponenttinen hinta F ∈ C tai (F_space, F_time) (Lupaava; palaa esiin kohdassa 007 summalain vaatimuksena)
  └── [KUMOTTU → 007] D: Avaruudellinen projektio / parien summa (kausaalinen kustannus) (Valittiin testattavaksi; kumottiin kohdassa 007 (≥3 pistettä ei redusoidu euklidiseen))

## 007 (007_phase_2_concrete_calculation_examples.md) — D kaatuu laskuesimerkeillä → kolme avointa pääongelmaa
  ├── [VALITTU → 008] Ongelma 1: Minkowskin keskileveyden korvike (Lorentz-invariantti, euklidinen reduktio) (Koko rakennelman kulmakivi)
  ├── [TUTKIMATTA] Ongelma 2: Kaksikomponenttisen / kompleksisen summalain muotoilu (Aikamainen komponentti tarvitaan estämään ilmaisten termien pinoaminen)
  ├── [TUTKIMATTA] Ongelma 3: Strassenin spektrin kompleksinen tai vektoriarvoinen laajennus (Kompleksisuusteorian kysymys; odottaa ongelmia 1–2)
  └── [UMPIKUJA] Timantti (a): Kompaktisuus rajauksella (kausaalinen timantti) (Rikkoo Lorentz-invarianssin: tulos riippuu valitusta timantista)

## 008 (008_phase_2_minkowski_analog_of_mean_width.md) — Minkowskin keskileveyden kandidaatit (A–D) + varasuunnitelma
  ├── [UMPIKUJA] A: Avaruudellinen halkaisija max √d² (Liian karkea: ei erota kollineaarisia ja ei-kollineaarisia konfiguraatioita)
  ├── [UMPIKUJA] B: Nollasuuntien geometrinen keskiarvo √(W_+ W_-) (Antaa kolmiolle 1,366 (euklidinen 1,5); nollasuunnat eivät määrää ≥2D-geometriaa)
  ├── [VALITTU → 009] C: Hyperbolinen integraaligeometria (Crofton-kaava & valuaatioteoria) (Ainoa Lorentz-invariantti ja geometrisesti rikas kandidaatti)
  ├── [TUTKIMATTA] D: Lepokoordinaatisto (T^μν) + euklidinen keskileveys (Hajoaa degeneroituneissa tapauksissa; vain rajoitettuun käyttöön)
  └── [TUTKIMATTA] Varapolku: Rajoitettu teoria (vain avaruudelliset hyperpinnat) (Pragmaattinen varasuunnitelma (esim. holografiset siivut))

## 010 (010_phase_2_hyperbolic_valuation.md) — Hyperbolinen Hadwigerin lause → virittäjien valinta
  ├── [KUMOTTU → 011] W₁: Ensimmäinen hyperbolinen quermassintegraali W₁ (Valittiin testattavaksi; kohdassa 011 todettiin Crofton-leveyden korvaavan W₁:n)
  └── [UMPIKUJA] W_k / χ: Muut quermassintegraalit (W_{n-1}) ja Eulerin karakteristika χ (χ ei skaalaudu; kaarevuustermit dominoivat pienessä mittakaavassa)

## 011 (011_phase_2_behavior_of_hyperbolic_W1_tensor_geometry.md) — Kurssinkorjaus: olemassa oleva hyperbolinen Crofton-leveys (Lean 4)
  ├── [VALITTU → 012] Crofton W_C: Hyperbolinen Crofton-leveys Liouville–Santaló-mitalla (SL₂(R)-invariantti) (Eksakti kalibrointi croftonDist = dist; todistettu ≤4 pisteelle)
  └── [TUTKIMATTA] Koko taso: Kokonaisen hyperbolisen tason hintafunktion olemassaolo (>4 pistettä) (Avoin ongelma Sekinal/atg-theory Chapter V:ssä)

## 013 (013_phase_2_crofton_width_tensor_sum_hyperbolic_locations.md) — Kausaalinen summalaki hyperbolisessa Crofton-kehyksessä
  ├── [VALITTU → 014] add_dsum: Lean-formalisaation CroftonSpectralSystem.add_dsum -rakenteen analyysi (Selvittää positiivisuusehdon ja summalain itsenäisyyden)
  └── [TUTKIMATTA] Kaus. konveks.: Kausaalinen konveksisuus ja valuaatio-ominaisuus ilman translaatioinvarianssia (Avoin lisärakenne-ehdokas summalain kytkemiseksi Crofton-mittaan)

## 016 (016_phase_2_advancing_without_general_hyperbolic_add_dsum_theory.md) — Eteneminen ilman yleistä add_dsum-teoriaa: Polku A vs. Polku B
  ├── [VALITTU → 017] Polku A: Rajoitetut konfiguraatiot, joissa add_dsum todistettu (hypRegularSquare, 2 pistettä) (Valittu kohdassa 017: konkreettiset, tarkistettavat tulokset ensin)
  ├── [TUTKIMATTA] Polku B: Ehdolliset Strassen-rajat CroftonSpectralSystem-oletuksen alla (Rinnakkainen linja; rakentuu Polun A tulosten päälle)
  └── [TUTKIMATTA] Yleinen teoria: Yleinen karakterisaatio kaikille add_dsum-konfiguraatioille (Eto 2026) (Aidosti avoin ongelma; dokumentoitu muttei pysäytä etenemistä)

## 018 (018_phase_2_hyperbolic_regular_square_crofton_add_dsum_test.md) — Hyperbolinen neliö (s=600) läpäisee symmetrisen testin → epäsymmetriset testit
  ├── [VALITTU → 019] Epäsymm. testi: Epäsymmetrinen add_dsum-testi (kolmio + neliö) ja subadditiivisuuden analyysi (Toteutettu kohdissa 019–020: paljasti erillisten ja leikkaavien peitteiden jaon)
  └── [TUTKIMATTA] Alkulukurikkomus: Eto (2026) -tyyppisen kahden alkuluvun rikkomuksen etsiminen hyperbolisissa konfiguraatioissa (Testaa preflat- ja flat-luokkien rajaa hyperbolisella tasolla)

## 020 (020_phase_2_add_dsum_geometric_classification.md) — Geometrinen luokittelu: erilliset (additiivinen) vs. leikkaavat (subadditiivinen) peitteet
  ├── [VALITTU → 021] Lean & k-gonit: Numeerinen Lean-kartoitus ja säännölliset k-gonit (k=3–6) → päällekkäistesti (Toteutettu kohdissa 021–024; johti eksplisiittiseen rikkoutumiskynnykseen kohdassa 024)
  └── [TUTKIMATTA] Vain erilliset: Rajoitettu hyperbolinen spektri vain erillisille (additiivisille) konfiguraatioille (Turvallinen aliluokka, jossa W_C on additiivinen ja add_dsum toteutuu)

## 024 (024_phase_2_overlapping_triangle_square_add_dsum_violation.md) — Päällekkäinen kolmio + neliö (w=2): rikkoutumiskynnys → strateginen tarkastelu
  ├── [VALITTU → 025] Uusi suunta: Vaihtoehtoisten kehysten ja tavoitteen uudelleenmuotoilun kartoitus (Käynnistetty kohdassa 025 GitHub Pages -arkiston julkaisun jälkeen)
  ├── [TUTKIMATTA] Kaus. eristys: Kausaalinen eristysehto tai rajoitettu leikkaus add_dsum-ehdon pelastamiseksi (Tutkii, riittääkö kausaalinen eristys fysikaalisesti mielekkääseen hyperboliseen spektriin)
  └── [TUTKIMATTA] Vaihe 3: 2-komp.: Paluu kaksikomponenttiseen Minkowskin funktionaaliin F = (F_space, F_time) (Kytkee hyperbolisen avaruudellisen sektorin aikamaiseen komponenttiin)

## 025 (025_phase_2_alternative_frameworks_and_analogies.md) — Strateginen haarautuma: Polku 1 (uudet geometriat) vs. Polku 2 (preflat-spektri)
  ├── [VALITTU → 026] Polku 2: Tavoitteen uudelleenmuotoilu: itsenäinen preflat-spektriteoria ilman Strassenin add_dsum-ehtoa (Valittu kohdassa 026 ensisijaiseksi linjaksi; este tulkitaan hyperbolisen teorian ominaispiirteeksi)
  ├── [TUTKIMATTA] Polku 1a: Funk: Funk-geometria yhtenäisenä kehyksenä (euklidinen, Minkowski, Hilbert, hyperbolinen) (Sivupolku (paluupiste 1): tammikuu 2026 Cauchy–Crofton-kaava Funk-geometriassa)
  ├── [TUTKIMATTA] Polku 1b: Jakaut.: Pseudoriemannin Crofton-kaavat jakautumilla (Bernig–Faifman–Solanes 2022) (Sivupolku (paluupiste 2): muodollisesti signatuurista riippumaton Aleskerin Radon-muunnos)
  ├── [TUTKIMATTA] Polku 1c: Monot.: Monotoniset Hadwiger-lauseet hyperbolisilla konvekseilla joukoilla (syyskuu 2026) (Sivupolku: monotonisten valuaatioiden kytkentä subadditiivisuuteen)
  └── [TUTKIMATTA] Polku 1d: A–P: Hyperbolinen Ambartzumian–Pleijel-identiteetti vaihtoehtoisena Crofton-rakenteena (Sivupolku: vaihtoehtoinen reitti Crofton-kaavaan ja isoperimetriseen epäyhtälöön)

## 027 (027_phase_2_preflat_definition_and_hyperbolic_spectrum.md) — Polku 2: Preflat-spektri S_H = (y, δ) ja kolme hyperbolista analogiaa
  ├── [VALITTU → 028] Coxeter-testi: Hyperbolisten Coxeter-ryhmien kasvunopeusanalogia (Δ(2,3,7) → 4 kolmioryhmää) (Laajennettu kohdissa 028–031: kasvunopeus τ ja geometrinen koko (W_C, A) järjestyvät eri tavoin)
  ├── [TUTKIMATTA] Gromov-normi: Hyperbolinen tilavuus ja Gromov-normi additiivisena referenssipisteenä (Yhdisteille additiivinen (||M#N|| = ||M||+||N||), isometrisessä liimauksessa subadditiivinen (Kuessner))
  ├── [TUTKIMATTA] Kvanttiresurssi: Kvanttipunoutumisen subadditiivisuus ja additiivisuuden esteet resurssiteoriassa (Suora rakenteellinen yhteys: tensor-additiiviset vs. subadditiiviset resurssimonotonit)
  └── [TUTKIMATTA] Berger/Cayley: Berger-massat ja Cayley–Menger-determinantit (euklidinen W vs. hyperbolinen puoliympärysmitta) (Kirjallisuusvihje kohdan 027 lähteistä (hexagonmath.org, joulukuu 2026))

## 032 (032_phase_2_vector_add_dsum_and_dimension_specific_laws.md) — Moniulotteinen spektri → vektorimuotoinen add_dsum ja riippumattomuustesti
  ├── [VALITTU → 033] M1: Δ(2,3,7): Kasvunopeus vs. Crofton-kynnys: eksplisiittinen minimimalli M1 (033–037) (Johti M1-auditointiin ja laajennusten L1–L3 nimeämiseen kohdassa 037)
  └── [TUTKIMATTA] Pinta-alakynnys: Pinta-alan ulottuvuuden eksakti rikkoutumiskynnys hyperbolisille konfiguraatioille (Jäi sivuhaaraksi kohdasta 033 (pinta-ala korreloi W_C:n kanssa mutta skaalautuu eri tavoin))

## 037 (037_phase_2_minimal_model_m1_audit_and_extensions.md) — Minimimallin M1 auditointi → laajennukset L1, L2 ja L3
  ├── [VALITTU → 038] L2: Δ(3,3,4): Tiukin perhetesti: Δ(3,3,4):n tarkka kasvunopeus τ ≈ 1,4013 (suhde 0,398) (Toteutettu kohdassa 038: vahvisti riippumattomuussuunnan perheessä, jätti L1:n avoimeksi)
  └── [KUMOTTU → 039] M1 (F=0,3): Arvo F = 0,3 Δ(2,3,7)-kolmiolle kokonaislukuindekseillä (Kohdassa 039 osoitettiin, ettei F = 0,3 toteudu kokonaislukuarvoisella q ≥ 2 (q=2 → F ≈ 0,502))

## 038 (038_phase_2_l2_delta_334_exact_growth_threshold_test.md) — L2 valmis → valinta kriittisen L1:n ja L3:n välillä
  ├── [VALITTU → 039] L1 (kriittisin): F_growth ≡ log τ -tunnistuksen ja Coxeter-sillan auditointi (reitit a ja b) (Valittu kohdassa 039: paljasti skaalaepäsopivuuden ja summaoperaation epämääräisyyden)
  └── [KUMOTTU → 040] L3 (suoraan): Ei-identtiset ja ei-Coxeter-konfiguraatiot ilman L1-tarkistusta (Siirrettiin L1:n jälkeen puhtaaseen Crofton-muotoon kohdassa 040)

## 039 (039_phase_2_l1_audit_coxeter_obstacles_and_reformulation.md) — L1-auditointi: korjaus τ(G₁×G₂)=max → vahva konjektuuri vs. heikko väite
  ├── [VALITTU → 040] Reitti (b) + L3: Heikko väite puhtaassa Crofton-kehyksessä ilman Coxeter-siltaa (040–044) (Johti yleiseen rikkoutumiskynnykseen (042) ja kolmen alueen luokitteluun (043–044))
  ├── [TUTKIMATTA] Reitti (a): Coxeter: Vahva väite (avoin konjektuuri): tensorisilta log τ:lle & summaoperaatio (× vs. *) (Erillinen alaprojekti: suorassa tulossa τ=max (ei rikkoudu), vapaassa tulossa τ(Z*Z)=3>2)
  └── [UMPIKUJA] log τ additiiv.: Oletus τ(G₁ × G₂) = τ₁ τ₂ suoran tulon sanamitalla (Kumottu kohdassa 039: vakiomuotoisella sanamitalla τ(G₁ × G₂) = max(τ₁, τ₂))

## 044 (044_phase_2_no_permanent_violation_without_containment.md) — Kolmijako (A, B, C): ei pysyvää rikkoutumista ilman sisältymistä (b < 1)
  ├── [VALITTU → 045] Uniformi C?: Voidaanko ei-sisältyville konfiguraatioille konstruoida tasainen vakio C > 1? (Testattu kohdassa 045: homogeenisuus pakottaa C_min = ∞ kaikilla s > 1)
  └── [TUTKIMATTA] Ei-konveksit: Crofton-rajoitteen ylitys ei-konvekseilla joukoilla tai painotetuilla mitoilla (Avoin suunta, jos pysyvää rikkoutumista haetaan ilman sisältymistä)

## 045 (045_phase_2_uniform_weak_subadditivity_divergence_and_bounded_q.md) — Uniformi C_min = ∞ aina kun s > 1 → siirtymä malleihin M2 ja M3
  ├── [VALITTU → 046] M2 + M3 (κ): Rajoitettu aakkoskoko q_i ≤ Q (M2) ja normalisoitu binäärientropiavakio κ (M3) (Johti eksaktiin skaalauslakiin C_min(Q) = κ Q^(s-1) ja korjaukseen κ = h(a) kohdassa 047)
  └── [UMPIKUJA] Uniformi C: Äärellinen uniformi weak-subadditiivisuusvakio rajoittamattomille q ≥ 2 (Mahdoton aina kun s > 1 homogeenisuuden g(λq₁, λq₂) = λ^(s-1)g vuoksi)

## 047 (047_phase_2_kappa_correction_and_triangle_numerical_test.md) — Korjaus κ = h(a) = 2^(-H₂(a)) (eksakti Q ≥ Q₀) → ei-Coxeterit ja yleinen teoreema
  ├── [VALITTU → 048] Ei-Coxeter → M0: Suorakulmaiset viisikulmiot (048–050), yleinen preflat-teoreema M0 (051) ja vertailu (052) (Vahvisti κ:n muodosta riippumattomuuden ja yleisen M0-rajan F(S+T) ≤ max(F₁,F₂) + w log 2)
  ├── [KUMOTTU → 047] κ = h(b): Kohdan 046 kaava suuremman osuuden b funktiona (Korjattu kohdassa 047: rajoite q_i ≤ Q pakottaa optimin pienemmän osuuteen a = w₁/w_sum)
  └── [UMPIKUJA] Hyp. suorakulmio: Neljän suoran kulman hyperbolinen suorakulmio (ehdotettu 048:ssa) (Korjattu kohdassa 049: hyperbolisen nelikulmion kulmasumma < 2π → korvattiin viisikulmiolla)

## 052 (052_phase_2_explicit_hyperbolic_inequality_vs_kappa_sharpness.md) — Yleinen preflat-raja M0 (+ w log 2) vs. κ-tarkennus (0,77 < 1) → seuraavat askeleet
  ├── [TUTKIMATTA] Colab/Lean-audit: M0 vs. M2/M3 -mallien yhteismitallisuuden ja numeeristen arvojen (042–052) verifiointi (Tarkistaa suoran summan F_sum-määritelmän (w_sum log q vs. F₁+F₂) sekä eksaktit hyperboliset ympärysmitat Colabissa)
  ├── [TUTKIMATTA] Minkowski / V3: M0-teoreeman ja κ-tarkennuksen laajennus Minkowskin signatuuriin (2-komponenttinen F) (Kytkee saavutetun hyperbolisen preflat-teorian takaisin projektin alkuperäiseen Minkowski-tavoitteeseen)
  ├── [TUTKIMATTA] Polku 1a/1b: Paluu Funk-geometriaan tai pseudoriemannin Crofton-jakautumiin M0-rajan valossa (Testaa, siirtyykö heikennetty preflat-summalaki (+ w log 2) suoraan Funk- tai pseudoriemannin kehykseen)
  └── [TUTKIMATTA] N ≥ 3 komponenttia: Heikon subadditiivisuuden ja κ-vakion yleistys kolmen tai useamman konfiguraation summalle (Purkaa minimimallien M2/M3 kahden komponentin rajoitteen)
