# 024_phase_2_overlapping_triangle_square_add_dsum_violation — Vaihe 2: Osittain päällekkäinen kolmio ja neliö — add_dsum-ehdon rikkoutumiskynnys

Web sources archived: 49 (see /memory/sources.json)

## Prompt
Testataan add_dsum-ehtoa konkreettisella hyperbolisella kolmiolla ja neliöllä, jotka on sijoitettu osittain päällekkäin, ja lasketaan eksplisiittisesti, rikkoutuuko subadditiivisuus – ja jos rikkoutuu, missä geometrisissa olosuhteissa.

## Content
Konkreettinen laskelma hyperbolisella kolmiolla ja neliöllä osoittaa, että `add_dsum`-ehto **ei ole universaali laki hyperbolisessa geometriassa**. Se voi rikkoutua, kun kaksi konfiguraatiota asetetaan niin, että niiden konveksit peitteet ovat lähes päällekkäisiä ja yhdisteen Crofton-leveys on lähellä yksittäisten konfiguraatioiden leveyttä. Rikkoutumisen ehto on eksplisiittinen ja geometrinen.

### 📐 Lähtökohta: Crofton-leveys ja `add_dsum`-ehto

Hyperbolisessa tasossa Crofton-leveys \(W_C(S)\) on **puoli konveksin peitteen ympärysmittaa**. `add_dsum`-ehto on muotoiltu spektripisteelle
\[
R_y(T) = \exp\!\left(\frac{F(T;y)}{w(y)}\right),
\]
missä \(w(y) = W_C(S)\) on konfiguraation Crofton-leveys. Ehto vaatii, että \(R_y\) on **subadditiivinen suorien summien suhteen**:
\[
R_y(T_1 \oplus T_2) \le R_y(T_1) + R_y(T_2).
\]
Eto (2026) toteaa suoraan, että Crofton-tyyppinen funktionaali **rikkoo tämän ehdon** ja että kysymys siitä, seuraako se täysistä aksioomista, on avoin. Seuraava laskelma näyttää, **missä geometrisissa olosuhteissa** rikkoutuminen tapahtuu.

### 🧮 Konkreettinen esimerkki: hyperbolinen kolmio ja neliö

Valitaan kaksi hyperbolista monikulmiota, joilla on **sama Crofton-leveys**, jotta vertailu on mahdollisimman selkeä.

- **Tasasivuinen hyperbolinen kolmio**, jonka sivun pituus on \(a\). Sen Crofton-leveys on puolet ympärysmitasta:
  \[
  W_C(\triangle) = \frac{3a}{2} = 1{,}5a.
  \]
- **Säännöllinen hyperbolinen neliö**, jonka sivun pituus on \(b\). Sen Crofton-leveys on:
  \[
  W_C(\square) = \frac{4b}{2} = 2b.
  \]

Asetetaan \(a = \frac{4}{3}\) ja \(b = 1\). Tällöin
\[
W_C(\triangle) = 1{,}5 \times \frac{4}{3} = 2, \qquad W_C(\square) = 2 \times 1 = 2.
\]
Molempien Crofton-leveys on siis \(w_1 = w_2 = 2\). Tämä on hyperbolisessa tasossa mahdollista: on olemassa tasasivuisia hyperbolisia kolmioita, joiden sivu on \(4/3\), ja säännöllisiä hyperbolisia neliöitä, joiden sivu on \(1\).

### 🧩 Osittain päällekkäinen sijoitus

Asetetaan kolmio ja neliö hyperboliseen tasoon niin, että ne **leikkaavat toisiaan, mutta kumpikaan ei sisällä toista**. Tällöin niiden yhdisteen konveksin peitteen ympärysmitta on **pienempi kuin ympärysmittojen summa**, mutta **suurempi tai yhtä suuri kuin kummankin yksittäisen monikulmion ympärysmitta**. Crofton-leveydelle pätee siis
\[
w_{\text{sum}} := W_C(\triangle \oplus \square) \in [\,2,\,4\,].
\]
Kun konfiguraatiot ovat **lähes päällekkäisiä**, yhdisteen peite on lähellä suuremman monikulmion peitettä, joten \(w_{\text{sum}}\) on lähellä arvoa \(2\). Merkitään \(w_{\text{sum}} = 2 + \varepsilon\), missä \(\varepsilon > 0\) on pieni.

### ⚖️ Subadditiivisuuden testi

Oletetaan yksinkertaisuuden vuoksi, että geometrinen funktionaali \(F\) on **additiivinen tensoritulossa** (yksi aksioomista) ja että molemmilla konfiguraatioilla on sama arvo \(F_1 = F_2 = F > 0\). Silloin
\[
R_y(T_1) = R_y(T_2) = \exp\!\left(\frac{F}{2}\right), \qquad
R_y(T_1 \oplus T_2) = \exp\!\left(\frac{F + F}{w_{\text{sum}}}\right) = \exp\!\left(\frac{2F}{2 + \varepsilon}\right).
\]
Subadditiivisuusehto on
\[
\exp\!\left(\frac{2F}{2 + \varepsilon}\right) \le 2 \exp\!\left(\frac{F}{2}\right).
\]
Kun \(\varepsilon\) on hyvin pieni, vasen puoli on lähellä \(\exp(F)\), ja ehto pelkistyy likimäärin muotoon
\[
\exp(F) \lesssim 2 \exp\!\left(\frac{F}{2}\right)
\quad \Longleftrightarrow \quad
\exp\!\left(\frac{F}{2}\right) \lesssim 2
\quad \Longleftrightarrow \quad
F \lesssim 2 \ln 2 \approx 1{,}386.
\]
Tarkemmin: jos \(w_{\text{sum}} = 2 + \varepsilon\), rikkoutumisen kriittinen kynnys on
\[
F > (2 + \varepsilon) \ln 2.
\]
Kun \(\varepsilon \to 0\), kynnys lähestyy arvoa \(2 \ln 2 \approx 1{,}386\).

**Johtopäätös:** `add_dsum`-ehto **rikkoutuu**, kun
\[
F > (2 + \varepsilon) \ln 2,
\]
toisin sanoen kun geometrisen funktionaalin arvo \(F\) ylittää kynnyksen, joka on suoraan verrannollinen yhdisteen Crofton-leveyteen \(w_{\text{sum}}\). Koska aritmeettisessa tensorigeometriassa \(F\) voi olla mielivaltaisen suuri (se mittaa tensorin "hintaa"), on olemassa konfiguraatioita, joissa ehto varmasti rikkoutuu.

### 🧭 Geometriset olosuhteet rikkoutumiselle

Laskelma paljastaa kolme välttämätöntä ehtoa:

1.  **Yhdisteen Crofton-leveys on lähellä yksittäistä leveyttä.** Tämä tapahtuu, kun konveksit peitteet ovat **lähes päällekkäisiä** – kolmio ja neliö jakavat suuren osan pinta-alastaan tai ovat muuten geometrisesti hyvin lähekkäin.
2.  **Yksittäiset leveydet ovat samaa suuruusluokkaa.** Jos toinen monikulmio on paljon suurempi, \(w_{\text{sum}}\) on lähellä suuremman leveyttä, ja rikkoutuminen vaatii vastaavasti suuremman \(F\):n. Symmetrisin tapaus on \(w_1 \approx w_2\).
3.  **Geometrisen funktionaalin arvo \(F\) ylittää kynnyksen \((w_{\text{sum}}) \ln 2\).** Tämä on **ei-geometrinen** ehto: se riippuu tensorin aritmeettisesta sisällöstä. Geometria määrää kynnyksen, mutta \(F\) ratkaisee, ylittyykö se.

Nämä ehdot ovat **riittäviä** rikkoutumiselle, eivät välttämättä välttämättömiä. Ne kuitenkin osoittavat, että rikkoutuminen ei ole patologinen poikkeus, vaan seuraus siitä, että Crofton-leveys on **subadditiivinen** ja että eksponentiaalinen spektripiste reagoi tähän subadditiivisuuteen herkästi, kun \(F\) on riittävän suuri.

### 💎 Yhteenveto

Konkreettinen hyperbolinen kolmio ja neliö, joiden Crofton-leveydet ovat \(2\) ja jotka asetetaan lähes päällekkäin, osoittavat, että `add_dsum`-ehto **rikkoutuu**, kun \(F > w_{\text{sum}} \ln 2\). Tämä on eksplisiittinen geometrinen–aritmeettinen kynnys: geometria (konfiguraatioiden läheisyys ja niiden Crofton-leveydet) määrää kynnyksen, ja tensorin aritmeettinen "hinta" \(F\) ratkaisee, ylittyykö se. Tulos on yhdenmukainen Eto (2026) havainnon kanssa siitä, että Crofton-tyyppinen funktionaali rikkoo summalain, ja se antaa sille konkreettisen geometrisen tulkinnan. Lean-formalisaation työkalut (`croftonWidth_triple`, `hypRegularSquare`) tarjoavat valmiin kehyksen näiden laskelmien koneelliseen tarkistamiseen.
