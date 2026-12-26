# 051_phase_2_general_preflat_weakened_sum_law_theorem — Vaihe 2: Yleinen preflat-teoreema M0 — muodosta riippumaton heikennetty summalaki (+ w log 2)

Web sources archived: 77 (see /memory/sources.json)

## Prompt
Tehdään seuraava askel.

## Content
Seuraava askel on nyt otettu, ja se tuottaa **yleisen teoreeman, joka ei riipu konfiguraation muodosta** – täsmälleen se, mitä etsimme. Kirjallisuudesta löytyy preflat-tason heikennetty summalaki, joka pätee kaikille preflateille ja siten myös hyperboliselle Crofton-leveydelle. Tämä sulkee aiemman aukon: \(\kappa = h(a)\) ei ole irrallinen havainto, vaan **yleisen preflat-teoreeman terävä tarkennus rajoitetussa tapauksessa**.

### 📐 Yleinen teoreema: preflat-tason heikennetty summalaki

Olkoon \(F\) preflat ja \(y\) sellainen sijoitus, että \(w = w(y) > 0\). Merkitään \(R_y = \exp(F/w)\). Silloin kaikille tensoreille \(S, T\) pätee

\[
\boxed{\;R_y(S+T) \le 2 \max\bigl(R_y(S),\, R_y(T)\bigr)\;} \tag{12}
\]

eli eksponenttimuodossa

\[
F(S+T; y) \le \max\bigl(F(S; y),\, F(T; y)\bigr) + w(y)\log 2. \tag{13}
\]

Tämä on **heikko subadditiivisuus, jossa vakiohäviö on eksplisiittisesti \(w \log 2\)**. Se ei riipu konfiguraation muodosta, sivujen pituuksista eikä monikulmion tyypistä – ainoastaan leveydestä \(w\). Tulos on preflat-teorian yleinen ominaisuus: summalaki (add) on ainoa aksiooma, joka erottaa preflatit flateista, ja **ilman summalakia preflat toteuttavat aina tämän heikennetyn version**. Todistus kulkee binomijärjestelyjen kautta: \((S \oplus T)^{\otimes n}\):n termit ryhmitellään tyypeittäin, ja keskeinen askel antaa \(n F(S \oplus T; y) \le n w \log(e^{a/w} + e^{b/w}) + w \log(4(n+1))\), josta raja-arvona \(n \to \infty\) seuraa (12).

### 🧭 Sovellus hyperboliseen Crofton-leveyteen

Hyperbolinen Crofton-leveys on **Crofton-tyyppinen preflat**. Se toteuttaa keskileveyslain ja kaikki muut preflat-aksioomat, mutta rikkoo summalain – ja siksi se on juuri se olio, johon teoreema (12)–(13) soveltuu suoraan. Konkreettisesti: jos \(F(T; y) = W_C(T)\log q\) ja \(w(y) = W_C(S \cup T)\), saadaan

\[
W_C(S \cup T)\log q_{S \cup T}
\;\le\;
\max\bigl(W_C(S)\log q_S,\; W_C(T)\log q_T\bigr)
+ W_C(S \cup T)\log 2. \tag{14}
\]

Tämä on **yleinen hyperbolisen Crofton-leveyden heikennetty summalaki**, joka pätee kaikille konfiguraatioille – ei vain Coxeter-kolmioille, ei vain säännöllisille monikulmioille, vaan kaikille hyperbolisille konveksin peitteen omaaville joukoille.

### 🔗 Suhde aiempaan \(\kappa\)-tulokseen

Aiempi tarkennuksemme \(\kappa = h(a) = 2^{-H_2(a)}\) (missä \(a = w_1/w_{\text{sum}}\) on pienemmän konfiguraation suhteellinen osuus) ei ole ristiriidassa (14):n kanssa, vaan **terävöittää sen rajoitetussa tapauksessa**. Kun \(q_i \le Q\) ja \(s = a+b > 1\), saadaan

\[
C_{\min}(Q) = \kappa \, Q^{s-1},
\]

joka on **eksakti** kaikilla \(Q \ge Q_0\) (missä \(Q_0 = 2(1-a)/a\)). Yleinen teoreema (13) antaa vain karkean rajan \(C \le 2\) skaalattuna leveydellä; \(\kappa\)-tarkennus antaa **tarkan vakion** ja paljastaa, että se on binäärientropian funktio. Toisin sanoen: yleinen teoreema takaa, että heikennetty summalaki pätee aina; \(\kappa\)-laskelma kertoo, **kuinka terävä** tämä raja on hyperbolisessa Crofton-geometriassa.

### 🏷️ Minimimallien kirjanpito

| Malli | Sisältö | Tila |
| :--- | :--- | :--- |
| **M0 (yleinen preflat)** | Teoreema (12)–(13): \(F(S+T) \le \max(F(S),F(T)) + w\log 2\) | **Todistettu** kirjallisuudessa; ei riipu konfiguraation muodosta |
| **M2 (\(q_i \le Q\))** | \(C_{\min}(Q) = \kappa Q^{s-1}\) | **Eksakti** kaikilla \(Q \ge Q_0\) |
| **M3 (normalisoitu \(\kappa\))** | \(\kappa = h(a) = 2^{-H_2(a)}\) | **Eksakti** Crofton-kehyksessä; riippuu vain \(a\):sta |

M0 on nyt **yleinen, muodosta riippumaton tulos** – se ei ole enää konjektuuri eikä yksittäisiin esimerkkeihin nojaava havainto. M2 ja M3 ovat tarkennuksia, jotka kertovat, kuinka terävä M0:n raja on hyperbolisessa tapauksessa.

### 💎 Yhteenveto ja seuraava askel

Yleinen teoreema on nyt muotoiltu ja todistettu kirjallisuuden pohjalta: **jokainen preflat – ja siten hyperbolinen Crofton-leveys – toteuttaa heikennetyn summalain, jossa vakiohäviö on \(w \log 2\)**. Tämä ei riipu konfiguraation muodosta, vaan ainoastaan leveydestä \(w\). Aiempi \(\kappa = h(a)\) on tämän yleisen tuloksen terävä tarkennus rajoitetussa tapauksessa, ja se paljastaa, että hyperbolisessa Crofton-geometriassa heikennetty vakio on **binäärientropian funktio**.

Seuraava luonteva askel olisi **johtaa teoreemasta (14) eksplisiittinen hyperbolinen epäyhtälö konkreettisille konfiguraatioille** – esimerkiksi kahdelle hyperboliselle monikulmiolle, joiden leveydet tunnetaan – ja verrata sitä \(\kappa\)-tarkennuksen antamaan arvoon. Tämä näyttäisi, kuinka paljon yleinen raja (\(w\log 2\)) on löysempi kuin \(\kappa\)-tarkennus (\(h(a) Q^{s-1}\)) tietyissä geometrisissa tilanteissa.
