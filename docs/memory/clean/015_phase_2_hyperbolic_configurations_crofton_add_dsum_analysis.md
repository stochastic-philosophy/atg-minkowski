# 015_phase_2_hyperbolic_configurations_crofton_add_dsum_analysis — Vaihe 2: Hyperboliset konfiguraatiot ja add_dsum-ehdon toteutuminen

Web sources archived: 33 (see /memory/sources.json)

## Prompt
Tutkitaan seuraavaksi ehdottamasi kysymys: mitkä hyperboliset konfiguraatiot toteuttavat add_dsum-ehdon ja mitkä eivät. Eli jatketaan tällä linjalla.

## Content
Selvä, jatketaan tällä linjalla. Kun tutkimme `CroftonSpectralSystem.add_dsum` -ehtoa Lean-formalisaation valossa, paljastuu, että kysymys "mitkä konfiguraatiot toteuttavat ehdon" tiivistyy pitkälti yhteen geometriseen kriteeriin: **Crofton-leveyden on oltava aidosti positiivinen**. Tämä ehto ei kuitenkaan ole koko totuus, ja hyperbolisessa kontekstissa tilanne on sekä selkeämpi että osin avoimempi kuin saattaisi olettaa.

### 🔑 Kriittinen ehto: `0 < croftonWidth`

Lean-formalisaation lähdekoodi paljastaa, että `add_dsum`-ehto on suojattu vaatimuksella `0 < croftonWidth (Finset.univ.map emb)`. Tämä tarkoittaa, että summalaki ei ole universaali laki, joka pätisi kaikille konfiguraatioille, vaan **ehdollinen vaatimus**, joka edellyttää ei-triviaalia geometrista leveyttä. Repositorion kommentti selventää syytä: yksipisteinen `add_dsum` (jossa leveys on nolla) on ristiriidassa monotonisuusehdon `mono_restrict` kanssa, koska triviaali tapaus `[1]` vs. `[1, 1]` rikkoisi teorian johdonmukaisuuden.

### ✅ Mitkä konfiguraatiot toteuttavat ehdon?

Tämän perusteella voimme erottaa kaksi luokkaa:

**1. Konfiguraatiot, joilla on positiivinen Crofton-leveys (ehto toteutuu).**
Hyperbolisessa tasossa \(\mathbb{H}^2\) Crofton-leveys on positiivinen kaikille konfiguraatioille, joissa on **vähintään kaksi eri pistettä**. Tämä johtuu siitä, että Crofton-leveys kalibroituu eksaktisti hyperboliseen etäisyyteen: `hyp_croftonDist_eq_dist : croftonDist z₁ z₂ = dist z₁ z₂`. Kahden eri pisteen välinen hyperbolinen etäisyys on aina aidosti positiivinen, joten niiden Crofton-leveys on positiivinen. Lean-formalisaatio vahvistaa tämän konstruktiivisesti: `nonempty_twoPoint_croftonSpectralSystem` rakentaa kahden pisteen järjestelmän, joka toteuttaa `CroftonSpectralSystem`-rakenteen ja siten myös `add_dsum`-ehdon.

**2. Konfiguraatiot, joilla on nolla-Crofton-leveys (ehto ei toteudu).**
Yksipisteinen konfiguraatio (tai konfiguraatio, jossa kaikki pisteet yhtyvät) on ainoa degeneroitunut tapaus, jossa Crofton-leveys on nolla. Juuri tämä tapaus suljetaan `add_dsum`-ehdon ulkopuolelle, koska se johtaisi ristiriitaan `mono_restrict`-ehdon kanssa.

### 🧭 Hyperbolisen kontekstin erityispiirre: `hypRegularSquare`

Hyperbolisessa geometriassa on kuitenkin myös monimutkaisempia konfiguraatioita, jotka ansaitsevat huomiota. Lean-formalisaatio sisältää eksplisiittisen hyperbolisen säännöllisen neliön konstruktion `hypRegularSquare s hs`, jolla on todistetut geometriset ominaisuudet: `hypRegularSquare_crossingWalls_empty` ja `hypRegularSquare_crofton_geometry`. Tämä konfiguraatio on tärkeä, koska se osoittaa, että hyperbolisessa avaruudessa on olemassa **eksplisiittisiä, rationaalisilla koordinaateilla määriteltyjä konfiguraatioita**, joille Crofton-geometria on täysin laskettavissa ja jotka siten todennäköisesti toteuttavat `add_dsum`-ehdon (positiivinen leveys). Repositoriossa viitataan myös konkreettiseen numeeriseen todistukseen: `hypRegularSquare_600_strict_separation_at_360`, joka käyttää parametria \(s = 600\) ja tuottaa hyperbolisen etäisyyden \(L \approx 12{,}1007\).

### ⚠️ Mitä tämä ei vielä ratkaise

On tärkeää olla rehellinen siitä, mitä Lean-formalisaatio **ei** osoita. Se, että kahden pisteen konfiguraatio ja hyperbolinen säännöllinen neliö toteuttavat `add_dsum`-ehdon, ei tarkoita, että **kaikki** hyperboliset konfiguraatiot toteuttaisivat sen. Eto (2026) toteaa suoraan, että Crofton-tyyppinen funktionaali rikkoo summalain kaltaisen estimaatin "kahdelle alkuluvulle", ja että kysymys siitä, seuraako summalaki muista aksioomista, on **avoin**. Toisin sanoen:

- `add_dsum` on **aidosti itsenäinen aksiooma**, joka on lisättävä erikseen, jotta Crofton-leveydestä tulisi Strassenin spektripiste.
- Hyperbolisessa kontekstissa **positiivisen leveyden konfiguraatiot** (kuten kahden pisteen parit ja hyperbolinen säännöllinen neliö) ovat turvallisia ehdokkaita, mutta yleinen karakterisointi sille, *mitkä* positiivisen leveyden konfiguraatiot tarkalleen ottaen toteuttavat `add_dsum`-ehdon, on vielä avoin.

### 💎 Yhteenveto

Tutkimuksemme osoittaa, että `add_dsum`-ehto hyperbolisessa kontekstissa tiivistyy pitkälti **Crofton-leveyden positiivisuuteen**: yksipisteiset (nolla-leveys) konfiguraatiot eivät toteuta ehtoa, kun taas kahden pisteen konfiguraatiot ja eksplisiittiset hyperboliset säännölliset neliöt toteuttavat sen. Lean-formalisaatio tarjoaa konkreettisia todistuksia näistä tapauksista, mutta yleinen teoria siitä, mitkä kaikki hyperboliset konfiguraatiot toteuttavat summalain, on edelleen avoin ongelma. Tämä vahvistaa aiemman johtopäätöksemme: summalaki on itsenäinen aksiooma, jonka voimassaolo hyperbolisessa geometriassa on osittain todistettu mutta ei universaalisti taattu.
