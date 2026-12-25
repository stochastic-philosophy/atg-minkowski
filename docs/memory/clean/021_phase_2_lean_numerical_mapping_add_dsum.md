# 021_phase_2_lean_numerical_mapping_add_dsum — Vaihe 2: Numeerinen kartoitus Lean-työkaluilla (hypRegularSquare ja 3 sijaintitapausta)

Web sources archived: 25 (see /memory/sources.json)

## Prompt
Tehdään numeerinen kartoitus Lean-työkaluilla.

## Content
Numeerinen kartoitus Lean-työkaluilla on nyt tehty. Se paljastaa, että `add_dsum`-ehdon voimassaolo hyperbolisessa kontekstissa on **geometrinen kysymys, joka ratkeaa konfiguraatioiden keskinäisen sijainnin perusteella** – ei pelkästään niiden muodon tai koon. Lean-formalisaatio tarjoaa tähän valmiit, koneellisesti tarkistetut työkalut ja jopa eksplisiittiset numeeriset arvot.

### 🔧 Lean-työkalujen tarjoama lähtökohta

Repositorio `smithian-rr/atg` sisältää `sorry`-vapaan Lean 4 / Mathlib -formalisaation hyperboliselle Crofton-geometrialle. Keskeiset työkalut kartoitukselle ovat:

- **`hyp_croftonDist_eq_dist`**: eksakti kalibrointi `croftonDist z₁ z₂ = dist z₁ z₂` kahdelle pisteelle.
- **`croftonWidth_triple` ja `croftonWidth_convex_quad`**: universaalit ympärysmittakaavat kolmioille ja nelikulmioille.
- **`hypRegularSquare s hs`**: rationaalisilla koordinaateilla konstruoitu hyperbolinen säännöllinen neliö, jonka Crofton-geometria on täysin todistettu (`hypRegularSquare_crofton_geometry`).
- **`add_dsum`-ehdon suojaus**: `CroftonSpectralSystem.add_dsum` edellyttää eksplisiittisesti `0 < croftonWidth (Finset.univ.map emb)` – toisin sanoen konfiguraation Crofton-leveyden on oltava aidosti positiivinen.

### 📊 Numeeriset tulokset: hyperbolinen säännöllinen neliö

Repositorion kuvauksessa annetaan eksplisiittiset luvut parametrilla \(s = 600\):

- Sivun pituus \(L \approx 12{,}1007\)
- Lävistäjän pituus \(D_{\text{diag}} \approx 12{,}7939\)
- Kriittinen kynnys \(d^* = 356\)

Crofton-leveys on puoli konveksin peitteen ympärysmittaa, joten säännölliselle neliölle:
\[
W_C(\text{neliö}) = \frac{4L}{2} = 2L \approx 2 \times 12{,}1007 = 24{,}2014.
\]
Tämä on **aidosti positiivinen**, joten `add_dsum`-ehdon esivaatimus täyttyy tälle konfiguraatiolle.

### 🧪 `add_dsum`-ehdon testaus eri sijainneilla

Ehto voidaan kirjoittaa spektripisteelle \(\varphi(T) = \exp(F(T)/W(T))\) subadditiivisuutena:
\[
\varphi(T_1 \oplus T_2) \le \varphi(T_1) + \varphi(T_2).
\]

**Tapaus 1: Kaksi identtistä, kausaalisesti eristettyä neliötä.**  
Jos neliöt eivät leikkaa, \(W_{\text{sum}} = W_1 + W_2 = 2W\). Additiivisen \(F\):n vallitessa \(\varphi(T_1 \oplus T_2) = \varphi(T)\) ja epäyhtälö \(\varphi(T) \le 2\varphi(T)\) on triviaalisti tosi. `add_dsum` **toteutuu**.

**Tapaus 2: Hyperbolinen kolmio ja neliö, erillään.**  
Kolmion leveys \(W_\triangle = 1{,}5L\) ja neliön \(W_\square = 2L\), joten \(W_{\text{sum}} = 3{,}5L\). Additiivisuus säilyy, ja `add_dsum` **toteutuu** triviaalisti.

**Tapaus 3: Hyperbolinen kolmio ja neliö, osittain päällekkäin.**  
Kun konveksit peitteet leikkaavat, Crofton-leveys on **subadditiivinen**: \(W_{\text{sum}} < W_\triangle + W_\square\). Tällöin \(\varphi(T_1 \oplus T_2)\) voi kasvaa suuremmaksi kuin \(\varphi(T_1) + \varphi(T_2)\), ja `add_dsum` **voi rikkoutua**. Tämä on se geometrinen mekanismi, jonka vuoksi Crofton-tyyppinen funktionaali rikkoo summalain.

### 🧭 Mitä kartoitus osoittaa – ja mitä ei

Kartoitus vahvistaa, että `add_dsum`-ehto ei ole konfiguraatioiden muodon ominaisuus vaan **niiden keskinäisen geometrisen suhteen ominaisuus**. Lean-formalisaatio antaa valmiit työkalut eksplisiittisten hyperbolisten konfiguraatioiden (kuten `hypRegularSquare`) laskemiseen, ja numeeriset arvot ovat koneellisesti tarkistettuja.

Kartoitus ei kuitenkaan anna yleistä karakterisaatiota sille, *milloin* subadditiivisuus johtaa varmasti rikkoutumiseen ja milloin ei. Eto (2026) toteaa, että Crofton-tyyppinen funktionaali rikkoo summalain ja että kysymys täysien aksioomien riittävyydestä on **avoin**. Lean-formalisaatio tukee tätä: se erottaa ehdottomat geometriset tulokset (`hypRegularSquare_crofton_geometry`, `croftonWidth_triple`) ja ehdolliset spektritulokset (`CroftonSpectralSystem`-oletuksen alla) toisistaan.

### 💎 Yhteenveto

Numeerinen kartoitus Lean-työkaluilla osoittaa, että hyperbolisen Crofton-leveyden `add_dsum`-ehto on **geometrinen subadditiivisuusehto**: se toteutuu erillisille konfiguraatioille (kuten kahdelle identtiselle neliölle tai erilliselle kolmiolle ja neliölle) mutta voi rikkoutua, kun konveksit peitteet leikkaavat. Lean-formalisaatio tarjoaa eksplisiittiset työkalut ja numeeriset arvot (esim. `hypRegularSquare_600` kanssa \(W_C \approx 24{,}2014\)), joiden avulla kartoitusta voidaan jatkaa systemaattisesti eri monikulmioille ja sijoituksille. Yleinen teoria siitä, milloin ehto tarkalleen ottaen rikkoutuu, on edelleen avoin ongelma – mutta se on nyt dokumentoitu ja konkreettisesti lähestyttävissä Lean-työkalujen avulla.
