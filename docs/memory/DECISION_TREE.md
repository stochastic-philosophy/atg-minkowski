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

## 018 (018_phase_2_hyperbolic_regular_square_crofton_add_dsum_test.md) — Hyperbolinen neliö (s=600) läpäisee symmetrisen testin → epäsymmetrinen testi
  ├── [VALITTU → 019] Epäsymm. testi: Epäsymmetrinen add_dsum-testi (kolmio + neliö, erillään vs. päällekkäin) (Toteutettu kohdissa 019–020: paljasti Crofton-leveyden subadditiivisuuden roolin)
  └── [TUTKIMATTA] Alkulukurikkomus: Eto (2026) -tyyppisen kahden alkuluvun rikkomuksen etsiminen hyperbolisessa tasossa (Testaa preflat- ja flat-luokkien aritmeettista rajaa)

## 020 (020_phase_2_add_dsum_geometric_classification.md) — Geometrinen luokittelu → Lean-kartoitus ja säännölliset k-gonit
  ├── [VALITTU → 021] Lean & k-gonit: Lean-työkalujen kartoitus (hypRegularSquare) ja säännölliset k-gonit (k=3–6) (Eteni kohdissa 021–023; kaava W_C(k,θ) ja k-riippuvuus päällekkäisyydessä)
  └── [TUTKIMATTA] Ehdollinen raja: Tarkka geometrinen välttämätön ehto Luokan 2 (leikkaavat peitteet) sisällä (Kartoitus antoi riittävän mekanismin muttei yleistä rajapintaa)

## 023 (023_phase_2_regular_kgon_crofton_width_mapping.md) — Säännöllisten k-gonien Crofton-leveys → eksplisiittinen päällekkäisyystesti
  ├── [VALITTU → 024] Kolmio+neliö: Osittain päällekkäisen kolmion ja neliön eksplisiittinen rikkoutumislaskelma (Toteutettu kohdassa 024: kynnys F > 2 ln 2 rajalla ε → 0)
  └── [TUTKIMATTA] k-gonin kynnys: Lean 4:n idealCWThreshold (k^k - k + 1) ja äärellisten k-gonien numeerinen kartoitus (smithian/atg -repositorion k-gonien eksaktien rajojen suora vertailu)

## 024 (024_phase_2_overlapping_triangle_square_add_dsum_violation.md) — Päällekkäisyysrikkomus (F > 2 ln 2) → verifiointi ja siirtymä kohti Vaihetta 3
  ├── [TUTKIMATTA] ⊕ vs ⊗ tarkistus: Suoran summan (⊕) ja tensoritulon (⊗) additiivisuuden sekä tarkan ε-kynnyksen verifiointi (Colab/Lean) (Kohdassa 024 oletettiin F(T₁⊕T₂)=F₁+F₂ (tensoritulon sääntö); tarkistettava aidolle suoralle summalle ja eksaktille rajalle 2(2+ε)/(2-ε)·ln 2)
  └── [TUTKIMATTA] Vaihe 3 (F_time): Paluu Minkowskin kaksikomponenttiseen funktionaaliin (F_space, F_time) ja Lorentz-kovarianssiin (Yhdistää hyperbolisen Crofton-sektorin tulokset Minkowskin kausaaliseen rakenteeseen)
