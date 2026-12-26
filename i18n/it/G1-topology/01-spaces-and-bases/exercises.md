---
title: Esercizi
source: content/G1-topology/01-spaces-and-bases/exercises.md
source_hash: "65da3043"
translator: agent
reviewed_by: ""
---

::: exercise exr:tsp-five-families {level=1}
Quali di queste famiglie sono topologie?

1. Su $\mathbb{R}$: $\varnothing$, $\mathbb{R}$ e le semirette $(a, \infty)$.
2. Su $\mathbb{R}$: $\varnothing$, $\mathbb{R}$ e le semirette $[a, \infty)$.
3. Su $\mathbb{N}$: $\varnothing$ e gli insiemi che contengono $0$.
4. Su $\mathbb{N}$: $\mathbb{N}$ e gli insiemi finiti.
5. Su $\mathbb{Z}$: gli insiemi $U$ tali che $-n \in U$ per ogni $n \in U$.
:::

::: exercise exr:tsp-two-points {level=1}
Elenca le topologie sull'insieme $\{a, b\}$. Quali di queste sono metrizzabili?
:::

::: exercise exr:tsp-cofinite-closure {level=1}
Dai a $\mathbb{Z}$ la topologia cofinita. Trova la chiusura, l'interno e il bordo dell'insieme dei numeri pari, di $\{0, 1, 2\}$ e di $\mathbb{Z} \setminus \{0\}$.
:::

::: exercise exr:tsp-order-nat {level=1}
1. Dimostra che la topologia d'ordine su $\mathbb{N}$ è discreta.
2. Sia $[0, \omega] = \mathbb{N} \cup \{\omega\}$, con $n < \omega$ per ogni $n \in \mathbb{N}$, con la sua topologia d'ordine. Dimostra che ogni $\{n\}$ è aperto, che $\{\omega\}$ non è aperto e che $n \to \omega$.
:::

::: exercise exr:tsp-closure-union {level=2}
Sia $X$ uno spazio topologico.

1. Dimostra che $\overline{A \cup B} = \overline{A} \cup \overline{B}$ usando la @prop:tsp-closure-limit-points.
2. Dimostra che per una famiglia infinita la chiusura dell'unione contiene l'unione delle chiusure, e trova un esempio in $\mathbb{R}$ in cui le due non coincidono.
3. Dimostra che $\overline{A \cap B} \subseteq \overline{A} \cap \overline{B}$, e trova un esempio in cui i due insiemi non coincidono.
:::

::: exercise exr:tsp-cofinite-sequences {level=2}
Dai a $\mathbb{N}$ la topologia cofinita.

1. Dimostra che una successione in cui nessun valore compare infinite volte converge a ogni punto.
2. Trova i limiti della successione $0, 1, 0, 2, 0, 3, \dots$.
:::

::: exercise exr:tsp-product-order {level=2}
Sia $\mathcal{B}$ una base su $X$ e $\mathcal{C}$ una base su $Y$.

1. Dimostra che gli insiemi $B \times C$ con $B \in \mathcal{B}$ e $C \in \mathcal{C}$ formano una base su $X \times Y$.
2. Con gli intervalli aperti come $\mathcal{B}$ e $\mathcal{C}$, dimostra che questa base genera la topologia standard di $\mathbb{R}^2$.
:::

::: exercise exr:tsp-sorgenfrey {level=2}
1. Dimostra che $[a, b)$ è chiuso in $\mathbb{R}_{\ell}$, quindi $\mathbb{R}_{\ell}$ è l'unione dei due insiemi aperti non vuoti e disgiunti $(-\infty, 0)$ e $[0, \infty)$.
2. Dimostra che $1/n \to 0$ in $\mathbb{R}_{\ell}$ e che $-1/n$ non converge in $\mathbb{R}_{\ell}$.
:::

::: exercise exr:tsp-minimal-basis {level=2}
Sia $X$ uno spazio finito, con gli insiemi aperti minimi $U_x$. Dimostra che ogni base di $X$ contiene ogni $U_x$, quindi gli insiemi $U_x$ formano la base minima.
:::

::: exercise exr:tsp-interior-axioms {level=3}
Sia $i$ un'applicazione sulle parti di $X$ tale che $i(X) = X$, $i(A) \subseteq A$, $i(i(A)) = i(A)$ e $i(A \cap B) = i(A) \cap i(B)$. Dimostra che esiste esattamente una topologia su $X$ la cui applicazione di interno è $i$.
:::

::: exercise exr:tsp-seven {level=3}
Sia $i$ l'interno e $c$ la chiusura in uno spazio topologico.

1. Dimostra che $icic = ic$ e $cici = ci$.
2. Dimostra che $i$ e $c$ producono al più sette insiemi a partire da un insieme $A$: $A$, $iA$, $cA$, $icA$, $ciA$, $iciA$ e $cicA$.
3. Per l'insieme $A$ del @thm:tsp-fourteen, trova i sette insiemi e dimostra che sono distinti.
:::

::: exercise exr:tsp-fourteen-distinct {level=3}
Dimostra che l'insieme $A$ del @thm:tsp-fourteen dà esattamente 14 insiemi con chiusura e complementazione.
:::

::: exercise exr:tsp-kuratowski-paper {level=4 source=kuratowski1922a}
L'articolo di Kuratowski del 1922 prende le quattro proprietà della @def:tsp-kuratowski come assiomi, per gli insiemi di punti dello spazio euclideo.

1. Dimostra dalle quattro proprietà che $c$ conserva le inclusioni e che $c(A) \setminus c(B) \subseteq c(A \setminus B)$.
2. Leggi la parte dell'articolo sui quattordici insiemi e confronta la sua dimostrazione con quella del @thm:tsp-fourteen.
:::

::: exercise exr:tsp-hausdorff-axioms {level=4 source=hausdorff1914}
Hausdorff assegnò a ogni punto $x$ di un insieme $X$ una famiglia di insiemi $U_x$, i suoi intorni, con tre assiomi. (A) Ogni $U_x$ contiene $x$, e $x$ ha almeno un $U_x$. (B) Due intorni di $x$ contengono un terzo intorno di $x$. (C) Se $y \in U_x$, allora esiste un $U_y \subseteq U_x$.

1. Dimostra che gli intorni di tutti i punti formano una base su $X$.
2. Dimostra che nella topologia che generano, un insieme $N$ è un intorno di $x$ nel senso della @def:tsp-neighbourhood esattamente quando contiene qualche $U_x$.
3. Il quarto assioma di Hausdorff (D) richiede che due punti distinti abbiano intorni disgiunti. Trova uno spazio di questo capitolo che non lo soddisfa.
:::

::: exercise exr:tsp-count-compute {level=2 compute=true}
Usa il programma dell'@alg:tsp-count e dell'@alg:tsp-orbit.

1. Conta le topologie su $n \le 6$ punti e confronta con la @fig:tsp-count.
2. Conta le topologie in cui gli insiemi $U_x$ sono tutti distinti. Dimostra che queste corrispondono agli ordini parziali su $n$ punti.
3. Per ogni $n \le 6$, trova l'orbita più grande di un insieme rispetto a chiusura e complementazione.
4. Trova uno spazio su sette punti e un suo insieme con un'orbita di 14 insiemi.
:::

::: exercise exr:tsp-lean {level=2 lean=true}
In Mathlib, `IsOpen s` afferma che un insieme `s` è aperto, `nhds x` è la famiglia degli intorni di `x` e `closure s` è la chiusura. Dimostra in Lean che un insieme è aperto esattamente quando è un intorno di ognuno dei suoi punti, e che $\overline{A \cup B} = \overline{A} \cup \overline{B}$.
:::

::: lean exr:tsp-lean
:::
