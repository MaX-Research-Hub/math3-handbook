---
title: «Liquid Tensor Experiment»
source: content/F4-formal-mathematics/10-large-projects/03-blue-lte.md
source_hash: "117a4399"
translator: agent
reviewed_by: ""
---

Il primo grande progetto in Lean non verificò un teorema vecchio. Ne verificò uno nuovo, di cui l'autore stesso non era del tutto sicuro.

## La sfida

Dustin Clausen e Peter Scholze costruirono la matematica condensata, una nuova fondazione per le parti della matematica che mescolano algebra e topologia. Uno dei suoi teoremi centrali riguarda gli spazi vettoriali reali liquidi. La sua dimostrazione era lunga e delicata, e poche persone l'avevano letta per intero. Il 5 dicembre 2020 Scholze lanciò una sfida sul blog di Kevin Buzzard: verificare questo teorema in un assistente di dimostrazione [@scholze2022]. Scrisse che nessun altro aveva osato guardare i dettagli, e che aveva ancora qualche piccolo dubbio. Voleva una macchina che li eliminasse. Chiamò la sfida Il Liquid Tensor Experiment.

La comunità di Lean si mise all'opera. Johan Commelin guidò il lavoro, con Adam Topaz come secondo autore principale. Scrissero un blueprint della dimostrazione, a partire dalle note del corso di Scholze, e lo divisero in nodi. Il progetto aveva due metà. Il primo obiettivo era il Teorema 9.4 delle note, un enunciato tecnico su oggetti diversi da quelli del teorema principale, che Scholze considerava una tappa abbastanza significativa. La seconda metà doveva mostrare che il Teorema 9.4 implica il teorema principale. Il team dimostrò il Teorema 9.4 il 28 maggio 2021 [@leanliquid2022].

## Che cosa insegnò la dimostrazione

Il 5 giugno 2021 Scholze scrisse un resoconto dei primi sei mesi [@scholze2021]. La parte più difficile era ora verificata, e lui aveva imparato dal lavoro di formalizzazione. La dimostrazione su carta usava un oggetto che non costruiva, una risoluzione di Breen e Deligne. Commelin trovò un modo per evitarlo, e questo rese il resto dell'argomentazione più esplicito e più elementare. Scholze disse anche che Lean aveva lavorato come assistente: teneva traccia dei dettagli, così che le persone potessero pensare alle idee.

La seconda metà costruì i gruppi abeliani condensati e la loro algebra omologica, così che il teorema intero potesse essere enunciato e dimostrato. Il 14 luglio 2022 il progetto fu completo, un anno e mezzo dopo la sfida [@commelin2022]. La @fig:blue-lte-growth mostra la dimensione del repository durante il lavoro.

::: figure fig:blue-lte-growth {fig=f4-blue-lte-growth width=1.0}
Le righe dei file Lean del Liquid Tensor Experiment alla fine di ogni mese, da dicembre 2020 ad agosto 2022, in migliaia. I contrassegni indicano la dimostrazione del Teorema 9.4 il 28 maggio 2021 e la fine del progetto il 14 luglio 2022. I dati provengono dalla storia del repository.
:::

La curva non sale sempre. Nel giugno 2021, dopo il primo obiettivo, i file persero circa 4000 righe. Poi la dimensione crebbe fino a quasi 100 000 righe, per un teorema la cui dimostrazione su carta occupa poche decine di pagine. La maggior parte di queste righe è teoria generale di cui la dimostrazione aveva bisogno e che Mathlib non aveva ancora.

## Che cosa cambiò

Commelin e Topaz descrissero poi il loro metodo [@commelin2024]. Enunciarono il teorema principale in Lean subito, ed enunciarono ogni parte grande prima della sua dimostrazione. Una parte con un enunciato formale esatto è un confine di astrazione: le persone possono dimostrarla senza sapere come viene usata, e altre possono usarla prima che sia dimostrata. L'enunciato fissa ciò che una parte deve dare, come la specifica di un programma, e le persone sui due lati possono lavorare contemporaneamente. Il blueprint rese visibili questi confini.

Il progetto cambiò anche la visione di molti matematici. Prima di esso, pochi pensavano che un assistente di dimostrazione potesse gestire la ricerca alla frontiera di un campo. Le notizie di giugno 2021 resero il progetto noto ben fuori dalla comunità di Lean, e i progetti successivi di questo capitolo si basarono sui suoi metodi.

::: check chk:blue-lte
1. Perché Scholze voleva una dimostrazione formale del suo teorema?
2. Perché il Teorema 9.4 era un buon primo obiettivo?
3. Che cos'è un confine di astrazione, secondo questa sezione?
:::
