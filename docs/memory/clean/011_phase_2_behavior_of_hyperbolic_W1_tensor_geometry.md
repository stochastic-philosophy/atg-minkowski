# 011_phase_2_behavior_of_hyperbolic_W1_tensor_geometry — Vaihe 2: Kurssinkorjaus — Crofton-leveys korvaa W₁:n

Web sources archived: 61 (see /memory/sources.json)

## Prompt
Edetään ehdotuksesimukaisesti.

## Content
Kun lähdimme etsimään hyperbolista keskileveyttä, törmäsimme odottamattomaan tulokseen: **hyperbolista tensorigeometriaa on jo olemassa**, eikä se nojaa quermassintegraaleihin tai \(W_1\):een, vaan **Crofton-leveyteen**. Tämä muuttaa suunnitelmaa, ja on rehellistä korjata kurssia ennen kuin jatkamme pidemmälle.

### 🔍 Löydös: hyperbolinen tensorigeometria on jo olemassa

Sekinal/atg-theory -varaston **Chapter V: Hyperbolic Tensor Geometry** käsittelee suoraan kysymystämme. Se toteaa, että hyperbolisessa tasossa voidaan määritellä **yhtäaikainen Crofton-toteutus** (*simultaneous Crofton realization*) jokaiselle enintään neljän pisteen joukolle, ja että hyperboliset ympyrät tukevat eksaktia **wire-metriikkaa**. Samassa luvussa todetaan kuitenkin, että **kokonaisen hyperbolisen tason hintafunktion olemassaolo on avoin ongelma**.

Toinen lähde, *Crofton Tensor Geometry: Hyperbolic Phase Shifts, Cut-Capacity Cones, and Modulo-\(p^q\) Slice-Rank Rigidity in Lean 4*, vahvistaa tämän: se formalisoi hyperbolisen Crofton-leveyden ylemmässä puolitasossa \(\mathbb{H}^2\) ja todistaa **SL(2,\(\mathbb{R}\))-Möbius-invarianssin** äärellisille pistejoukoille. Kolmas lähde, smithian-rr/atg, sisältää Lean-formalisoinnin hyperbolisesta Crofton-geometriasta ja eksaktin kalibroinnin kahden pisteen väliselle Crofton-etäisyydelle.

### 📐 Mikä on Crofton-leveys, ja miksi se eroaa \(W_1\):stä?

Aiemmassa keskustelussa päättelimme, että hyperbolinen keskileveys ei ole yksikäsitteinen ja että \(W_1\) saattaisi olla lähin vastine euklidiselle keskileveydelle. Löydös osoittaa, että tämä päättely oli osittain väärä: **hyperbolisessa tensorigeometriassa keskeinen geometrinen funktionaali ei ole quermassintegraali vaan Crofton-leveys**.

Crofton-leveys määritellään **geodeettisten viivojen leikkausmittojen kautta**. Hyperbolisessa tasossa \(\mathbb{H}^2\) varustettuna Liouville–Santaló-geodeettisella mitalla \(2(v-u)^{-2}\,du\,dv\) Crofton-leveys mittaa sitä, kuinka monta geodeettista viivaa leikkaa annettua pistejoukkoa tai käyrää. Tämä on suora hyperbolinen analogia euklidiselle Crofton-kaavalle, jossa keskileveys voidaan ilmaista integraalina hyperplanejen yli.

Ero \(W_1\):een on olennainen:

- **\(W_1\)** on **quermassintegraali**, joka määritellään keskikaarevuuden kautta ja joka hyperbolisessa avaruudessa sisältää ympäristön kaarevuuden \(-1\) vaikutuksen. Se ei ole "keskileveys" vaan keskimääräinen kaarevuusintegraali.
- **Crofton-leveys** puolestaan on **integroitu leikkauslukumäärä geodeettisten viivojen yli**, ja se on suoraan geometrinen leveyden käsite. Se on SL(2,\(\mathbb{R}\))-invariantti ja redusoituu euklidiseen keskileveyteen siinä mielessä, että euklidisessa tasossa Crofton-kaava antaa keskileveyden.

Näin ollen hyperbolinen tensorigeometria ei tarvitse \(W_1\):tä tai muuta quermassintegraalia keskileveyden korvikkeena: **Crofton-leveys itsessään on se geometrinen funktionaali, joka korvaa euklidisen keskileveyden hyperbolisessa ympäristössä**.

### 🧭 Mitä tämä tarkoittaa projektillemme

Olemme nyt tilanteessa, jossa:

1. **Hyperbolinen versio on olemassa** – ei vain teoreettinen mahdollisuus, vaan Lean 4:llä formalisoitu ja osittain todistettu kehys.
2. **Keskileveyden korvike on Crofton-leveys**, ei quermassintegraali. Tämä ratkaisee aiemman ongelmamme hyperbolisen keskileveyden yksikäsitteisyydestä: Crofton-leveys on kanoninen valinta, joka nousee suoraan hyperbolisen integraaligeometrian Crofton-kaavasta.
3. **Avoin ongelma on koko tason tapaus**: enintään neljän pisteen konfiguraatioille Crofton-toteutus on todistettu, mutta yleinen tapaus on avoin.

### 🧪 Seuraava askel

Ehdotan, että seuraavaksi perehdymme **Crofton-leveyden eksplisiittiseen määritelmään hyperbolisessa avaruudessa** ja siihen, miten se käyttäytyy samoissa laskuesimerkeissä, joilla kandidaatti D kaatui (kaksi pistettä, kolme pistettä, tasasivuinen kolmio). Tavoitteena on ymmärtää, miksi Crofton-leveys onnistuu siinä, missä \(W_1\) ja aiemmat kandidaatit epäonnistuivat – ja mitkä ovat sen rajoitteet (kuten neljän pisteen raja).

Jos haluat, voin seuraavaksi kirjoittaa auki Crofton-leveyden määritelmän hyperbolisessa tasossa ja laskea sen arvot näille kolmelle perusesimerkille. Jatketaanko tällä linjalla?
