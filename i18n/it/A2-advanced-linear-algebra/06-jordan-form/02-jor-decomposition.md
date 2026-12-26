---
title: La scomposizione negli autospazi generalizzati
source: content/A2-advanced-linear-algebra/06-jordan-form/02-jor-decomposition.md
source_hash: "e11bb758"
translator: agent
reviewed_by: ""
---

Un operatore è diagonalizzabile quando i suoi autospazi riempiono lo spazio. In generale non è così, ma gli autospazi generalizzati ci riescono, purché il polinomio caratteristico si spezzi in fattori di grado $1$. Su $\mathbb{C}$ questo avviene sempre, per il teorema fondamentale dell'algebra.

::: theorem thm:jor-decomposition (La scomposizione negli autospazi generalizzati) {lean="none: Mathlib has the direct sum of the generalized eigenspaces, but not their dimensions a_i or the characteristic polynomials of the restrictions"}
Supponiamo che il polinomio caratteristico di $T$ si spezzi su $F$:
$$ \chi_T = (x - \lambda_1)^{a_1} \cdots (x - \lambda_k)^{a_k}, $$
con $\lambda_1, \dots, \lambda_k$ distinti. Allora
$$ V = G_{\lambda_1}(T) \oplus \cdots \oplus G_{\lambda_k}(T). $$
Ogni $G_{\lambda_i}$ è invariante per $T$ e ha dimensione $a_i$, e la restrizione di $T$ a esso ha polinomio caratteristico $(x - \lambda_i)^{a_i}$.
:::

::: proof
Per il teorema di Cayley-Hamilton (@thm:minp-cayley-hamilton), $m_T$ divide $\chi_T$, ed entrambi hanno come radici gli autovalori di $T$ (@thm:minp-minimal-polynomial). Quindi $m_T = (x - \lambda_1)^{e_1} \cdots (x - \lambda_k)^{e_k}$ con $1 \leq e_i \leq a_i$. La scomposizione primaria (@thm:minp-primary-decomposition) dà
$$ V = K_1 \oplus \cdots \oplus K_k, \qquad K_i = \ker (T - \lambda_i)^{e_i}, $$
con ogni $K_i$ invariante per $T$.

Mostriamo che $K_i = G_{\lambda_i}$. Ogni vettore annullato da $(T - \lambda_i)^{e_i}$ appartiene a $G_{\lambda_i}$, quindi $K_i \subseteq G_{\lambda_i}$. Sia $v$ un elemento di $G_{\lambda_i}$ e scriviamo $v = v_1 + \dots + v_k$ con $v_j$ in $K_j$. Allora $0 = (T - \lambda_i)^n v = \sum_j (T - \lambda_i)^n v_j$ e il termine $j$-esimo appartiene al sottospazio invariante $K_j$. La somma è diretta, quindi $(T - \lambda_i)^n v_j = 0$ per ogni $j$. Per $j \neq i$, $v_j$ appartiene a $K_j \subseteq G_{\lambda_j}$, dove $T - \lambda_i$ è invertibile (@prop:jor-generalized-invariant). Quindi $v_j = 0$ per $j \neq i$, e $v = v_i$ appartiene a $K_i$.

Per le dimensioni, poniamo $d_i = \dim G_{\lambda_i}$ e prendiamo una base di $V$ formata da basi dei $G_{\lambda_i}$. La matrice di $T$ è a blocchi diagonali, con la matrice $A_i$ di $T|_{G_{\lambda_i}}$ nel blocco $i$. Quindi $\chi_T = \chi_{A_1} \cdots \chi_{A_k}$. Ogni $\chi_{A_i}$ divide $\chi_T$, quindi si spezza, e le sue radici sono autovalori di $T|_{G_{\lambda_i}}$. Per la @prop:jor-generalized-invariant, parte 3, l'unico autovalore possibile è $\lambda_i$. Quindi $\chi_{A_i} = (x - \lambda_i)^{d_i}$, e l'unicità della fattorizzazione (@prop:minp-unique-factorization) dà $d_i = a_i$.
:::

Quindi la dimensione di $G_\lambda$ è la molteplicità algebrica di $\lambda$, e la dimensione di $E_\lambda \subseteq G_\lambda$ è la sua molteplicità geometrica. Le due coincidono per ogni $\lambda$ esattamente quando $G_\lambda = E_\lambda$ per ogni $\lambda$, cioè quando $T$ è diagonalizzabile. La dimostrazione mostra anche che l'esponente $e_i$ di $x - \lambda_i$ in $m_T$ è il più piccolo $k$ tale che $\ker (T - \lambda_i)^k = G_{\lambda_i}$: il passo in cui si ferma la catena dei nuclei del @lem:jor-kernel-chain.

::: example ex:jor-decomposition (La scomposizione per una matrice 3 per 3)
Per $B$ dell'@ex:jor-three, $\chi_B = (x - 3)^2 (x - 2)$. Il piano $G_3$, $z = x$, ha dimensione $2$, e la retta $G_2$ di $e_3$ ha dimensione $1$, come dice il teorema. Insieme danno $\mathbb{R}^3$: per esempio $(1, 0, 0) = (1, 0, 1) + (0, 0, -1)$, con il primo vettore in $G_3$ e il secondo in $G_2$. Gli esponenti di $m_B = (x - 3)^2 (x - 2)$ sono i passi in cui i nuclei si fermano: $\ker (B - 3I)^2 = G_3$ e $\ker (B - 2I) = G_2$. La @fig:jor-generalized-spaces disegna il piano e la retta.
:::

::: figure fig:jor-generalized-spaces {fig=a2-jor-generalized-spaces width=0.7}
Gli autospazi generalizzati di $B$ dell'@ex:jor-three. Il piano $G_3$ ($z = x$) contiene la retta di autovettori di $(1, 0, 1)$ e il vettore $e_2$, che $B - 3I$ manda su $(1, 0, 1)$. La retta $G_2$ è l'asse di $e_3$. Il vettore $(1, 0, 0)$ si spezza in $(1, 0, 1)$ nel piano e $(0, 0, -1)$ sulla retta.
:::

Le proiezioni sui $G_{\lambda_i}$ lungo gli altri sono polinomi in $T$, come nel Capitolo 5. Ridanno la scomposizione di Jordan-Chevalley: $S = \sum_i \lambda_i E_i$ è diagonalizzabile, $N = T - S$ è nilpotente e $S N = N S$ (@thm:minp-jordan-chevalley). La forma di Jordan, nelle due sezioni successive, trova una base in cui $N$ ha una forma semplice.

::: pitfall pit:jor-split (Il polinomio caratteristico deve spezzarsi)
Su $\mathbb{R}$, la rotazione $R = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$ ha $\chi_R = x^2 + 1$ e nessun autovalore reale. Ogni $G_\lambda(R)$ con $\lambda$ reale è $\{0\}$, e non riempiono $\mathbb{R}^2$. Su $\mathbb{C}$ il teorema si applica, con $G_i$ e $G_{-i}$. La Sezione 6.7 dà una forma reale che mantiene i numeri reali.
:::

::: check chk:jor-decomposition
Sia $A = \begin{bmatrix} 1 & 1 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 4 \end{bmatrix}$. Trova $G_1$ e $G_4$, e spezza $(1, 1, 1)$ nelle sue parti in $G_1$ e $G_4$.
:::
