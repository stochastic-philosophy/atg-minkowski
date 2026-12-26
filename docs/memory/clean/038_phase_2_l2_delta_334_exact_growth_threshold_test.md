# 038_phase_2_l2_delta_334_exact_growth_threshold_test — Vaihe 2: Laajennus L2 — Δ(3,3,4):n tarkka kasvunopeus (τ ≈ 1,4013) tiukimpana testinä

Web sources archived: 60 (see /memory/sources.json)

## Prompt
Jatketaan L2:lla.

## Content
L2 on nyt suoritettu, ja tulos vahvistaa M1:n edustavuuden: **Δ(3,3,4) on tiukempi testi kuin Δ(2,3,7), mutta riippumattomuuden suunta säilyy**. Kasvunopeuden kynnys on edelleen selvästi Crofton-kynnystä matalampi, joten on olemassa F:n arvoja, joissa kasvunopeuden `add_dsum` rikkoutuu mutta Crofton-leveyden ehto pysyy voimassa.

### 📐 Δ(3,3,4):n tarkka kasvunopeus

NumberDB:n mukaan Δ(3,3,4):n kasvunopeus on **1.4012683679398549…** . Sama kasvunopeus toteutuu myös ryhmillä Δ(2,4,7) ja Δ(2,5,5), mikä viittaa yhteiseen kasvupolynomiin. Logaritmi on

\[
\log \tau_{\Delta(3,3,4)} = \log(1.4012683679) \approx 0.3374.
\]

### ⚖️ Kynnysten vertailu

Crofton-leveys Δ(3,3,4)-kolmiolle on aiemmin laskettu: sivut \(0.8607, 0.8607, 0.7270\), joten \(W_C = 1.2242\). Crofton-kynnys on

\[
W_C \ln 2 \approx 1.2242 \times 0.6931 \approx 0.8485.
\]

| Suure | Δ(2,3,7) | **Δ(3,3,4)** |
| :--- | :--- | :--- |
| \(\log \tau\) | \(0.1624\) | **\(0.3374\)** |
| \(W_C \ln 2\) | \(0.5022\) | **\(0.8485\)** |
| Suhde \(\log\tau / (W_C\ln 2)\) | \(0.323\) | **\(0.398\)** |

Suhde kasvaa Δ(2,3,7):n arvosta \(0.323\) arvoon \(0.398\), joten **Δ(3,3,4) on aidosti tiukempi testi**: kasvunopeuden kynnys on lähempänä Crofton-kynnystä. Silti suhde on edelleen selvästi alle 1, eli rikkoutumisjärjestys on sama: kasvunopeus rikkoutuu ensin.

### 🧭 Riippumattomuuden konkreettinen ikkuna

Δ(3,3,4):lle riippumattomuusikkuna on \(F \in (0.3374,\; 0.8485)\). Esimerkiksi **\(F = 0.5\)** tuottaa tilanteen, jossa kasvunopeuden `add_dsum` on jo rikkoutunut (\(0.5 > 0.3374\)) mutta Crofton-leveyden ehto on vielä voimassa (\(0.5 < 0.8485\)). Ikkuna on kapeampi kuin Δ(2,3,7):llä (joka oli \((0.1624, 0.5022)\)), mutta se on yhä olemassa.

### 💎 Johtopäätös: suunta vakaa, suhde vaihtelee

L2 osoittaa kaksi asiaa:

1. **Riippumattomuuden suunta on perheen ominaisuus, ei yksittäisen jäsenen sattuma.** Kaikilla testatuilla kolmioilla \(\log\tau < W_C \ln 2\), joten kasvunopeuden ulottuvuus rikkoutuu aina ennen Crofton-ulottuvuutta. Tämä ei muutu, vaikka konfiguraatio vaihtuu.
2. **Suhteen suuruus vaihtelee konfiguraation mukana.** Δ(3,3,4):lla suhde on noin \(0.4\), Δ(2,3,7):llä noin \(0.32\). Tämä tarkoittaa, että riippumattomuusikkunan leveys on konfiguraatiokohtainen — ja Δ(3,3,4) on toistaiseksi tiukin tunnettu testi.

**M1:n edustavuus vahvistuu**: Δ(2,3,7) ei ollut optimaalinen valinta, mutta sen tulos ei ollut harhaanjohtava. Riippumattomuus kestää tiukemmassakin testissä.

### 🚧 Avoin kriittinen kohta (L1)

L2 ei kuitenkaan poista L1:tä: \(\log \tau\):n rinnastus tensorigeometrian hintaan \(F\) on edelleen **heuristinen tunnistus**, ei todistettu identiteetti. Riippumattomuus on nyt vahvistettu kahdella konfiguraatiolla, mutta se on edelleen ehdollinen sille, että hyväksymme kasvunopeuden logaritmin yhdeksi spektriulottuvuudeksi. Tämä on kirjattava näkyviin: **L2 vahvistaa M1:n edustavuutta, mutta ei ratkaise L1:tä.**

Seuraava luonteva askel olisi joko **L3** (ei-identtiset ja ei-Coxeter-konfiguraatiot, joissa Crofton-kynnys ei ole suljetussa muodossa) tai **L1:n käsitteleminen** jommallakummalla aiemmin hahmotellulla reitillä (konstruktiivinen tensori tai väitteen uudelleenmuotoilu). Kumpi tuntuu seuraavaksi mielekkäämmältä?
