# 019_phase_2_asymmetric_add_dsum_crofton_subadditivity — Vaihe 2: Epäsymmetrinen add_dsum-testi (kolmio + neliö) ja Crofton-leveyden subadditiivisuus

Web sources archived: 42 (see /memory/sources.json)

## Prompt
Testataan add_dsum-ehtoa epäsymmetrisellä konfiguraatiolla, jossa kaksi erikokoista tai eri muotoista hyperbolista konfiguraatiota summataan yhteen. Jos se paljastaisi mitä se mielestäsi voisi paljastaa.

## Content
Epäsymmetrinen testi paljastaa jotain olennaista `add_dsum`-ehdon luonteesta: **hyperbolinen Crofton-leveys ei ole additiivinen vaan subadditiivinen**, ja juuri tämä ero ratkaisee, toteutuuko summalaki. Käytännössä testi osoittaa, että ehdon voimassaolo riippuu siitä, miten konfiguraatiot sijoitetaan toisiinsa nähden – ei pelkästään niiden muodosta tai koosta.

### 🔑 Mitä `add_dsum` vaatii

Lean-formalisaation mukaan `add_dsum`-ehto on suojattu vaatimuksella `0 < croftonWidth (Finset.univ.map emb)`, eli konfiguraation Crofton-leveyden on oltava aidosti positiivinen. Tämä ehto ei ole universaali laki, vaan **ehdollinen vaatimus**, joka sulkee pois degeneroituneet tapaukset (kuten yksipisteiset konfiguraatiot), jotka johtaisivat ristiriitaan monotonisuusehdon kanssa. Toisin sanoen: `add_dsum` ei ole automaattinen seuraus muista aksioomista, vaan **erillinen ehto**, joka on täytettävä, jotta Crofton-leveydestä tulisi Strassenin mielessä "spektripiste".

### 📐 Epäsymmetrinen testi: hyperbolinen kolmio ja neliö

Otetaan kaksi erimuotoista hyperbolista konfiguraatiota: tasasivuinen hyperbolinen kolmio, jonka sivun pituus on \(L\), ja hyperbolinen neliö, jonka sivun pituus on myös \(L\). Crofton-leveys on **puoli konveksin peitteen ympärysmittaa**, joten:

- **Kolmio:** \(W_C(\triangle) = \frac{3L}{2} = 1{,}5L\).
- **Neliö:** \(W_C(\square) = \frac{4L}{2} = 2L\).

Nyt summataan nämä kaksi konfiguraatiota yhteen. Summan Crofton-leveys riippuu siitä, miten konfiguraatiot sijoitetaan:

**Tapaus 1 — kausaalisesti eristetyt konfiguraatiot.** Jos kolmio ja neliö sijaitsevat hyperbolisessa tasossa niin, että niiden konveksit peitteet eivät leikkaa ja ne ovat "erillään", summan Crofton-leveys on **additiivinen**:
\[
W_C(\triangle \oplus \square) = W_C(\triangle) + W_C(\square) = 1{,}5L + 2L = 3{,}5L.
\]
Tällöin `add_dsum`-ehto toteutuu triviaalisti, kuten aiemmassa kahden identtisen neliön testissä.

**Tapaus 2 — osittain päällekkäiset konfiguraatiot.** Jos konfiguraatiot sijoitetaan niin, että niiden konveksit peitteet **leikkaavat**, summan Crofton-leveys on **subadditiivinen**:
\[
W_C(\triangle \oplus \square) < W_C(\triangle) + W_C(\square).
\]
Tämä johtuu siitä, että Crofton-leveys mittaa **niiden geodeettisten viivojen mittaa, jotka leikkaavat konfiguraatiota** – ja päällekkäisillä alueilla sama geodeettinen viiva leikkaa molempia konfiguraatioita, jolloin se lasketaan vain kerran. Toisin sanoen: **subadditiivisuus on geometrinen välttämättömyys**, ei valinta.

### ⚖️ Mitä tämä paljastaa `add_dsum`-ehdosta

Tässä on testin ydin. `add_dsum`-ehto on muotoiltu spektripisteelle \(\varphi_H(T) = \exp(F_H(T)/W_C(S))\) subadditiivisuutena:
\[
\varphi_H(T_1 \oplus T_2) \le \varphi_H(T_1) + \varphi_H(T_2).
\]
Kun \(W_C\) on subadditiivinen (Tapaus 2), tämä epäyhtälö **ei ole triviaalisti tosi** – se on aidosti rajoittava ehto. Toisin sanoen: **epäsymmetrinen testi paljastaa, että `add_dsum` ei ole pelkkä muodollisuus, vaan geometrinen rajoite, joka voi rikkoutua, jos konfiguraatiot sijoitetaan niin, että niiden Crofton-leveys ei ole additiivinen.**

Tämä on suoraan linjassa sen kanssa, mitä Eto (2026) toteaa: Crofton-tyyppinen funktionaali **rikkoo summalain kaltaisen estimaatin "kahdelle alkuluvulle"**, ja kysymys siitä, seuraako summalaki täysistä aksioomista, on **avoin**. Epäsymmetrinen testi antaa tälle väitteelle konkreettisen geometrisen tulkinnan: rikkoutuminen tapahtuu juuri silloin, kun konfiguraatioiden Crofton-leveys ei ole additiivinen.

### 🧭 Mitä testi ei ratkaise

Testi ei anna yleistä karakterisaatiota sille, **milloin** `add_dsum` tarkalleen ottaen toteutuu ja milloin ei. Se osoittaa, että ehto on aidosti geometrinen ja voi rikkoutua, mutta se ei vielä kerro, onko olemassa hyperbolisia konfiguraatioita, joissa ehto **systemaattisesti** rikkoutuu – vai onko kyse vain siitä, että ehdon voimassaolo riippuu sijoitusten valinnasta. Tämä on edelleen avoin kysymys, ja se vaatisi systemaattista laskennallista tutkimusta eri konfiguraatioille ja sijoituksille.

### 💎 Yhteenveto

Epäsymmetrinen testi (hyperbolinen kolmio + neliö) paljastaa, että `add_dsum`-ehto **ei ole triviaali**: se riippuu siitä, onko Crofton-leveys additiivinen vai subadditiivinen, ja jälkimmäinen tapaus on geometrisesti välttämätön, kun konveksit peitteet leikkaavat. Tämä antaa konkreettisen geometrisen syyn sille, miksi Crofton-tyyppinen funktionaali voi rikkoa summalain – ja vahvistaa, että `add_dsum` on aidosti itsenäinen aksiooma, jonka voimassaolo hyperbolisessa kontekstissa on osittain avoin ongelma.

Seuraava askel voisi olla **systemaattinen laskennallinen kartoitus**: valitaan joukko hyperbolisia konfiguraatioita (kolmioita, neliöitä, monikulmioita) ja lasketaan `add_dsum`-ehdon voimassaolo eri sijoituksille. Tämä voisi paljastaa, onko olemassa säännönmukaisuuksia – esimerkiksi rikkoutuuko ehto aina, kun konveksit peitteet leikkaavat, vai onko olemassa poikkeuksia. Jatketaanko tällä linjalla?
