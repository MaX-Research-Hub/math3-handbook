---
title: Note
source: content/F3-set-theory/11-sets-in-lean/notes.md
source_hash: "921fd09f"
translator: agent
reviewed_by: ""
---

## Storia

Lean è un dimostratore di teoremi e un linguaggio di programmazione la cui quarta versione è stata descritta nel 2021 da Leonardo de Moura e Sebastian Ullrich [@demoura2021]. Mathlib, la sua libreria di matematica, è stata descritta nel 2020 dalla sua comunità [@mathlib2020]. I pre-insiemi e il modello `ZFSet` della Sezione 11.5 si trovano in due file di Mathlib di Mario Carneiro. La riga del copyright indica l'anno 2018 e vengono dalla versione per Lean 3 della libreria.

La libreria di base di Lean dimostra il terzo escluso a partire dall'assioma della scelta, con un ragionamento che la fonte chiama teorema di Diaconescu. La dimostrazione usa anche gli assiomi di estensionalità per gli enunciati e per le funzioni, come dice la Sezione 11.4.

Il progetto Flypitch di Jesse Michael Han e Floris van Doorn ha fornito una dimostrazione formale, in Lean, dell'indipendenza dell'ipotesi del continuo [@han2020]. Han ha avviato il progetto all'Università di Pittsburgh nell'agosto 2018. La dimostrazione che ZFC non dimostra l'ipotesi del continuo è stata completata nell'aprile 2019, e la dimostrazione di entrambe le direzioni nel settembre 2019. Usa modelli a valori booleani, con il forcing di Cohen per la negazione dell'ipotesi del continuo e un forcing chiuso per successioni numerabili per l'ipotesi stessa.

## Dove porta questo capitolo

F4 studia la teoria dei tipi alla base di Lean: termini, tipi, universi e regole del kernel. Questo capitolo ha usato gli universi e i quozienti di quella teoria senza le sue regole. F9 dimostra su carta l'indipendenza dell'ipotesi del continuo, con il forcing: è ciò che Flypitch ha fatto in Lean.

## Altri libri

L'articolo su Mathlib [@mathlib2020] spiega il progetto della libreria, con le sue classi di tipi e le sue convenzioni per i nomi. L'articolo su Lean 4 [@demoura2021] descrive il sistema. I file di Mathlib `Mathlib/SetTheory/ZFC/PSet.lean` e `Mathlib/SetTheory/ZFC/Basic.lean` sono la fonte per la Sezione 11.5 e i loro commenti spiegano la costruzione.
