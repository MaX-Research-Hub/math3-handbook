---
title: "Tipi che dipendono da termini"
source: content/F7-type-theory/07-dependent-types/01-dept-why.md
source_hash: "4824f6e9"
translator: agent
reviewed_by: ""
---

F4 permette famiglie di tipi in Lean (@sec:typ-dependent): `Fin n` contiene i numeri minori di `n`, `Vector α n` contiene le liste di lunghezza `n`, e un enunciato `P n` dà un tipo di dimostrazioni per ogni `n`. Una funzione che restituisce un termine di una famiglia così ha un tipo di funzione dipendente (@def:typ-dependent-function-type): il tipo del risultato nomina il suo argomento.

```lean
#check @Vector.replicate
example : Vector Nat 3 := Vector.replicate 3 0
example (n : Nat) : Fin (n + 1) := 0
example : ∀ n : Nat, n + 0 = n := fun _ => rfl
```

```text
@Vector.replicate : {α : Type u_1} → (n : Nat) → α → Vector α n
```

Il Sistema F non ha un tipo di questo genere: un termine come `3` non appare mai all'interno dei suoi tipi.

Cambiano tre cose: ci sono i nuovi costruttori di tipi Π (@sec:dept-pi) e Σ (@sec:dept-sigma), i sistemi precedenti diventano vertici di un unico cubo (@sec:dept-cube, @sec:dept-coc), e un verificatore deve calcolare. L'ultima riga sopra supera il controllo dei tipi perché `n + 0` si calcola in `n`. La @sec:dept-checking mostra come un verificatore decide queste uguaglianze, e la @sec:dept-lean ritorna a Lean.

Gli esempi nel sistema formale usano queste costanti:

$$ \mathrm{Nat} : \mathrm{Type}, \quad \mathrm{zero} : \mathrm{Nat}, \quad \mathrm{succ} : \mathrm{Nat} \to \mathrm{Nat}, \quad \mathrm{Vec} : \mathrm{Nat} \to \mathrm{Type}, $$ {#eq:dept-signature}

$$ \mathrm{nil} : \mathrm{Vec}\,\mathrm{zero}, \qquad \mathrm{cons} : \Pi n{:}\mathrm{Nat}.\ \mathrm{Nat} \to \mathrm{Vec}\,n \to \mathrm{Vec}\,(\mathrm{succ}\,n). $$

I vettori contengono numeri, e $\mathrm{cons}$ prende prima la lunghezza della coda. La funzione `Vectors` di `examples/F7/dept` dichiara queste costanti, con la definizione $\mathrm{one} := \mathrm{succ}\,\mathrm{zero}$.

::: check chk:dept-why
1. Quali di questi tipi dipendono da un termine: `Nat → Nat`, `Fin 3`, `(n : Nat) → Fin (n + 1)`, `(α : Type) → α → α`?
2. Scrivi il tipo di $\mathrm{cons}\,\mathrm{zero}$.
:::
