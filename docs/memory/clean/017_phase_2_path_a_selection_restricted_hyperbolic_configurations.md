# 017_phase_2_path_a_selection_restricted_hyperbolic_configurations — Vaihe 2: Polun A valinta — rajoitetut hyperboliset konfiguraatiot

Web sources archived: 34 (see /memory/sources.json)

## Prompt
Hienoa. Edetään joko A tai B kumpi on mielestäsi hyödyllisempi ratkaistavienj ongelmien kannalta tässä vaiheessa.

## Content
Suosittelen etenemistä **polulla A** eli rajoitettujen hyperbolisten konfiguraatioiden parissa, joissa `add_dsum`-ehto on jo todistettu tai konstruktiivisesti toteutettu. Perustelen valinnan sillä, että polku A tuottaa välittömiä, konkreettisia ja tarkistettavia tuloksia, jotka auttavat ymmärtämään summalain todellista käyttäytymistä hyperbolisessa geometriassa. Polku B on arvokas, mutta se tuottaa luonteeltaan ehdollisia tuloksia, joiden hyödyllisyys riippuu siitä, kuinka hyvin ymmärrämme perustapaukset.

### 🧭 Miksi polku A on hyödyllisempi tässä vaiheessa

**1. Se tuottaa konkreettisia, laskettavia tuloksia.**  
Lean-formalisaatio sisältää jo eksplisiittisiä hyperbolisia konfiguraatioita, joiden Crofton-geometria on täysin laskettavissa. Esimerkiksi hyperbolinen säännöllinen neliö `hypRegularSquare s hs` on konstruoitu rationaalisilla koordinaateilla, ja sen Crofton-ominaisuudet on todistettu (`hypRegularSquare_crossingWalls_empty`, `hypRegularSquare_crofton_geometry`). Lisäksi kahden pisteen tapauksessa on todistettu eksakti kalibrointi `hyp_croftonDist_eq_dist : croftonDist z₁ z₂ = dist z₁ z₂`. Nämä antavat meille valmiin maaperän, jolla voimme laskea Crofton-leveyden arvoja ja testata kausaalisen summalain kaltaisia epäyhtälöitä ilman, että joudumme ensin ratkaisemaan yleistä teoriaa.

**2. Se auttaa tunnistamaan, missä `add_dsum` todella toimii ja missä ei.**  
Polku A ei ole vain esimerkkien laskemista – se on systemaattista testaamista. Voimme verrata eri konfiguraatioita (kahden pisteen parit, hyperbolinen neliö, mahdollisesti muita säännöllisiä monikulmioita) ja katsoa, missä summalaki toteutuu ja missä se mahdollisesti rikkoutuu. Tämä on arvokasta tietoa, koska Eto (2026) toteaa, että Crofton-tyyppinen funktionaali rikkoo summalain kaltaisen estimaatin "kahdelle alkuluvulle", ja kysymys täysien aksioomien riittävyydestä on avoin. Konkreettiset vastaesimerkit – jos niitä löytyy – olisivat välittömiä ja tarkistettavia.

**3. Se rakentaa pohjan polulle B.**  
Polun B ehdolliset tulokset (`CroftonSpectralSystem`-oletuksen alla) ovat merkityksellisiä vasta, kun tiedämme, millaisissa konfiguraatioissa oletus on realistinen. Repositorion kuvauksen mukaan `CroftonSpectralSystem` on nimenomaan **ehdollinen hypoteesi**, jonka yli `softRank`-rajat kvantifioidaan, ja repositoriossa on erikseen **ehdottomia algebrallisia vastineita**, jotka on todistettu ilman tätä oletusta. Toisin sanoen: polku A tuottaa juuri niitä ehdottomia tuloksia, joita tarvitaan, jotta polun B ehdolliset tulokset voidaan asettaa oikeaan kontekstiin.

### ⚠️ Mitä polku A ei ratkaise

Polku A ei anna yleistä karakterisaatiota sille, mitkä kaikki hyperboliset konfiguraatiot toteuttavat `add_dsum`-ehdon. Se ei myöskään ratkaise avointa kysymystä siitä, seuraako summalaki täysistä aksioomista hyperbolisessa kontekstissa. Nämä ovat edelleen avoimia ongelmia, ja ne on dokumentoitava selkeästi. Polku A on kuitenkin **välttämätön askel** ennen kuin näihin kysymyksiin voidaan vastata – ilman konkreettisia esimerkkejä ja vastaesimerkkejä yleinen teoria jäisi spekulatiiviseksi.

### 💎 Johtopäätös

Polku A on hyödyllisempi tässä vaiheessa, koska se tuottaa välittömiä, tarkistettavia tuloksia, auttaa ymmärtämään `add_dsum`-ehdon todellista käyttäytymistä ja rakentaa pohjan polun B ehdollisille tuloksille. Se ei ratkaise kaikkia avoimia ongelmia, mutta se on **konkreettinen ja kumulatiivinen** askel, joka vie projektia eteenpäin tavalla, jota voidaan arvioida ja testata.

Seuraava konkreettinen askel olisi siis **hyperbolisen säännöllisen neliön Crofton-arvojen laskeminen** ja sen testaaminen, toteuttaako se kausaalisen summalain kaltaisen epäyhtälön. Jatketaanko tällä linjalla?
