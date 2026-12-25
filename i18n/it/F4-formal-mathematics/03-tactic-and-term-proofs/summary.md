---
title: Riepilogo
source: content/F4-formal-mathematics/03-tactic-and-term-proofs/summary.md
source_hash: "e620f39d"
translator: agent
reviewed_by: ""
---

- Uno stato delle tattiche è un elenco di obiettivi, ciascuno un contesto di ipotesi e un tipo obiettivo (la @def:tac-tactic-state). Una tattica agisce sul primo obiettivo. Può chiuderlo, modificarlo o suddividerlo in più obiettivi.
- Ogni obiettivo è un buco in un termine non ancora completo. Una dimostrazione con tattiche riempie i buchi e, quando non resta nessun obiettivo, il termine è il termine di dimostrazione (la @def:tac-proof-term, la @def:tac-tactic-proof). `#print` lo mostra.
- Le tattiche fondamentali scrivono ciascuna una piccola parte di termine. `intro` scrive un `fun`, `apply` un'applicazione, `constructor` e `use` un costruttore. `obtain` scrive gli eliminatori, `left` e `right` i costruttori di `∨`, ed `exfalso` l'eliminazione di `False`. `by_contra` scrive una dimostrazione per assurdo e `induction` il ricursore.
- Una dimostrazione come termine scrive il termine direttamente, con costruttori anonimi, `fun` con schemi, `match`, `▸`, `have` e `show ... from` (la @def:tac-term-proof). Un blocco `by` può riempire una parte di un termine, e `exact` e `refine` inseriscono termini in una dimostrazione con tattiche.
- `show_term` stampa il termine che un blocco di tattiche costruisce, e `exact?` e `apply?` cercano nella libreria un lemma che chiuda l'obiettivo.
- L'uguaglianza è il tipo induttivo `Eq` con l'unico costruttore `Eq.refl`. Una riscrittura astrae l'obiettivo in un `motive`, e il suo termine è `Eq.mpr (congrArg P h)` applicato a una dimostrazione del nuovo obiettivo (la @prop:tac-rw-is-eq-rec). `funext`, `ext`, `congr` e `calc` sono gli altri strumenti per le uguaglianze.
- Una dimostrazione lunga acquista una struttura grazie a `have` e `suffices`, ai punti di focus, a `case`, `all_goals` e `<;>`, e ai nomi delle ipotesi che usa successivamente.
- L'elaborazione trasforma il testo sorgente in un termine, ed esegue le tattiche (la @def:tac-elaboration). Il kernel verifica il termine e confronta il suo tipo con l'enunciato (la @def:tac-proof-kernel). Le tattiche non richiedono quindi alcuna fiducia: è il criterio di de Bruijn (l'@rem:tac-de-bruijn). Il motore dell'@alg:tac-goal-engine lo mostra in Go.
- Lean si fida di tre assiomi: `propext`, `Quot.sound` e `Classical.choice` (la @def:tac-standard-axioms). Il terzo escluso è un teorema che ne consegue (la @prop:tac-em-from-choice). `#print axioms` elenca gli assiomi usati da un teorema, e una dimostrazione con `native_decide` aggiunge un assioma che si fida del compilatore.
