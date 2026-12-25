---
title: Aritmetica di Peano e suoi modelli non standard
source: content/F2-logic/10-peano-arithmetic/index.md
source_hash: "3281e4a4"
translator: agent
reviewed_by: ""
---

In F1 abbiamo dimostrato che due sistemi di Peano qualsiasi sono isomorfi, quindi gli assiomi di Peano descrivono i numeri naturali a meno di isomorfismo. Nel Capitolo 8 abbiamo trovato una struttura che soddisfa ogni enunciato vero su $(\mathbb{N}, 0, S, +, \cdot, <)$, ma che non le è isomorfa. Entrambi i risultati sono corretti. La differenza sta nell'assioma di induzione. In F1 l'assioma parla di tutti i sottoinsiemi dei numeri. Un enunciato del primo ordine può parlare solo degli elementi, quindi una teoria del primo ordine può enunciare l'induzione solo per gli insiemi definiti da formule.

In questo capitolo scriviamo gli assiomi di Peano del primo ordine e studiamo che cosa dimostrano e che cosa lasciano aperto. Un loro modello con un elemento maggiore di tutti i numerali è un *modello non standard*. I suoi elementi iniziano con una copia di $\mathbb{N}$, e gli elementi rimanenti vengono a blocchi, ciascuno ordinato come $\mathbb{Z}$. Quando il modello è numerabile, i blocchi sono ordinati come $\mathbb{Q}$. La @fig:pa-opening mostra questo ordine.

::: figure fig:pa-opening {fig=f2-pa-opening width=0.95}
L'ordine di un modello non standard numerabile dell'aritmetica di Peano. Inizia con i numeri standard $0, 1, 2, \dots$, una copia di $\mathbb{N}$. Più in alto vengono i blocchi, ciascuno una copia di $\mathbb{Z}$, attorno a elementi come $c$, $2c$ e $c^2$. I blocchi non hanno primo né ultimo elemento, e tra due blocchi qualsiasi se ne trova un terzo, quindi i blocchi sono ordinati come $\mathbb{Q}$.
:::

La @sec:pa-two-kinds confronta l'assioma di induzione di F1 con la sua forma del primo ordine. La @sec:pa-axioms presenta l'aritmetica di Robinson $\mathsf{Q}$ e l'aritmetica di Peano $\mathsf{PA}$. La @sec:pa-proves deriva le leggi dell'aritmetica in $\mathsf{PA}$ e mostra che $\mathsf{Q}$ decide la verità di ogni enunciato con quantificatori limitati. La @sec:pa-nonstandard costruisce modelli non standard e ne determina l'ordine. La @sec:pa-overspill dimostra l'overspill («traboccamento»): una formula vera per ogni numero standard è vera anche per un numero non standard. La @sec:pa-presburger esamina i numeri con l'addizione e senza moltiplicazione, dove ogni enunciato è deciso dagli assiomi. La @sec:pa-independent enuncia teoremi sui numeri naturali che sono veri ma che $\mathsf{PA}$ non dimostra.

## Obiettivi

Dopo questo capitolo saprai:

- spiegare perché l'induzione del primo ordine copre solo gli insiemi definibili, e perché questo lascia spazio a modelli non standard;
- enunciare gli assiomi di $\mathsf{Q}$ e $\mathsf{PA}$ e derivarne le leggi dell'aritmetica;
- mostrare con un contromodello che $\mathsf{Q}$ non dimostra un enunciato;
- decidere la verità di un enunciato con quantificatori limitati, a mano e con un programma;
- descrivere l'ordine di un modello non standard numerabile di $\mathsf{PA}$ e dimostrare che ha questa forma;
- usare l'overspill per trovare elementi non standard con proprietà assegnate;
- calcolare le successioni di Goodstein ed enunciare che cosa l'aritmetica di Peano non può dimostrare su di esse.

## Prerequisiti

Dal Capitolo 8 ti servono la compattezza (@thm:lsk-compactness), i modelli numerabili (@cor:henk-countable-model) e il modello non standard della @prop:lsk-nonstandard-n. Dal Capitolo 9 ti servono gli insiemi definibili (@def:dfn-definable), il teorema di Cantor sugli ordini numerabili densi (@thm:dfn-cantor) e gli insiemi periodici dell'aritmetica di Presburger (@prop:dfn-presburger-periodic). Dal Capitolo 7 ti serve il teorema di completezza nella forma del @cor:henk-strong-completeness. Da F1 ti servono i sistemi di Peano (@def:peano-system), la [[proof-by-induction|dimostrazione per induzione]] e la divisione con resto (@thm:division-algorithm).
