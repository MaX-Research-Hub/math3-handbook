---
title: Due teoremi oltre questo libro
source: content/A3-groups/10-solvable-nilpotent/06-solv-outlook.md
source_hash: "58a916e9"
translator: agent
reviewed_by: ""
---

L'ordine di un gruppo spesso decide se il gruppo è risolubile. I gruppi di ordine $p^n$ sono nilpotenti, e i gruppi di ordine $pq$ e $p^2 q$ sono risolubili (@cor:solv-pq). Il più piccolo gruppo non risolubile è $A_5$, di ordine $60 = 2^2 \cdot 3 \cdot 5$, con tre fattori primi. Due teoremi spiegano questo schema. Li enunciamo indicando le fonti, ma non li dimostriamo: entrambe le dimostrazioni richiedono la teoria delle rappresentazioni dei gruppi o molto di più.

## Un gruppo semplice risolubile

Prima un piccolo fatto che collega i gruppi risolubili e i gruppi semplici.

::: lemma lem:solv-simple (Gruppi semplici risolubili)
Un gruppo semplice risolubile è ciclico di ordine primo.
:::

::: proof
Sia $G$ semplice e risolubile. Se $G' = G$, allora $G^{(i)} = G$ per ogni $i$, e $G \neq \{e\}$, in contraddizione con la @prop:solv-derived-criterion. Quindi $G'$ è un sottogruppo normale diverso da $G$, e la semplicità dà $G' = \{e\}$. Allora $G$ è abeliano, e un gruppo abeliano semplice è ciclico di ordine primo (@sec:alt-simplicity).
:::

Quindi per dimostrare che un gruppo di un certo ordine è risolubile, basta sapere che nessun gruppo semplice non abeliano ha un ordine che lo divide. Per la @prop:solv-composition, un gruppo finito è risolubile esattamente quando nessuno dei suoi fattori di composizione è un gruppo semplice non abeliano.

## Teorema di Burnside

::: theorem thm:solv-burnside (Teorema di Burnside)
Siano $p$ e $q$ primi, e sia $G$ un gruppo di ordine $p^a q^b$. Allora $G$ è risolubile.
:::

Burnside lo dimostrò nel 1904 [@burnside1904] con i caratteri delle rappresentazioni di gruppi. A8 sviluppa questi caratteri e dimostra il teorema. I gruppi di ordine $p^a q^b$ in generale non hanno un sottogruppo normale evidente, e i teoremi di Sylow del Capitolo 5 non bastano. Con il @lem:solv-simple e il @thm:solv-closure, il teorema afferma che l'ordine di un gruppo semplice finito non abeliano ha almeno tre fattori primi distinti. L'ordine 60 di $A_5$ ha i tre fattori primi 2, 3 e 5.

## Teorema di Feit-Thompson

::: theorem thm:solv-feit-thompson (Teorema di Feit-Thompson)
Ogni gruppo finito di ordine dispari è risolubile.
:::

Feit e Thompson lo dimostrarono nel 1963 [@feitthompson1963]. Il loro articolo ha 255 pagine. Con il @lem:solv-simple, il teorema afferma che ogni gruppo semplice finito non abeliano ha ordine pari, e quindi contiene un elemento di ordine 2. Burnside aveva congetturato questo fatto. La classificazione dei gruppi semplici finiti (@sec:jh-simple) studia un gruppo semplice attraverso i centralizzatori dei suoi elementi di ordine 2, e il teorema garantisce che questi elementi esistono.

I due teoremi forniscono un test rapido per molti ordini. Un gruppo di ordine $3^4 \cdot 5^3$ è risolubile per uno dei due teoremi. Un gruppo di ordine $3 \cdot 5 \cdot 7 \cdot 11$ è risolubile per il teorema di Feit-Thompson. Un gruppo di ordine $2^{10} \cdot 3^5$ è risolubile per il teorema di Burnside. Per gli ordini inferiori a 60, l'@exr:solv-below-sixty completa l'elenco con i teoremi di Sylow.

::: check chk:solv-outlook
1. Per quali degli ordini 100, 105, 120 e 225 i due teoremi dicono che ogni gruppo è risolubile?
2. Dimostra che un gruppo semplice non abeliano di ordine inferiore a 200 ha ordine divisibile per 2 e per altri due primi.
3. Perché un gruppo semplice di ordine 60 non contraddice nessuno dei due teoremi?
:::
