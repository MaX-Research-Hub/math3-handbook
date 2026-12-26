---
title: Il teorema di Stone-Weierstrass
source: content/N3-real-analysis/14-stone-weierstrass/04-sw-theorem.md
source_hash: "d33a465f"
translator: agent
reviewed_by: ""
---

Le due condizioni della @sec:sw-algebras sono necessarie per la densità. La forma reticolare della @sec:sw-lattices mostra che sono anche sufficienti.

::: theorem thm:sw-stone-weierstrass (Teorema di Stone-Weierstrass)
Sia $K$ uno spazio metrico compatto e sia $A$ una sottoalgebra di $C(K)$ che separa i punti e non si annulla in alcun punto di $K$. Allora $A$ è densa in $C(K)$: per ogni $f \in C(K)$ e $\varepsilon > 0$ esiste un $g \in A$ tale che $\lVert f - g \rVert_\infty < \varepsilon$.
:::

::: proof
Se $K$ è un singolo punto $x$, allora esiste un $g \in A$ con $g(x) \ne 0$. Ogni $f \in C(K)$ è un multiplo costante di $g$, quindi $A = C(K)$.

Abbia ora $K$ almeno due punti, e sia $L = \overline A$. Per la @prop:sw-closure-algebra, $L$ è un'algebra, e per la @prop:sw-square-root e l'@eq:sw-max-min è un reticolo. Per il @lem:sw-two-points, applicato ad $A$, le funzioni di $A \subseteq L$ assumono due valori qualsiasi $a$ e $b$ in due punti distinti qualsiasi $x \ne y$. Quindi il @thm:sw-lattice si applica a $L$ e $L$ è densa in $C(K)$. Poiché $L$ è chiusa, $L = C(K)$.
:::

::: lean thm:sw-stone-weierstrass
:::

La dimostrazione usa l'iterazione per $\sqrt t$, con opportuni polinomi di una variabile, e non il teorema di Weierstrass. Otteniamo così una terza dimostrazione di quel teorema.

::: example ex:sw-weierstrass-again (Polinomi, ancora)
Su $K = [a, b]$ i polinomi formano un'algebra che contiene $1$ e la funzione iniettiva $x$. Per il @thm:sw-stone-weierstrass sono densi in $C[a, b]$. Su $[0, 1]$ sono densi anche i polinomi pari, poiché contengono $1$ e la funzione iniettiva $x^2$. Ogni $f \in C[0, 1]$ è limite uniforme di polinomi in $x^2$.
:::

::: example ex:sw-lipschitz (Funzioni lipschitziane)
Le funzioni lipschitziane su $K$ formano un'algebra per l'@ex:sw-algebras. Contiene le costanti e, per $x \ne y$, la funzione $d(\cdot, x)$ è lipschitziana e separa $x$ da $y$. Quindi ogni funzione continua su uno spazio metrico compatto è limite uniforme di funzioni lipschitziane.
:::

Quando una condizione non è soddisfatta, il teorema descrive comunque la chiusura di $A$, come mostra l'@exr:sw-vanishing-point per un'algebra che si annulla in un punto.

::: pitfall pit:sw-compact
Il teorema richiede uno spazio compatto $K$. Su $\mathbb{R}$ i polinomi formano un'algebra che contiene $1$ e $x$, ma non sono densi nello spazio $C_b(\mathbb{R})$ delle funzioni continue limitate. Un polinomio $p$ con $\lVert \sin - p \rVert_\infty < 1$ sarebbe limitato su $\mathbb{R}$, quindi costante, diciamo $p = c$. Allora $|\sin x - c| < 1$ in $x = \pi/2$ e in $x = -\pi/2$, da cui $c > 0$ e $c < 0$.
:::

C'è un secondo modo di vedere il ruolo della compattezza. La dimostrazione richiede ricoprimenti finiti nel @thm:sw-lattice, e su $\mathbb{R}$ gli insiemi aperti $U_y$ potrebbero non ammettere nessun sottoricoprimento finito.

::: check chk:sw-theorem
1. L'algebra generata da $e^x$ è densa in $C[0, 1]$? L'algebra generata da $\sin x$ è densa in $C[0, \pi]$?
2. Sia $K$ la circonferenza unitaria in $\mathbb{R}^2$. Dimostra che le restrizioni dei polinomi in due variabili a $K$ sono dense in $C(K)$.
3. Perché il @thm:sw-stone-weierstrass non si applica ai polinomi su $[0, 1]$ senza termine costante? Qual è la chiusura di questa algebra?
:::
