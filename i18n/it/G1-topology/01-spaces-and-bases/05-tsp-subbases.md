---
title: Subbasi e topologie d'ordine
source: content/G1-topology/01-spaces-and-bases/05-tsp-subbases.md
source_hash: "b0bc23cc"
translator: agent
reviewed_by: ""
---

Una base deve soddisfare la regola sull'intersezione. Una sottobase no, eppure genera una topologia.

::: definition def:tsp-subbasis (Sottobase)
Una **sottobase** su un insieme $X$ è una famiglia $\mathcal{S}$ di sottoinsiemi di $X$. La topologia generata da $\mathcal{S}$ è la topologia generata dalla famiglia $\mathcal{B}$ delle intersezioni finite $S_1 \cap \dots \cap S_k$ di elementi di $\mathcal{S}$, con $k \ge 0$. L'intersezione vuota, per $k = 0$, è $X$.
:::

::: lean def:tsp-subbasis
:::

::: proposition prop:tsp-subbasis-generates (Le sottobasi generano topologie)
La famiglia $\mathcal{B}$ delle intersezioni finite di elementi di $\mathcal{S}$ è una base. La topologia che genera è la topologia più grossolana su $X$ che contiene $\mathcal{S}$.
:::

::: proof
La proprietà 1 di una base è soddisfatta, poiché $X \in \mathcal{B}$. L'intersezione di due intersezioni finite è un'intersezione finita, quindi la proprietà 2 vale con $B_3 = B_1 \cap B_2$. Una topologia che contiene $\mathcal{S}$ contiene ogni intersezione finita dei suoi elementi, e quindi ogni unione di queste. Per il @thm:tsp-basis-criterion queste unioni sono gli insiemi aperti della topologia generata.
:::

::: lean prop:tsp-subbasis-generates
:::

::: definition def:tsp-order-topology (Topologia d'ordine)
Sia $X$ un insieme con un ordine totale $<$ e con almeno due punti. La **topologia d'ordine** su $X$ è la topologia generata dalla sottobase formata dalle semirette aperte $(a, \to) = \{x : x > a\}$ e $(\leftarrow, b) = \{x : x < b\}$ per $a, b \in X$.
:::

::: lean def:tsp-order-topology
:::

La base delle intersezioni finite contiene le semirette, $X$ e gli intervalli aperti $(a, b)$. Se $X$ ha un elemento minimo $m$, allora gli intervalli $[m, b) = (\leftarrow, b)$ sono aperti. Su $\mathbb{R}$ gli intervalli aperti formano una base, quindi la topologia d'ordine è la topologia standard. Su $\mathbb{Z}$ ogni $\{n\} = (n - 1, n + 1)$ è aperto, quindi la topologia d'ordine è discreta.

::: example ex:tsp-ordered-square (Il quadrato ordinato)
Ordina il quadrato $[0, 1]^2$ con l'ordine lessicografico: $(s, t) < (s', t')$ quando $s < s'$, oppure $s = s'$ e $t < t'$. Lo spazio con questa topologia d'ordine si chiama il quadrato ordinato. Se $p_1 < q_1$, allora l'intervallo da $p$ a $q$ è una striscia di segmenti verticali con due pezzi di segmento agli estremi. Se $t < u$, l'intervallo da $(s, t)$ a $(s, u)$ è il segmento verticale $\{s\} \times (t, u)$ (@fig:tsp-ordered-square). Quindi per ogni $s$ l'insieme $\{s\} \times (0, 1)$ è aperto, e questi insiemi aperti, non vuoti e disgiunti, sono più che numerabili. Ognuno contiene un insieme non vuoto della base, quindi il quadrato ordinato non ha una base numerabile, a differenza di $[0, 1]^2$ nel piano.
:::

::: figure fig:tsp-ordered-square {fig=g1-tsp-ordered-square width=0.7}
Due intervalli aperti nel quadrato ordinato. A sinistra: l'intervallo da $p$ a $q$ quando $p_1 < q_1$. A destra: l'intervallo da $(s, t)$ a $(s, u)$, un segmento verticale.
:::

::: example ex:tsp-omega-one (Gli ordinali minori di $\omega_1$)
Sia $\omega_1$ il primo ordinale non numerabile e dai all'insieme $[0, \omega_1)$ degli ordinali numerabili la sua topologia d'ordine. Un successore $\beta + 1$ è isolato: $\{\beta + 1\} = (\beta, \beta + 2)$ è aperto. Anche l'ordinale $0$ è isolato, poiché $\{0\} = [0, 1)$. Un ordinale limite $\lambda$ non è isolato. Ogni intorno aperto di $\lambda$ contiene un intervallo $(\beta, \lambda]$ con $\beta < \lambda$, e quindi contiene infiniti ordinali minori. Gli ordinali limite sono quindi i punti di accumulazione di $[0, \omega_1)$. Questo spazio ritorna nei Capitoli 5 e 6.
:::

::: check chk:tsp-subbases
1. Quale topologia su $\mathbb{R}$ generano le semirette $(a, \infty)$ come sottobase? Quale topologia generano le semirette chiuse $[a, \infty)$ e $(-\infty, b]$?
2. In $[0, \omega_1)$, l'insieme degli ordinali limite è chiuso?
3. La successione $(1/2 + 1/n, 0)$ converge nel quadrato ordinato? In tal caso, a quale punto?
:::
