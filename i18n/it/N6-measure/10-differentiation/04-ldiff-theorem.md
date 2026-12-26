---
title: Il teorema di differenziazione di Lebesgue
source: content/N6-measure/10-differentiation/04-ldiff-theorem.md
source_hash: "0f270a9d"
translator: agent
reviewed_by: ""
---

Per l'@eq:ldiff-average-error, le medie convergono in $x$ quando la media di $|f(y) - f(x)|$ su palle piccole tende a $0$. Questi punti hanno un nome.

::: definition def:ldiff-lebesgue-point (Punto di Lebesgue)
Sia $f \in L^1_{\mathrm{loc}}(\mathbb{R}^n)$. Un punto $x$ è un **punto di Lebesgue** di $f$ se
$$ \lim_{r \to 0} \frac{1}{m(B(x, r))} \int_{B(x, r)} |f(y) - f(x)| \, dy = 0 . $$ {#eq:ldiff-lebesgue-point}
:::

Ogni punto di continuità di $f$ è un punto di Lebesgue, per l'@eq:ldiff-average-error, e in un punto di Lebesgue $A_r f(x) \to f(x)$. Per $f = \mathbf{1}_{[0, 1]}$ la media di $|f(y) - f(0)|$ su $B(0, r)$ è $\frac12$ per $r \le 1$, quindi $0$ non è un punto di Lebesgue.

::: theorem thm:ldiff-lebesgue-differentiation (Teorema di differenziazione di Lebesgue)
Sia $f \in L^1_{\mathrm{loc}}(\mathbb{R}^n)$. Allora quasi ogni punto di $\mathbb{R}^n$ è un punto di Lebesgue di $f$. In particolare
$$ \lim_{r \to 0} \frac{1}{m(B(x, r))} \int_{B(x, r)} f \, dm = f(x) \qquad \text{per quasi ogni } x . $$ {#eq:ldiff-differentiation}
:::

Questo è il **teorema di differenziazione di Lebesgue**. L'idea della dimostrazione è nella @fig:ldiff-proof. Scrivi $f = g + h$, con $g$ continua e $\lVert h \rVert_1$ piccolo. La funzione $g$ non dà problemi. La funzione $h$ può essere grande solo su un insieme di misura piccola, e la disuguaglianza massimale dice lo stesso per le sue medie.

::: figure fig:ldiff-proof {fig=n6-ldiff-proof width=0.95}
A sinistra: una funzione a gradini $f$ con otto gradini su $[0, 1]$ (in nero), e una $g$ continua con $\lVert f - g \rVert_1 \approx 0.046$ (a colori), che è lineare su intervalli brevi nei salti. A destra: $|h| = |f - g|$ (in nero) e $Mh$ (a colori). I punti dove $Mh > \alpha$ per $\alpha = 0.2$ formano i segmenti spessi, di lunghezza totale circa $0.08$, sotto la stima $3 \lVert h \rVert_1 / \alpha = 0.69$. Fuori da questi segmenti le medie di $f$ restano vicine a quelle di $g$.
:::

::: proof
Per $x \in \mathbb{R}^n$ sia
$$ \Omega f(x) = \limsup_{r \to 0} \frac{1}{m(B(x, r))} \int_{B(x, r)} |f(y) - f(x)| \, dy , $$
così che $x$ è un punto di Lebesgue quando $\Omega f(x) = 0$. Per $|x| < R$ e $r < 1$ la palla $B(x, r)$ sta in $B(0, R + 1)$, quindi $\Omega f = \Omega (f \mathbf{1}_{B(0, R+1)})$ su $B(0, R)$. Un'unione numerabile di insiemi di misura nulla ha misura nulla, quindi basta dimostrare il teorema per ogni $f \mathbf{1}_{B(0, R+1)}$ con $R = 1, 2, \dots$, che sta in $L^1(\mathbb{R}^n)$. Dunque sia $f \in L^1(\mathbb{R}^n)$.

Sia $\varepsilon > 0$. Per il @thm:lsp-dense esiste una $g$ continua a supporto compatto con $\lVert f - g \rVert_1 < \varepsilon$. Poniamo $h = f - g$. Per l'@eq:ldiff-average-error, $\Omega g = 0$ ovunque. Poiché $|f(y) - f(x)| \le |g(y) - g(x)| + |h(y)| + |h(x)|$,
$$ \Omega f(x) \le \Omega g(x) + Mh(x) + |h(x)| = Mh(x) + |h(x)| . $$
Sia $\alpha > 0$. Se $\Omega f(x) > 2\alpha$, allora $Mh(x) > \alpha$ oppure $|h(x)| > \alpha$. Per il @thm:ldiff-maximal-inequality e la @prop:lint-markov, l'insieme $\{ \Omega f > 2\alpha \}$ è contenuto in un insieme misurabile di misura al più
$$ \frac{3^n}{\alpha} \lVert h \rVert_1 + \frac{1}{\alpha} \lVert h \rVert_1 < \frac{(3^n + 1) \varepsilon}{\alpha} . $$
Questo vale per ogni $\varepsilon > 0$, quindi $\{ \Omega f > 2\alpha \}$ è un insieme di misura nulla, e quindi misurabile secondo Lebesgue. L'unione di questi insiemi per $\alpha = 1, \frac12, \frac13, \dots$ è l'insieme di misura nulla $\{ \Omega f > 0 \}$. L'@eq:ldiff-differentiation vale in ogni punto di Lebesgue, per l'@eq:ldiff-average-error.
:::

Le medie non cambiano quando $f$ cambia su un insieme di misura nulla, mentre il valore $f(x)$ nell'@eq:ldiff-lebesgue-point sì. Il teorema dà anche $|f| \le Mf$ quasi ovunque. Su $\mathbb{R}$ è l'enunciato dell'@rem:riem-milestone.

Per una funzione indicatrice il teorema dice qualcosa sugli insiemi.

::: definition def:ldiff-density-point (Punto di densità)
Sia $E \subseteq \mathbb{R}^n$ un insieme misurabile. Un punto $x$ è un **punto di densità** di $E$ se
$$ \lim_{r \to 0} \frac{m(E \cap B(x, r))}{m(B(x, r))} = 1 . $$
:::

::: theorem thm:ldiff-density (Teorema di densità di Lebesgue)
Sia $E \subseteq \mathbb{R}^n$ un insieme misurabile. Allora quasi ogni punto di $E$ è un punto di densità di $E$, e in quasi ogni punto $x \notin E$ il rapporto $m(E \cap B(x, r)) / m(B(x, r))$ tende a $0$.
:::

::: proof
La funzione $\mathbf{1}_E$ è localmente integrabile, e $A_r \mathbf{1}_E(x)$ è il rapporto. Applica il @thm:ldiff-lebesgue-differentiation.
:::

Quindi un insieme misurabile non può essere sparso in modo uniforme. Nessun insieme misurabile $E \subseteq \mathbb{R}$ ha $m(E \cap I) = \frac12 m(I)$ per ogni intervallo $I$ (@exr:ldiff-half-density). L'insieme di Cantor «grasso» dell'@ex:omeas-fat-cantor-intervals non contiene alcun intervallo, ma quasi tutti i suoi punti sono punti di densità. In un punto di bordo il rapporto può tendere a un numero tra $0$ e $1$, come mostra la @fig:ldiff-density.

::: figure fig:ldiff-density {fig=n6-ldiff-density width=0.95}
A sinistra: un triangolo equilatero $E$, con dischi di raggio $r = 0.15$ attorno a un punto interno, un punto su un lato, un vertice e un punto esterno. A destra: il rapporto $m(E \cap B(x, r)) / m(B(x, r))$ in funzione di $r$ per questi quattro punti, ciascuno nel colore del proprio punto. Per $r \to 0$ tende a $1$, $\frac12$, $\frac16$ e $0$. Il vertice ha angolo $\frac{\pi}{3}$, un sesto dell'angolo intero.
:::

::: check chk:ldiff-theorem
1. Trova i punti di Lebesgue di $f = \mathbf{1}_{[0, 1]}$ su $\mathbb{R}$.
2. Sia $f = \mathbf{1}_{\mathbb{Q}}$. Il punto $0$ è un punto di Lebesgue di $f$? E della funzione $0$, che è uguale a $f$ quasi ovunque?
3. In quale punto della dimostrazione si usa che $g$ è continua, e in quale che $\lVert h \rVert_1$ è piccolo?
:::
