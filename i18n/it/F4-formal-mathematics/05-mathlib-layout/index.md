---
title: La struttura e le convenzioni di denominazione di Mathlib
source: content/F4-formal-mathematics/05-mathlib-layout/index.md
source_hash: "b19ded02"
translator: agent
reviewed_by: ""
---

Le dimostrazioni dei Capitoli da 1 a 4 hanno usato lemmi come `Nat.succ_le_iff`, `mul_comm` e `Finset.sum_range_succ`, e sono iniziate con `import Mathlib`. Questo capitolo riguarda la libreria dietro questi nomi. Mathlib contiene più di 270 000 teoremi in 8712 file, e nessuna persona conosce tutto. Ma ha un ordine: poche cartelle principali, un grafo degli import che indica quale file può usare quale, e regole per i nomi che ti permettono di indovinare il nome di un lemma a partire dal suo enunciato. La @fig:mlib-opening mostra le cartelle principali e le loro dimensioni.

::: figure fig:mlib-opening {fig=f4-mlib-opening width=1.0}
Le cartelle principali di Mathlib al pin di questo libro, con aree proporzionali al numero di file. Algebra e teoria delle categorie sono le più grandi. La cartella dell'algebra lineare, che contiene la maggior parte di A1, è colorata. Le 15 cartelle più piccole, da `FieldTheory` in giù, condividono un rettangolo. Un nome lungo è spezzato su due righe.
:::

La Sezione 5.1 spiega cos'è Mathlib e come una modifica entra in esso, e la Sezione 5.2 è una visita alle sue cartelle. La Sezione 5.3 legge il grafo degli import, con un programma Go che calcola la profondità di ogni file. La Sezione 5.4 spiega i namespace e la notazione con punto, la Sezione 5.5 le convenzioni di denominazione, e la Sezione 5.6 le regole di stile.

## Obiettivi

Dopo questo capitolo sei in grado di:

- Dire cos'è Mathlib, indicarne le dimensioni al pin, e descrivere il percorso di una modifica dal ramo di lavoro al ramo principale;
- Indicare le cartelle principali di Mathlib e trovare il modulo che dichiara un dato nome;
- Leggere l'intestazione di un file di Mathlib e spiegare quanto costa un import;
- Usare namespace, `open`, sezioni e `variable`, e leggere la notazione con punto come `h.trans h'`;
- Intuire il nome di un lemma dal suo enunciato, e scrivere un enunciato a partire da un nome;
- Leggere le risposte dei linter e sostituire un nome deprecato.

## Prerequisiti

Ti servono i Capitoli da 1 a 4 di questo libro: un file Lean, l'infoview, dimostrazioni con tattiche, strutture e classi. La Sezione 5.3 usa i grafi orientati (la @def:kcon-directed-graph) e l'idea di cammino in essi. Gli esempi provengono da F1 e da A1, in particolare il teorema rango-nullità per le applicazioni lineari (il @thm:rank-nullity-maps).
