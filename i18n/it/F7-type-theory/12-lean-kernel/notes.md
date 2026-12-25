---
title: Note
source: content/F7-type-theory/12-lean-kernel/notes.md
source_hash: "a12ea426"
translator: agent
reviewed_by: ""
---

## Storia

De Bruijn progettò Automath in modo che un piccolo verificatore leggesse ogni dimostrazione, e la sua descrizione del linguaggio espone l'idea che F4 chiama criterio di de Bruijn [@debruijn1970]. Diaconescu dimostrò nel 1975 che un topos in cui vale l'assioma della scelta è booleano [@diaconescu1975], e Goodman e Myhill diedero l'argomento per la teoria degli insiemi costruttiva [@goodman1978]. De Moura, Kong, Avigad, van Doorn e von Raumer descrissero il primo Lean nel 2015, con un piccolo kernel separato dall'elaboratore [@demoura2015]. De Moura e Ullrich descrissero Lean 4, una nuova implementazione in cui gran parte del sistema è scritto in Lean stesso [@demoura2021]. Carneiro scrisse per esteso la teoria dei tipi di Lean 3 e ne costruì il modello nella teoria degli insiemi [@carneiro2019], e più tardi riscrisse in Lean il kernel di Lean 4 come `lean4lean` [@carneiro2024].

## Dove porta questo capitolo

Il Capitolo 13 misura la forza della teoria dei tipi di cui questo capitolo legge il kernel: la coerenza di Lean relativa alla teoria degli insiemi con cardinali inaccessibili, enunciata qui nel @thm:lkern-carneiro, è il suo oggetto.

## Altri libri

[@leanreference2026] dà gli assiomi di Lean, il formato di esportazione e i kernel esterni, con i consigli per convalidare una dimostrazione. [@avigad2024tpil] introduce gli assiomi e i quozienti di Lean dal lato dell'utente. [@carneiro2019] dà le regole complete del kernel di Lean 3 e le dimostrazioni dei fatti nel @thm:lkern-carneiro.
