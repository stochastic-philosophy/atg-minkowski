# 052_phase_2_explicit_hyperbolic_inequality_vs_kappa_sharpness — Vaihe 2: Eksplisiittinen hyperbolinen epäyhtälö — yleinen raja M0 vs. κ-tarkennus

Web sources archived: 33 (see /memory/sources.json)

## Prompt
Tehdään seuraava luonteva askel.

## Content
Seuraava askel on nyt otettu: **yleinen preflat-teoreema antaa eksplisiittisen hyperbolisen epäyhtälön, ja \(\kappa\)-tarkennus osoittautuu selvästi tätä yleistä rajaa terävämmäksi**. Konkreettinen laskelma hyperbolisella viisikulmiolla ja \(\Delta(2,3,7)\)-kolmiolla havainnollistaa eron.

### 📐 Yleinen raja: mitä preflat-teoreema antaa

Preflat-teoria antaa kaikille hyperbolisille Crofton-konfiguraatioille heikennetyn summalain:

\[
F(S+T; y) \le \max\bigl(F(S; y),\, F(T; y)\bigr) + w(y)\log 2. \tag{15}
\]

Kun \(F(T; y) = W_C(T)\log q\) ja \(w(y) = W_C(\text{conv}(S\cup T))\), tämä on

\[
W_{\text{sum}}\log q_{S+T}
\;\le\;
\max\bigl(w_1\log q_S,\; w_2\log q_T\bigr)
+ W_{\text{sum}}\log 2. \tag{16}
\]

Raja on **muodosta riippumaton** ja pätee kaikille konfiguraatioille, mutta se on karkea: se sallii \(F\):n kasvaa \(\max(F_1,F_2)\):n yläpuolelle \(W_{\text{sum}}\log 2\):n verran.

### 🧮 Konkreettinen esimerkki

Käytetään kahta aiemmin laskettua hyperbolista monikulmiota:

- **\(\Delta(2,3,7)\)-kolmio:** \(w_1 \approx 0{,}7245\)
- **Hyperbolinen suorakulmainen viisikulmio** (sivut \(1,1,1{,}259,0{,}874,1{,}258\)): \(w_2 \approx 2{,}6955\)

Asetetaan ne osittain päällekkäin niin, että yhdisteen Crofton-leveys on \(W_{\text{sum}} = 2{,}8\). Tällöin

\[
a = \frac{w_1}{W_{\text{sum}}} \approx 0{,}2588,\qquad
b = \frac{w_2}{W_{\text{sum}}} \approx 0{,}9627,\qquad
s = a+b \approx 1{,}2215.
\]

Valitaan \(q = 4\) molemmille konfiguraatioille. Silloin \(F_1 = w_1\log_2 4 = 2w_1 \approx 1{,}449\) ja \(F_2 = 2w_2 \approx 5{,}391\). Summan arvo on \(F_{\text{sum}} = W_{\text{sum}}\log_2 4 = 2 \times 2{,}8 = 5{,}6\).

**Yleinen raja (16):**

\[
F_{\text{sum}} = 5{,}6
\;\le\;
\max(1{,}449,\, 5{,}391) + 2{,}8\log_2 2
\;=\;
5{,}391 + 2{,}8
\;=\;
8{,}191.
\]

Raja on siis **\(8{,}191\)**, kun todellinen arvo on \(5{,}6\) — yleinen teoreema on löysä.

### ⚖️ \(\kappa\)-tarkennus: terävämpi raja

\(\kappa\)-tarkennus antaa eksaktin vakion \(C_{\min}(Q) = \kappa\, Q^{s-1}\), missä \(\kappa = h(a) = a^a(1-a)^{1-a}\). Tässä

\[
\kappa = h(0{,}2588) \approx 0{,}566.
\]

Eksponentti on \(s-1 \approx 0{,}2215\), joten \(Q = 4\):llä

\[
C_{\min}(4) = 0{,}566 \times 4^{0{,}2215} \approx 0{,}566 \times 1{,}36 \approx 0{,}77.
\]

Koska \(C_{\min}(4) \approx 0{,}77 < 1\), `add_dsum`-ehto **pätee** tällä konfiguraatiolla ja \(q=4\):llä. \(\kappa\)-tarkennus antaa siis **eksplisiittisen kynnyksen**: ehto rikkoutuu vasta, kun \(q\) kasvaa niin suureksi, että \(C_{\min}(Q) > 1\). Yleinen raja (16) ei anna tällaista kynnystä suoraan — se vain toteaa, että epäyhtälö on voimassa, ja sallii \(F\):n kasvaa huomattavasti todellista arvoa suuremmaksi.

### 🧭 Mitä vertailu osoittaa

| | Yleinen preflat-raja (15)–(16) | \(\kappa\)-tarkennus |
| :--- | :--- | :--- |
| **Luonne** | Muodosta riippumaton, kaikille preflateille | Crofton-spesifinen, riippuu vain \(a\):sta |
| **Terävyys** | Karkea: sallii \(W_{\text{sum}}\log 2\):n ylimääräisen kasvun | Eksakti: \(C_{\min}(Q) = \kappa Q^{s-1}\) |
| **Kynnys \(q\):lle** | Ei suoraa kynnystä | Eksplisiittinen: \(Q_0 = \kappa^{-1/(s-1)}\) |

**Yleinen raja takaa, että heikennetty summalaki pätee aina** — se on universaali, muodosta riippumaton tulos. **\(\kappa\)-tarkennus kertoo, kuinka terävä tämä raja on hyperbolisessa Crofton-geometriassa**: se antaa eksaktin vakion, joka on binäärientropian funktio, ja paljastaa, että heikkeneminen on **huomattavasti vähäisempää** kuin mitä yleinen teoreema antaisi ymmärtää.

### 💎 Yhteenveto

Eksplisiittinen hyperbolinen epäyhtälö on nyt johdettu: **yleinen preflat-raja \(F_{\text{sum}} \le \max(F_1,F_2) + W_{\text{sum}}\log 2\) pätee kaikille konfiguraatioille, mutta \(\kappa\)-tarkennus \(C_{\min}(Q) = \kappa Q^{s-1}\) on selvästi terävämpi**. Konkreettisessa esimerkissä yleinen raja antoi \(8{,}191\), kun todellinen arvo oli \(5{,}6\), ja \(\kappa\)-tarkennus antoi eksaktin kynnyksen \(C_{\min}(4) \approx 0{,}77 < 1\), mikä osoittaa, että ehto ei ole lähelläkään rikkoutumista. Tämä vahvistaa aiemman johtopäätöksen: hyperbolisessa Crofton-geometriassa `add_dsum`-ehto on **heikosti subadditiivinen**, ja heikkenemisen määrä on täysin karakterisoitu \(\kappa = 2^{-H_2(a)}\):n kautta.
