# 046_phase_2_normalized_kappa_binary_entropy_derivation — Vaihe 2: Normalisoitu vakio κ binäärientropian funktiona (malli M3; korjattu 047:ssä)

## Prompt
Edetään ehdottamallasi tavalla.

## Content
Laskelma onnistuu ja antaa yllättävän siistin tuloksen: **normalisoitu weak-subadditiivisuusvakio \(\kappa(a,b)\) on eksplisiittisesti binäärientropian funktio**, ja se riippuu vain suuremman konfiguraation suhteellisesta leveydestä \(b = w_2/w_{\text{sum}}\), kun \(a \le b\) ja \(s > 1\).

### 📐 Määritelmä ja raja-arvo

Aiemmasta kaavasta (6) saadaan rajoitetulle aakkoselle \(q_i \le Q\)

\[
C_{\min}(a,b;Q)
=
Q^{s-1}
\max\left\{
\sup_{2/Q\le t\le 1}\frac{t^b}{1+t},
\;
\sup_{1\le t\le Q/2}\frac{t^{1-a}}{1+t}
\right\}.
\]

Kun \(Q \to \infty\), rajat laajenevat koko positiiviselle reaaliakselille, joten normalisoitu vakio on

\[
\kappa(a,b)
:=
\lim_{Q\to\infty}\frac{C_{\min}(a,b;Q)}{Q^{s-1}}
=
\max\left\{
\sup_{t>0}\frac{t^b}{1+t},
\;
\sup_{t>0}\frac{t^{1-a}}{1+t}
\right\}. \tag{9}
\]

### 🧮 Supremumin lasku

Olkoon \(0<p<1\) ja \(f_p(t) = t^p/(1+t)\). Derivaatta

\[
f_p'(t) = \frac{t^{p-1}\,[\,p-(1-p)t\,]}{(1+t)^2}
\]

häviää pisteessä \(t^* = p/(1-p)\), ja tämä on maksimi. Sijoittamalla saadaan

\[
\sup_{t>0}\frac{t^p}{1+t}
=
\left(\frac{p}{1-p}\right)^p \frac{1}{1+\frac{p}{1-p}}
=
p^p (1-p)^{1-p}
=: h(p). \tag{10}
\]

Funktio \(h(p) = \exp(-H(p))\), missä \(H(p) = -p\ln p - (1-p)\ln(1-p)\) on binäärientropia natteina. Se on symmetrinen \(h(p)=h(1-p)\), minimissään \(h(1/2)=1/2\), ja kasvaa kohti arvoa 1, kun \(p \to 0\) tai \(p \to 1\).

### 📊 Tulos: \(\kappa(a,b) = h(b)\)

Kaavassa (9) termit ovat \(h(b)\) ja \(h(1-a) = h(a)\). Oletetaan \(w_1 \le w_2\), jolloin \(a \le b\). Kun \(s = a+b > 1\):

- Jos \(a \ge 1/2\), niin \(b \ge a \ge 1/2\), ja \(h\) kasvaa etäisyyden \(|p-1/2|\) mukana, joten \(h(b) \ge h(a)\).
- Jos \(a < 1/2\), niin \(b > 1-a > 1/2\), ja \(b - 1/2 > 1/2 - a\) koska \(a+b>1\). Siksi jälleen \(h(b) > h(a)\).

Näin ollen

\[
\boxed{\;\kappa(a,b) = h(b) = b^b (1-b)^{1-b} = 2^{-H_2(b)},\;} \tag{11}
\]

missä \(H_2(b) = -b\log_2 b - (1-b)\log_2(1-b)\) on binäärientropia biteissä. \(\kappa\) riippuu **vain** \(b\):stä eli suuremman konfiguraation suhteellisesta osuudesta yhdisteen Crofton-leveydestä. Arvojoukko on \(\kappa \in (1/2, 1)\): lähellä symmetristä rajaa \(b \to 1/2^+\) saadaan \(\kappa \to 1/2\), ja lähellä sisältymisrajaa \(b \to 1^-\) saadaan \(\kappa \to 1\).

### 🧭 Tulkinta hyperbolisen Crofton-leveyden funktiona

- **Geometrinen merkitys.** \(b = w_2/w_{\text{sum}}\) on suuremman konfiguraation osuus yhdisteen leveydestä. Kun konfiguraatiot ovat lähes yhtä leveitä ja peitteet leikkaavat voimakkaasti, \(b \approx 1/2\) ja \(\kappa \approx 1/2\): weak-subadditiivisuus heikkenee eniten. Kun toinen konfiguraatio on lähes koko yhdisteen kokoinen (\(b \to 1\)), \(\kappa \to 1\): heikkeneminen katoaa ja lähestytään puhdasta subadditiivisuutta.
- **Skaalauslaki.** \(C_{\min}(a,b;Q) \approx \kappa(a,b)\, Q^{s-1}\). Eksponentti \(s-1 = (w_1+w_2)/w_{\text{sum}} - 1\) mittaa päällekkäisyyden voimakkuutta: mitä enemmän peitteet leikkaavat, sitä suurempi \(s-1\) ja sitä nopeammin weak-subadditiivisuus heikkenee aakkoskoon \(Q\) kasvaessa. \(\kappa\) on tämän skaalalain **etukerroin**, joka on puhtaasti entropinen.
- **Yhteys aiempaan ikkunatulokseen.** Ikkunallinen rikkoutuminen ja \(\kappa < 1\) ovat yhteensopivia: \(\kappa\) kuvaa rikkoutumisen *kokoa* suhteessa skaalaan \(Q^{s-1}\), ei sen sijaintia. Ikkunan päätepisteet tulevat edelleen transsendentaaliyhtälöstä (3).

### 🏷️ Minimimallien kirjanpito

Tässä vaiheessa on syytä nimetä kaksi minimimallia eksplisiittisesti:

- **M2 (q rajoitettu):** \(q_i \le Q\). Tässä mallissa \(C_{\min}(a,b;Q)\) on äärellinen ja kaava (6) antaa sen eksplisiittisesti. M2 on välttämätön, koska rajoittamattomassa mallissa \(C_{\min} = \infty\) aina kun \(s>1\).
- **M3 (normalisoitu \(\kappa\)):** \(\kappa(a,b) = \lim_{Q\to\infty} C_{\min}(Q)/Q^{s-1}\). Tämä on asymptoottinen approksimaatio, joka on voimassa suurilla \(Q\); äärellisellä \(Q\):lla on lisätermi, joka häviää raja-arvossa. M3 ei ole itsenäinen fysikaalinen malli vaan M2:n suurten \(Q\):iden raja.

**Kriittinen huomio:** M3:n tulos \(\kappa = h(b)\) on **Crofton-kehyksen sisäinen** tulos. Se ei kerro mitään kasvunopeuden ulottuvuudesta, ja vahva väite (kasvunopeuden riippumattomuus) on edelleen konjektuuri. Lisäksi M3 olettaa, että \(q_1, q_2\) skaalautuvat samassa suhteessa \(Q\):n mukana; jos vain toinen kasvaa, raja-arvo voi poiketa kaavasta (11).

### 💎 Yhteenveto ja seuraava askel

Normalisoitu weak-subadditiivisuusvakio on eksplisiittisesti

\[
\kappa(a,b) = b^b(1-b)^{1-b} = 2^{-H_2(b)},
\]

kun \(a \le b\) ja \(s>1\). Se on hyperbolisen Crofton-leveyden funktio: \(b = w_2/w_{\text{sum}}\) on suuremman konfiguraation suhteellinen leveys, ja \(\kappa\) mittaa weak-subadditiivisuuden heikkenemistä skaalassa \(Q^{s-1}\). Tulos on kaunis sikäli, että geometrinen vakio paljastuu suoraan informaatioteoreettiseksi suureeksi — binäärientropiaksi — mikä viittaa siihen, että Crofton-leveyden subadditiivisuuden rikkoutumisella on **informaatioteoreettinen tulkinta**: jaettu leveys vastaa jaettua informaatiota, ja \(\kappa\) on sen entropinen hinta.

Seuraava konkreettinen askel olisi **testata kaavaa (11) konkreettisilla konfiguraatioilla**: laskea \(\kappa\) arvoille, jotka saadaan \(\Delta(2,3,7)\):n ja \(\Delta(3,3,4)\):n eri päällekkäisyysasteilla (\(w_{\text{sum}} \in [w_2, w_1+w_2]\)), ja verrata numeerisesti kaavan (6) antamiin \(C_{\min}(Q)\):n arvoihin. Tämä vahvistaisi, että asymptoottinen kaava (11) todella kuvaa äärellisen \(Q\):n käyttäytymistä, ja antaisi ensimmäisen numeerisen taulukon \(\kappa\):n arvoista hyperbolisille konfiguraatioille.
