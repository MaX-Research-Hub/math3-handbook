---
title: Gli insiemi come tipi
source: content/F4-formal-mathematics/08-sets-functions-quotients/05-sfq-subtypes.md
source_hash: "30f574b9"
translator: agent
reviewed_by: ""
---

Un insieme `s : Set α` è un predicato, ma molti enunciati richiedono un tipo: il dominio di una funzione, il tipo dei termini in un `Equiv`, o il tipo di base di una struttura. La Sezione 4.2 ha presentato il sottotipo `{x : α // p x}` (la @def:cls-subtype). Questa sezione mostra che Mathlib trasforma ogni insieme in un sottotipo di questo genere, e che cosa ciò comporta per le funzioni e le loro dimostrazioni.

## La coercione dagli insiemi ai tipi

Quando un insieme compare dove Lean si aspetta un tipo, Lean inserisce la coercione `↥s`. Si tratta del sottotipo `{x : α // x ∈ s}`, e un suo termine è una coppia formata da un elemento e una dimostrazione di appartenenza:

```lean
def F4.nonneg : Set ℝ := {x | 0 ≤ x}

def F4.two : F4.nonneg := ⟨2, by norm_num [F4.nonneg]⟩

#check F4.two
#check (F4.two : ℝ)
```

```text
F4.two : ↑F4.nonneg
↑F4.two : ℝ
```

Il tipo di `F4.two` viene stampato come `↑F4.nonneg`: la freccia indica la coercione dell'insieme a tipo. La seconda riga compie la coercione inversa: da un termine del sottotipo al suo valore in `ℝ`, che è `Subtype.val`. Per `x : ↥s`, il valore è `x.val` oppure `(x : α)`, e la dimostrazione di appartenenza è `x.property` oppure `x.2`. La @fig:sfq-subtype disegna le due direzioni.

::: figure fig:sfq-subtype {fig=f4-sfq-subtype width=1.0}
Il sottotipo `↥s` dell'insieme `s` dei reali non negativi. Ogni suo termine è una coppia formata da un numero reale e una dimostrazione `h` che il numero appartiene a `s`, e `Subtype.val` manda la coppia al numero. Il numero `-1` è un numero reale, ma nessun termine di `↥s` gli corrisponde.
:::

La coercione funziona per ogni insieme. L'insieme totale `Set.univ` diventa un tipo, e una funzione può prendere un insieme e poi un suo elemento:

```lean
#check ((Set.univ : Set ℕ) : Type)
#check fun (s : Set ℕ) (x : s) => x.val + 1
```

```text
↑Set.univ : Type
fun s x => ↑x + 1 : (s : Set ℕ) → ↑s → ℕ
```

Il secondo tipo è un tipo di funzione dipendente, come nel Capitolo 2: il tipo dell'argomento `x` dipende dall'argomento `s`.

## Funzioni su un insieme

F1 spesso restringe una funzione a una parte del suo dominio. Il quadrato non è iniettivo su `ℝ`, ma lo è sui reali non negativi. In Lean ci sono due modi per dirlo. Il primo modo definisce una funzione sul sottotipo. I suoi valori devono appartenere di nuovo al sottotipo, quindi ogni valore porta con sé una dimostrazione:

```lean
def F4.sq : F4.nonneg → F4.nonneg := fun x => ⟨(x : ℝ) ^ 2, by
  show (0 : ℝ) ≤ (x : ℝ) ^ 2
  positivity⟩

example : Function.Injective F4.sq := by
  intro x y h
  have hx : (0 : ℝ) ≤ x := x.2
  have hy : (0 : ℝ) ≤ y := y.2
  have h' : (x : ℝ) ^ 2 = (y : ℝ) ^ 2 := congrArg Subtype.val h
  apply Subtype.ext
  nlinarith [sq_nonneg ((x : ℝ) - y), sq_nonneg ((x : ℝ) + y)]
```

La riga `show` sviluppa l'appartenenza `(x : ℝ) ^ 2 ∈ F4.nonneg` in una disuguaglianza che `positivity` dimostra. Nella dimostrazione di iniettività, `h` è un'equazione tra coppie. Il termine `congrArg Subtype.val h` la trasforma in un'equazione tra i valori, e `Subtype.ext` riduce l'obiettivo `x = y` a `(x : ℝ) = y` nello stesso modo. Le dimostrazioni di appartenenza non hanno alcun ruolo nell'equazione, per irrilevanza delle dimostrazioni.

Il secondo modo mantiene la funzione su `ℝ` ed enuncia l'iniettività sull'insieme, con `Set.InjOn`:

```lean
example : Set.InjOn (fun x : ℝ => x ^ 2) {x | 0 ≤ x} := by
  intro x hx y hy h
  have hx' : 0 ≤ x := hx
  have hy' : 0 ≤ y := hy
  simp only at h
  nlinarith [sq_nonneg (x - y), sq_nonneg (x + y)]

example : ¬ Function.Injective (fun x : ℝ => x ^ 2) := by
  intro h
  have := @h (-1) 1 (by norm_num)
  norm_num at this
```

Il secondo modo è spesso più semplice, perché nessun valore richiede una dimostrazione. Mathlib lo usa per gli enunciati di analisi: `Set.InjOn f s`, `Set.MapsTo f s t` e `Set.SurjOn f s t`. Il primo modo è necessario quando il risultato deve essere un tipo, per esempio per un `Equiv`. Un'applicazione iniettiva determina un'equivalenza con la sua immagine, che è un insieme trasformato in tipo:

```lean
#check Equiv.ofInjective (fun n : ℕ => 2 * n) (fun a b h => by simpa using h)
```

```text
Equiv.ofInjective (fun n => 2 * n) ⋯ : ℕ ≃ ↑(Set.range fun n => 2 * n)
```

Questa è la biiezione di F1 tra i numeri naturali e i numeri pari, nella forma della @def:sfq-equiv.

::: check chk:sfq-subtypes
1. Per `x : ↥s` con `s : Set ℝ`, che cosa sono `x.val` e `x.2`?
2. Perché la definizione di `F4.sq` richiede una dimostrazione, mentre `fun x : ℝ => x ^ 2` no?
3. Quale enunciato è vero: `Function.Injective (fun x : ℝ => x ^ 2)` oppure `Set.InjOn (fun x : ℝ => x ^ 2) {x | 0 ≤ x}`?
:::
