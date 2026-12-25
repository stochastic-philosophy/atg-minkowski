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
  ├── [TUTKIMATTA] Koneellinen tark.: Colab/Lean-verifiointi: eksakti ε-kynnys sekä suoran summan ⊕ vs. tensoritulon ⊗ ehto (Avoimeksi jäänyt tarkistus: kohdan 024 lasku oletti F(T₁⊕T₂)=F₁+F₂ (oikeastaan ⊗-additiivisuus) ja likiarvon (2+ε)ln 2)
  ├── [TUTKIMATTA] Kaus. eristys: Kausaalinen eristysehto tai rajoitettu leikkaus add_dsum-ehdon pelastamiseksi (Tutkii, riittääkö kausaalinen eristys fysikaalisesti mielekkääseen hyperboliseen spektriin)
  └── [TUTKIMATTA] Vaihe 3: 2-komp.: Paluu kaksikomponenttiseen Minkowskin funktionaaliin F = (F_space, F_time) (Kytkee hyperbolisen avaruudellisen sektorin aikamaiseen komponenttiin)

## 025 (025_phase_2_alternative_frameworks_and_analogies.md) — Strateginen haarautuma: Polku 1 (uudet geometriat) vs. Polku 2 (preflat-spektri)
  ├── [VALITTU → 026] Polku 2: Tavoitteen uudelleenmuotoilu: itsenäinen preflat-spektriteoria ilman Strassenin add_dsum-ehtoa (Valittu kohdassa 026 ensisijaiseksi linjaksi; este tulkitaan hyperbolisen teorian ominaispiirteeksi)
  ├── [TUTKIMATTA] Polku 1a: Funk: Funk-geometria yhtenäisenä kehyksenä (euklidinen, Minkowski, Hilbert, hyperbolinen) (Sivupolku (paluupiste 1): tammikuu 2026 Cauchy–Crofton-kaava Funk-geometriassa)
  ├── [TUTKIMATTA] Polku 1b: Jakaut.: Pseudoriemannin Crofton-kaavat jakautumilla (Bernig–Faifman–Solanes 2022) (Sivupolku (paluupiste 2): muodollisesti signatuurista riippumaton Aleskerin Radon-muunnos)
  ├── [TUTKIMATTA] Polku 1c: Monot.: Monotoniset Hadwiger-lauseet hyperbolisilla konvekseilla joukoilla (syyskuu 2026) (Sivupolku: monotonisten valuaatioiden kytkentä subadditiivisuuteen)
  └── [TUTKIMATTA] Polku 1d: A–P: Hyperbolinen Ambartzumian–Pleijel-identiteetti vaihtoehtoisena Crofton-rakenteena (Sivupolku: vaihtoehtoinen reitti Crofton-kaavaan ja isoperimetriseen epäyhtälöön)

## 027 (027_phase_2_preflat_definition_and_hyperbolic_spectrum.md) — Polku 2: Preflat-spektri S_H = (y, δ) ja kolme hyperbolista analogiaa
  ├── [VALITTU → 028] Coxeter-testi: Hyperbolisten Coxeter-ryhmien kasvunopeusanalogia (Δ(2,3,7), τ ≈ 1,17628) (Ensimmäinen testi tehty kohdassa 028: rakenteellinen (ei numeerinen) analogia)
  ├── [TUTKIMATTA] Gromov-normi: Hyperbolinen tilavuus ja Gromov-normi additiivisena referenssipisteenä (Yhdisteille additiivinen (||M#N|| = ||M||+||N||), isometrisessä liimauksessa subadditiivinen (Kuessner))
  └── [TUTKIMATTA] Kvanttiresurssi: Kvanttipunoutumisen subadditiivisuus ja additiivisuuden esteet resurssiteoriassa (Suora rakenteellinen yhteys: tensor-additiiviset vs. subadditiiviset resurssimonotonit)

## 028 (028_phase_2_coxeter_growth_rate_analogy_test.md) — Coxeter Δ(2,3,7) testattu → seuraavat analogia- ja formalisointiaskeleet
  ├── [TUTKIMATTA] Lisä-Coxeterit: Kasvunopeusvertailu ryhmille Δ(2,3,8), Δ(3,3,4) ja Δ(4,4,4) vs. k-gonien W_C (Ehdotettu seuraava askel kohdassa 028 hyperbolisten spektrisuureiden järjestyksen kartoittamiseksi)
  ├── [TUTKIMATTA] δ(y)-tarkistus: Rikkoutumiskynnyksen δ(y) tarkistus Eton/OpenAI:n tarkan suoransummaehdon suhteen (Varmistaa, että S_H = (y, δ) nojaa tarkkaan suoran summan (⊕) eikä tensoritulon (⊗) sääntöön)
  └── [TUTKIMATTA] Berger/Cayley: Berger-massat ja Cayley–Menger-determinantit (euklidinen W vs. hyperbolinen puoliympärysmitta) (Uusi kirjallisuusvihje kohdan 027 lähteistä (hexagonmath.org, joulukuu 2026))
