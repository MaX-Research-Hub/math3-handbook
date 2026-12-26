---
title: Il criterio di Cartan per la risolubilità
source: content/A9-lie-algebras/04-killing-form/04-kill-solvability.md
source_hash: "888850f3"
translator: agent
reviewed_by: ""
---

D'ora in poi $k$ è un sottocampo di $\mathbb{C}$. Ci chiediamo quando un'algebra di Lie $L$ di operatori è risolubile. Il teorema di Lie dice che un'algebra risolubile $L$ è triangolare su $\mathbb{C}$. In una base triangolare, un elemento di $[L, L]$ è strettamente triangolare, quindi il suo prodotto con qualsiasi elemento di $L$ ha traccia $0$. Il criterio di Cartan dice che queste tracce nulle bastano.

## Il lemma sulla traccia

::: lemma lem:kill-trace-lemma (Il lemma sulla traccia) {lean="none: Mathlib has only an auxiliary form of the trace lemma for Cartan's criterion"}
Sia $V$ uno spazio vettoriale di dimensione finita su $\mathbb{C}$, e siano $A \subseteq B$ sottospazi di $\mathfrak{gl}(V)$. Poniamo
$$ M = \{x \in \mathfrak{gl}(V) : [x, B] \subseteq A\} . $$
Se $x \in M$ e $\operatorname{tr}(xy) = 0$ per ogni $y \in M$, allora $x$ è nilpotente.
:::

::: proof
Possiamo supporre $V \neq 0$. Per il @thm:minp-jordan-chevalley, $x = s + n$ con $s$ diagonalizzabile, $n$ nilpotente e $sn = ns$. Scegliamo una base di $V$ in cui $s = \operatorname{diag}(a_1, \dots, a_m)$. Mostriamo che ogni $a_i$ è $0$. Sia $E \subseteq \mathbb{C}$ il sottospazio generato da $a_1, \dots, a_m$ su $\mathbb{Q}$. Basta mostrare che ogni applicazione $\mathbb{Q}$-lineare $f \colon E \to \mathbb{Q}$ è $0$.

*L'operatore test.* Dato $f$, poniamo $y = \operatorname{diag}(f(a_1), \dots, f(a_m))$ nella stessa base. Per le unità matriciali,
$$ [s, E_{ij}] = (a_i - a_j)E_{ij}, \qquad [y, E_{ij}] = (f(a_i) - f(a_j))E_{ij} . $$ {#eq:kill-test}
Poiché $f$ è lineare, $f(a_i) - f(a_j) = f(a_i - a_j)$ dipende solo dal numero $a_i - a_j$. Per interpolazione esiste un polinomio $r \in \mathbb{C}[t]$ tale che $r(a_i - a_j) = f(a_i - a_j)$ per ogni $i$ e $j$. Il caso $i = j$ dà $r(0) = 0$. Per l'@eq:kill-test, $\operatorname{ad} y = r(\operatorname{ad} s)$.

*L'operatore $y$ appartiene a $M$.* Abbiamo $\operatorname{ad} x = \operatorname{ad} s + \operatorname{ad} n$. L'applicazione $\operatorname{ad} s$ è diagonalizzabile per l'@eq:kill-test, e $\operatorname{ad} n$ è nilpotente per il @lem:nsol-ad-of-nilpotent. Commutano, poiché $[\operatorname{ad} s, \operatorname{ad} n] = \operatorname{ad}[s, n] = 0$. Questa è quindi la decomposizione di Jordan-Chevalley di $\operatorname{ad} x$, e $\operatorname{ad} s = p(\operatorname{ad} x)$ per un polinomio $p$. Applichiamo entrambi i membri a $x$. Poiché $[s, x] = 0$ e $[x, x] = 0$, otteniamo $0 = p(0)x$. Se $x = 0$ non c'è nulla da dimostrare, altrimenti $p(0) = 0$. Quindi $\operatorname{ad} y = r(p(\operatorname{ad} x))$ è un polinomio in $\operatorname{ad} x$ senza termine noto. Poiché $x \in M$, $\operatorname{ad} x$ manda $B$ in $A \subseteq B$, e lo fa ogni potenza $(\operatorname{ad} x)^j$ con $j \ge 1$. Dunque $[y, B] \subseteq A$, e $y \in M$.

*La traccia.* Per interpolazione $y$ è un polinomio in $s$, quindi $y$ commuta con $n$, e $ny$ è nilpotente con traccia $0$. L'ipotesi dà
$$ 0 = \operatorname{tr}(xy) = \operatorname{tr}(sy) = \sum_{i=1}^{m} a_i f(a_i) . $$
I numeri $f(a_i)$ sono razionali. Quindi possiamo applicare l'applicazione $\mathbb{Q}$-lineare $f$ a questa somma e ottenere $\sum_i f(a_i)^2 = 0$. Dunque $f(a_i) = 0$ per ogni $i$, e $f = 0$ su $E$.
:::

L'applicazione $f$ svolge il ruolo del coniugio complesso, ed esiste in ogni campo di caratteristica $0$.

::: example ex:kill-trace-lemma (Un operatore test)
Sia $x = \operatorname{diag}(\sqrt2, 1, -1 - \sqrt2)$. Lo spazio $E$ ha base $1, \sqrt2$ su $\mathbb{Q}$. Prendiamo $f$ con $f(1) = 0$ e $f(\sqrt2) = 1$. Allora $y = \operatorname{diag}(1, 0, -1)$, e $\operatorname{tr}(xy) = 1 + 2\sqrt2 \neq 0$. Applicando $f$ a questa traccia si ottiene $2 = 1^2 + 0^2 + (-1)^2$, la somma dei quadrati della dimostrazione.
:::

## Il criterio

::: theorem thm:kill-cartan-solvable (Il criterio di Cartan per la risolubilità) {lean="none: Mathlib has only an auxiliary form of Cartan's criterion, not the criterion for solvability"}
Sia $V$ uno spazio vettoriale di dimensione finita su $k \subseteq \mathbb{C}$, e sia $L$ una sottoalgebra di Lie di $\mathfrak{gl}(V)$. Se $\operatorname{tr}(xy) = 0$ per ogni $x \in [L, L]$ e ogni $y \in L$, allora $L$ è risolubile.
:::

Questo teorema è il **criterio di Cartan per la risolubilità**.

::: proof
Possiamo supporre $V \neq 0$. Mostriamo che ogni $x \in [L, L]$ è nilpotente. Allora $[L, L]$ è un'algebra di Lie nilpotente per il @cor:nsol-strict-triangular, quindi è risolubile per la @prop:nsol-nilpotent-solvable. Poiché $L/[L, L]$ è abeliana, $L$ è risolubile per la @prop:nsol-solvable-closed.

Supponiamo prima di tutto $k = \mathbb{C}$. Usiamo il @lem:kill-trace-lemma con $A = [L, L]$ e $B = L$. Allora $M = \{z : [z, L] \subseteq [L, L]\}$ contiene $L$, e quindi contiene $x$. Dobbiamo mostrare che $\operatorname{tr}(xz) = 0$ per ogni $z \in M$. Qui $M$ può essere più grande di $L$. Ma $x$ è una somma di parentesi $[u, v]$ con $u, v \in L$, e la forma di traccia su $\mathfrak{gl}(V)$ è invariante: $\operatorname{tr}([u, v]z) = \operatorname{tr}(u[v, z])$. Qui $[v, z] = -[z, v] \in [L, L]$ e $u \in L$, quindi l'ipotesi dice che questa traccia è $0$. Per il lemma $x$ è nilpotente.

Sia ora $k$ un qualsiasi sottocampo di $\mathbb{C}$. Una base di $V$ rende $L$ un'algebra di Lie di matrici su $k$. Sia $L' \subseteq \mathfrak{gl}_m(\mathbb{C})$ l'insieme di tutte le combinazioni lineari complesse di elementi di $L$. Si tratta di un'algebra di Lie, e $[L', L']$ è il sottospazio complesso generato da $[L, L]$, poiché la parentesi è bilineare. Per lo stesso motivo $\operatorname{tr}(xy) = 0$ per $x \in [L', L']$ e $y \in L'$. Nel primo caso ogni $x \in [L, L] \subseteq [L', L']$ è nilpotente.
:::

La @fig:kill-proof-chain mostra i passaggi, e i risultati di *Algebra lineare avanzata* e del Capitolo 3 che vi entrano.

::: figure fig:kill-proof-chain {fig=a9-kill-proof-chain width=0.95}
La dimostrazione del @thm:kill-cartan-solvable dall'alto in basso, in cinque riquadri uniti da frecce, con il risultato usato da ogni passaggio a destra. Il riquadro con il bordo tratteggiato è il viceversa, che usa il teorema di Lie.
:::

::: corollary cor:kill-solvable-killing (Risolubilità dalla forma di Killing)
Sia $L$ un'algebra di Lie su $k \subseteq \mathbb{C}$. Se $\kappa(x, y) = 0$ per ogni $x \in [L, L]$ e ogni $y \in L$, allora $L$ è risolubile. In particolare $L$ è risolubile quando $\kappa = 0$.
:::

::: proof
L'algebra $\operatorname{ad} L \subseteq \mathfrak{gl}(L)$ ha algebra derivata $\operatorname{ad} [L, L]$, e $\operatorname{tr}(\operatorname{ad} x \operatorname{ad} y) = \kappa(x, y)$. Quindi $\operatorname{ad} L$ è risolubile per il @thm:kill-cartan-solvable. Il nucleo di $\operatorname{ad}$ è $Z(L)$, che è abeliana, e $L/Z(L) \cong \operatorname{ad} L$. Quindi $L$ è risolubile per la @prop:nsol-solvable-closed.
:::

::: lean cor:kill-solvable-killing
:::

Il viceversa è il punto in cui entra il teorema di Lie. Vale per ogni modulo.

::: proposition prop:kill-solvable-converse (Forme di traccia di un'algebra risolubile) {lean="none: needs Lie's theorem in flag form, which Mathlib does not state"}
Sia $L$ un'algebra di Lie risolubile su $k \subseteq \mathbb{C}$, e sia $V$ un $L$-modulo. Allora $\beta_V(x, y) = 0$ per ogni $x \in [L, L]$ e ogni $y \in L$. In particolare $L$ è risolubile se e solo se $\kappa([L, L], L) = 0$.
:::

::: proof
Possiamo supporre $V \neq 0$. L'immagine di $L$ in $\mathfrak{gl}(V)$ è risolubile per la @prop:nsol-solvable-closed. In una base di $V$ è un'algebra di Lie di matrici su $k$. Sia $L' \subseteq \mathfrak{gl}_m(\mathbb{C})$ il sottospazio complesso che genera. La serie derivata di $L'$ è costituita dai sottospazi complessi generati dai termini della serie derivata dell'immagine, quindi $L'$ è risolubile. Per il @cor:nsol-triangular esiste una matrice complessa invertibile $P$ tale che ogni matrice di $P^{-1}L'P$ sia triangolare superiore. Il commutatore di due matrici triangolari superiori è strettamente triangolare superiore. Quindi per $x \in [L, L]$ e $y \in L$, la matrice $P^{-1}x_Vy_VP$ è il prodotto di una matrice strettamente triangolare superiore e di una matrice triangolare superiore. La sua diagonale è $0$ e $\beta_V(x, y) = 0$. L'ultima affermazione è il caso $V = L$, per il @cor:kill-solvable-killing.
:::

Su $\mathfrak{b}_2$ la forma $\kappa$ si annulla su $[L, L] \times L$, come deve essere, ma non su $L \times L$. Quindi un'algebra risolubile può avere $\kappa \neq 0$. Ogni algebra nilpotente ha $\kappa = 0$ (@exr:kill-heisenberg).

::: pitfall
Il lemma sulla traccia non vale in caratteristica $p > 0$. Sia $K$ un campo di caratteristica $p$. Prendiamo $V = K^p$, $A = 0$ e $B = \mathfrak{gl}(V)$. Allora $M$ è la retta delle matrici scalari, e $\operatorname{tr}(I \cdot cI) = pc = 0$ per ogni $c$. Ma $I$ non è nilpotente.
:::

::: check chk:kill-solvability
1. Nella dimostrazione del lemma sulla traccia, sia $x = \operatorname{diag}(2, -2)$. Quali $f$ sono possibili, e qual è $y$ per $f(2) = 1$?
2. Le matrici diagonali in $\mathfrak{gl}_2$ formano un'algebra di Lie abeliana $L$. Vale $\operatorname{tr}(xy) = 0$ su $L \times L$? Questo contraddice la @prop:kill-solvable-converse?
3. Dimostra che $\mathfrak{sl}_n$ non è risolubile per $n \ge 2$, con un singolo valore di $\kappa$.
:::
