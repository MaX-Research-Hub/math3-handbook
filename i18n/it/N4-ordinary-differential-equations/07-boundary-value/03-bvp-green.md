---
title: "La funzione di Green"
source: content/N4-ordinary-differential-equations/07-boundary-value/03-bvp-green.md
source_hash: "93ffde31"
translator: agent
reviewed_by: ""
---

Nel primo caso dell'alternativa, per ogni secondo membro $g$ esiste esattamente una soluzione $y$, e $y$ dipende linearmente da $g$. Questa sezione scrive questa applicazione lineare come operatore integrale, con un nucleo costruito a partire da due soluzioni dell'equazione omogenea.

## Costruzione

Sia $L y = y'' + p y' + q y$ con $p$, $q$ continue su $[a, b]$, e siano le condizioni separate e omogenee:
$$ B_a y = \alpha_0 \, y(a) + \alpha_1 \, y'(a) = 0 , \qquad B_b y = \beta_0 \, y(b) + \beta_1 \, y'(b) = 0 . $$ {#eq:bvp-homogeneous-conditions}
Questo basta anche per dati $\gamma_a$, $\gamma_b$ non nulli: se $w$ è una qualsiasi funzione di classe $C^2$ con $B_a w = \gamma_a$ e $B_b w = \gamma_b$, allora $y - w$ risolve un problema con secondo membro $g - L w$ e condizioni omogenee.

::: definition def:bvp-green (Funzione di Green)
Supponiamo che il problema omogeneo $L y = 0$ con l'@eq:bvp-homogeneous-conditions abbia solo la soluzione $y = 0$. Una **funzione di Green** del problema è una funzione continua $G$ sul quadrato $[a, b] \times [a, b]$ tale che per ogni $g$ continua la soluzione di $L y = g$ con l'@eq:bvp-homogeneous-conditions sia
$$ y(t) = \int_a^b G(t, s) \, g(s) \, ds . $$ {#eq:bvp-green-integral}
:::

::: lean def:bvp-green
:::

Una $G$ con questa proprietà, se esiste, è unica. Se $G_1$ e $G_2$ avessero entrambe la proprietà, allora per $t$ fissato la funzione continua $H(s) = G_1(t, s) - G_2(t, s)$ avrebbe $\int_a^b H g \, ds = 0$ per ogni $g$ continua, e ponendo $g = H$ si ottiene $\int_a^b H^2 \, ds = 0$, quindi $H = 0$.

Per costruire $G$, sia $u$ la soluzione di $L u = 0$ con $u(a) = \alpha_1$, $u'(a) = -\alpha_0$, e sia $v$ la soluzione di $L v = 0$ con $v(b) = \beta_1$, $v'(b) = -\beta_0$. Allora $u \ne 0$ soddisfa la condizione in $a$ e $v \ne 0$ soddisfa la condizione in $b$. Se $u$ e $v$ fossero linearmente dipendenti, $u$ soddisferebbe entrambe le condizioni e risolverebbe il problema omogeneo, il che è escluso. Quindi il wronskiano $W = u v' - u' v$ non ha zeri su $[a, b]$, per la @def:lvar-wronskian e il @thm:lvar-abel.

::: theorem thm:bvp-green (La funzione di Green di un problema separato)
Nell'ipotesi della @def:bvp-green, con $u$, $v$ e $W$ come sopra, la funzione di Green esiste ed è data da
$$ G(t, s) = \begin{cases} \dfrac{u(t) \, v(s)}{W(s)} , & a \le t \le s \le b , \\[2ex] \dfrac{u(s) \, v(t)}{W(s)} , & a \le s \le t \le b . \end{cases} $$ {#eq:bvp-green-formula}
Per ogni $s \in (a, b)$, la funzione $t \mapsto G(t, s)$ risolve $L y = 0$ su $[a, s]$ e su $[s, b]$, soddisfa entrambe le condizioni, è continua in $t = s$, e la sua derivata ha un salto di $1$ in quel punto:
$$ \partial_t G(s^+, s) - \partial_t G(s^-, s) = 1 . $$ {#eq:bvp-green-jump}
:::

::: proof
Le due formule coincidono sulla diagonale, quindi $G$ è continua sul quadrato. Per $g$ continua, l'integrale @eq:bvp-green-integral dà
$$ y(t) = v(t) A(t) + u(t) B(t) , \qquad A(t) = \int_a^t \frac{u g}{W} \, ds , \qquad B(t) = \int_t^b \frac{v g}{W} \, ds . $$
Per il teorema fondamentale dell'analisi si ha $A' = u g / W$ e $B' = -v g / W$, quindi
$$ y' = v' A + u' B + \frac{v u g - u v g}{W} = v' A + u' B . $$
Derivando ancora:
$$ y'' = v'' A + u'' B + \frac{v' u g - u' v g}{W} = v'' A + u'' B + g , $$
poiché $u v' - u' v = W$. Con $L u = L v = 0$ si ha $L y = A \, L v + B \, L u + g = g$. In $t = a$ si ha $A(a) = 0$, quindi $y(a) = B(a) u(a)$ e $y'(a) = B(a) u'(a)$, e $B_a y = B(a) \, B_a u = 0$. Allo stesso modo $B(b) = 0$ dà $B_b y = A(b) \, B_b v = 0$. Quindi $y$ è una soluzione e, per il @thm:bvp-alternative, è l'unica.

Per $s$ fissato, la funzione $t \mapsto G(t, s)$ è un multiplo di $u$ su $[a, s]$ e un multiplo di $v$ su $[s, b]$, il che dà l'equazione e le condizioni. Il salto della derivata in $t = s$ è $\frac{u(s) v'(s) - u'(s) v(s)}{W(s)} = 1$.
:::

Il nucleo della variazione delle costanti, l'@eq:lvar-green, è nullo per $s > t$: la soluzione di un problema di Cauchy al tempo $t$ dipende solo dalla forza prima di $t$. La funzione di Green di un problema al contorno non è nulla da nessuna delle due parti della diagonale.

L'ultima parte del teorema dà un'interpretazione fisica. Se $g$ è concentrata vicino a $s$, con $\int g = 1$, allora $y$ è vicina a $G(\cdot, s)$. Quindi $G(\cdot, s)$ è la risposta a una sorgente unitaria in $s$.

## La corda e l'asta

I problemi di fisica sono spesso scritti nella forma $-y'' + q y = g$, così che una sorgente positiva dia una soluzione positiva. Anche per un problema di questa forma chiamiamo $G$ la sua funzione di Green quando l'@eq:bvp-green-integral dà la sua soluzione. È $-1$ volte la funzione di Green di $y'' - q y$ del @thm:bvp-green, e il salto nell'@eq:bvp-green-jump diventa $-1$.

::: example ex:bvp-green-tent (La funzione di Green di $-y''$)
Consideriamo $-y'' = g$ su $[0, 1]$ con $y(0) = y(1) = 0$. Per $L y = y''$ la costruzione dà $u = -t$ e $v = 1 - t$. I fattori costanti in $u$ e $v$ non cambiano l'@eq:bvp-green-formula, quindi possiamo prendere $u = t$ e $v = t - 1$, con wronskiano $W = t \cdot 1 - 1 \cdot (t - 1) = 1$. La funzione di Green di $-y''$ è $-1$ volte l'@eq:bvp-green-formula:
$$ G_0(t, s) = \begin{cases} t (1 - s) , & t \le s , \\ s (1 - t) , & s \le t . \end{cases} $$ {#eq:bvp-green-tent}
Come funzione di $t$ è una tenda: cresce con pendenza $1 - s$ da $0$ fino al valore $s(1 - s)$ in $t = s$, e decresce con pendenza $-s$ fino a $0$ in $t = 1$. Per $g = 1$,
$$ \int_0^1 G_0(t, s) \, ds = (1 - t) \int_0^t s \, ds + t \int_t^1 (1 - s) \, ds = \frac{t (1 - t)}{2} , $$
che è la temperatura dell'@ex:bvp-rod. Su un intervallo $[a, b]$ la funzione di Green di $-y''$ è $G_0(t, s) = \frac{(t - a)(b - s)}{b - a}$ per $t \le s$ e $\frac{(s - a)(b - t)}{b - a}$ per $s \le t$, e $\int_a^b G_0(t, s) \, ds = \frac12 (t - a)(b - t)$.
:::

La @fig:bvp-green mostra tre delle tende, e la @fig:bvp-green-3d mostra $G_0$ sull'intero quadrato con le sue curve di livello. In una corda con tensione unitaria, $G_0(\cdot, s)$ è la forma della corda sotto un carico unitario concentrato in $s$, il che spiega lo spigolo.

::: figure fig:bvp-green {fig=n4-bvp-green width=1.0}
La funzione di Green $G_0(t, s)$ di $-y''$ su $[0, 1]$ con $y(0) = y(1) = 0$, come funzione di $t$ per $s = 0.2$, $0.5$ e $0.8$. Ogni grafico è una tenda con lo spigolo in $t = s$, dove l'altezza è $s(1 - s)$ e la pendenza cala di $1$.
:::

::: figure fig:bvp-green-3d {fig=n4-bvp-green-3d width=0.6}
Le curve di livello $G_0(t, s) = c$ sul quadrato unitario per $c = 0.02$, $0.06$, $0.1$, $0.15$, $0.2$ e $0.24$. Ogni curva è formata da due iperboli $t(1 - s) = c$ e $s(1 - t) = c$ che si incontrano con uno spigolo sulla diagonale $t = s$, dove $G_0$ ha la sua cresta. La figura è simmetrica rispetto alla diagonale, poiché $G_0(t, s) = G_0(s, t)$.
:::

## Simmetria

Il nucleo $G_0$ è simmetrico in $t$ e $s$. Il motivo sta nella forma dell'operatore. Un'equazione del secondo ordine è in forma autoaggiunta quando è scritta come
$$ L y = (P y')' + Q y , $$ {#eq:bvp-self-adjoint}
con $P$ di classe $C^1$ e $P \ne 0$ su $[a, b]$, e $Q$ continua. Ogni equazione $y'' + p y' + q y = g$ assume questa forma dopo moltiplicazione per $P = e^{\int p}$. Per $y$ e $z$ di classe $C^2$, la regola del prodotto dà l'identità di Lagrange
$$ (L y) z - y (L z) = \big( P (y' z - y z') \big)' . $$ {#eq:bvp-lagrange}
Se $y$ e $z$ soddisfano entrambe la condizione separata in $a$, i vettori $(y(a), y'(a))$ e $(z(a), z'(a))$ sono dipendenti, come nella dimostrazione della @prop:bvp-kernel-dimension, quindi $y'(a) z(a) - y(a) z'(a) = 0$, e lo stesso vale in $b$. Integrando l'@eq:bvp-lagrange si ottiene
$$ \int_a^b (L y) \, z \, dt = \int_a^b y \, (L z) \, dt $$ {#eq:bvp-green-identity}
per tutte le $y$, $z$ che soddisfano l'@eq:bvp-homogeneous-conditions. Con il prodotto interno $\langle y, z \rangle = \int_a^b y z \, dt$ questo dice che $L$ è simmetrico su questo spazio di funzioni, come una [[symmetric-matrix|matrice simmetrica]] o un [[self-adjoint-operator|operatore autoaggiunto]].

::: proposition prop:bvp-green-symmetric (La funzione di Green è simmetrica)
Sia $L$ nella forma autoaggiunta @eq:bvp-self-adjoint, con le condizioni separate @eq:bvp-homogeneous-conditions, e supponiamo che il problema omogeneo abbia solo la soluzione $y = 0$. Con $u$ e $v$ come sopra, $C = P (u v' - u' v)$ è una costante non nulla, e la soluzione di $L y = g$ con l'@eq:bvp-homogeneous-conditions è l'@eq:bvp-green-integral con
$$ G(t, s) = \frac{u\big( \min(t, s) \big) \, v\big( \max(t, s) \big)}{C} . $$
In particolare $G(t, s) = G(s, t)$.
:::

::: proof
Per l'@eq:bvp-lagrange con $y = u$ e $z = v$, la funzione $P (u' v - u v')$ ha derivata $(L u) v - u (L v) = 0$, quindi $C$ è costante, e $C \ne 0$ poiché $P \ne 0$ e $W \ne 0$. Dividendo per $P$, l'equazione $L y = g$ diventa $y'' + \frac{P'}{P} y' + \frac{Q}{P} y = \frac{g}{P}$, che ha gli stessi $u$, $v$ e $W$. Per il @thm:bvp-green la sua soluzione è
$$ y(t) = \int_a^b \frac{u(\min(t, s)) \, v(\max(t, s))}{W(s)} \, \frac{g(s)}{P(s)} \, ds , $$
e $W(s) P(s) = C$.
:::

::: lean prop:bvp-green-symmetric
:::

L'applicazione $g \mapsto y$ è l'operatore integrale $\mathcal{G} g(t) = \int_a^b G(t, s) g(s) \, ds$ con nucleo continuo. Per il @thm:asc-integral-operator è un operatore compatto su $C[a, b]$, e per la proposizione è simmetrico: $\langle \mathcal{G} f, g \rangle = \langle f, \mathcal{G} g \rangle$. Un problema $L y + \lambda y = g$ diventa l'[[integral-equation|equazione integrale]] $y + \lambda \mathcal{G} y = \mathcal{G} g$ del tipo della @def:cmap-integral-equation.

::: check chk:bvp-green
1. Usa l'@eq:bvp-green-tent per risolvere $-y'' = t$ su $[0, 1]$ con $y(0) = y(1) = 0$, e trova $y(\frac12)$.
2. Scrivi la funzione di Green di $-y''$ su $[0, 2]$ con condizioni di Dirichlet, e verifica il suo salto.
3. La funzione di Green di $y'' + t y' = g$ su $[0, 1]$, $y(0) = y(1) = 0$, è simmetrica? Quanto vale $P$?
:::
