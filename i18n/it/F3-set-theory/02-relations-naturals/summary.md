---
title: Riepilogo
source: content/F3-set-theory/02-relations-naturals/summary.md
source_hash: "ef3659ec"
translator: agent
reviewed_by: ""
---

- La coppia di Kuratowski è $(a, b) = \{\{a\}, \{a, b\}\}$ (@def:zrel-kuratowski-pair). Soddisfa $(a, b) = (c, d)$ se e solo se $a = c$ e $b = d$ (@thm:zrel-pair). Le coordinate si recuperano dall'insieme: $\bigcap p = \{a\}$ e $\bigcup p = \{a, b\}$.
- Il prodotto $A \times B$ è un insieme, ricavato da $\mathcal{P}(\mathcal{P}(A \cup B))$ per separazione (@prop:zrel-product-set, @def:zrel-product). Una relazione è un insieme di coppie. Il suo dominio e la sua immagine stanno in $\bigcup \bigcup R$, e la sua inversa, le composizioni, le restrizioni e le immagini sono insiemi.
- Una funzione è una relazione in cui ogni elemento del dominio ha esattamente un valore (@def:zrel-function). Le funzioni da $A$ a $B$ formano l'insieme $B^A \subseteq \mathcal{P}(A \times B)$ (@prop:zrel-functions-set). Le famiglie, le loro unioni e i loro prodotti sono insiemi.
- Il successore è $S(x) = x \cup \{x\}$ (@def:zrel-successor) e un insieme è transitivo quando i suoi elementi sono suoi sottoinsiemi (@def:zrel-transitive). I naturali di von Neumann sono $0 = \emptyset$, $1 = \{0\}$, $2 = \{0, 1\}$, e $\omega$ è il più piccolo insieme induttivo (@def:zrel-omega). Ogni naturale e $\omega$ sono transitivi (@prop:zrel-nat-transitive).
- L'induzione su $\omega$ segue dalla definizione di $\omega$ (@thm:zrel-omega-induction). $(\omega, 0, s)$ è un sistema di Peano (@thm:zrel-omega-peano) e il teorema di ricorsione vale in ZF (@thm:zrel-recursion), con il rimpiazzamento quando i valori non appartengono a un dato insieme.
- L'addizione e la moltiplicazione su $\omega$ sono definite per ricorsione e valgono le regole di F1. L'ordine è l'appartenenza: $m < n$ se e solo se $m \in n$, e allora $m \subsetneq n$ (@prop:zrel-order-membership). Ogni insieme non vuoto di naturali ha un elemento minimo (@prop:zrel-omega-well-ordered).
- $\mathbb{Z}$ e $\mathbb{Q}$ sono quozienti di insiemi di coppie, e $\mathbb{R}$ è l'insieme dei tagli in $\mathcal{P}(\mathbb{Q})$. Ogni sistema numerico è un insieme di ZF e ciascuno contiene una copia del precedente.
- L'@alg:zrel-pair e l'@alg:zrel-nat calcolano i codici di Ackermann delle coppie e dei naturali. Il codice di $S(n)$ è $c(n) + 2^{c(n)}$.
- In Mathlib, `ZFSet.pair` è la coppia di Kuratowski, `ZFSet.prod` e `ZFSet.funs` sono $A \times B$ e $B^A$, e `Ordinal.toZFSet` manda ogni naturale nel suo insieme di von Neumann.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $(a, b)$ | la coppia di Kuratowski $\{\{a\}, \{a, b\}\}$ | @sec:zrel-pairs |
| $A \times B$ | l'insieme delle coppie $(a, b)$ con $a \in A$ e $b \in B$ | @sec:zrel-relations |
| $\operatorname{dom} R$ | il dominio della relazione $R$ | @sec:zrel-relations |
| $\operatorname{ran} R$ | l'immagine della relazione $R$ | @sec:zrel-relations |
| $R^{-1}$ | l'inversa della relazione $R$ | @sec:zrel-relations |
| $S \circ R$ | la composizione delle relazioni $R$ e $S$ | @sec:zrel-relations |
| $R \restriction C$ | la restrizione di $R$ all'insieme $C$ | @sec:zrel-relations |
| $R[C]$ | l'immagine dell'insieme $C$ tramite $R$ | @sec:zrel-relations |
| $A/E$ | l'insieme delle classi della relazione di equivalenza $E$ su $A$ | @sec:zrel-relations |
| $B^A$ | l'insieme delle funzioni da $A$ a $B$ | @sec:zrel-functions |
| $\prod_{i \in I} A_i$ | il prodotto della famiglia $(A_i)_{i \in I}$ | @sec:zrel-functions |
| $S(x)$ | il successore $x \cup \{x\}$ | @sec:zrel-von-neumann |
| $\omega$ | il più piccolo insieme induttivo, l'insieme dei numeri naturali in ZF | @sec:zrel-von-neumann |
| $s$ | la funzione successore $n \mapsto S(n)$ su $\omega$ | @sec:zrel-recursion |
