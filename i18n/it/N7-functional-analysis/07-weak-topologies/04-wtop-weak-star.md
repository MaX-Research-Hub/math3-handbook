---
title: La topologia debole\*
source: content/N7-functional-analysis/07-weak-topologies/04-wtop-weak-star.md
source_hash: "642d4ce7"
translator: agent
reviewed_by: ""
---

Il duale $X^*$ di uno spazio normato è a sua volta uno spazio normato, quindi ha la propria topologia debole, la topologia iniziale di tutti i $\xi \in X^{**}$. Una famiglia più piccola di funzionali su $X^*$ è l'immagine $J(X)$ dell'immersione canonica (@def:hahn-bidual): le valutazioni $f \mapsto f(x)$ nei punti $x \in X$. Questa famiglia dà una topologia meno fine, con più insiemi compatti.

::: definition def:wtop-weak-star (Topologia debole\*)
Sia $X$ uno spazio normato. La **topologia debole\*** di $X^*$ è la topologia iniziale delle applicazioni $f \mapsto f(x)$, per $x \in X$. Una rete $(f_\alpha)$ in $X^*$ converge debolmente\* a $f$ se $f_\alpha(x) \to f(x)$ per ogni $x \in X$.
:::

::: lean def:wtop-weak-star
:::

Come nella Sezione 7.2, gli insiemi
$$ V(f_0; x_1, \dots, x_n; \varepsilon) = \{ f \in X^* : |f(x_i) - f_0(x_i)| < \varepsilon \text{ per } i = 1, \dots, n \} $$ {#eq:wtop-basic-star}
con $x_1, \dots, x_n \in X$ e $\varepsilon > 0$ formano una base degli intorni deboli\* di $f_0$. La convergenza di una rete è la convergenza di una rete di funzioni in ogni punto di $X$. Quindi la topologia debole\* è la topologia della convergenza puntuale su $X$, ristretta a $X^*$. L'addizione e la moltiplicazione per scalari sono continue in questa topologia, poiché lo sono in ogni punto $x$.

La topologia debole\* è di Hausdorff. Se $f \ne g$ in $X^*$, allora $f(x) \ne g(x)$ per qualche $x \in X$, e gli insiemi $V(f; x; \varepsilon)$ e $V(g; x; \varepsilon)$ sono disgiunti per $\varepsilon = \frac12 |f(x) - g(x)|$. Ogni applicazione $f \mapsto f(x)$ è $J x \in X^{**}$, quindi è continua rispetto alla topologia debole di $X^*$. Dunque la topologia debole\* è meno fine della topologia debole di $X^*$, che a sua volta è meno fine della topologia della norma. Se $J(X) = X^{**}$, allora le topologie debole e debole\* di $X^*$ coincidono.

Le due topologie differiscono su $\ell^1 = c_0^*$ (@sec:bop-dual). I vettori unitari $e_n \in \ell^1$ agiscono su $x \in c_0$ come $e_n(x) = x_n$, che tende a $0$. Quindi $e_n \to 0$ debolmente\*. Nella topologia debole di $\ell^1$ la successione $(e_n)$ non ha limite, come mostra l'@exr:wtop-unit-vectors. Quindi la topologia debole\* di $\ell^1$ è strettamente meno fine della sua topologia debole.

## Misure

Sia $K$ uno spazio compatto di Hausdorff. Per il @thm:rmk-dual, ogni $f \in C(K)^*$ è della forma $f(u) = \int_K u \, d\nu$ per un'unica misura di Radon con segno $\nu$ su $K$, con $\lVert f \rVert = |\nu|(K)$. Identifichiamo $f$ con $\nu$, come nella @sec:bop-measures. Una successione di misure $\nu_n$ tende allora debolmente\* a $\nu$ esattamente quando
$$ \int_K u \, d\nu_n \to \int_K u \, d\nu \qquad \text{per ogni } u \in C(K) . $$ {#eq:wtop-measures}
Per le misure positive questa è la convergenza debole delle misure della @def:rmk-weak-convergence, poiché ogni funzione continua su $K$ è limitata. Per la @prop:rmk-riemann-sums, le somme di Riemann $\frac1n (\delta_{1/n} + \dots + \delta_{n/n})$ tendono debolmente\* alla misura di Lebesgue su $[0, 1]$.

::: proposition prop:wtop-dirac (Misure di Dirac)
Sia $K$ uno spazio compatto di Hausdorff.

1. L'applicazione $t \mapsto \delta_t$ da $K$ a $C(K)^*$ è continua rispetto alla topologia debole\*, ed è un omeomorfismo di $K$ sulla sua immagine.
2. Se $s \ne t$, allora $\lVert \delta_s - \delta_t \rVert = 2$.
:::

::: proof
Sia $t_\alpha \to t$ una rete convergente in $K$. Per ogni $u \in C(K)$, $\delta_{t_\alpha}(u) = u(t_\alpha) \to u(t) = \delta_t(u)$, quindi $\delta_{t_\alpha} \to \delta_t$ debolmente\*. Per il @thm:fil-continuity-nets l'applicazione è continua. È iniettiva per la parte 2. Un'applicazione continua e iniettiva da uno spazio compatto in uno spazio di Hausdorff è un omeomorfismo sulla sua immagine (@thm:tcpt-homeomorphism).

Per la parte 2, $|u(s) - u(t)| \le 2 \lVert u \rVert_\infty$, quindi $\lVert \delta_s - \delta_t \rVert \le 2$. Il lemma di Urysohn (@thm:ury-urysohn) dà una funzione continua $u \colon K \to [-1, 1]$ con $u(s) = 1$ e $u(t) = -1$. Allora $(\delta_s - \delta_t)(u) = 2$.
:::

::: lean prop:wtop-dirac
:::

In $C[0, 1]^*$ le masse puntuali $\delta_{1/n}$ tendono quindi debolmente\* a $\delta_0$, mentre $\lVert \delta_{1/n} - \delta_0 \rVert = 2$ per ogni $n$. La @fig:wtop-dirac mostra una funzione $u$ e i valori $u(1/n)$.

::: figure fig:wtop-dirac {fig=n7-wtop-dirac width=0.95}
Una funzione continua $u$ su $[0, 1]$, e le masse puntuali $\delta_{1/n}$ per $n = 1, \dots, 8$ disegnate come punte in $1/n$. L'accoppiamento $\delta_{1/n}(u) = u(1/n)$ è l'altezza di $u$ sopra ciascuna punta, e tende a $u(0)$.
:::

## Insiemi polari

::: definition def:wtop-polar (Insieme polare)
Sia $A$ un sottoinsieme di uno spazio normato $X$. L'**insieme polare** di $A$ è
$$ A^\circ = \{ f \in X^* : |f(x)| \le 1 \text{ per ogni } x \in A \} . $$
:::

::: lean def:wtop-polar
:::

Il polare è l'intersezione degli insiemi $\{ f : |f(x)| \le 1 \}$ per $x \in A$. Ciascuno di essi è convesso e chiuso nella topologia debole\*, quindi $A^\circ$ è convesso e chiuso nella topologia debole\*. Un insieme più grande ha un polare più piccolo. Il polare della palla unitaria chiusa è $\overline{B}_X^\circ = \overline{B}_{X^*}$, per la definizione della norma di $X^*$. Il polare della palla $\{ \lVert x \rVert \le r \}$ è la palla $\{ \lVert f \rVert \le 1/r \}$.

## Separazione nel duale

Un insieme convesso e chiuso nella topologia debole\* di $X^*$ si separa da ogni punto esterno già con un punto di $X$, e non solo con un punto di $X^{**}$. Sia $C \subseteq X^*$ convesso e chiuso nella topologia debole\*, e sia $f_0 \in X^* \setminus C$. Allora esiste $x \in X$ tale che
$$ \sup_{f \in C} f(x) < f_0(x) . $$ {#eq:wtop-separation}

Per vederlo, prendi un insieme di base $V(f_0; x_1, \dots, x_n; \varepsilon)$ che non interseca $C$. Sia $Q f = (f(x_1), \dots, f(x_n))$, un'applicazione lineare da $X^*$ a $\mathbb{R}^n$. Allora $Q(C)$ è convesso, e i suoi punti distano almeno $\varepsilon$ da $Q f_0$ nella norma del massimo. Quindi $Q f_0$ non appartiene alla chiusura $D$ di $Q(C)$, che è chiusa e convessa. Il @thm:hahn-separation-strict in $\mathbb{R}^n$, con gli insiemi $D$ e $\{ Q f_0 \}$, dà numeri $a_1, \dots, a_n$ tali che $\sup_{y \in D} \sum_i a_i y_i < \sum_i a_i f_0(x_i)$. Il punto $x = \sum_i a_i x_i$ soddisfa l'@eq:wtop-separation, poiché $f(x) = \sum_i a_i f(x_i)$.

::: check chk:wtop-weak-star
1. Sia $f_n = n e_n$ in $\ell^1 = c_0^*$. La successione $(f_n)$ converge debolmente\*? È limitata?
2. Sia $\nu_n$ la misura di densità $n$ su $[0, \frac1n]$ e $0$ altrove in $[0, 1]$. Calcola $\lim_n \int u \, d\nu_n$ per $u \in C[0, 1]$, e trova il limite debole\* di $\nu_n$.
3. Trova il polare dell'insieme $\{ e_1, e_2 \}$ in $(\mathbb{R}^2)^*$, scrivendo i funzionali $f(x) = a x_1 + b x_2$ come punti $(a, b)$.
:::
