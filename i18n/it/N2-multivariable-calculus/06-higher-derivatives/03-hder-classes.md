---
title: Le classi $C^k$ e $C^\infty$
source: content/N2-multivariable-calculus/06-higher-derivatives/03-hder-classes.md
source_hash: "b5d5d104"
translator: agent
reviewed_by: ""
---

In N1 una funzione di una variabile è di classe $C^k$ quando ha $k$ derivate e l'ultima è continua (@def:class-ck). In più variabili si contano le derivate parziali. Una derivata parziale di ordine $k$ di $f$ è una funzione $\partial_{i_k} \cdots \partial_{i_2} \partial_{i_1} f$, dove si deriva prima rispetto a $x_{i_1}$, poi rispetto a $x_{i_2}$, e così via, con indici $i_1, \dots, i_k$ da $1$ a $n$. Una funzione di $n$ variabili ha $n^k$ derivate di questo tipo di ordine $k$, se esistono.

::: definition def:class-ck-rn (Le classi $C^k$ su un insieme aperto)
Sia $U \subseteq \mathbb{R}^n$ aperto e sia $k \ge 0$ un intero. Una funzione $f \colon U \to \mathbb{R}$ è di classe $C^k$ su $U$ quando tutte le sue derivate parziali di ordine al più $k$ esistono e sono continue su $U$. È di classe $C^\infty$, o liscia, quando è di classe $C^k$ per ogni $k$. Un'applicazione $\mathbf{f} \colon U \to \mathbb{R}^m$ è di classe $C^k$ quando ciascuna delle sue componenti lo è. Scriviamo $C^k(U)$ per l'insieme di queste funzioni.
:::

::: lean def:class-ck-rn
:::

Per $k = 0$ la classe è formata dalle funzioni continue, e per $k = 1$ è la classe della @def:class-c1-rn. Ogni funzione di classe $C^1$ è differenziabile (@thm:c1-implies-differentiable), e una funzione differenziabile è continua. Applicato alle derivate parziali di ordine $k - 1$, questo mostra che le classi formano una scala, come in una variabile:
$$ C^\infty(U) \subseteq \dots \subseteq C^2(U) \subseteq C^1(U) \subseteq C^0(U) . $$

::: example ex:hder-classes-examples (Esempi per le classi)
1. Un polinomio in $x_1, \dots, x_n$ è liscio su $\mathbb{R}^n$: ogni derivata parziale di un polinomio è un polinomio.
2. La funzione $e^x \cos y$ è liscia su $\mathbb{R}^2$, poiché ogni sua derivata parziale è $\pm e^x \cos y$ oppure $\pm e^x \sin y$.
3. La funzione dell'@ex:hder-peano-counterexample è di classe $C^1$ ma non di classe $C^2$ su $\mathbb{R}^2$, poiché $f_{xy}$ non è continua nell'origine.
4. La norma $\lVert \mathbf{x} \rVert$ è liscia su $\mathbb{R}^n \setminus \{\mathbf{0}\}$, dove è la radice quadrata di un polinomio positivo. Non è differenziabile in $\mathbf{0}$.
:::

Le regole di N1 per somme, prodotti e composizioni si estendono.

::: proposition prop:hder-ck-rules (Somme, prodotti e composizioni)
Sia $k \ge 0$ oppure $k = \infty$, e sia $U \subseteq \mathbb{R}^n$ aperto.

1. Se $f, g \colon U \to \mathbb{R}$ sono di classe $C^k$, allora anche $f + g$ e $fg$ lo sono, e anche $f/g$ dove $g \ne 0$.
2. Se $\mathbf{f} \colon U \to \mathbb{R}^m$ è di classe $C^k$, $V \subseteq \mathbb{R}^m$ è aperto con $\mathbf{f}(U) \subseteq V$, e $\mathbf{g} \colon V \to \mathbb{R}^p$ è di classe $C^k$, allora $\mathbf{g} \circ \mathbf{f}$ è di classe $C^k$.
:::

::: proof
Usiamo induzione su $k$; il caso $k = \infty$ segue dai casi finiti. Per $k = 0$ gli enunciati sono le regole per le funzioni continue (@prop:top-continuity-rules). Sia $k \ge 1$ e supponiamo che gli enunciati valgano per $k - 1$.

1. Le derivate parziali sono $\partial_i(f + g) = \partial_i f + \partial_i g$ e $\partial_i(fg) = (\partial_i f) g + f (\partial_i g)$, per le regole di N1 nella variabile $x_i$. Le funzioni ai secondi membri sono somme e prodotti di funzioni di classe $C^{k-1}$, quindi sono di classe $C^{k-1}$ per ipotesi induttiva. Così ogni $\partial_i$ di $f + g$ e $fg$ è di classe $C^{k-1}$, il che significa che $f + g$ e $fg$ sono di classe $C^k$. Per il quoziente, $1/g$ è la composizione di $g$ con la funzione liscia $t \mapsto 1/t$ per $t \ne 0$, e si applica il punto 2.
2. Per la regola della catena nella forma classica (@eq:chain-classical), ogni componente $g_l \circ \mathbf{f}$ ha le derivate parziali
$$ \partial_i (g_l \circ \mathbf{f}) = \sum_{q=1}^{m} \big( (\partial_q g_l) \circ \mathbf{f} \big) \, \partial_i f_q . $$
Qui $\partial_q g_l$ è di classe $C^{k-1}$ su $V$ e $\mathbf{f}$ è di classe $C^{k-1}$, quindi $(\partial_q g_l) \circ \mathbf{f}$ è di classe $C^{k-1}$ per ipotesi induttiva. Le funzioni $\partial_i f_q$ sono di classe $C^{k-1}$. Per il punto 1 con $k - 1$, la somma di prodotti è di classe $C^{k-1}$. Così $g_l \circ \mathbf{f}$ è di classe $C^k$.
:::

::: lean prop:hder-ck-rules
:::

Per le funzioni di classe $C^k$ l'ordine di derivazione non conta, per tutte le derivate di ordine fino a $k$.

::: proposition prop:hder-order-free (L'ordine delle derivate parziali) {lean="none: Mathlib has the symmetry of second derivatives, but not the result for partial derivatives of higher order"}
Sia $f$ di classe $C^k$ su un insieme aperto $U \subseteq \mathbb{R}^n$, con $k \ge 2$. Allora una derivata parziale $\partial_{i_m} \cdots \partial_{i_1} f$ di ordine $m \le k$ dipende solo da quante volte ciascun indice $1, \dots, n$ compare tra $i_1, \dots, i_m$, e non dal loro ordine.
:::

::: proof
Ogni ordine degli indici si ottiene da un altro con un numero finito di scambi di due elementi contigui. È quindi sufficiente mostrare che un singolo scambio non cambia la derivata. Uno scambio degli indici nelle posizioni $p$ e $p + 1$ trasforma $\partial_{i_{p+1}} \partial_{i_p} g$ in $\partial_{i_p} \partial_{i_{p+1}} g$, dove $g = \partial_{i_{p-1}} \cdots \partial_{i_1} f$ è di classe $C^{k - p + 1}$ con $k - p + 1 \ge 2$. Queste coincidono per il @thm:schwarz, poiché le derivate parziali seconde di $g$ sono continue. Le derivate rimanenti $\partial_{i_m} \cdots \partial_{i_{p+2}}$ agiscono allora su funzioni uguali.
:::

Così una funzione di classe $C^k$ in due variabili ha al più $m + 1$ derivate parziali distinte di ordine $m \le k$: una per ogni numero $j$ di derivate rispetto a $x$, con $m - j$ derivate rispetto a $y$. La @sec:hder-multi-index le conta in $n$ variabili.

::: check chk:hder-classes
1. La funzione $f(x, y) = |x| y$ è di classe $C^1$ su $\mathbb{R}^2$? È di classe $C^1$ nel semipiano $x > 0$?
2. Sia $f$ di classe $C^3$ su $\mathbb{R}^2$. Elenca le derivate parziali distinte di ordine 3 di $f$.
:::
