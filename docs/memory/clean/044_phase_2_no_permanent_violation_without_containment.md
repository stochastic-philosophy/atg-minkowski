# 044_phase_2_no_permanent_violation_without_containment — Vaihe 2: Ei pysyvää rikkoutumista ilman sisältymistä (b < 1 → ikkunoitu rikkoutuminen)

Web sources archived: 28 (see /memory/sources.json)

## Prompt
Edetään ehdottamallasi tavalla.

## Content
Croftonin kehyksessä **ei-sisältyvien konfiguraatioiden heikon subadditiivisuuden rikkoutuminen on väistämättä ikkunoitua, eikä pysyvää rikkoutumista esiinny**. Tämä johtopäätös seuraa suoraan funktion $g(q_2)$ asymptoottisesta käyttäytymisestä arvoilla $b < 1$, kun taas pysyvä rikkoutuminen arvolla $b=1$ vastaa täsmälleen **sisältymissuhdetta**, joka on Croftonin leveyden luontainen degeneroitunut tapaus.

### 📐 Miksi rikkoutuminen voi olla vain ikkunoitua, kun $b < 1$

Heikon subadditiivisuuden rikkoutumisen ehto on $g(q_2) := q_1^a q_2^b / (q_1 + q_2) > 1$. Kun $b < 1$ (eli $w_{\text{sum}} > w_2$, sisältymissuhdetta ei ole), tarkastellaan molempien päiden asymptoottista käyttäytymistä:

* Kun $q_2 \to 0^+$, $g(q_2) \approx q_1^{a-1} q_2^b \to 0$ (koska $b>0$).
* Kun $q_2 \to \infty$, $g(q_2) \approx q_1^a q_2^{b-1} \to 0$ (koska $b<1$).

Jatkuva funktio lähestyy nollaa molemmissa päissä, joten **maksimiarvo saavutetaan väistämättä jossakin äärellisessä pisteessä $q_2^*$**. Rikkoutumisalue on $\{q_2 : g(q_2) > 1\}$, ja se jää yhtälön $g(q_2) = 1$ kahden juuren väliin (jos maksimi ylittää arvon 1), joten **se ei voi olla rajoittamaton**. Tämä on täsmälleen edellä mainitun "alueen B" merkitys: rikkoutuminen tapahtuu vain äärellisellä välillä $[q_2^-, q_2^+]$.

### 🧩 Ainoa mahdollinen pysyvä rikkoutuminen: $b = 1$ (sisältymissuhde)

Kun $b = 1$ (eli $w_{\text{sum}} = w_2$, yksi konfiguraatio sisältyy täysin toisen konfiguraation konveksiin peitteeseen), pätee $g(q_2) = q_1^a q_2 / (q_1 + q_2)$. Tällöin

* Kun $q_2 \to \infty$, $g(q_2) \to q_1^a$.

Jos $q_1^a > 1$ eli $q_1 > 1$ ja $a > 0$ (mikä pätee lähes aina), niin $g(q_2) > 1$ pätee **kaikilla riittävän suurilla arvoilla $q_2$**. Tämä on edellä mainitun "alueen C" pysyvä rikkoutuminen: **se on mahdollinen siksi, että yksi konfiguraatio sisältyy täysin toiseen, jolloin konveksi peite ei tuota uutta "leveyttä"**, mikä johtaa siihen, että termin $q_2$ eksponentti $b$ on täsmälleen 1 ja kumoaa nimittäjän lineaarisen kasvun.

Siten Croftonin leveyden kehyksessä **pysyvä rikkoutuminen ja sisältymissuhde ovat saman ilmiön kaksi puolta**: heti kun $b < 1$ (ei sisältymistä), rikkoutuminen on väistämättä rajoittunut äärelliseen ikkunaan.

### 🔭 Mitä tämä tarkoittaa projektille

Tämä tulos täydentää heikon subadditiivisuuden kokonaiskuvan **kolmijakoiseksi rakenteeksi**:

| Tapaus | $b$ | Rikkoutumiskäyttäytyminen | Geometrinen vastine |
| --- | --- | --- | --- |
| Puhtaasti subadditiivinen | $b \le a$ ($s=1$) | Ei rikkoutumista | Konfiguraatioiden konveksit peitteet ovat erilliset |
| Ikkunoitu rikkoutuminen | $a < b < 1$ | Äärellinen väli $[q_2^-, q_2^+]$ | Konveksit peitteet leikkaavat osittain, ei sisältymistä |
| Pysyvä rikkoutuminen | $b = 1$ | $q_2 > q_1/(q_1^a - 1)$ | Toinen konveksi peite sisältyy toiseen |

**Ei-sisältyvien konfiguraatioiden rikkoutuminen ei voi olla "pysyvää"** – tämä on Croftonin leveyden rakenteellinen rajoite geometrisena invarianttina. Jos tämän rajoitteen yli halutaan päästä, on siirryttävä pois Croftonin kehyksestä, esimerkiksi ottamalla käyttöön **ei-konveksit joukot**, **painotetut mitat** tai palaamalla yleisempään **heikon subadditiivisuuden vakion $C$** määritelmään ja tutkimalla, voiko $C$ olla tasaisesti suurempi kuin 1 ei-sisältyvässä tapauksessa (sen sijaan, että vaadittaisiin rikkoutumista kaikilla arvoilla $q_2$).

Seuraava luonnollinen kysymys on: **voidaanko ei-sisältyville konfiguraatioille konstruoida tasainen vakio $C > 1$** siten, että $w(A \cup B) \le C[w(A)+w(B)]$ pätee kaikille $A, B$, ja että vakion $C$ minimiarvo voidaan ilmaista eksplisiittisesti geometristen parametrien $(a,b,s)$ avulla? Tämä antaisi täydellisen karakterisoinnin heikon subadditiivisuuden vakiolle ja toimisi siltana "ikkunoidusta rikkoutumisesta" kohti "tasaista heikkoa subadditiivisuutta".

## Kiinaksi:
在 Crofton 框架内，**非包含构型的弱次可加性突破必然是窗口化的，不存在永久性突破**。这一结论直接来自函数 \(g(q_2)\) 在 \(b < 1\) 时的渐近行为，而 \(b=1\) 的永久性突破恰好对应**包含关系**，是 Crofton 宽度的固有退化情形。

### 📐 为什么 \(b < 1\) 时突破只能是窗口化的

弱次可加性突破的条件是 \(g(q_2) := q_1^a q_2^b / (q_1 + q_2) > 1\)。当 \(b < 1\) 时（即 \(w_{\text{sum}} > w_2\)，不存在包含关系），考察两端渐近行为：

- 当 \(q_2 \to 0^+\)，\(g(q_2) \approx q_1^{a-1} q_2^b \to 0\)（因 \(b>0\)）。
- 当 \(q_2 \to \infty\)，\(g(q_2) \approx q_1^a q_2^{b-1} \to 0\)（因 \(b<1\)）。

连续函数在两端都趋于 0，因此**最大值必然在某个有限 \(q_2^*\) 处取得**。突破区域是 \(\{q_2 : g(q_2) > 1\}\)，它被夹在 \(g(q_2) = 1\) 的两个根之间（如果最大值超过 1），**不可能是无界的**。这正是前文“区域 B”的精确含义：突破只发生在有限区间 \([q_2^-, q_2^+]\) 内。

### 🧩 唯一可能的永久性突破：\(b = 1\)（包含关系）

当 \(b = 1\)（即 \(w_{\text{sum}} = w_2\)，一个构型完全包含在另一个构型的凸包中），\(g(q_2) = q_1^a q_2 / (q_1 + q_2)\)。此时

- 当 \(q_2 \to \infty\)，\(g(q_2) \to q_1^a\)。

如果 \(q_1^a > 1\)，即 \(q_1 > 1\) 且 \(a > 0\)（这几乎总是成立），则 \(g(q_2) > 1\) 对**所有充分大的 \(q_2\)** 成立。这就是前文“区域 C”的永久性突破：**它之所以可能，是因为一个构型被另一个完全包含，凸包没有产生新的“宽度”**，导致 \(q_2\) 的指数 \(b\) 恰好等于 1，压过了分母的线性增长。

因此，在 Crofton 宽度框架内，**永久性突破与包含关系是同一现象的两面**：只要 \(b < 1\)（非包含），突破就必然是有限窗口的。

### 🔭 这对项目意味着什么

这个结论将弱次可加性的图景补全为一个**三分结构**：

| 情形 | \(b\) | 突破行为 | 几何对应 |
| :--- | :--- | :--- | :--- |
| 纯次可加 | \(b \le a\)（\(s=1\)） | 无突破 | 构型凸包不相交 |
| 窗口化突破 | \(a < b < 1\) | 有限区间 \([q_2^-, q_2^+]\) | 凸包部分重叠，无包含 |
| 永久性突破 | \(b = 1\) | \(q_2 > q_1/(q_1^a - 1)\) | 一个凸包包含另一个 |

**非包含构型的突破不可能“永久”**，这是 Crofton 宽度作为几何不变量的一个结构性限制。如果希望超越这一限制，就需要离开 Crofton 框架，例如引入**非凸集**、**带权测度**，或者回到更一般的**弱次可加性常数 \(C\)** 的定义中，考察 \(C\) 是否能在非包含情形下一致地大于 1（而不是要求突破对所有 \(q_2\) 成立）。

下一步自然的问题是：**能否在非包含构型中构造一个一致的 \(C > 1\)**，使得 \(w(A \cup B) \le C[w(A)+w(B)]\) 对所有 \(A, B\) 成立，而 \(C\) 的最小值由几何参数 \((a,b,s)\) 显式给出？这将是弱次可加性常数的完整刻画，也是从“窗口化突破”走向“一致弱次可加性”的桥梁。
