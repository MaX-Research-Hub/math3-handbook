---
title: Valori regolari e bordi
source: content/G9-differential-topology/01-sard-theorem/06-msrd-boundary.md
source_hash: "e2cd6944"
translator: agent
reviewed_by: ""
---

D'ora in poi tutte le applicazioni sono lisce, e il teorema di Sard nella forma G4 è sufficiente (@thm:pou-sard).

::: corollary cor:msrd-dense (I valori regolari sono densi) {lean="none: Mathlib has no regular values of maps between manifolds"}
Sia $N$ una varietà liscia e siano $f_j \colon M_j \to N$ per $j = 1, 2, \dots$ una famiglia numerabile di applicazioni lisce da varietà lisce. I punti di $N$ che sono valori regolari di tutte le $f_j$ formano un insieme denso, e gli altri punti hanno misura nulla. Se una delle applicazioni $f \colon M \to N$ è [[proper-map|propria]], allora l'insieme dei suoi valori regolari è anche aperto.
:::

::: proof
I valori critici di ogni $f_j$ hanno misura nulla, e quindi anche la loro unione numerabile. Un insieme di misura nulla ha complementare denso. Supponi che $f$ sia propria. Vicino a un punto dove $df_p$ è suriettiva, un minore della matrice jacobiana non è $0$, quindi $df$ resta suriettiva. Quindi i punti critici formano un insieme chiuso. Un'applicazione propria verso una varietà è chiusa (@prop:tcpt-proper-closed), quindi i valori critici formano un insieme chiuso.
:::

Se $M$ è compatta, ogni applicazione è propria. Se $f$ non è propria, i valori regolari non per forza formano un insieme aperto: vedi il @chk:msrd-boundary.

## Controimmagini in una varietà con bordo

Sia $X$ una varietà liscia $m$-dimensionale con bordo e $f \colon X \to N$ un'applicazione liscia verso una varietà $n$-dimensionale senza bordo. Intorno a un punto del bordo, $f$ è, in una carta, la restrizione di un'applicazione liscia su un aperto di $\mathbb{R}^m$ al semispazio $\mathbb{H}^m$ (@def:smf-half-space). L'applicazione $\partial f$ è la restrizione di $f$ a $\partial X$, una varietà di dimensione $m - 1$ (@thm:smf-boundary-manifold; per $m = 1$ un insieme discreto). Un valore $c$ è regolare per $f$ se $df_p$ è suriettiva per ogni $p \in f^{-1}(c)$, anche per $p \in \partial X$.

::: theorem thm:msrd-preimage-boundary (Controimmagini con bordo) {lean="none: Mathlib has no preimage theorem for regular values"}
Sia $c \in N$ un valore regolare di $f$ e di $\partial f$. Allora $S = f^{-1}(c)$ è vuoto oppure una varietà liscia con bordo di dimensione $m - n$. È un sottoinsieme chiuso di $X$, e $\partial S = S \cap \partial X$.
:::

::: proof
L'insieme $S$ è chiuso poiché $f$ è continua. Se $n = 0$, allora $S$ è un'unione di componenti di $X$. Sia $n \geq 1$. Nell'interno di $X$ l'affermazione è il @thm:sie-regular-level-set: intorno a ogni punto di $S$ esistono coordinate $x$ di $X$ in cui $S$ è data da $x^1 = \dots = x^n = 0$.

Sia $p \in S \cap \partial X$. Prendi una carta di $X$ con $p \mapsto 0 \in \mathbb{H}^m$ e una carta di $N$ con $c \mapsto 0 \in \mathbb{R}^n$. In queste carte $f$ è la restrizione di un'applicazione liscia $F \colon O \to \mathbb{R}^n$ su un aperto $O \ni 0$ di $\mathbb{R}^m$. La derivata di $\partial f$ in $0$ è composta dalle prime $m - 1$ colonne di $DF(0)$. È suriettiva perché $c$ è un valore regolare di $\partial f$. Quindi $n \leq m - 1$, e dopo una permutazione di $x^1, \dots, x^{m-1}$ le prime $n$ colonne formano una matrice invertibile. Allora
$$ \Phi(x) = \bigl( F^1(x), \dots, F^n(x), \, x^{n+1}, \dots, x^m \bigr) $$ {#eq:msrd-boundary-chart}
ha derivata invertibile in $0$, quindi è un diffeomorfismo di un intorno di $0$ su un insieme aperto (@thm:inverse-function). Non modifica l'ultima coordinata $x^m$. Quindi manda i punti con $x^m \geq 0$ in punti dello stesso tipo, e dà una nuova carta di $X$ in $p$. In questa carta $S$ è l'insieme
$$ y^1 = \dots = y^n = 0 , \qquad y^m \geq 0 . $$
Le coordinate $(y^{n+1}, \dots, y^m)$ sono una carta di $S$ su un aperto di $\mathbb{H}^{m-n}$. I punti del bordo di $S$ sono i punti con $y^m = 0$, e questi sono i punti in $\partial X$. Tutte queste carte sono restrizioni di carte di $X$ a piani coordinati, quindi i cambi di carta sono lisce. Lo spazio $S$ è di Hausdorff e con base numerabile come sottospazio di $X$.
:::

In un punto del bordo, la regolarità di $\partial f$ implica quella di $f$. Il viceversa è falso, e la condizione su $\partial f$ è necessaria.

::: example ex:msrd-touching (Un livello che tocca il bordo)
Sia $X = \mathbb{H}^2$ il semipiano $y \geq 0$ e sia $f(x, y) = y + x^2$. La derivata $(2x, 1)$ non è mai $0$, quindi $0$ è un valore regolare di $f$. Ma $\partial f(x) = x^2$ e $0$ è un valore critico di $\partial f$. L'insieme $f^{-1}(0)$ è il punto $(0, 0)$, una varietà di dimensione $0$. Il teorema darebbe dimensione $1$. Per $f(x, y) = y - x^2$ la controimmagine di $0$ è una parabola, senza punti di bordo, benché incontri $\partial X$ nell'origine.
:::

Per il @cor:msrd-dense, applicato a $f$ sull'interno di $X$ e a $\partial f$, quasi ogni $c \in N$ soddisfa tutte e due le condizioni. I Capitoli 2-4 usano il teorema in questo modo.

::: proposition prop:msrd-sublevel (Insiemi di sottolivello) {lean="none: Mathlib has no preimage theorem for regular values"}
Sia $M$ una varietà liscia $n$-dimensionale senza bordo con $n \geq 1$ e sia $c$ un valore regolare di un'applicazione liscia $f \colon M \to \mathbb{R}$. Allora $M_c = \{ p \in M : f(p) \leq c \}$ è vuoto oppure una varietà liscia $n$-dimensionale con bordo, e $\partial M_c = f^{-1}(c)$.
:::

::: proof
L'insieme $f < c$ è aperto in $M$, quindi è una varietà di dimensione $n$. Sia $f(p) = c$. In una carta in $p$ una certa derivata parziale di $f$ non è $0$, diciamo $\partial f/\partial x^n$. Per il teorema della funzione inversa le funzioni $x^1, \dots, x^{n-1}, c - f$ sono coordinate di $M$ vicino a $p$. In esse $M_c$ è definito dalla condizione che l'ultima coordinata sia almeno $0$. Quindi esse danno una carta di $M_c$ su un aperto di $\mathbb{H}^n$, che manda i punti con $f = c$ su $\partial\mathbb{H}^n$. Tutte queste carte sono restrizioni di carte di $M$ a $M_c$, quindi i cambi di carta sono lisce. Lo spazio $M_c$ è di Hausdorff e con base numerabile come sottospazio di $M$.
:::

Se $M$ stesso ha un bordo che incontra $f^{-1}(c)$, allora compaiono angoli: prendi il disco chiuso e la funzione $y$ con $c = 0$. I Capitoli 6 e 7 evitano questa situazione: lì $f$ è costante su ogni componente del bordo.

::: check chk:msrd-boundary
1. Trova un'applicazione liscia su $\mathbb{R}$ i cui valori critici siano densi in $\mathbb{R}$. Perché l'insieme dei suoi valori regolari non è aperto?
2. Sia $X$ il disco unitario chiuso e $f(x, y) = x$. Per quali $c$ è $f^{-1}(c)$ una varietà con bordo $f^{-1}(c) \cap \partial X$?
3. Sia $f \colon M \to \mathbb{R}$ liscia e propria con $f \geq 0$. Dimostra che $M_c$ è compatta per ogni $c$.
:::
