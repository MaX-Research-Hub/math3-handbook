---
title: Più vincoli
source: content/N2-multivariable-calculus/09-lagrange/03-lag-several.md
source_hash: "3253c969"
translator: agent
reviewed_by: ""
---

Una curva in $\mathbb{R}^3$ è spesso data da due equazioni, come una circonferenza ottenuta intersecando una sfera con un piano. In generale, $m$ equazioni $g_1 = c_1, \dots, g_m = c_m$ in $\mathbb{R}^n$ definiscono un insieme di dimensione $n - m$ quando sono indipendenti. Le raccogliamo in un'unica applicazione $\mathbf{g} = (g_1, \dots, g_m) \colon U \to \mathbb{R}^m$, e allora il vincolo è $\mathbf{g}(\mathbf{x}) = \mathbf{c}$. La matrice jacobiana $D\mathbf{g}(\mathbf{a})$ (@def:jacobian-matrix) è la matrice $m \times n$ le cui righe sono $\nabla g_1(\mathbf{a}), \dots, \nabla g_m(\mathbf{a})$.

Con un solo vincolo la condizione era $\nabla g(\mathbf{a}) \ne \mathbf{0}$. Con $m$ vincoli la condizione è che gli $m$ gradienti siano linearmente indipendenti, cioè che $D\mathbf{g}(\mathbf{a})$ abbia rango $m$. Allora $\mathbf{c}$ è un valore regolare vicino a $\mathbf{a}$ nel senso del Capitolo 8 (@def:regular-value).

## Curve per un punto dell'insieme del vincolo

Nella @sec:lag-curve abbiamo visto che $\nabla f(\mathbf{a})$ è ortogonale alla velocità di ogni curva in $S$ per un punto di estremo $\mathbf{a}$. Per usare questo fatto, servono molte curve di questo tipo. Il lemma seguente afferma che ogni vettore del nucleo di $D\mathbf{g}(\mathbf{a})$ è la velocità di una di tali curve. Il Capitolo 8 chiama questo nucleo lo spazio tangente a $S$ in $\mathbf{a}$ (@def:tangent-space-level-set, @prop:tangent-space-kernel).

::: lemma lem:lag-tangent-curves (Curve con una data velocità)
Sia $U$ un insieme aperto di $\mathbb{R}^n$, sia $\mathbf{g} \colon U \to \mathbb{R}^m$ di classe $C^1$ con $m < n$, sia $S = \{\mathbf{x} \in U : \mathbf{g}(\mathbf{x}) = \mathbf{c}\}$, e sia $\mathbf{a}$ un punto di $S$ in cui $D\mathbf{g}(\mathbf{a})$ ha rango $m$. Allora per ogni $\mathbf{v}$ con $D\mathbf{g}(\mathbf{a}) \mathbf{v} = \mathbf{0}$ esistono un $\delta > 0$ e una curva $\boldsymbol{\gamma} \colon (-\delta, \delta) \to S$ di classe $C^1$ con $\boldsymbol{\gamma}(0) = \mathbf{a}$ e $\boldsymbol{\gamma}'(0) = \mathbf{v}$.
:::

::: proof
La matrice $D\mathbf{g}(\mathbf{a})$ ha rango $m$, quindi ha $m$ colonne linearmente indipendenti. Numeriamo le variabili in modo che siano le ultime $m$ colonne, e scriviamo $\mathbf{x} = (\mathbf{u}, \mathbf{w})$ con $\mathbf{u}$ in $\mathbb{R}^{n-m}$ e $\mathbf{w}$ in $\mathbb{R}^m$, e $\mathbf{a} = (\mathbf{b}, \mathbf{a}_2)$. Dividiamo la matrice nello stesso modo, $D\mathbf{g}(\mathbf{a}) = (A \;\; B)$, con $A$ di tipo $m \times (n - m)$ e $B$ di tipo $m \times m$. La matrice $B$ è invertibile.

Per il teorema delle funzioni implicite (@thm:implicit-function), esistono un insieme aperto $V$ che contiene $\mathbf{b}$ e un'applicazione $\boldsymbol{\varphi} \colon V \to \mathbb{R}^m$ di classe $C^1$ con $\boldsymbol{\varphi}(\mathbf{b}) = \mathbf{a}_2$ e $\mathbf{g}(\mathbf{u}, \boldsymbol{\varphi}(\mathbf{u})) = \mathbf{c}$ per ogni $\mathbf{u}$ in $V$. La regola della catena in $\mathbf{u} = \mathbf{b}$ dà $A + B \, D\boldsymbol{\varphi}(\mathbf{b}) = 0$, quindi $D\boldsymbol{\varphi}(\mathbf{b}) = -B^{-1} A$.

Scriviamo $\mathbf{v} = (\mathbf{p}, \mathbf{q})$ nello stesso modo. Allora $D\mathbf{g}(\mathbf{a}) \mathbf{v} = A \mathbf{p} + B \mathbf{q} = \mathbf{0}$, quindi $\mathbf{q} = -B^{-1} A \mathbf{p} = D\boldsymbol{\varphi}(\mathbf{b}) \mathbf{p}$. Scegliamo $\delta > 0$ tale che $\mathbf{b} + t \mathbf{p}$ appartenga a $V$ per $|t| < \delta$, e poniamo
$$ \boldsymbol{\gamma}(t) = \big( \mathbf{b} + t \mathbf{p}, \; \boldsymbol{\varphi}(\mathbf{b} + t \mathbf{p}) \big) . $$
Questa curva è di classe $C^1$, sta in $S$ e passa per $\mathbf{a}$ in $t = 0$. La sua velocità in $0$ è $(\mathbf{p}, D\boldsymbol{\varphi}(\mathbf{b}) \mathbf{p}) = (\mathbf{p}, \mathbf{q}) = \mathbf{v}$.
:::

::: lean lem:lag-tangent-curves
:::

## Il teorema

::: theorem thm:lagrange-several-constraints (Lagrange, più vincoli)
Sia $U$ un insieme aperto di $\mathbb{R}^n$, siano $f \colon U \to \mathbb{R}$ e $\mathbf{g} = (g_1, \dots, g_m) \colon U \to \mathbb{R}^m$ di classe $C^1$, e sia $S = \{\mathbf{x} \in U : \mathbf{g}(\mathbf{x}) = \mathbf{c}\}$. Supponiamo che $f$ abbia un estremo locale su $S$ in $\mathbf{a}$ e che i gradienti $\nabla g_1(\mathbf{a}), \dots, \nabla g_m(\mathbf{a})$ siano linearmente indipendenti. Allora esistono numeri $\lambda_1, \dots, \lambda_m$ unici tali che
$$ \nabla f(\mathbf{a}) = \lambda_1 \nabla g_1(\mathbf{a}) + \dots + \lambda_m \nabla g_m(\mathbf{a}) . $$ {#eq:lag-several-rule}
:::

::: proof
Se $m = n$, gli $n$ gradienti indipendenti formano una base di $\mathbb{R}^n$ e l'enunciato è ovvio. Dunque sia $m < n$ e sia $M = D\mathbf{g}(\mathbf{a})$. Per ogni $\mathbf{v}$ nel nucleo $N(M)$, il @lem:lag-tangent-curves fornisce una curva in $S$ per $\mathbf{a}$ con velocità $\mathbf{v}$, e la @prop:lag-curve-velocity dà $\nabla f(\mathbf{a}) \cdot \mathbf{v} = 0$. Quindi $\nabla f(\mathbf{a})$ appartiene a $N(M)^\perp$.

Per la @prop:fundamental-orthogonality, $N(M) = C(M^T)^\perp$, e per il @thm:complement, $N(M)^\perp = (C(M^T)^\perp)^\perp = C(M^T)$. Lo spazio delle colonne $C(M^T)$ è l'insieme delle combinazioni delle righe di $M$, che sono i gradienti $\nabla g_i(\mathbf{a})$. Quindi $\nabla f(\mathbf{a})$ è una tale combinazione, che è l'@eq:lag-several-rule. I numeri $\lambda_i$ sono unici perché i gradienti sono indipendenti.
:::

::: lean thm:lagrange-several-constraints
:::

I numeri $\lambda_1, \dots, \lambda_m$ sono ancora i moltiplicatori di Lagrange, uno per ogni vincolo, e la funzione di Lagrange è
$$ L(\mathbf{x}, \boldsymbol{\lambda}) = f(\mathbf{x}) - \sum_{i=1}^{m} \lambda_i \big( g_i(\mathbf{x}) - c_i \big) . $$
I suoi punti critici sono le soluzioni dell'@eq:lag-several-rule insieme agli $m$ vincoli: $n + m$ equazioni in $n + m$ incognite. Il metodo della @sec:lag-theorem si estende alla lettera, con il passo 2 sostituito da: troviamo i punti di $S$ in cui i gradienti $\nabla g_i$ sono dipendenti.

In parole, il teorema afferma che in un punto di estremo $\nabla f$ non ha componente lungo $S$. È ortogonale allo spazio tangente di $S$, quindi appartiene allo spazio normale, che è generato dai gradienti dei vincoli.

::: example ex:lag-two-constraints (Il punto più alto di un'ellisse)
Il piano $x + y + z = 1$ interseca il cilindro $x^2 + y^2 = 1$ secondo un'ellisse. Troviamo il suo punto più alto e quello più basso, come nella @fig:lag-two-constraints. Qui $f(x, y, z) = z$, $g_1 = x^2 + y^2$ con $c_1 = 1$, e $g_2 = x + y + z$ con $c_2 = 1$.

L'ellisse è chiusa e limitata: $|x| \le 1$, $|y| \le 1$ e $|z| = |1 - x - y| \le 3$ su di essa. Quindi $f$ ha un valore massimo e un valore minimo su di essa. I gradienti $\nabla g_1 = (2x, 2y, 0)$ e $\nabla g_2 = (1, 1, 1)$ sono dipendenti solo se $\nabla g_1$ è multiplo di $(1, 1, 1)$, il che richiede $x = y = 0$, e tali punti non stanno sul cilindro. Quindi il passo 2 non fornisce candidati.

Le equazioni dell'@eq:lag-several-rule sono
$$ 0 = 2\lambda_1 x + \lambda_2 , \qquad 0 = 2\lambda_1 y + \lambda_2 , \qquad 1 = \lambda_2 . $$
Quindi $\lambda_2 = 1$ e $2 \lambda_1 x = 2 \lambda_1 y = -1$. Allora $\lambda_1 \ne 0$ e $x = y$. Il cilindro dà $2x^2 = 1$, quindi $x = y = \pm 1/\sqrt2$, e il piano dà $z = 1 - 2x$. I due candidati sono
$$ \Big( -\tfrac{1}{\sqrt2}, -\tfrac{1}{\sqrt2}, 1 + \sqrt2 \Big) \quad \text{e} \quad \Big( \tfrac{1}{\sqrt2}, \tfrac{1}{\sqrt2}, 1 - \sqrt2 \Big) . $$
Il punto più alto ha $z = 1 + \sqrt2 \approx 2.414$ e quello più basso ha $z = 1 - \sqrt2 \approx -0.414$.
:::

::: figure fig:lag-two-constraints {fig=n2-two-constraints width=0.6}
Il cilindro $x^2 + y^2 = 1$ e il piano $x + y + z = 1$ si intersecano secondo un'ellisse. Il suo punto più alto e quello più basso stanno sulla diagonale $x = y$, dove il gradiente $(0, 0, 1)$ dell'altezza è una combinazione delle normali del cilindro e del piano.
:::

Un secondo modo di risolvere questo esempio è sostituire $z = 1 - x - y$ in $f$. Il problema diventa quello di trovare il valore massimo di $1 - x - y$ sulla circonferenza $x^2 + y^2 = 1$, con un solo vincolo. Eliminare un vincolo in questo modo funziona quando il vincolo è facile da risolvere, e i moltiplicatori svolgono lo stesso lavoro quando non lo è.

::: check chk:lag-several
1. Trova i valori estremi di $f(x, y, z) = x$ sulla circonferenza in cui la sfera $x^2 + y^2 + z^2 = 1$ interseca il piano $y + z = 1$.
2. Dimostra che i gradienti dei due vincoli nel punto 1 sono indipendenti in ogni punto della circonferenza.
:::
