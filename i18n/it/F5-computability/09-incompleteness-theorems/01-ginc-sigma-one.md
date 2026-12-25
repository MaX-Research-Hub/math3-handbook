---
title: Formule sigma-uno
source: content/F5-computability/09-incompleteness-theorems/01-ginc-sigma-one.md
source_hash: "6ac39967"
translator: agent
reviewed_by: ""
---

F2 ha mostrato che $\mathsf{Q}$ decide ogni enunciato limitato (@prop:pa-delta-zero-absolute). Un $\exists$ non limitato davanti a una formula limitata mantiene metà di questa proprietà: $\mathsf{Q}$ dimostra l'enunciato quando è vero. Questa è la metà che le dimostrazioni di questo capitolo utilizzano.

::: definition def:ginc-sigma-one (Formula $\Sigma_1$)
Una **formula $\Sigma_1$** di $\mathcal{L}_A$ è una formula $\exists y_1 \cdots \exists y_n \, \varphi$ con $\varphi$ limitata (@def:pa-delta-zero). Una formula $\Pi_1$ è una della forma $\forall y_1 \cdots \forall y_n \, \varphi$ con $\varphi$ limitata. Una relazione $R \subseteq \mathbb{N}^k$ è $\Sigma_1$ quando una formula $\Sigma_1$ la definisce in $\mathfrak{N}$.
:::

::: lean def:ginc-sigma-one
:::

La negazione di una formula $\Sigma_1$ è equivalente a una formula $\Pi_1$. La formula $\exists a \, \exists b \, (x = a \cdot a + b \cdot b)$ definisce le somme di due quadrati. È $\Sigma_1$, ed è anche equivalente a una formula limitata, poiché $a$ e $b$ sono al massimo $x$. La formula $\exists x \, (x \cdot x = \overline{49})$ è un enunciato $\Sigma_1$. La @fig:ginc-sigma-one ne verifica le istanze $x = 0, 1, 2, \dots$ fino al testimone $7$.

::: figure fig:ginc-sigma-one {fig=f5-ginc-sigma-one width=1.0}
Un enunciato $\Sigma_1$ viene verificato mediante una ricerca. Per $\exists x \, (x \cdot x = \overline{49})$ la parte limitata $x \cdot x = \overline{49}$ viene decisa per $x = 0, 1, 2, \dots$, e la ricerca si ferma al testimone $7$. Per $\exists x \, (x \cdot x = \overline{50})$ non si ferma mai.
:::

::: theorem thm:ginc-sigma-one-complete (Completezza $\Sigma_1$) {lean="none: Mathlib has no proof system for first order logic"}
Ogni enunciato $\Sigma_1$ vero in $\mathfrak{N}$ è dimostrabile in $\mathsf{Q}$.
:::

::: proof
Sia $\exists y_1 \cdots \exists y_n \, \varphi$ vero, con $\varphi$ limitata. Allora $\mathfrak{N} \models \varphi[m_1, \dots, m_n]$ per certi $m_1, \dots, m_n$. Per la @prop:pa-delta-zero-absolute, $\mathsf{Q} \vdash \varphi(\bar{m}_1, \dots, \bar{m}_n)$. Ora ${\exists}\mathrm{I}$, usato $n$ volte, dà $\mathsf{Q} \vdash \exists y_1 \cdots \exists y_n \, \varphi$.
:::

Questa proprietà è la **completezza $\Sigma_1$**. Poiché $\mathfrak{N} \models \mathsf{Q}$, vale anche il viceversa: un enunciato $\Sigma_1$ è dimostrabile in $\mathsf{Q}$ esattamente quando è vero. Lo stesso vale per ogni teoria coerente $T \supseteq \mathsf{Q}$ i cui teoremi sono veri, per esempio $\mathsf{PA}$.

Nulla di simile vale per gli enunciati $\Pi_1$. Un enunciato $\Pi_1$ vero $\forall y \, \varphi(y)$ ha infinite istanze vere, e ciascuna ha una dimostrazione, ma queste dimostrazioni non si sommano in un'unica dimostrazione. La @sec:ginc-halting mostra che ogni teoria coerente $T \supseteq \mathsf{Q}$ con assiomi ricorsivamente enumerabili lascia fuori qualche enunciato vero equivalente a un enunciato $\Pi_1$. L'asimmetria è quella del @thm:cenum-complement: gli enunciati $\Sigma_1$ veri sono ricorsivamente enumerabili, mentre per le loro negazioni vedremo che non è così.

La dimostrazione del @thm:ginc-sigma-one-complete è essa stessa un algoritmo. Una ricerca tra le tuple $(m_1, \dots, m_n)$ nell'ordine della funzione coppia trova un testimone, e l'@alg:pa-delta-zero lo conferma. Il pacchetto `examples/F5/arith` fa questo in `Search`. Per l'enunciato $\exists x \, \exists y \, (x \cdot y = \overline{91} \wedge \bar{1} < x \wedge \bar{1} < y)$ raggiunge la coppia $(13, 7)$ al codice $217$.

::: check chk:ginc-sigma-one
1. È $\forall x < \bar{5} \, \exists y \, (x + y = \bar{5})$ una formula $\Sigma_1$? È equivalente a una?
2. $\mathsf{Q}$ dimostra $\exists x \, (S(x) = \bar{3})$?
3. L'enunciato $\exists x \, (S(x) = 0)$ è $\Sigma_1$. $\mathsf{Q}$ lo dimostra?
:::
