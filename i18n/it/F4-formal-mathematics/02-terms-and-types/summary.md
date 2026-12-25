---
title: Riepilogo
source: content/F4-formal-mathematics/02-terms-and-types/summary.md
source_hash: "2052849b"
translator: agent
reviewed_by: ""
---

- Ogni termine di Lean ha un tipo, e `#check` lo mostra (la @def:typ-typed-term). Un tipo non è un insieme: `3 : ℕ` è un giudizio, non un enunciato. I numerali di tipi diversi sono termini diversi, e una coercione `↑` sposta un termine in un altro tipo.
- Una funzione di tipo `α → β` si scrive `fun x => t` e si applica scrivendo la funzione davanti all'argomento (la @def:typ-function-type). Una funzione di due argomenti ha tipo `α → β → γ`, che si legge `α → (β → γ)`.
- In un tipo di funzione dipendente `(x : α) → β x`, il tipo del valore dipende dall'argomento (la @def:typ-dependent-function-type). `∀ x, P x` è un tipo di questo genere, con le dimostrazioni come valori. Gli argomenti tra graffe sono impliciti, e Lean li trova per unificazione.
- I tipi vivono in universi: `Prop : Type`, `Type : Type 1`, e così via (la @def:typ-universe). Non esiste un tipo di tutti i tipi, poiché una teoria dei tipi con `U : U` è incoerente (la @prop:typ-no-type-in-type).
- Un enunciato è un tipo in `Prop`, e una sua dimostrazione è un termine di quel tipo (la @def:typ-propositions-as-types). L'implicazione e `∀` sono tipi di funzione, `∧` ed `∃` sono coppie, `∨` ha due costruttori, `False` non ne ha nessuno, e `¬p` è `p → False`. Due qualsiasi dimostrazioni di un enunciato sono uguali (la @prop:typ-proof-irrelevance).
- Verificare una dimostrazione significa calcolare il tipo di un termine, con una regola per ogni forma di termine (l'@alg:typ-type-check).
- Un tipo induttivo è dato dai suoi costruttori, e i suoi termini sono gli alberi finiti di costruttori (la @def:typ-inductive-type). `ℕ`, `List`, `Option`, `Or`, `And`, `False`, `Exists` ed `Eq` sono tipi induttivi. Le funzioni che partono da essi sono definite per casi.
- Il ricursore di un tipo induttivo dà ogni ricorsione strutturale su di esso (la @def:typ-recursor). Per `ℕ` è il teorema di ricorsione di F1, e la funzione che esso dà è unica (il @thm:typ-nat-rec). L'induzione è ricorsione in `Prop`. Una ricorsione che non è strutturale richiede una misura decrescente.
- Due termini sono uguali per definizione quando il calcolo li porta allo stesso termine, e allora `rfl` dimostra la loro uguaglianza (la @def:typ-definitional-equality). `n + 0 = n` vale per calcolo, ma `0 + n = n` richiede induzione (la @prop:typ-zero-add).
