---
title: Sottrarre con i salti
source: content/S2-adding-and-subtracting/03-add-in-your-head/03-hops-back-and-up.md
source_hash: "3eb680c2"
translator: agent
reviewed_by: ""
---

Lan ha 63 perline. Ne usa 28 per una collana. Quante perline restano? Devi calcolare $63 - 28$. Lan fa dei salti all'indietro su una linea dei numeri vuota. Guarda la @fig:head-back-line.

::: figure fig:head-back-line {fig=s2-head-back-line width=1}
$63 - 28$: un salto indietro di 20 fino a 43, poi uno di 3 fino alla decina, 40, e poi uno di 5 fino a 35.
:::

Lan scompone 28 in 20 e 8. Salta indietro di 20, da 63 a 43. Poi deve togliere 8. Da 43 a 40 sono 3, quindi salta indietro di 3 fino a 40. Poi salta indietro degli altri 5, fino a 35. Quindi $63 - 28 = 35$.

::: example ex:head-back-52 (Saltare indietro)
$82 - 47$. Salta indietro di 40: da 82 a 42. Poi togli 7: salta indietro di 2 fino a 40, e di altri 5 fino a 35. Quindi $82 - 47 = 35$.
:::

## Contare in avanti

Ben fa $63 - 28$ in un altro modo. Pensa: «28 e quanti fanno 63?». Parte da 28 e fa dei salti in avanti fino a 63. Guarda la @fig:head-count-up.

::: figure fig:head-count-up {fig=s2-head-count-up width=1}
$63 - 28$ contando in avanti: da 28, un salto di 2 fino a 30, un salto di 30 fino a 60, e un salto di 3 fino a 63. I salti fanno $2 + 30 + 3 = 35$.
:::

Ben salta di 2 da 28 a 30. Poi salta di 30, da 30 a 60. Poi salta di 3, da 60 a 63. Somma i salti: $2 + 30 + 3 = 35$. È la stessa risposta di Lan.

::: proposition prop:head-count-up (Contare in avanti per sottrarre)
Per trovare $63 - 28$, puoi partire da 28 e fare dei salti in avanti fino a 63. I salti insieme sono la differenza.
:::

::: proof (Perché funziona)
La differenza dice quanto distano 28 e 63 sulla linea. Lan va da 63 a 28 saltando indietro. Ben va da 28 a 63 saltando in avanti. Il percorso ha la stessa lunghezza in entrambe le direzioni. Quindi la somma dei salti di Ben è la differenza.
:::

Contare in avanti è utile quando i due numeri sono vicini tra loro. Per $71 - 68$, conta in avanti: da 68 a 70 sono 2, e da 70 a 71 è 1. Quindi la differenza è 3. Saltare indietro di 68 richiederebbe molto più tempo.

::: pitfall pit:head-answer-is-hops
Quando conti in avanti, la risposta è la somma dei salti, non il numero dove ti fermi. Nella @fig:head-count-up, Ben si ferma a 63. Ma la risposta è 35, la lunghezza di tutti i suoi salti.
:::

::: check chk:head-hops-back
1. Calcola $74 - 36$ con i salti indietro.
2. Calcola $91 - 87$ contando in avanti.
3. Calcola $65 - 29$ nel modo che preferisci. Poi fallo nell'altro modo.
:::
