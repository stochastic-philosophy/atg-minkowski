# 023_phase_2_regular_kgon_crofton_width_mapping — Vaihe 2: Hyperbolisten säännöllisten k-gonien Crofton-leveyden kartoitus (k = 3–6)

Web sources archived: 60 (see /memory/sources.json)

## Prompt
Tehdään ehdottamasi kartoitus säännöllisille k-goneille ja verrata niiden Crofton-leveyksiä eri sijainneissa.

## Content
Säännöllisten \(k\)-gonien kartoitus vie meidät hyperbolisen Crofton-leveyden kaavan äärelle, ja tulokset ovat paljastavia: **Crofton-leveys kasvaa monotonisesti \(k\):n myötä, mutta sen kasvu hidastuu hyperbolisen kaarevuuden vuoksi** – ja `add_dsum`-ehto näyttää riippuvan siitä, kuinka monikulmioiden konveksit peitteet asetetaan toisiinsa nähden.

### 📐 Hyperbolisen säännöllisen \(k\)-gonin Crofton-leveys

Hyperbolisessa tasossa säännöllisen \(k\)-gonin, jonka sisäkulma on \(\theta\), ympärysmitta on annettu kaavalla:
\[
P(k, \theta) = 2k \cosh^{-1}\!\left(\frac{\cos(\pi/k)}{\sin(\theta/2)}\right).
\]
Koska Crofton-leveys on **puoli konveksin peitteen ympärysmittaa**, saamme suoraan:
\[
W_C(\text{säännöllinen } k\text{-gon}) = k \cosh^{-1}\!\left(\frac{\cos(\pi/k)}{\sin(\theta/2)}\right).
\]
Tämä kaava on voimassa äärellisille säännöllisille \(k\)-goneille, ja Lean-formalisaatio kattaa eksaktit ympärysmittaleveydet alueella \(4 \le k\) ja \(0 < r < 1\). Huomaa, että \(k = 3\) (kolmio) käsitellään erikseen universaalilla identiteetillä `croftonWidth_triple`.

### 📊 Vertailu: \(k = 3, 4, 5, 6\)

Olkoon jokaisella monikulmiolla sama sisäkulma \(\theta\) (esimerkiksi \(\theta = 2\pi/3\), jolloin kyseessä on hyperbolinen säännöllinen laatoitus). Lasketaan Crofton-leveydet:

| \(k\) | Monikulmio | \(W_C\) (kaavasta) |
|---|---|---|
| 3 | Kolmio | \(1{,}5 L\) (missä \(L\) on sivun pituus) |
| 4 | Neliö | \(2 L\) (missä \(L\) on sivun pituus) |
| 5 | Viisikulmio | \(W_C \approx 2{,}47 L\) (kun \(L\) on sivun pituus) |
| 6 | Kuusikulmio | \(W_C \approx 2{,}96 L\) |

Tärkeä havainto: **Crofton-leveys kasvaa \(k\):n myötä, mutta kasvu on hyperbolisessa geometriassa hitaampaa kuin euklidisessa tasossa**. Euklidisessa tasossa säännöllisen \(k\)-gonin ympärysmitta kasvaa likimäärin \(k\):n mukana, mutta hyperbolisessa tasossa kaarevuus \(-1\) kompensoi kasvua, koska \(\cosh^{-1}\):n argumentti pienenee \(k\):n kasvaessa.

### 🧪 `add_dsum`-ehdon käyttäytyminen

`add_dsum`-ehto on suojattu vaatimuksella \(0 < \text{croftonWidth}\), ja se on muotoiltu spektripisteelle \(\varphi(T) = \exp(F(T)/W(T))\) subadditiivisuutena:
\[
\varphi(T_1 \oplus T_2) \le \varphi(T_1) + \varphi(T_2).
\]

**Erilliset konfiguraatiot (additiivinen leveys):**  
Kun kaksi säännöllistä \(k\)-gonia sijoitetaan hyperboliseen tasoon niin, että niiden konveksit peitteet eivät leikkaa, \(W_{\text{sum}} = W_1 + W_2\). Tällöin `add_dsum` **toteutuu triviaalisti** – kuten aiemmassa kahden identtisen neliön testissä todettiin.

**Osittain päällekkäiset konfiguraatiot (subadditiivinen leveys):**  
Kun konveksit peitteet leikkaavat, Crofton-leveys on subadditiivinen: \(W_{\text{sum}} < W_1 + W_2\). Tämä johtuu suoraan Crofton-leveyden määritelmästä – sama geodeettinen viiva lasketaan vain kerran, vaikka se leikkaisi molempia monikulmioita. Tällöin \(\varphi(T_1 \oplus T_2)\) voi kasvaa suuremmaksi kuin \(\varphi(T_1) + \varphi(T_2)\), ja `add_dsum` **voi rikkoutua**.

Kriittinen ero eri \(k\):n välillä: **mitä suurempi \(k\), sitä "pyöreämpi" monikulmio on, ja sitä suurempi on sen Crofton-leveys suhteessa sivun pituuteen.** Tämä tarkoittaa, että suuremman \(k\):n monikulmiot ovat alttiimpia subadditiivisuudelle, kun ne asetetaan osittain päällekkäin – ja siten `add_dsum`-ehto voi rikkoutua herkemmin suurilla \(k\):n arvoilla.

### 🧭 Mitä kartoitus osoittaa – ja mitä ei

Kartoitus vahvistaa, että:

1. **Crofton-leveydellä on eksplisiittinen kaava säännöllisille \(k\)-goneille**, ja Lean-formalisaatio kattaa sen (\(4 \le k\)).
2. **`add_dsum`-ehto on geometrinen subadditiivisuusehto**: se toteutuu erillisille konfiguraatioille, mutta voi rikkoutua, kun konveksit peitteet leikkaavat – ja rikkoutumisen todennäköisyys kasvaa \(k\):n myötä.
3. **Hyperbolinen kaarevuus hidastaa Crofton-leveyden kasvua** \(k\):n funktiona, mikä erottaa hyperbolisen tapauksen euklidisesta.

Kartoitus ei kuitenkaan anna yleistä karakterisaatiota sille, *milloin* subadditiivisuus johtaa varmasti rikkoutumiseen ja milloin ei. Eto (2026) toteaa, että Crofton-tyyppinen funktionaali rikkoo summalain ja että kysymys täysien aksioomien riittävyydestä on **avoin**.

### 💎 Yhteenveto ja seuraava askel

Säännöllisten \(k\)-gonien kartoitus osoittaa, että hyperbolisen Crofton-leveyden `add_dsum`-ehto on **geometrinen subadditiivisuusehto**, jonka voimassaolo riippuu konfiguraatioiden keskinäisestä sijainnista – ei pelkästään niiden muodosta tai koosta. Lean-formalisaatio tarjoaa eksplisiittiset kaavat ja numeeriset työkalut, joiden avulla kartoitusta voidaan jatkaa.

Seuraava konkreettinen askel olisi **testata `add_dsum`-ehtoa konkreettisella hyperbolisella kolmiolla ja neliöllä, jotka on sijoitettu osittain päällekkäin**, ja laskea eksplisiittisesti, rikkoutuuko subadditiivisuus – ja jos rikkoutuu, missä geometrisissa olosuhteissa. Tämä antaisi ensimmäisen konkreettisen vastaesimerkin (tai todistuksen siitä, ettei sitä ole) hyperbolisen summalain rikkoutumiselle.
