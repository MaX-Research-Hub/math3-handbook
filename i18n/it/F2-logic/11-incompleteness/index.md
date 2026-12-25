---
title: I teoremi di incompletezza, e la strada verso F5
source: content/F2-logic/11-incompleteness/index.md
source_hash: "87046dd6"
translator: agent
reviewed_by: ""
---

Il Capitolo 10 ha mostrato che $\mathsf{PA}$ dimostra le leggi dell'aritmetica, ed ha presentato due enunciati veri che $\mathsf{PA}$ non dimostra. Questo capitolo spiega perché nessun insieme elencabile di assiomi veri dimostra tutti gli enunciati veri dell'aritmetica. Il metodo ha tre passi. Le formule e le derivazioni diventano numeri. Le affermazioni sulle formule e sulle derivazioni diventano così affermazioni sui numeri, che le formule di $\mathcal{L}_A$ possono esprimere. Infine si può costruire una formula che parla del proprio numero, e l'enunciato che dice «io non sono dimostrabile» non viene deciso.

::: figure fig:inc-opening {fig=f2-inc-opening width=0.95}
Una formula è una stringa di simboli. Ogni simbolo ha un codice, e la formula riceve il numero $2^{a_1 + 1} 3^{a_2 + 1} 5^{a_3 + 1} \cdots$ costruito dai codici $a_1, a_2, a_3, \dots$ dei suoi simboli. Una derivazione è un albero di formule, e riceve un numero costruito nello stesso modo dai numeri delle sue formule: un codice di codici.
:::

La @fig:inc-opening mostra la codifica. La @sec:inc-numbering assegna un numero a ogni formula e a ogni derivazione, e mostra che un programma verifica le derivazioni attraverso i loro numeri. La @sec:inc-beta mostra che una formula con $+$ e $\cdot$ può parlare di successioni finite di numeri. La @sec:inc-representable definisce quando una formula rappresenta una funzione in $\mathsf{Q}$, ed enuncia che ogni funzione calcolabile è rappresentata. La @sec:inc-diagonal dimostra il lemma diagonale, che dà enunciati che parlano di sé stessi. La @sec:inc-tarski dimostra che la verità in $\mathfrak{N}$ non è definibile in $\mathfrak{N}$. La @sec:inc-statements dimostra i due teoremi di incompletezza a partire da due risultati enunciati. La @sec:inc-road elenca ciò che i teoremi non dicono, dimostra che la dimostrabilità non è decidibile, ed elenca ciò che il volume F5, *Calcolabilità*, dimostra.

Alcuni risultati di questo capitolo sono enunciati senza dimostrazione, perché le loro dimostrazioni richiedono una definizione esatta di programma. Ognuno di questi risultati porta l'indicazione «enunciato». Una volta dimostrati questi, le dimostrazioni che li usano sono complete.

## Obiettivi

Dopo questo capitolo saprai:

- calcolare il numero di Gödel di una formula breve, e decodificare un numero in una formula;
- usare la funzione $\beta$ di Gödel per codificare una successione finita con due numeri;
- dire che cosa significa che una funzione o un insieme è rappresentabile in $\mathsf{Q}$;
- dimostrare il lemma diagonale a partire dalla rappresentabilità della sostituzione;
- dimostrare il teorema di Tarski secondo cui la verità in $\mathfrak{N}$ non è definibile;
- dimostrare il primo teorema di incompletezza a partire dal teorema di rappresentabilità, ed enunciare la forma di Rosser e il secondo teorema;
- dire che cosa i teoremi di incompletezza non affermano.

## Prerequisiti

Ti serve il Capitolo 10: gli assiomi di $\mathsf{Q}$ (@def:pa-robinson), i numerali (@def:pa-numeral), la @prop:pa-numerals e il fatto dopo la @prop:pa-delta-zero-absolute secondo cui $\mathsf{Q}$ dimostra ogni enunciato $\Sigma_1$ vero. Dal Capitolo 5 ti servono le stringhe ufficiali delle formule (@def:fol-formula) e la leggibilità unica (@prop:fol-formula-readability). Dal Capitolo 6 ti servono le derivazioni (@def:fnd-derivable) e il verificatore (@alg:fnd-eigenvariable), e dal Capitolo 7 il teorema di completezza (@thm:henk-completeness). Da F1 ti servono la scomposizione in primi (@thm:fundamental-theorem-arithmetic), il teorema cinese dei resti (@thm:chinese-remainder) e il ragionamento diagonale (@thm:cantor-diagonal).
