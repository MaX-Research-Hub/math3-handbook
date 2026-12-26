---
title: Soluzioni
source: content/N6-measure/10-differentiation/solutions.md
source_hash: "35d7fb31"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:ldiff-averages
1. $A_r f(x) = \frac{1}{2r} \int_{x - r}^{x + r} y^2 \, dy = x^2 + \frac{r^2}{3}$.
2. Il semipiano contiene metà del disco $B(0, r)$, quindi $A_r f(0) = \frac12$ per ogni $r$, mentre $f(0) = 1$.
3. Sì. È limitata su $\{ |x| \ge 1 \}$, e $\int_{-1}^{1} |x|^{-1/2} \, dx = 4$. Quindi il suo integrale su ogni insieme limitato è finito.
:::

::: answer chk:ldiff-vitali-lemma
1. I raggi sono $1.5$, $1$ e $0.5$, quindi l'ordine è $(1, 4)$, $(0, 2)$, $(3.5, 4.5)$. L'algoritmo sceglie $(1, 4)$, e gli altri due lo incontrano. Allora $3B = (-2, 7)$ contiene l'unione $(0, 4.5)$, e $4.5 \le 3 \cdot 3 = 9$.
2. Prendi $I = (0, 1)$ e $J = (0, 10)$. Se $I$ viene scelto per primo, $J$ incontra $I$ e non viene scelto, ma $J$ non è contenuto in $3I = (-1, 2)$.
:::

::: answer chk:ldiff-maximal
1. $B(3, 3) = (0, 6)$ contiene $[0, 1]$ tranne il punto $0$, quindi la media di $f$ su questa palla è $\frac16$. Quindi $Mf(3) \ge \frac16$.
2. Per la @prop:ldiff-continuous-averages, $A_r |f|(x) \to |f(x)|$ per $r \to 0$, e $Mf(x) \ge A_r |f|(x)$ per ogni $r$.
3. Nel punto centrale la finestra $k = 0$ dà $3$. In ciascuno degli estremi la finestra $k = 1$ dà $\frac33 = 1$, e le finestre più grandi danno $\frac{3}{2k + 1} \le 1$. Quindi $Ma = (1, 3, 1)$.
:::

::: answer chk:ldiff-theorem
1. Ogni punto tranne $0$ e $1$. Vicino agli altri punti $f$ è costante. In $0$ e $1$ la media di $|f - f(x)|$ su $B(x, r)$ è $\frac12$ per $r \le 1$.
2. No: $f(0) = 1$, e $|f(y) - 1| = 1$ per quasi ogni $y$, quindi la media è $1$. Per la funzione $0$ il punto $0$ è un punto di Lebesgue.
3. La continuità di $g$ dà $\Omega g = 0$, per l'@eq:ldiff-average-error. La norma $\lVert h \rVert_1$, che è piccola, rende piccoli gli insiemi $\{ Mh > \alpha \}$ e $\{ |h| > \alpha \}$, per il @thm:ldiff-maximal-inequality e la @prop:lint-markov.
:::

::: answer chk:ldiff-nicely
1. Sì. L'intervallo $(x + h, x + 2h)$ è contenuto in $B(x, 2h)$, e la sua lunghezza $h$ è $\frac14$ della lunghezza $4h$ della palla. Quindi $r = 2h$ e $\kappa = \frac14$.
2. Sì in entrambi i casi. Per $B(x, h^2)$ prendi $r = h^2$ e $\kappa = 1$. Il disco $B(x + (h, 0), h)$ è contenuto in $B(x, 2h)$, e la sua area è $\frac14$ dell'area di $B(x, 2h)$, quindi $\kappa = \frac14$.
:::

::: answer chk:ldiff-ftc
1. $F(x) = \min(x, \frac12)$. Allora $F'(x) = f(x)$ in ogni $x \in (0, 1)$ tranne $\frac12$, dove $F$ non ha derivata. Questi sono i punti di Lebesgue di $f$ in $(0, 1)$.
2. Con un solo intervallo, $k = 1$, la definizione dice che una funzione assolutamente continua è continua.
3. No. Una funzione di Lipschitz è assolutamente continua, e $c$ non lo è (@prop:ldiff-cantor). Per esempio, $c$ cresce di $2^{-j}$ su $[0, 3^{-j}]$, e $(3/2)^j \to \infty$.
:::

::: answer chk:ldiff-monotone
1. $F' = 0$ in ogni $x \ne \frac12$. Quindi $\int_0^1 F' = 0 < 1 = F(1) - F(0)$.
2. $F' = 1 + c' = 1$ quasi ovunque, quindi $\int_0^1 F' = 1$, mentre $F(1) - F(0) = 2$.
3. La parte 1 richiede una famiglia finita di palle. Per ottenerla, la dimostrazione del @thm:ldiff-maximal-inequality prende un insieme compatto all'interno di un insieme misurabile. Non sappiamo ancora che $F_\alpha$ è misurabile. La parte 2 prende tutta la famiglia infinita e maggiora direttamente la misura esterna $m^*(F_\alpha)$.
:::

## Esercizi

::: solution exr:ldiff-indicator-maximal
Per $0 < x < 1$, le palle piccole attorno a $x$ sono contenute in $[0, 1]$, quindi $Mf(x) = 1$, il valore massimo. Sia $x \le 0$ e $s = |x|$. Per $r \le s$ la media su $(x - r, x + r)$ è $0$. Per $s \le r \le s + 1$ è $\frac{r - s}{2r}$, che cresce al crescere di $r$. Per $r \ge s + 1$ è $\frac{1}{2r}$, che decresce. Quindi $Mf(x) = \frac{1}{2(1 + s)}$. Il caso $x \ge 1$ è analogo per simmetria rispetto a $\frac12$, quindi
$$ Mf(x) = 1 \text{ su } (0, 1) , \qquad Mf(x) = \frac{1}{1 + |2x - 1|} \text{ altrimenti} . $$
In $0$ e $1$ il valore è $\frac12$, benché lì $f = 1$. L'insieme $\{ Mf > \alpha \}$ è vuoto per $\alpha \ge 1$, è $(0, 1)$ per $\frac12 \le \alpha < 1$, e è l'intervallo aperto $|2x - 1| < \frac1\alpha - 1$ per $\alpha < \frac12$. Quindi $Mf$ è semicontinua inferiormente. Poiché $Mf(x) \ge \frac{1}{4|x|}$ per $x \le -1$, $Mf$ non è integrabile.
:::

::: solution exr:ldiff-step-points
Poni $c_0 = c_{k+1} = 0$, così che vicino a $t_i$ si ha $f = c_i$ a sinistra di $t_i$ e $f = c_{i+1}$ in $t_i$ e a destra. Ogni punto che non è uno di $t_0, \dots, t_k$ ha un intorno dove $f$ è costante, quindi è un punto di Lebesgue. In $t_i$ e per $r$ piccolo, la media di $|f - f(t_i)|$ su $B(t_i, r)$ è $\frac12 |c_i - c_{i+1}|$. Quindi $t_i$ è un punto di Lebesgue esattamente quando $c_i = c_{i+1}$.
:::

::: solution exr:ldiff-square-corner
Sia $r < \frac12$. Nell'angolo, $E \cap B(x, r)$ è un quarto del disco, quindi il rapporto è $\frac14$. In $(\frac12, 0)$ è metà del disco, quindi il rapporto è $\frac12$.
:::

::: solution exr:ldiff-sqrt
La funzione $f(t) = \frac{1}{2\sqrt{t}}$ è in $L^1[0, 1]$, con integrale $1$, e $\sqrt{x} = \int_0^x f$. Un integrale di questa forma è assolutamente continuo. Ma $\frac{\sqrt{h} - \sqrt{0}}{h} = h^{-1/2}$ tende a $\infty$ per $h \to 0$, quindi nessuna costante di Lipschitz va bene.
:::

::: solution exr:ldiff-maximal-log
Per $0 < y < 1$, la derivata di $-\frac{1}{\log t}$ è $\frac{1}{t \log^2 t}$, quindi $\int_0^y f = \frac{1}{|\log y|}$ per $y \le \frac12$. In particolare $\lVert f \rVert_1 = \frac{1}{\log 2}$. Per $0 < x < \frac14$, la palla $B(x, x) = (0, 2x)$ dà
$$ Mf(x) \ge \frac{1}{2x} \int_0^{2x} f = \frac{1}{2x \lvert \log 2x \rvert} \ge \frac{1}{2x \lvert \log x \rvert} , $$
poiché $|\log 2x| = |\log x| - \log 2$. L'integrale di $\frac{1}{2x |\log x|}$ su $(0, \frac14)$ è infinito, perché $-\frac12 \log |\log x|$ è una primitiva, e tende a $-\infty$ per $x \to 0$. Quindi $Mf$ non è integrabile sull'insieme limitato $(0, \frac14)$.
:::

::: solution exr:ldiff-two-indicators
La funzione è simmetrica rispetto a $\frac32$. In $\frac32$, la palla di raggio $r$ contiene la massa $0$ per $r \le \frac12$, la massa $2(r - \frac12)$ per $\frac12 \le r \le \frac32$, e la massa $2$ per $r$ più grandi. La media $\frac{r - 1/2}{r}$ cresce fino a $\frac23$ in $r = \frac32$, e dopo $\frac1r$ decresce. Quindi $Mf(\frac32) = \frac23$.

Sia $x \ge 3$. La palla migliore che raggiunge solo $[2, 3]$ è $B(x, x - 2)$, con media $\frac{1}{2(x - 2)}$. La palla migliore che raggiunge entrambi gli intervalli è $B(x, x)$, con media $\frac1x$. Una palla che contiene solo una parte di un intervallo può crescere fino a contenerlo tutto, e la media aumenta. Quindi
$$ Mf(x) = \max\Big( \frac{1}{2(x - 2)}, \frac1x \Big) , $$
che è $\frac{1}{2(x - 2)}$ su $[3, 4]$ e $\frac1x$ per $x \ge 4$. Su $[0, 3]$ abbiamo $Mf \ge \frac12$. Quindi per $\alpha \le \frac14$, $\{ Mf > \alpha \} = (3 - \frac1\alpha, \frac1\alpha)$, di lunghezza $\frac2\alpha - 3$. La stima del @thm:ldiff-maximal-inequality è $\frac{3}{\alpha} \lVert f \rVert_1 = \frac6\alpha$, circa tre volte più grande.
:::

::: solution exr:ldiff-window-average
Abbiamo $\varphi_\varepsilon(x - y) = \frac{1}{2\varepsilon}$ per $|x - y| \le \varepsilon$ e $0$ altrimenti. Quindi
$$ f * \varphi_\varepsilon(x) = \frac{1}{2\varepsilon} \int_{x - \varepsilon}^{x + \varepsilon} f(y) \, dy = A_\varepsilon f(x) , $$
poiché i due estremi formano un insieme di misura nulla. Per $f = \mathbf{1}_{[0, 1]}$ e $\varepsilon \le 1$, $f * \varphi_\varepsilon(0) = \frac12$, quindi il limite è $\frac12 \ne f(0)$.
:::

::: solution exr:ldiff-ac-bv
Prendi $\delta$ per $\varepsilon = 1$, e dividi $[a, b]$ in $j$ intervalli di lunghezza minore di $\delta$. Sia $P$ una partizione, e aggiungile i $j - 1$ punti di divisione. In questo modo $V(F, P)$ non diminuisce. I pezzi della nuova partizione all'interno di uno dei $j$ intervalli sono disgiunti, con lunghezza totale minore di $\delta$, quindi la loro somma è minore di $1$. Quindi $V(F, P) < j$, e $V_a^b(F) \le j$.

La funzione $\mathbf{1}_{[1/2, 1]}$ ha variazione $1$ su $[0, 1]$, ma non è continua, quindi non è assolutamente continua.
:::

::: solution exr:ldiff-half-density
Supponi che $m(E) > 0$. Per il @thm:ldiff-density, quasi ogni punto di $E$ è un punto di densità di $E$, quindi esiste un punto di questo tipo $x$. Allora $m(E \cap (x - r, x + r)) / 2r \to 1$, quindi questo rapporto è maggiore di $\frac12$ per un $r$ piccolo. Questo contraddice l'ipotesi, quindi $m(E) = 0$.
:::

::: solution exr:ldiff-jump-derivative
La funzione $J$ è crescente e continua a destra, e $J(x) \le \sum_k d_k$. La sua misura di Lebesgue-Stieltjes $\mu_J$ mette la massa $d_k$ in ogni $x_k$, poiché assegna a $(s, t]$ la massa $\sum_{s < x_k \le t} d_k$. La misura $\mu_J$ è concentrata sull'insieme numerabile $\{ x_1, x_2, \dots \}$, che ha misura nulla, quindi $\mu_J \perp m$, e $g = 0$ nella @prop:ldiff-measure-derivative. Gli intervalli $(x, x + h]$ e $(x - h, x]$ si restringono bene a $x$, e $\mu_J$ assegna loro le masse $J(x + h) - J(x)$ e $J(x) - J(x - h)$. Quindi per quasi ogni $x$ entrambi i rapporti incrementali unilaterali tendono a $0$, e $J'(x) = 0$.
:::

::: solution exr:ldiff-vitali-proof
Sia $R$ l'estremo superiore dei raggi, e sia $\mathcal{F}_j$ l'insieme delle palle di $\mathcal{F}$ con raggio in $(2^{-j-1} R, 2^{-j} R]$, per $j \ge 0$. Per il lemma di Zorn, sia $\mathcal{G}_0$ una sottofamiglia massimale disgiunta di $\mathcal{F}_0$. Per $j \ge 1$, sia $\mathcal{G}_j$ una sottofamiglia massimale disgiunta delle palle in $\mathcal{F}_j$ che non incontrano alcuna palla di $\mathcal{G}_0 \cup \dots \cup \mathcal{G}_{j-1}$. Sia $\mathcal{G}$ l'unione di tutti i $\mathcal{G}_j$. Le sue palle sono a due a due disgiunte.

Sia $B = B(x, r)$ in $\mathcal{F}_j$. Se $B$ non incontrasse alcuna palla di $\mathcal{G}_0 \cup \dots \cup \mathcal{G}_j$, potremmo aggiungerla a $\mathcal{G}_j$. Quindi $B$ incontra una palla $B' = B(x', r')$ di $\mathcal{G}_i$ con $i \le j$. Allora $r' > 2^{-i-1} R \ge 2^{-j-1} R \ge \frac{r}{2}$, quindi $r \le 2r'$. Un punto $y \in B$ soddisfa $|y - x'| < 2r + r' \le 5r'$, quindi $B \subseteq 5B'$.

Palle disgiunte contengono punti distinti a coordinate razionali, quindi $\mathcal{G}$ è numerabile.
:::

::: solution exr:ldiff-dyadic-maximal
L'insieme $\{ M_d f > \alpha \}$ è l'unione degli intervalli diadici $Q$ con $\frac{1}{m(Q)} \int_Q |f| > \alpha$. Un $Q$ di questo tipo ha $m(Q) < \lVert f \rVert_1 / \alpha$. Gli intervalli diadici che contengono un dato $Q$ formano una catena le cui lunghezze raddoppiano, quindi solo un numero finito di essi ha questa proprietà, e $Q$ è contenuto nel più grande. Due intervalli diadici o sono disgiunti o uno contiene l'altro. Quindi gli intervalli massimali $Q_1, Q_2, \dots$ sono disgiunti, e ricoprono l'insieme. Allora
$$ m\{ M_d f > \alpha \} = \sum_j m(Q_j) \le \sum_j \frac{1}{\alpha} \int_{Q_j} |f| \le \frac{1}{\alpha} \lVert f \rVert_1 . $$
:::

::: solution exr:ldiff-lp-points
Per ogni razionale $q$, $|f - q|^p \le 2^{p-1} (|f|^p + |q|^p)$ è localmente integrabile. Per il @thm:ldiff-lebesgue-differentiation esiste un insieme di misura nulla $Z_q$ fuori dal quale $A_r(|f - q|^p)(x) \to |f(x) - q|^p$. L'unione $Z$ di tutti i $Z_q$ ha misura nulla. Sia $x \notin Z$ e $\varepsilon > 0$, e prendi un razionale $q$ con $|f(x) - q| < \varepsilon$. Su $B(x, r)$ con la misura $m / m(B(x, r))$, il @thm:lsp-minkowski dà
$$ \big( A_r(|f - f(x)|^p)(x) \big)^{1/p} \le \big( A_r(|f - q|^p)(x) \big)^{1/p} + |q - f(x)| . $$
Per $r \to 0$ il secondo membro tende a $2 |f(x) - q| < 2\varepsilon$. Quindi il primo membro tende a $0$.
:::

::: solution exr:ldiff-ftc-proof
Per il @thm:ldiff-ftc, $F(t) - F(s) = \int_s^t F'$. Per una partizione $P$,
$$ V(F, P) = \sum_i \Big| \int_{x_{i-1}}^{x_i} F' \Big| \le \int_a^b |F'| , $$
quindi $V_a^b(F) \le \int_a^b |F'|$. La dimostrazione del @thm:ldiff-ftc mostra che la funzione di variazione $v$ è assolutamente continua, ed è crescente. Quindi $v(b) - v(a) = \int_a^b v'$, con $v(a) = 0$ e $v(b) = V_a^b(F)$. Per $h > 0$, la partizione $\{ a, x, x + h \}$ di $[a, x + h]$ dà $|F(x + h) - F(x)| \le v(x + h) - v(x)$. Quindi $|F'(x)| \le v'(x)$ ovunque esistano entrambe le derivate, cioè quasi ovunque. Allora $\int_a^b |F'| \le \int_a^b v' = V_a^b(F)$.
:::

::: solution exr:ldiff-hardylittlewood1930
Sia $G(x) = \int_0^x |f| - \alpha x$, una funzione continua, dove per $x < 0$ l'integrale si prende con il segno. Un punto $x$ ha $M^+ f(x) > \alpha$ esattamente quando $G(y) > G(x)$ per qualche $y > x$. Sia $O$ l'insieme di questi punti. È aperto, poiché $G$ è continua.

Per $x \to \infty$, $G(x) \le \lVert f \rVert_1 - \alpha x \to -\infty$, e per $x \to -\infty$, $G(x) \ge \alpha |x| - \lVert f \rVert_1 \to \infty$. Sia $(a, b)$ una componente connessa di $O$, cioè un intervallo il più grande possibile. Se $b = \infty$, prendi $x > a$ e un punto $z \ge x$ in cui $G$ è massimo su $[x, \infty)$. Allora $z \in O$, ed è impossibile. Quindi $b$ è finito e $b \notin O$, cioè $G(y) \le G(b)$ per ogni $y > b$.

Questo è il lemma del sole nascente: $G \le G(b)$ su $(a, b)$. Supponi che $G(x) > G(b)$ per qualche $x \in (a, b)$, e sia $z$ un punto dove $G$ è massimo su $[x, b]$. Allora $z < b$ e $z \in O$, quindi qualche $y > z$ ha $G(y) > G(z) \ge G(x) > G(b)$. Allora $y > b$, ed è impossibile.

Poiché $G \to \infty$ in $-\infty$, $a$ è finito. Allora $a \notin O$ dà $G(b) \le G(a)$, e la continuità dà $G(a) \le G(b)$. Quindi $G(a) = G(b)$, cioè $\int_a^b |f| = \alpha (b - a)$. Sommando sulle componenti disgiunte $(a_k, b_k)$ di $O$,
$$ m\{ M^+ f > \alpha \} = \sum_k (b_k - a_k) = \frac{1}{\alpha} \sum_k \int_{a_k}^{b_k} |f| \le \frac{1}{\alpha} \lVert f \rVert_1 . $$
:::

::: solution exr:ldiff-vitali1908
Sia $U$ un intervallo aperto limitato che contiene $E$. Gli intervalli di $\mathcal{V}$ contenuti in $U$ formano comunque un ricoprimento di Vitali di $E$, quindi usiamo solo questi. Scegli $I_1$. Se $I_1, \dots, I_k$ sono stati scelti e non ricoprono $E$, sia $s_k$ l'estremo superiore delle lunghezze degli intervalli di $\mathcal{V}$ che non incontrano nessuno di questi. Un punto di $E$ fuori dal chiuso $I_1 \cup \dots \cup I_k$ sta in intervalli di questo tipo, quindi $0 < s_k \le m(U)$. Scegli $I_{k+1}$ tra questi, con lunghezza maggiore di $\frac12 s_k$. Se la scelta si interrompe, $E$ è ricoperto. Altrimenti gli $I_k$ sono disgiunti e stanno in $U$, quindi $\sum_k m(I_k) \le m(U)$, e $m(I_k) \to 0$.

Fissa $j$, e sia $x \in E$ fuori da $I_1 \cup \dots \cup I_j$. Esiste $I \in \mathcal{V}$ che contiene $x$ e non incontra nessuno di $I_1, \dots, I_j$. Se $I$ non incontrasse nessun $I_k$, allora $m(I) \le s_k < 2 m(I_{k+1})$ per ogni $k$, quindi $m(I) = 0$, ed è impossibile. Sia $k > j$ il primo indice con $I \cap I_k \ne \emptyset$. Allora $I$ non incontra nessuno di $I_1, \dots, I_{k-1}$, quindi $m(I) \le s_{k-1} < 2 m(I_k)$. Un intervallo che incontra $I_k$ ed è lungo meno del doppio sta in $5 I_k$, l'intervallo con lo stesso centro e $5$ volte la lunghezza. Quindi
$$ m^*\Big( E \setminus \bigcup_k I_k \Big) \le \sum_{k > j} 5 \, m(I_k) , $$
che tende a $0$ per $j \to \infty$.
:::

::: solution exr:ldiff-compute
La successione ha $13$ uni, quindi $\sum_j |a_j| = 13$, e non ci sono due uni vicini. I conteggi sono:

| $\alpha$ | $\#\{ Ma > \alpha \}$ | $\frac{3}{\alpha} \sum_j \lvert a_j \rvert$ |
| --- | --- | --- |
| $0.05$ | $255$ | $780$ |
| $0.1$ | $119$ | $390$ |
| $0.25$ | $39$ | $156$ |
| $0.5$ | $13$ | $78$ |

Un solo uno in posizione $j$ dà $Ma(i) \ge \frac{1}{2|i - j| + 1}$, con uguaglianza quando nessun altro uno è vicino. Quindi per $\alpha = \frac12$ contano solo i $13$ uni, e per $\alpha = \frac14$ ognuno aggiunge se stesso e i suoi $2$ vicini, $3 \cdot 13 = 39$. Per $\alpha = 0.1$ le distanze $|i - j| \le 4$ danno $9 \cdot 13 = 117$ punti. Contando le posizioni da $0$, gli uni in $245$ e $253$ condividono il punto $249$. Gli uni in $879$ e $891$ aggiungono i $3$ punti tra i loro intervalli, poiché $\frac{2}{13} > 0.1$. Quindi il conteggio è $119$.
:::

::: solution exr:ldiff-lean
Per `MeasureTheory.setAverage_const`, la media `⨍ x in s, c` di una costante su un insieme di misura finita positiva è la costante. L'abbiamo verificato con Lean 4.36.0 e Mathlib.

```lean
import Mathlib.MeasureTheory.Integral.Average
import Mathlib.MeasureTheory.Covering.Differentiation
import Mathlib.MeasureTheory.Measure.Lebesgue.Basic

open MeasureTheory

theorem average_const_ball (x : ℝ) {r : ℝ} (hr : 0 < r) (c : ℝ) :
    ⨍ _ in Metric.ball x r, c = c :=
  setAverage_const (Metric.measure_ball_pos volume x hr).ne' measure_ball_lt_top.ne c

#check @VitaliFamily.ae_tendsto_average
```

Il `#check` stampa il teorema per una famiglia di Vitali `v`, che è il nome di Mathlib per una scelta di insiemi attorno a ogni punto che si restringono a quel punto e hanno una proprietà di ricoprimento. Se `f` è localmente integrabile, allora per quasi ogni `x` le medie `⨍ y in a, f y ∂μ` tendono a `f x` lungo `v.filterAt x`.
:::
