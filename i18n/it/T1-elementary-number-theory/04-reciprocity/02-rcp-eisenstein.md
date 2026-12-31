---
title: "Il lemma di Eisenstein"
source: content/T1-elementary-number-theory/04-reciprocity/02-rcp-eisenstein.md
source_hash: "0d98b2bb"
translator: agent
reviewed_by: ""
---

Il lemma di Gauss calcola $\left(\frac{a}{p}\right)$ come $(-1)^{\mu}$, dove $\mu$ conta i resti maggiori di $p/2$. Per $a$ dispari, Eisenstein sostituì il conteggio $\mu$ con una somma di parti intere, che è più facile da vedere in un disegno.

::: theorem thm:rcp-eisenstein (Lemma di Eisenstein)
Sia $p$ un primo dispari, $a$ un intero dispari con $p \nmid a$, e $h = (p - 1)/2$. Allora
$$
\left(\frac{a}{p}\right) = (-1)^{T}, \qquad T = \sum_{k=1}^{h} \left\lfloor \frac{ka}{p} \right\rfloor.
$$
:::

Questa formula è il **lemma di Eisenstein**. Qui $\lfloor x \rfloor$ è la parte intera di $x$, il più grande intero $\leq x$.

::: proof
Dividi: $ka = p \lfloor ka/p \rfloor + r_k$ con $0 < r_k < p$. Come nella dimostrazione del @thm:qres-gauss-lemma, poni $s_k = r_k$ quando $r_k < p/2$ e $s_k = p - r_k$ quando $r_k > p/2$; il secondo caso si verifica $\mu$ volte. Gli $s_k$ sono i numeri $1, \dots, h$ in qualche ordine, quindi $\sum_k s_k = \sum_k k$. Sia $R$ la somma degli $r_k$ maggiori di $p/2$. Allora
$$
\sum_{k=1}^{h} k = \sum_{k=1}^{h} s_k = \sum_{k=1}^{h} r_k - 2R + \mu p.
$$
Sommando le divisioni ottieni $a \sum k = pT + \sum r_k$. Sottrai le due equazioni:
$$
(a - 1) \sum_{k=1}^{h} k = pT - \mu p + 2R.
$$
Il primo membro è pari, poiché $a$ è dispari. Modulo 2, quindi, $0 \equiv T - \mu$, dato che $p$ è dispari. Quindi $(-1)^{\mu} = (-1)^{T}$, e il lemma di Gauss dà la tesi.
:::

La somma $T$ ha una rappresentazione grafica. Il numero $\lfloor ka/p \rfloor$ conta gli interi $y$ con $1 \leq y \leq ka/p$, cioè i punti a coordinate intere $(k, y)$ con $y \geq 1$ sulla retta $y = ax/p$ o al di sotto di essa, per $x = k$. Quindi $T$ è il numero di punti a coordinate intere con $1 \leq x \leq h$ e $y \geq 1$ sotto questa retta. La @fig:rcp-eisenstein li mostra per $p = 11$ e $a = 7$.

::: figure fig:rcp-eisenstein {fig=t1-rcp-eisenstein width=0.6}
Il lemma di Eisenstein per $p = 11$ e $a = 7$. Per $x = k$, la colonna di punti sotto la retta $y = 7x/11$ ha $\lfloor 7k/11 \rfloor$ punti: 0, 1, 1, 2 e 3 per $k = 1, \dots, 5$. Quindi $T = 7$ e $\left(\frac{7}{11}\right) = -1$.
:::

::: example ex:rcp-eisenstein-13
Per $p = 13$ e $a = 5$, le parti intere $\lfloor 5k/13 \rfloor$ per $k = 1, \dots, 6$ sono $0, 0, 1, 1, 1, 2$. Quindi $T = 5$ e $\left(\frac{5}{13}\right) = -1$. Questo è coerente con la @fig:qres-gauss-lemma, dove $\mu = 3$: le parità di $T$ e $\mu$ coincidono, benché i numeri siano diversi.
:::

Il lemma richiede $a$ dispari. Per $a = 2$ tutte le parti intere $\lfloor 2k/p \rfloor$ sono 0, poiché $2k < p$, ma 2 non è un residuo modulo ogni primo. Il valore di $\left(\frac{2}{p}\right)$ è stato ottenuto con il lemma di Gauss nel Capitolo 3.

::: check chk:rcp-eisenstein
1. Calcola $\left(\frac{3}{11}\right)$ con il lemma di Eisenstein.
2. Calcola $\left(\frac{11}{7}\right)$ con il lemma di Eisenstein e confronta con la @fig:rcp-opening.
:::
