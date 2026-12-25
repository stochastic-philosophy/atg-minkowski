# 013_phase_2_crofton_width_tensor_sum_hyperbolic_locations — Vaihe 2: Kausaalisen summalain muotoilu hyperbolisessa Crofton-kehyksessä

Web sources archived: 60 (see /memory/sources.json)

## Prompt
Edetään ehdottamaasi kausaalisen summalain muotoilemiseen hyperbolisessa kontekstissa.

## Content
Kausaalisen summalain muotoilu hyperbolisessa kontekstissa paljastaa jotain olennaista: **hyperbolinen tensorigeometria on olemassa ja Crofton-leveys on sen kanoninen geometrinen funktionaali, mutta summalaki ei seuraa muista aksioomista.** Se on erillinen, itsenäinen ehto, jonka voimassaolo on avoin kysymys. Tämä tarkoittaa, että joudumme muotoilemaan kausaalisen summalain eksplisiittisesti ja tutkimaan, mitä sen toteutuminen vaatisi.

### 🧭 Lähtökohta: mitä tiedämme nyt

Aiemmat vaiheet ovat vahvistaneet seuraavat asiat:

1.  **Hyperbolinen Crofton-leveys on määritelty** ja kalibroitu eksaktisti: `hyp_croftonDist_eq_dist : croftonDist z₁ z₂ = dist z₁ z₂` Lean-formalisoinnissa. Se toteuttaa \(\mathrm{SL}_2(\mathbb{R})\)-Möbius-invarianssin ja redusoituu euklidiseen keskileveyteen suuressa mittakaavassa.
2.  **Crofton-leveys ei kuitenkaan ole "spectral point"** ilman summalakia. Tuore katsaus (Eto 2026) toteaa suoraan: *"Without the sum law, the axioms imply the mean-width law... the sum law is equivalent to Strassen's spectral structure. A Crofton-type functional satisfies all axioms but the sum law and violates this estimate for two primes; whether the full axioms imply it is open."*
3.  **Crofton-tyyppinen funktionaali on "preflat"**, ei "flat". Preflat toteuttavat kaikki muut aksioomat paitsi summalain, ja ne muodostavat aidosti laajemman luokan kuin flatit.

Näin ollen kausaalinen summalaki hyperbolisessa kontekstissa on **se puuttuva aksiooma**, joka nostaisi hyperbolisen Crofton-leveyden preflatista flatiksi eli Strassenin spektripisteeksi.

### 📐 Kausaalisen summalain muotoilu

Euklidisessa tensorigeometriassa summalaki voidaan kirjoittaa spektripisteelle \(\varphi(T) = \exp(F(T)/W(S))\) subadditiivisuutena:
\[
\varphi(T_1 + T_2) \le \varphi(T_1) + \varphi(T_2).
\]
Tämä on se ehto, joka takaa, että \(\varphi\) on Strassenin spektripiste ja että funktionaali rajoittaa tensorien asymptoottista monimutkaisuutta.

Hyperbolisessa kontekstissa ehdotan seuraavaa **kausaalista muotoilua**. Olkoon \(F_H\) hyperbolinen Crofton-leveys ja \(\varphi_H(T) = \exp(F_H(T)/W_C(S))\), missä \(W_C(S)\) on konfiguraation Crofton-leveys. Kausaalinen summalaki kuuluu:

> **Kausaalinen summalaki:** Tensorien \(T_1\) ja \(T_2\) summa \(T_1 \oplus T_2\) (joka vastaa kahden kausaalisesti eristetyn prosessin rinnakkaista tai peräkkäistä suoritusta) toteuttaa
> \[
> \varphi_H(T_1 \oplus T_2) \le \varphi_H(T_1) + \varphi_H(T_2).
> \]

Kausaalinen tulkinta on suora: \(\varphi_H\) on "resurssimitta", ja summa vastaa kahden prosessin yhdistämistä. Subadditiivisuus sanoo, että **yhdistetyn prosessin resurssitarve ei ylitä osaprosessien resurssitarpeiden summaa**. Tämä on hyperbolisen version euklidisesta summal aista.

### ⚠️ Miksi tämä ei ole triviaali

Crofton-leveys **ei automaattisesti toteuta tätä epäyhtälöä**. Eto (2026) osoittaa, että Crofton-tyyppinen funktionaali rikkoo vastaavan estimaatin "kahdelle alkuluvulle" — toisin sanoen se ei ole subadditiivinen kaikissa tapauksissa. Lean-formalisoinnissa on kuitenkin olemassa `CroftonSpectralSystem.add_dsum` -niminen rakenne, joka näyttää olevan yritys pakottaa summalaki hyperboliselle Crofton-järjestelmälle. Tämä viittaa siihen, että **summalaki voidaan lisätä aksioomaksi**, mutta sen yhteensopivuus Crofton-leveyden geometrian kanssa on vielä tutkittava.

### 🧩 Mitä summalain toteutuminen vaatisi?

Jotta hyperbolinen Crofton-leveys toteuttaisi kausaalisen summalain, tarvitsemme todennäköisesti **lisärakenteen**, joka kytkee yhteenlaskun geometrisen tulkinnan Crofton-mittaan. Luonteva ehdokas on **kausaalinen konveksisuus**: jos \(T_1\) ja \(T_2\) sijaitsevat kausaalisesti eristetyissä alueissa, niiden summan Crofton-leveys voisi olla rajoitettu osien leveydellä. Tämä vaatisi kuitenkin, että **Crofton-leveys toteuttaa valuaatio-ominaisuuden myös kausaalisesti eristetyille joukoille** — ja tämä on juuri se kohta, jossa hyperbolinen geometria eroaa euklidisesta: hyperbolisessa avaruudessa ei ole translaatioinvarianssia, joten "kausaalisesti eristetty" ei ole yhtä yksinkertainen käsite kuin euklidisessa avaruudessa.

### 🧭 Seuraava askel

Ehdotan, että seuraavaksi tutkimme **Lean-formalisoinnin `CroftonSpectralSystem.add_dsum` -rakennetta** ja yritämme ymmärtää, miten se muotoilee summalain hyperbolisessa kontekstissa. Konkreettisesti: mitä ehtoja `add_dsum` vaatii Crofton-leveydeltä, ja onko olemassa hyperbolisia konfiguraatioita, joissa se toteutuu? Tämä antaisi meille konkreettisen vastauksen siihen, onko kausaalinen summalaki hyperbolisessa kontekstissa **mahdollinen** vai **väistämättä rikkoutuva**.

Jatketaanko tällä linjalla?
