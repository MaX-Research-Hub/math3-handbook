---
title: Riepilogo
source: content/F4-formal-mathematics/04-structures-and-classes/summary.md
source_hash: "dd8eb765"
translator: agent
reviewed_by: ""
---

- Una struttura è un tipo induttivo con un unico costruttore, i cui argomenti sono campi con un nome (la @def:cls-structure). Lean definisce una proiezione per ogni campo. Un valore si scrive con il costruttore, con le parentesi angolari, oppure con i nomi dei campi, e la regola eta vale per `rfl`.
- Un campo può contenere una dimostrazione, quindi un valore della struttura porta con sé la sua dimostrazione. `Rat` contiene un numeratore, un denominatore e le dimostrazioni che la frazione è ridotta ai minimi termini. `extends` copia i campi di un genitore, e un campo condiviso da due genitori compare una sola volta.
- Il sottotipo `{x : α // p x}` contiene un valore e una dimostrazione che `p` vale per esso (la @def:cls-subtype). Un sottotipo è un tipo, mentre un insieme `{x | p x}` è un predicato.
- Una nozione incapsulata tiene i dati e le relative dimostrazioni in un'unica struttura, come fanno le applicazioni lineari `V →ₗ[ℝ] W` (la @def:cls-bundled). Mathlib incapsula le applicazioni che compone e lascia non incapsulate proprietà come `Continuous f`.
- Una classe di tipi è una struttura i cui valori vengono trovati da Lean automaticamente (la @def:cls-type-class). Un'istanza è un valore dichiarato di una classe (la @def:cls-instance). Un argomento tra parentesi quadre viene trovato mediante ricerca di istanze. Notazioni come `+` e i numerali passano per le classi `HAdd`, `Add` e `OfNat`.
- La ricerca di istanze concatena le istanze, con i loro argomenti di istanza come nuovi obiettivi, e torna indietro quando un obiettivo fallisce (la @def:cls-instance-search, l'@alg:cls-instance-search). `#synth` mostra il risultato. Due percorsi verso un'istanza formano un rombo, e Mathlib rende i due valori uguali per `rfl`.
- La gerarchia algebrica è un grafo di classi collegate tramite `extends` (la @def:cls-algebraic-hierarchy). `Group.ofLeftAxioms` costruisce un gruppo a partire da tre assiomi (la @prop:cls-group-from-monoid). `Module K V` con `Field K` e `AddCommGroup V` dà gli otto assiomi di uno spazio vettoriale (la @prop:cls-module-is-vector-space).
- Una coercione è una funzione che Lean inserisce e mostra come `↑` (la @def:cls-coercion). Le conversioni `Nat.cast`, `Int.cast` e `Rat.cast` collegano `ℕ`, `ℤ`, `ℚ` e `ℝ`. Rispettano l'addizione (la @prop:cls-cast-add) e le altre operazioni, che `push_cast`, `norm_cast` e `exact_mod_cast` usano. Non rispettano la sottrazione in `ℕ`.
- Una proposizione è decidibile quando un'istanza di `Decidable p` dà un booleano che la riflette (la @def:cls-decidable). `if` e `decide` richiedono un'istanza di questo tipo. L'uguaglianza tra numeri reali è decidibile solo mediante la logica classica, quindi una definizione che la verifica deve essere `noncomputable`.
