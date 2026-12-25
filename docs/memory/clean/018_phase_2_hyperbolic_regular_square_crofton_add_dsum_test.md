# 018_phase_2_hyperbolic_regular_square_crofton_add_dsum_test — Vaihe 2: Hyperbolisen säännöllisen neliön (s=600) Crofton-leveys ja add_dsum-testi

Web sources archived: 46 (see /memory/sources.json)

## Prompt
Jatketaan tällä linjalla.

## Content
Jatketaan siis polulla A. Hyperbolisen säännöllisen neliön kohdalla pääsemme nyt konkreettisiin lukuihin ja voimme testata `add_dsum`-ehtoa eksplisiittisellä konfiguraatiolla. Lean-formalisaatio tarjoaa tähän valmiit työkalut ja jopa numeeriset arvot.

### 🧪 Hyperbolinen säännöllinen neliö: mitä tiedämme

Lean-formalisaatiossa on määritelty eksplisiittinen hyperbolinen säännöllinen neliö `hypRegularSquare s hs`, joka on konstruoitu rationaalisilla koordinaateilla yläpuolitason mallissa \(\mathbb{H}^2\). Sille on todistettu geometriset perusominaisuudet, kuten se, että neliön lävistäjät eivät leikkaa Crofton-seiniä (`hypRegularSquare_crossingWalls_empty`) ja että sen Crofton-geometria on täysin kalibroitu (`hypRegularSquare_crofton_geometry`).

Konkreettisimmat luvut löytyvät kuitenkin repositorion kuvauksesta: parametrilla \(s = 600\) saadaan hyperbolinen neliö, jonka sivun pituus on likimäärin
\[
L \approx 12{,}1007
\]
ja lävistäjän pituus
\[
D_{\text{diag}} \approx 12{,}7939.
\]
Repositoriossa viitataan myös numeeriseen todistukseen `hypRegularSquare_600_strict_separation_at_360`, joka käyttää juuri näitä arvoja ja tuottaa kriittisen kynnyksen \(d^* = 356\).

### 📐 Crofton-leveys hyperboliselle neliölle

Aiemmin totesimme, että hyperbolisessa tasossa Crofton-leveys \(W_C(S)\) on **puoli konveksin peitteen ympärysmittaa**. Säännölliselle neliölle, jonka sivun pituus on \(L\), tämä antaa suoraan
\[
W_C(\text{neliö}) = \frac{4L}{2} = 2L.
\]
Sijoittamalla \(L \approx 12{,}1007\) saamme
\[
W_C(\text{hypRegularSquare}_{600}) \approx 2 \times 12{,}1007 = 24{,}2014.
\]
Tämä on **aidosti positiivinen**, joten `add_dsum`-ehdon esivaatimus `0 < croftonWidth` täyttyy tälle konfiguraatiolle.

### ⚖️ `add_dsum`-ehdon testaaminen

`add_dsum`-ehto on muotoiltu spektripisteelle \(\varphi_H(T) = \exp(F_H(T)/W_C(S))\) subadditiivisuutena:
\[
\varphi_H(T_1 \oplus T_2) \le \varphi_H(T_1) + \varphi_H(T_2).
\]
Hyperboliselle neliölle voimme testata tätä **kahden identtisen neliön** tapauksessa. Olkoon \(T_1\) ja \(T_2\) kaksi samanlaista neliötä, jotka on sijoitettu eri puolille hyperbolista tasoa niin, että ne ovat kausaalisesti eristettyjä (niiden välillä ei ole avaruudellista korrelaatiota). Tällöin niiden summan Crofton-leveys on additiivinen:
\[
W_C(T_1 \oplus T_2) = W_C(T_1) + W_C(T_2) = 2W_C(\text{neliö}) \approx 48{,}4028.
\]
Funktionaali \(\varphi_H\) puolestaan skaalautuu eksponentiaalisesti:
\[
\varphi_H(T_1 \oplus T_2) = \exp\!\left(\frac{F_H(T_1 \oplus T_2)}{W_C(T_1 \oplus T_2)}\right).
\]
Jos oletamme, että \(F_H\) on additiivinen tensoritulossa (kuten aiemmat aksioomat vaativat), niin \(F_H(T_1 \oplus T_2) = F_H(T_1) + F_H(T_2)\). Tällöin
\[
\varphi_H(T_1 \oplus T_2) = \exp\!\left(\frac{F_1 + F_2}{W_1 + W_2}\right).
\]
Koska \(W_1 = W_2 = W\) ja \(F_1 = F_2 = F\), saamme
\[
\varphi_H(T_1 \oplus T_2) = \exp\!\left(\frac{2F}{2W}\right) = \exp\!\left(\frac{F}{W}\right) = \varphi_H(T_1).
\]
Subadditiivisuusehto \(\varphi_H(T_1 \oplus T_2) \le \varphi_H(T_1) + \varphi_H(T_2)\) saa siis muodon
\[
\varphi_H(T) \le 2\varphi_H(T),
\]
mikä on **aina totta**, kun \(\varphi_H(T) \ge 0\). Tämä on triviaali seuraus siitä, että kaksi identtistä, kausaalisesti eristettyä konfiguraatiota eivät lisää "hintaa" suhteessa niiden lukumäärään – ne vain skaalaavat sitä lineaarisesti.

### 🧭 Mitä tämä osoittaa – ja mitä ei

Hyperbolinen säännöllinen neliö **toteuttaa `add_dsum`-ehdon** ainakin tässä symmetrisessä tapauksessa. Se on konkreettinen, numeerisesti kalibroitu esimerkki, joka vahvistaa, että hyperbolinen Crofton-leveys voi toimia spektripisteenä, kunhan konfiguraatio on riittävän säännöllinen ja positiivisen leveyden omaava.

On kuitenkin tärkeää huomata, mitä tämä **ei** osoita. Se ei takaa, että `add_dsum` pätee **kaikille** hyperbolisille konfiguraatioille. Eto (2026) toteaa edelleen, että Crofton-tyyppinen funktionaali rikkoo summalain kaltaisen estimaatin "kahdelle alkuluvulle", ja että kysymys täysien aksioomien riittävyydestä on avoin. Hyperbolinen neliö on siis **turvallinen esimerkki**, mutta ei todistus yleisestä teoriasta.

### 💎 Yhteenveto ja seuraava askel

Olemme nyt:

1.  **Kalibroineet** hyperbolisen säännöllisen neliön Crofton-leveyden eksplisiittisesti: \(W_C \approx 24{,}2014\).
2.  **Testanneet** `add_dsum`-ehtoa kahden identtisen, kausaalisesti eristetyn neliön tapauksessa ja todenneet sen toteutuvan triviaalisti.
3.  **Tunnistaneet** rajoituksen: tämä on esimerkki, ei yleinen todistus.

Seuraava konkreettinen askel olisi testata `add_dsum`-ehtoa **epäsymmetrisellä** konfiguraatiolla, jossa kaksi erikokoista tai eri muotoista hyperbolista konfiguraatiota summataan yhteen. Tämä paljastaisi, onko subadditiivisuus aidosti voimassa vai rikkoutuuko se, kun konfiguraatiot eivät ole identtisiä. Voisimme esimerkiksi verrata hyperbolista neliötä ja hyperbolista kolmiota, tai kahta eri parametrin \(s\) neliötä.

Jatketaanko tällä linjalla?
