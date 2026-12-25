---
title: Note
source: content/F7-type-theory/10-universes/notes.md
source_hash: "583d2290"
translator: agent
reviewed_by: ""
---

## Storia

La gerarchia dei tipi di Russell [@russell1908] e la prima teoria di Martin-Löf, con `V : V` [@martinlof1971], sono le due risposte della @sec:univ-why. Girard dimostrò nella sua tesi che il sistema U, e quindi la seconda risposta, è incoerente [@girard1972]. Martin-Löf sostituì allora il tipo di tutti i tipi con una gerarchia di universi.

Coquand studiò la coerenza di estensioni della logica del secondo ordine e del calcolo delle costruzioni, e trovò altri sistemi ai quali si applica il paradosso [@coquand1986]. Hurkens ridusse il termine del paradosso a uno breve in λU⁻, costruito su un universo con le applicazioni $\sigma$ e $\tau$, e studiò come si riduce [@hurkens1995]. Harper e Pollack mostrarono come un verificatore possa ricavare i livelli degli universi e risolvere i vincoli tra di essi, e questo rese pratico il polimorfismo degli universi [@harper1991]. Carneiro scrisse la teoria dei tipi di Lean, con i suoi livelli, `Prop` impredicativo, l'irrilevanza definizionale delle dimostrazioni e l'eliminazione dei subsingoletti, e ne costruì un modello insiemistico con cardinali inaccessibili [@carneiro2019].

## Dove porta questo capitolo

Il Capitolo 11 legge `Eq` come tipo identità, e l'irrilevanza della @prop:univ-irrelevance dà l'unicità delle dimostrazioni di identità. Il Capitolo 12 mostra dove il kernel di Lean verifica l'irrilevanza delle dimostrazioni e i livelli, e aggiunge `Classical.choice`, l'unica via d'uscita da `Nonempty`. Il Capitolo 13 confronta la forza di Lean con quella di ZFC.

## Altri libri

[@avigad2024tpil] introduce gli universi di Lean, il polimorfismo degli universi e `Prop` impredicativo dal lato dell'utente. [@carneiro2019] dà le regole complete della teoria dei tipi di Lean, con le condizioni per l'eliminazione grande.
