---
title: Classi, universi e che cosa aggiunge Lean
source: content/F3-set-theory/11-sets-in-lean/07-stl-comparison.md
source_hash: "0e9a93e4"
translator: agent
reviewed_by: ""
---

ZFC e Lean incontrano lo stesso problema in due modi. Alcune collezioni sono troppo grandi per essere oggetti: la classe di tutti gli insiemi in ZFC, e il tipo di tutti i tipi in Lean.

## Classi proprie e universi

In ZFC, una classe è una formula, e una classe propria è una classe che non è un insieme (@def:zfc-class). La classe $V$ di tutti gli insiemi è propria (@thm:zfc-no-universal-set), e così pure la classe di tutti gli ordinali (@thm:wo-burali-forti). ZFC non ha un oggetto per una classe propria. Un enunciato su $V$ è un enunciato su una formula, e una dimostrazione su tutti gli ordinali è uno schema di dimostrazioni.

Lean sostituisce le classi proprie con gli universi della @def:stl-universe-level. La collezione di tutti i tipi di `Type 0` è un oggetto, `Type 0` stesso, ma vive un livello più in alto, in `Type 1`. Gli ordinali di `Type 0` formano il tipo `Ordinal.{0}`, anch'esso in `Type 1`, e la @prop:stl-not-small dice che non può scendere a `Type 0`. In questo modo il paradosso di Burali-Forti e il paradosso di Russell diventano fatti sui livelli.

```lean
open ZFClass in
example : (Set.univ : ZFClass.{0}) ᶜ∉ Set.univ := ZFClass.univ_notCMem_univ
example : Type 1 := Type 0
example (x : ZFSet.{0}) : ZFClass.{0} := {y | y ∈ x}
example : ¬ Small.{0} Ordinal.{0} := not_small_ordinal
example : Cardinal.IsInaccessible Cardinal.univ.{0, 1} := Cardinal.IsInaccessible.univ
```

Il terzo esempio costruisce una classe da ogni insieme di `ZFSet`, la classe dei suoi elementi, come in ZFC. L'ultimo esempio considera il cardinale di `Cardinal.{0}`, visto in `Cardinal.{1}`. Mathlib dimostra che questo cardinale è inaccessibile, nel senso della @def:cum-inaccessible. Per la Sezione 10.5, ZFC non dimostra che esista un cardinale inaccessibile, se ZFC è coerente. Quindi Lean con Mathlib dimostra un enunciato sui cardinali che ZFC non dimostra. Qui non andiamo oltre nel confronto tra i due sistemi, poiché richiede uno studio attento della logica di Lean, e questo libro non ne contiene le fonti.

## Che cosa nascondono i tipi e che cosa mostrano

I tipi nascondono alcune domande di ZFC. In ZFC, $3 \in 4$ è vero e $3 \in \pi$ ha una risposta che dipende dalla codifica dei reali. In Lean, nessuna delle due domande si può scrivere, poiché `3 : ℕ` e `π : ℝ` non sono insiemi. La maggior parte della matematica non ha bisogno di queste domande, e i tipi le tengono lontane.

I tipi mostrano anche alcune strutture che ZFC lascia implicite. Ogni oggetto di Lean porta con sé il proprio tipo, quindi una funzione, un insieme e un numero non si confondono mai. Il cardinale di un tipo è definito per tutti i tipi in una volta, tramite un quoziente, mentre il Capitolo 6 ha bisogno della scelta per dare un ordinale iniziale a ogni insieme. Quando un enunciato ha effettivamente bisogno degli insiemi di ZFC, come nei Capitoli 1, 2 e 10, il modello `ZFSet` della Sezione 11.5 è disponibile.

I due fondamenti concordano sulla matematica di questo volume. Ogni teorema dei Capitoli 3-9 che le sezioni su Lean hanno enunciato, dal confronto tra buoni ordinamenti al teorema di König, vale in Mathlib nella forma di questo capitolo.

::: check chk:stl-comparison
1. Quale oggetto di Lean ha il ruolo della classe propria di tutti gli ordinali di `Type 0`?
2. Perché Lean non può formare l'enunciato `3 ∈ π`?
3. Che cosa dice, a parole, `Cardinal.IsInaccessible.univ`?
:::
