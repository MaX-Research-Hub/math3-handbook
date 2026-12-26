---
title: Algebra multilineare ed esterna
source: content/A2-advanced-linear-algebra/12-exterior-algebra/index.md
source_hash: "c15a311d"
translator: agent
reviewed_by: ""
---

Due vettori $u$ e $v$ nel piano generano un parallelogramma, e $\det[u \; v]$ è la sua area con un segno. Due vettori nello spazio generano anch'essi un parallelogramma, ma nessun determinante di A1 ne dà l'area. Questo capitolo costruisce un oggetto $u \wedge v$, il prodotto esterno di $u$ e $v$, che registra il parallelogramma: il suo piano, la sua area e il suo verso di rotazione. La @fig:wedge-opening lo mostra nel piano, dove $u \wedge v$ è il numero $\det[u \; v]$ moltiplicato per un elemento fisso $e_1 \wedge e_2$.

::: figure fig:wedge-opening {fig=a2-wedge-opening width=0.95}
Il prodotto esterno di due vettori del piano. (a) $u = (2, 0.5)$ e $v = (0.7, 1.6)$ generano un parallelogramma di area $2.85$, e la rotazione da $u$ a $v$ è antioraria, quindi $u \wedge v = 2.85\, e_1 \wedge e_2$. (b) Nell'altro ordine la rotazione è oraria, e $v \wedge u = -u \wedge v$.
:::

Il prodotto esterno obbedisce alle regole del determinante: è multilineare e alternante. La potenza esterna $\Lambda^k V$ è alle applicazioni alternanti ciò che il prodotto tensoriale del Capitolo 11 è alle applicazioni bilineari. I suoi elementi sono somme di prodotti esterni $v_1 \wedge \dots \wedge v_k$, e ha dimensione $\binom{n}{k}$ quando $\dim V = n$.

Per $k = n$ lo spazio $\Lambda^n V$ è una retta, e un'applicazione lineare $T$ vi agisce tramite il numero $\det T$. Questo definisce il determinante senza coordinate. Un sottospazio di dimensione $k$ è descritto a meno di un fattore da un elemento di $\Lambda^k V$, le cui coordinate sono le coordinate di Plücker. Un prodotto scalare su $V$ ne induce uno su $\Lambda^k V$, in cui la lunghezza di un prodotto esterno è un volume, e la stella di Hodge contiene il prodotto vettoriale di A1. L'ultima sezione costruisce le potenze simmetriche, i cui elementi sono polinomi.

## Obiettivi

Dopo questo capitolo saprai:

- lavorare con applicazioni multilineari alternanti e con la proprietà universale di $\Lambda^k V$;
- scrivere $v_1 \wedge \dots \wedge v_k$ nella base $e_S$ tramite i minori $k \times k$ di $[v_1 \; \cdots \; v_k]$;
- definire il determinante di un operatore tramite la sua azione su $\Lambda^n V$, e dimostrare la regola del prodotto e la formula di Cauchy-Binet con esso;
- verificare l'indipendenza di vettori con un solo prodotto esterno, ed esaminare un 2-vettore con le relazioni di Plücker;
- calcolare volumi $k$-dimensionali e la stella di Hodge in $\mathbb{R}^n$;
- formare le potenze simmetriche di uno spazio e determinarne le dimensioni.

## Prerequisiti

Dal Capitolo 11 servono il prodotto tensoriale e la sua proprietà universale (@def:tp-tensor-product, @thm:tp-universal) e la sua base (@thm:tp-basis). Dal Capitolo 2 servono lo spazio quoziente e la sua proprietà universale (@def:quo-quotient-space, @thm:quo-universal), e dal Capitolo 3 lo spazio duale (@def:dual-space). Dal Capitolo 1 servono le [[basis|basi]] e la [[dimension|dimensione]] su un qualsiasi [[field|campo]], e il fatto che un'applicazione lineare può assumere valori qualsiasi su una base (@thm:fld-free-on-basis).

Da A1 serve il [[determinant|determinante]]: le sue regole (@def:determinant), la formula con le permutazioni (@thm:det-formula) e la regola del prodotto (@thm:det-product). Servono anche il [[permutation-sign|segno di una permutazione]] (@def:permutation-sign), il [[cross-product|prodotto vettoriale]] (@def:cross-product), il [[inner-product|prodotto scalare]] e le [[orthonormal-basis|basi ortonormali]], e il volume da $A^{\mathsf T} A$ (@prop:lsq-gram-determinant).
