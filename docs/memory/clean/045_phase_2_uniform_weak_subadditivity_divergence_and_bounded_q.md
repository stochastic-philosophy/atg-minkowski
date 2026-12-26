# 045_phase_2_uniform_weak_subadditivity_divergence_and_bounded_q — Vaihe 2: Uniformin vakion divergenssi (C_min = ∞, s > 1) ja rajoitettu malli M2 (q_i ≤ Q)

## Prompt
Edetään ehdottamallasi tavalla (voit ajatella millä kielellä tahansa, mutta vastaa suomen kielellä)

## Content
Ehdotettu askel johtaa terävään mutta osin negatiiviseen tulokseen: **ei-sisältymistapauksissa ei ole olemassa äärellistä, kaikille \(q_1,q_2\ge 2\) pätevää uniformia weak-subadditiivisuusvakiota \(C\)**, kun \(s=a+b>1\). Ainoa poikkeus on \(s=1\) eli erilliset konfiguraatiot, jolloin \(C_{\min}=1\). Jos \(q\):t rajoitetaan äärelliseen väliin, saadaan eksplisiittinen \(C_{\min}(Q)\), joka kasvaa kuten \(Q^{s-1}\).

### 📐 Määritelmä ja homogeenisuus

Olkoot \(w_1\le w_2\), \(w_{\text{sum}}\in[w_2,w_1+w_2]\), ja

\[
a=\frac{w_1}{w_{\text{sum}}},\qquad b=\frac{w_2}{w_{\text{sum}}},\qquad s=a+b\ge 1.
\]

Ei-sisältymistapauksessa \(b<1\), ja jos konveksit peitteet leikkaavat, \(s>1\). `add_dsum`-ehto on

\[
q_1^a q_2^b \le q_1+q_2. \tag{1}
\]

Määritellään

\[
g(q_1,q_2):=\frac{q_1^a q_2^b}{q_1+q_2}.
\]

Uniformi weak-subadditiivisuusvakio olisi

\[
C_{\min}(a,b):=\sup_{q_1,q_2\ge 2} g(q_1,q_2), \tag{2}
\]

eli pienin \(C\), jolla \(g\le C\) kaikilla sallituilla \(q\):illa.

### ⚠️ Skaalausargumentti: \(C_{\min}=\infty\), kun \(s>1\)

Funktio \(g\) on homogeeninen asteen \(s-1\) suhteen:

\[
g(\lambda q_1,\lambda q_2)=\lambda^{s-1}g(q_1,q_2). \tag{3}
\]

Erityisesti symmetrisellä valinnalla \(q_1=q_2=q\):

\[
g(q,q)=\frac{q^{a+b}}{2q}=\frac{q^{s-1}}{2}. \tag{4}
\]

Kun \(s>1\) ja \(q\to\infty\), tämä kasvaa rajatta. Näin ollen

\[
\boxed{\;C_{\min}(a,b)=+\infty \quad \text{aina, kun } s>1.\;} \tag{5}
\]

Tämä koskee **kaikkia ei-sisältymistapauksia, joissa konveksit peitteet leikkaavat** (\(s>1\), \(b<1\)). Ainoa tapaus, jossa äärellinen uniformi vakio on olemassa, on \(s=1\) eli erilliset konfiguraatiot; silloin AM–GM antaa \(g\le 1\), joten \(C_{\min}=1\).

### 📊 Jos \(q\):t rajoitetaan: eksplisiittinen \(C_{\min}(Q)\)

Jos \(q_1,q_2\in[2,Q]\), äärellinen vakio saadaan. Kirjoitetaan \(t=q_2/q_1\). Homogeenisuuden avulla

\[
C_{\min}(a,b;Q)
=
Q^{s-1}
\max\left\{
\sup_{2/Q\le t\le 1}\frac{t^b}{1+t},
\;
\sup_{1\le t\le Q/2}\frac{t^{1-a}}{1+t}
\right\}. \tag{6}
\]

Tässä toinen eksponentti on \(b-s+1=1-a\). Kaava (6) on eksplisiittinen ja riippuu vain geometrisista parametreista \((a,b,s)\) sekä rajoitteesta \(Q\). Suurilla \(Q\):

\[
C_{\min}(a,b;Q)=\Theta\!\left(Q^{s-1}\right). \tag{7}
\]

Esim. \(Q=2\):lla ainoa sallittu pari on \((2,2)\), joten

\[
C_{\min}(a,b;2)=2^{s-2}. \tag{8}
\]

### 🧭 Tulkinta: miksi uniformi \(C\) ei toteudu

Aiempi havainto "rikkoutuminen on ikkunallista" ja "uniformi \(C>1\)" eivät ole sama asia:

- **Ikkunallinen rikkoutuminen** tarkoittaa, että kiinnitetyllä \(q_1\):llä ehto voi päteä sekä pienillä että suurilla \(q_2\):n arvoilla ja rikkoutua välissä. Tämä on yhteensopiva sen kanssa, että \(C_{\min}\) on ääretön, koska ikkunan leveys ja korkeus kasvavat skaalattaessa molempia \(q\):ita.
- **Uniformi weak-subadditiivisuus** vaatisi, että \(g\) olisi kaikkialla rajoitettu vakiolla \(C\). Homogeenisuus (3) tekee tämän mahdottomaksi aina, kun \(s>1\): skaalaamalla molempia \(q\):ita kasvatetaan \(g\):tä rajatta.

Näin ollen **ei-sisältymistapauksissa ei ole olemassa äärellistä uniformia \(C\):tä**, ellei \(q\):ita rajoiteta tai epäyhtälöä muuteta.

### 🛠️ Mahdollisia korjauksia ja seuraava askel

Jos halutaan äärellinen weak-subadditiivisuusvakio, on kolme luontevaa vaihtoehtoa:

1. **Rajoitettu aakkoskokoa:** \(q_i\le Q\), jolloin \(C_{\min}(Q)\) saadaan kaavasta (6). Tämä on minimimalli M2: "q rajoitettu".
2. **Sallitaan \(Q\):sta riippuva vakio:** \(C(Q)=\Theta(Q^{s-1})\). Tämä kuvaa, kuinka paljon weak-subadditiivisuus heikkenee, kun tensoridimensio kasvaa.
3. **Muutetaan normalisointia:** esim. tarkastellaan \(g(q,q)\):n sijaan skaalattua suuretta \(g/Q^{s-1}\), jolloin saadaan äärellinen "geometrinen vakio" \(\kappa(a,b)\).

Seuraava konkreettinen askel olisi laskea \(\kappa(a,b)\) eksplisiittisesti kaavasta (6) ja tulkita se hyperbolisen Crofton-leveyden funktiona. Tämä antaisi "asteittaisen weak-subadditiivisuusvakion", joka on äärellinen ja kertoo, kuinka paljon \(s>1\) heikentää subadditiivisuutta suhteessa skaalaan \(Q^{s-1}\).
