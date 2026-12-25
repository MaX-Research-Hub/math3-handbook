---
title: "L'uguaglianza come tipo"
source: content/F7-type-theory/11-identity-types/01-idty-why.md
source_hash: "5948d34f"
translator: agent
reviewed_by: ""
---

La teoria dei tipi ha due specie di uguaglianza. La prima è l'uguaglianza definizionale, la relazione $\equiv$ della @def:dept-conversion. Vale quando il calcolo porta due termini a una forma comune; la decide il kernel, e chi scrive non ne dà mai una dimostrazione. In Lean, $2 + 2 \equiv 4$ e $(\lambda x{:}\mathrm{Nat}.\,x + 0)\,n \equiv n$, poiché un passo δ, un passo β e passi ι portano ciascun lato alla stessa forma normale. La seconda è l'uguaglianza proposizionale: un tipo $a = b$ i cui termini sono dimostrazioni. È un enunciato che può richiedere una dimostrazione per induzione, come succede per $0 + n = n$ con $n$ variabile (@prop:cic-nat-add). Il kernel del Capitolo 9 accetta $\mathrm{Eq.refl}\,\mathrm{Nat}\,n$ come dimostrazione di $n + 0 = n$ e la rifiuta per $0 + n = n$, e la differenza è esattamente la differenza tra le due specie di uguaglianza.

In Lean la seconda specie è la famiglia induttiva

```lean
inductive Eq {α : Sort u} (a : α) : α → Prop
  | refl : Eq a a
```

con il parametro $a$ e un indice. È una famiglia nel senso della @def:indt-family. Il costruttore `Eq.refl a` costruisce una dimostrazione di `a = a` e nient'altro, quindi una dimostrazione di `a = b` può esistere per una variabile `b` solo attraverso un'ipotesi. Il ricursore `Eq.rec` segue la ricetta della @def:indt-recursor. Con l'opzione `pp.proofs` attiva, Lean 4.36.0 stampa

```text
@Eq.rec : {α : Sort u_2} → {a : α} → {motive : (a_1 : α) → a = a_1 → Sort u_1} →
  motive a (Eq.refl a) → {a_1 : α} → (t : a = a_1) → motive a_1 t
```

Il motivo dipende dal punto d'arrivo $a_1$ e dalla dimostrazione $t$, e l'unica premessa secondaria è il caso di `refl`. Quindi per dimostrare una proprietà di ogni $b$ e di ogni dimostrazione di $a = b$, basta dimostrarla per $b$ uguale ad $a$ e con la dimostrazione uguale a `refl`. È il principio di induzione dell'uguaglianza.

Ogni uso di un'equazione in Lean si riduce a questo ricursore. Una riscrittura `rw [h]` con `h : a = b` costruisce il termine `Eq.mpr (congrArg P h) ?new` (@prop:tac-rw-is-eq-rec), e `Eq.mpr` è un'applicazione di `Eq.rec`. Simmetria, transitività e congruenza sono definizioni che usano `Eq.rec`. Il termine `h ▸ e`, che trasforma `e : P a` in `P b`, è `Eq.rec` con il motivo `fun x _ => P x`.

Il ricursore dice come usare una dimostrazione di $a = b$. Lascia aperto che cosa sia una dimostrazione di questo tipo, e la domanda ha una forma precisa. Siano $p$ e $q$ due dimostrazioni di $a = b$. Esiste una dimostrazione di $p = q$? In Lean la risposta è sì per definizione: `Eq` vive in `Prop`, e due dimostrazioni di una stessa proposizione sono uguali per definizione. Quindi `example (p q : a = b) : p = q := rfl` viene accettato. Ma questa risposta viene dalla regola di Lean sull'irrilevanza delle dimostrazioni, non dalla dichiarazione induttiva. Se la stessa famiglia si dichiara in `Type`, come fece Martin-Löf, le regole non danno una dimostrazione di $p = q$, come mostra la Sezione 11.4.

La teoria dei tipi di Martin-Löf [@martinlof1975; @martinlof1984] non ha `Prop`. Il suo tipo identità vive in un universo di tipi, e il suo ricursore elimina in qualsiasi tipo. Il resto del capitolo studia questo tipo identità.

::: check chk:idty-why
1. Nel kernel del Capitolo 9, quale delle due equazioni $n + 0 = n$ e $0 + n = n$ ha come dimostrazione $\mathrm{Eq.refl}\,\mathrm{Nat}\,n$, e perché?
2. Scrivi il motivo di `Eq.rec` che `h ▸ e` usa quando `e : P a` e `h : a = b`.
:::
