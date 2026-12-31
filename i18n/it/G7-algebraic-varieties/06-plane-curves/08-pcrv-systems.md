---
title: Curve con punti assegnati
source: content/G7-algebraic-varieties/06-plane-curves/08-pcrv-systems.md
source_hash: "36fae99f"
translator: agent
reviewed_by: ""
---

## Conteggio delle condizioni

Una conica passa per cinque punti, se non ce ne sono tre allineati (@prop:pvar-five-points). Ogni punto dà un'equazione lineare nei sei coefficienti. Un punto doppio dà più equazioni, perché devono annullarsi anche le derivate prime.

Sia $S_d$ lo spazio delle forme di grado $d$ in $x, y, z$, insieme allo $0$. Per l'@eq:pcrv-dimension la sua dimensione è $\frac{1}{2}(d + 1)(d + 2)$. Le curve di grado $d$ sono i punti dello spazio proiettivo $\mathbb{P}(S_d)$.

::: definition def:pcrv-system (Sistemi lineari)
Sia $W \subseteq S_d$ un sottospazio lineare con $W \ne 0$. L'insieme delle curve date dagli elementi non nulli di $W$ è un **sistema lineare di curve piane** di grado $d$. La sua *dimensione* è $\dim W - 1$. Un sistema lineare di dimensione $1$ è un *fascio*. Un *punto base* è un punto che appartiene a tutte le curve del sistema.
:::

::: lean def:pcrv-system
:::

Un fascio è formato dalle curve $sF + tG$ con $[s : t] \in \mathbb{P}^1$, dove $F$ e $G$ sono due sue curve diverse. I suoi punti base sono i punti comuni a $F$ e $G$. Per un punto qualsiasi $p$ passa esattamente una curva del fascio, perché $sF(p) + tG(p) = 0$ ha una soluzione $[s : t]$.

::: proposition prop:pcrv-conditions (Condizioni da punti multipli) {lean="none: Mathlib has the homogeneous components of polynomials, but not the count of the linear conditions that a multiple point puts on forms of degree d"}
Siano $p_1, \dots, p_r$ punti distinti di $\mathbb{P}^2$, e siano $m_1, \dots, m_r \ge 0$ e $d \ge 1$ interi. Sia $W \subseteq S_d$ formato dallo $0$ e da tutte le forme $F$ tali che $m_{p_i}(F) \ge m_i$ per ogni $i$.

1. $W$ è un sottospazio lineare di $S_d$ e la sua codimensione è al più $\sum_i \frac{1}{2}m_i(m_i + 1)$.
2. Per un solo punto con $m_1 \le d + 1$ la codimensione è esattamente $\frac{1}{2}m_1(m_1 + 1)$.
:::

::: proof
Prendi prima un solo punto $p$ e poni $m = m_1$. Per la @prop:pcrv-invariant possiamo scegliere coordinate con $p = [0 : 0 : 1]$, poiché un cambio di coordinate induce un isomorfismo lineare di $S_d$. Scrivi
$$ F = \sum_{i + j \le d} c_{ij}\,x^iy^jz^{d - i - j} . $$
Allora $m_p(F) \ge m$ significa $c_{ij} = 0$ per ogni $i + j < m$. Queste sono equazioni lineari in coefficienti diversi. Ci sono $l + 1$ coppie con $i + j = l$. Se $m \le d + 1$, tutte queste coppie corrispondono a coefficienti di $F$, quindi la codimensione è
$$ 1 + 2 + \cdots + m = \tfrac{1}{2}m(m + 1) . $$
Se $m > d + 1$, resta solo $F = 0$. La sua codimensione è $\frac{1}{2}(d + 1)(d + 2)$, che è minore di $\frac{1}{2}m(m + 1)$.

Con più punti $W$ è l'intersezione degli spazi relativi ai singoli punti. La codimensione di un'intersezione è al più la somma delle codimensioni.
:::

Quindi $W \ne 0$ appena $\frac{1}{2}(d + 1)(d + 2) > \sum_i \frac{1}{2}m_i(m_i + 1)$.

::: pitfall pit:pcrv-dependent (Le condizioni possono dipendere l'una dall'altra)
Con più punti la disuguaglianza può essere stretta. Prendi le coniche con punti doppi in due punti $p \ne q$. Il conteggio dà $6$ condizioni e $\dim S_2 = 6$. Ma $L^2$ è una conica di questo tipo, dove $L$ è la retta per $p$ e $q$. Non ce ne sono altre: per la @prop:pcrv-lines $L$ è una componente, e anche l'altra retta passa per tutti e due i punti. Quindi la codimensione è $5$.
:::

::: example ex:pcrv-grid (Cubiche per nove punti)
Sia $\operatorname{char} k \ne 2$ e prendi i nove punti $(a, b)$ con $a, b \in \{-1, 0, 1\}$. Lo spazio $S_3$ ha dimensione $10$. Ci si aspetta quindi una cubica per nove punti. Ma sia $x^3 - xz^2$ sia $y^3 - yz^2$ si annullano nei nove punti, e non sono proporzionali.

Non ce ne sono altre fuori dal loro fascio. Supponi che $f$ abbia grado al più $3$ e si annulli nei nove punti. Sottrai multipli di $x^3 - x$ e $y^3 - y$, in modo che non restino i termini $x^3$ e $y^3$. Per $b \in \{-1, 0, 1\}$ fissato, il polinomio $f(x, b)$ ha grado al più $2$ e tre zeri, quindi è $0$. Perciò ogni coefficiente di $f$, visto come polinomio in $x$, è un polinomio in $y$ di grado al più $2$ con tre zeri. Quindi $f = 0$. I nove punti danno solo $8$ condizioni.
:::

La @fig:pcrv-pencil mostra alcune di queste cubiche.

::: figure fig:pcrv-pencil {fig=g7-pcrv-pencil width=0.62}
Sei curve del fascio $s(x^3 - x) + t(y^3 - y)$, tratteggiate per $st < 0$. Tutte passano per i nove punti della griglia.
:::

Nel Capitolo 7 dimostreremo di più: ogni cubica per otto dei punti passa anche per il nono.

## Un punto di molteplicità inferiore di uno al grado

Una curva irriducibile di grado $d \ge 2$ non ha un punto di molteplicità $d$, poiché una forma di grado $d$ in due variabili è un prodotto di rette. La molteplicità $d - 1$ è possibile: per $d = 3$ si ottengono le cubiche singolari del @thm:pcrv-cubics.

::: proposition prop:pcrv-monoid (Un punto di molteplicità inferiore di uno al grado) {lean="none: Mathlib has no rational curves in P^2 and no lines through a point of multiplicity d - 1 as a parametrization"}
Sia $F$ una curva irriducibile di grado $d \ge 2$ con un punto $p$ di molteplicità $d - 1$. Allora $V(F)$ è una curva razionale.
:::

::: proof
Metti $p$ in $[0 : 0 : 1]$. Allora $F = z\,A(x, y) + B(x, y)$ con forme $A$ di grado $d - 1$ e $B$ di grado $d$. Tutte e due sono non nulle, poiché $F$ è irriducibile, $d \ge 2$ e $m_p(F) = d - 1$. Non hanno un fattore comune. Ora sia $[s : t] \in \mathbb{P}^1$. La retta per $p$ nella direzione $(s, t)$ è formata da $p$ e dai punti $[s : t : c]$. Un punto così appartiene a $F$ se e solo se $c\,A(s, t) + B(s, t) = 0$. Se $A(s, t) \ne 0$, c'è esattamente una soluzione $c$. Definiamo quindi
$$ \varphi : \mathbb{P}^1 \to V(F) , \qquad \varphi([s : t]) = [\,sA(s, t) : tA(s, t) : -B(s, t)\,] . $$ {#eq:pcrv-monoid}
Le tre forme hanno lo stesso grado $d$. Non hanno uno zero comune, poiché $A$ e $B$ non ne hanno. Quindi $\varphi$ è un morfismo e la sua immagine sta in $V(F)$ perché
$$ F(sA, tA, -B) = -B \cdot A(sA, tA) + B(sA, tA) = -BA^{d - 1}A + A^dB = 0 . $$
L'applicazione razionale $[x : y : z] \mapsto [x : y]$ da $V(F)$ a $\mathbb{P}^1$ è inversa dove $A \ne 0$ e $(x, y) \ne (0, 0)$. Quindi $V(F)$ e $\mathbb{P}^1$ sono birazionali.
:::

Quindi le rette per $p$ parametrizzano la curva (@fig:pcrv-monoid).

::: figure fig:pcrv-monoid {fig=g7-pcrv-monoid width=0.6}
La quartica $x^4 + y^4 = xy(x + y)$ con il suo punto triplo. Ogni retta per questo punto incontra la curva al più in un altro punto.
:::

::: example ex:pcrv-monoid (Una quartica con un punto triplo)
Sia $\operatorname{char} k \ne 2$. La quartica della @fig:pcrv-monoid è $zA + B$ con $A = -xy(x + y)$ e $B = x^4 + y^4$. Le forme $A$ e $B$ non hanno un fattore comune, poiché $B$ non è $0$ in $(1, 0)$, $(0, 1)$ e $(1, -1)$. Quindi la quartica è irriducibile. In coordinate affini, la retta $y = tx$ dà
$$ x = \frac{t(1 + t)}{1 + t^4} , \qquad y = \frac{t^2(1 + t)}{1 + t^4} . $$
Le tre tangenti nel punto triplo sono le rette per $t = 0$ e $t = -1$, e la retta $x = 0$. Per $t^4 = -1$ il punto sta all'infinito e non è reale.
:::

Quindi tutte le cubiche singolari irriducibili sono razionali. Invece la cubica liscia della @prop:mrat-cubic-not-rational non lo è.

::: check chk:pcrv-systems
1. Quante quintiche con un punto triplo in un punto dato $p$ abbiamo? Da' la dimensione del sistema lineare.
2. Due coniche senza una componente comune definiscono un fascio. Possono tutte le sue curve essere singolari? Prova con $x^2$ e $y^2$ per $\operatorname{char} k \ne 2$.
3. Usa l'@eq:pcrv-monoid per trovare una parametrizzazione di $y^2z = x^3$.
:::
