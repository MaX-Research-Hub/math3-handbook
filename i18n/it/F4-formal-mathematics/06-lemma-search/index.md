---
title: Trovare i lemmi
source: content/F4-formal-mathematics/06-lemma-search/index.md
source_hash: "8ddc950c"
translator: agent
reviewed_by: ""
---

La maggior parte dei passi di una dimostrazione in Lean usa un lemma che Mathlib possiede già. La parte difficile è spesso trovarlo. Il Capitolo 5 ha dato le regole che generano un nome a partire da un enunciato, così puoi indovinare molti nomi. Questo capitolo dà gli altri metodi: tattiche che cercano nella libreria un lemma che chiude l'obiettivo, una ricerca per forma dell'enunciato e una ricerca testuale. Dice anche cosa fare quando la ricerca non riesce perché il lemma non c'è. La @fig:srch-opening mostra l'ordine in cui conviene provarli.

::: figure fig:srch-opening {fig=f4-srch-opening width=1.0}
L'ordine delle ricerche di questo capitolo. Ogni passo costa più tempo del precedente e ogni insuccesso ti porta al passo successivo. Indovinare il nome costa pochi secondi, mentre `exact?` costa da pochi secondi a un minuto. Loogle e la ricerca testuale richiedono un browser web. Alla fine dimostri il fatto direttamente.
:::

La Sezione 6.1 indovina un nome e verifica l'ipotesi. La Sezione 6.2 spiega le tattiche `exact?`, `apply?` e `rw?`: che cosa cercano, che cosa stampano e quanto costano. La Sezione 6.3 cerca per forma, con Loogle e il comando `#find`. La Sezione 6.4 cerca a parole, con LeanSearch, la documentazione e il codice sorgente. La Sezione 6.5 dice che cosa fare quando il lemma non è in Mathlib. La Sezione 6.6 segue una ricerca dal primo tentativo alla dimostrazione finale, per una disuguaglianza del logaritmo di N1.

## Obiettivi

Dopo questo capitolo potrai:

- Indovinare il nome di un lemma e verificare l'ipotesi con `#check`, il suggerimento al passaggio del mouse e il completamento automatico;
- Usare `exact?`, `apply?` e `rw?`, leggere il loro output e dire che cosa cercano;
- Spiegare perché una dimostrazione trovata da `exact?` è altrettanto affidabile di una che hai scritto tu;
- Scrivere query per Loogle per costante, per nome, per forma e per conclusione;
- Cercare a parole e verificare la risposta nella documentazione e nel codice sorgente;
- Dimostrare un fatto mancante, dargli la forma generale e il nome che Mathlib gli avrebbe dato.

## Prerequisiti

Hai bisogno dei Capitoli da 1 a 5 di questo libro, in particolare delle convenzioni di denominazione della Sezione 5.5 e delle cartelle della Sezione 5.2. La @sec:finding-lemmas usa `exact?` e la documentazione per la prima volta, e la Sezione 3.4 usa `exact?` e `apply?`; questo capitolo va oltre. L'esempio svolto della Sezione 6.6 è la disuguaglianza $\ln(1 + x) < x$ dell'@exr:elem-exp-inequalities.
