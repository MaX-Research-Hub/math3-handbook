---
title: Note
source: content/F7-type-theory/09-inductive-constructions/notes.md
source_hash: "432f54ea"
translator: agent
reviewed_by: ""
---

## Storia

Coquand e Huet hanno definito il calcolo delle costruzioni [@coquand1988], e Coquand e Paulin vi hanno aggiunto i tipi induttivi, ciascuno con i propri costruttori e il proprio ricursore [@coquand1990]. Paulin-Mohring ha esposto le regole delle definizioni induttive in Coq, con le restrizioni sull'eliminazione da `Prop` [@paulinmohring1993]. Werner ha dimostrato la normalizzazione forte per il calcolo delle costruzioni con tipi induttivi ed eliminazione grande di quelli piccoli, e la confluenza con η sui termini tipati [@werner1994]. Giménez ha dato la condizione di guardia per i punti fissi nel calcolo delle costruzioni, e ha tradotto i punti fissi con guardia in ricursori [@gimenez1995].

Lean 4 ha un kernel con ricursori, nessuna cumulatività e irrilevanza delle dimostrazioni per definizione [@demoura2021]. Carneiro ha esposto le regole del kernel di Lean 3, ha costruito un modello che ne dimostra la coerenza, e ha mostrato che la sua uguaglianza definizionale non è transitiva e non è decidibile [@carneiro2019]. Abel e Coquand hanno costruito un termine tipato senza forma normale in una teoria con un sort impredicativo `Prop` di proposizioni e un'uguaglianza con l'irrilevanza delle dimostrazioni, confutando così una congettura di Werner [@abel2020].

## Dove porta questo capitolo

Il Capitolo 10 costruisce la gerarchia di universi, il `Prop` impredicativo e la regola che stabilisce quali proposizioni si eliminano in ogni sort, e fa girare il paradosso di un tipo di tutti i tipi. Il Capitolo 11 legge l'uguaglianza come una famiglia induttiva. Il Capitolo 12 legge il kernel di Lean 4, con le sue espressioni, le sue verifiche di uguaglianza definizionale e i suoi tipi quoziente, ed estende il kernel di questo capitolo alle dichiarazioni che Lean esporta.

## Altri libri

[@avigad2024tpil] presenta i tipi induttivi di Lean 4, i tipi mutui e annidati, e i ricursori che il kernel ne ricava. [@nederpelt2014] sale lungo il λ-cubo fino al calcolo delle costruzioni e aggiunge definizioni e passi δ, come nella @sec:cic-rules.
