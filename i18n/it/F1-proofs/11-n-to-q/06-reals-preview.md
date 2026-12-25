---
title: Che cosa devono fare i numeri reali
source: content/F1-proofs/11-n-to-q/06-reals-preview.md
source_hash: "55f8330d"
translator: agent
reviewed_by: ""
---

Ogni passo di questo capitolo ha aggiunto numeri per riparare un difetto. Gli interi hanno riparato la sottrazione, e i razionali hanno riparato la divisione. La @prop:rationals-gap mostra il difetto di $\mathbb{Q}$: alcuni insiemi limitati superiormente non hanno estremo superiore. I numeri reali riparano questo difetto. Questa sezione elenca ciò che essi devono fare. I numeri reali sono trattati in N1, Capitolo 1, che prende l'elenco come assiomi e ne trae le conseguenze.

## L'elenco

Vogliamo un insieme $\mathbb{R}$ che contenga $\mathbb{Q}$, con un'addizione, una moltiplicazione e un ordine che coincidano con quelli di $\mathbb{Q}$ sui numeri razionali, tale che:

1. $\mathbb{R}$ è un campo: valgono le regole della @prop:rat-pair-field-ops;
2. $\mathbb{R}$ è un campo ordinato: l'ordine è totale ed è compatibile con l'addizione e con la moltiplicazione per numeri positivi;
3. $\mathbb{R}$ è completo: ogni sottoinsieme non vuoto di $\mathbb{R}$ limitato superiormente ha un estremo superiore in $\mathbb{R}$.

I numeri razionali hanno le proprietà 1 e 2 e non soddisfano la proprietà 3. In $\mathbb{R}$ l'insieme $A$ della @sec:gaps-in-q ha un estremo superiore $b$, e N1 dimostra che $b^2 = 2$. Quindi $\sqrt2$ esiste come numero reale. N1 afferma inoltre che le tre proprietà fissano $\mathbb{R}$ (@prop:reals-unique-field): due campi ordinati completi sono gli stessi a meno di una biiezione che conserva le operazioni e l'ordine.

## Due modi di costruire ℝ

N1 costruisce un campo ordinato completo a partire da $\mathbb{Q}$ in due modi (@sec:constructions-of-r), ed entrambi usano gli strumenti di questo volume.

Un taglio di Dedekind (@def:reals-dedekind-cut) è un insieme non vuoto di numeri razionali, non tutto $\mathbb{Q}$, che contiene ogni razionale minore di ciascuno dei suoi elementi e non ha elemento massimo. L'insieme $A$ insieme ai razionali negativi è un taglio, e rappresenta $\sqrt2$. Un numero reale è un taglio, l'ordine è l'inclusione degli insiemi, e l'estremo superiore di un insieme di tagli è la loro unione. Quindi i numeri reali sono insiemi di numeri razionali, e la completezza deriva dall'unione del Capitolo 4.

Una successione di Cauchy di numeri razionali è una successione i cui termini si avvicinano l'uno all'altro, come fanno le due catene della @fig:rationals-gap. Due successioni di questo tipo sono equivalenti quando la loro differenza tende a 0, e un numero reale è una classe di equivalenza. Quindi i numeri reali sono un insieme quoziente, costruito con lo stesso metodo usato per $\mathbb{Z}$ e $\mathbb{Q}$ in questo capitolo.

I decimali infiniti sono un terzo modello, più vicino alla scuola. La divisione in colonna assegna a ogni numero razionale uno sviluppo decimale, e un decimale infinito indica il numero reale a cui si avvicinano le sue prime $n$ cifre. Anche qui entra in gioco un'equivalenza: $0.4999\ldots$ e $0.5000\ldots$ indicano lo stesso numero reale, poiché differiscono per meno di $10^{-n}$ per ogni $n$.

## Che cosa costa ogni passo

Ogni nuovo sistema guadagna una proprietà e ne perde una. $\mathbb{Z}$ guadagna la sottrazione e perde il principio del buon ordinamento: l'insieme degli interi negativi non ha elemento minimo. $\mathbb{Q}$ guadagna la divisione e perde la discretezza: nessun numero razionale è quello successivo a $x$. $\mathbb{R}$ guadagna la completezza e perde la numerabilità: per il Capitolo 10, $\mathbb{N}$, $\mathbb{Z}$ e $\mathbb{Q}$ sono numerabili, mentre $\mathbb{R}$ non lo è. Un passo ulteriore, verso i numeri complessi di S23, guadagna una radice quadrata di $-1$ e perde l'ordine: nessun ordine totale su $\mathbb{C}$ è compatibile con le sue operazioni.

::: check chk:nq-reals
1. Quale delle tre proprietà dell'elenco non vale per $\mathbb{Q}$, e quale insieme lo mostra?
2. Quale taglio di Dedekind è il numero razionale $\frac12$?
3. Spiega perché $0.999\ldots$ e $1$ indicano lo stesso numero reale.
:::
