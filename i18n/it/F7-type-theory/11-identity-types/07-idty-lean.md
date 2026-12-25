---
title: "Univalenza e Lean"
source: content/F7-type-theory/11-identity-types/07-idty-lean.md
source_hash: "e4db8c0b"
translator: agent
reviewed_by: ""
---

La Sezione 11.6 contava due equivalenze da `Bool` a sé stessa. In Lean con Mathlib il conteggio è un teorema. Sia `notEquiv` l'equivalenza le cui due funzioni sono `not`.

::: proposition prop:idty-bool-equivs (Le equivalenze di Bool)
Il tipo `Bool ≃ Bool` ha esattamente due elementi, `Equiv.refl Bool` e `notEquiv`, e sono diversi.
:::

::: proof
Due equivalenze sono uguali quando le loro funzioni coincidono in ogni punto, per `Equiv.ext`. Un'equivalenza `e` è iniettiva, quindi `e true` e `e false` sono diversi, e dei quattro casi per questi due valori ne restano due. Se `e true = true` e `e false = false`, allora `e` coincide con l'identità in entrambi i punti. Se `e true = false` e `e false = true`, allora `e` coincide con `not`. Le due sono diverse, poiché differiscono in `true`. ∎
:::

::: lean prop:idty-bool-equivs
:::

Lean 4.36.0 con Mathlib verifica questa dimostrazione:

```lean
def notEquiv : Bool ≃ Bool := ⟨not, not, Bool.not_not, Bool.not_not⟩

theorem refl_ne_not : Equiv.refl Bool ≠ notEquiv := fun h =>
  Bool.noConfusion (congrArg (fun e : Bool ≃ Bool => e true) h)

theorem bool_equivs (e : Bool ≃ Bool) : e = Equiv.refl Bool ∨ e = notEquiv := by
  cases ht : e true <;> cases hf : e false
  · exact absurd (e.injective (ht.trans hf.symm)) Bool.noConfusion
  · exact Or.inr (Equiv.ext fun b => by cases b <;> simp [notEquiv, ht, hf])
  · exact Or.inl (Equiv.ext fun b => by cases b <;> simp [ht, hf])
  · exact absurd (e.injective (ht.trans hf.symm)) Bool.noConfusion
```

Mathlib calcola anche il numero: `Fintype.card (Bool ≃ Bool) = 2` vale con `rfl`. Con l'univalenza, le due equivalenze danno due cammini $\mathrm{ua}(\mathrm{id})$ e $\mathrm{ua}(\mathrm{not})$ da $\mathrm{Bool}$ a sé stesso, e sono diversi, poiché $\mathrm{idtoeqv}$ li manda in equivalenze diverse. La @fig:idty-bool li disegna.

::: figure fig:idty-bool {fig=f7-idty-bool width=1.0}
Le due equivalenze di $\mathrm{Bool}$ e i due cappi che danno. A sinistra l'identità e la negazione come frecce tra due copie di $\{\mathrm{false}, \mathrm{true}\}$. A destra l'universo vicino a $\mathrm{Bool}$, con il cappio $\mathrm{ua}(\mathrm{id})$, che è $\mathrm{refl}$, e il cappio $\mathrm{ua}(\mathrm{not})$.
:::

In Lean, `Bool = Bool` è una proposizione, quindi non può avere due dimostrazioni diverse. Lean ha `Equiv.cast : α = β → α ≃ β`, l'applicazione $\mathrm{idtoeqv}$, e `Equiv.cast rfl` è `Equiv.refl` per definizione. Quindi un inverso di `Equiv.cast` in `Bool` contraddice Lean.

::: theorem thm:idty-not-lean (L'univalenza è incoerente con Lean)
Sia `ua : (Bool ≃ Bool) → Bool = Bool` tale che `Equiv.cast (ua e) = e` per ogni `e`. Allora `False`.
:::

::: proof
Per l'irrilevanza delle dimostrazioni, `ua notEquiv` e `rfl` sono la stessa dimostrazione di `Bool = Bool` (@prop:idty-lean-uip). Quindi l'ipotesi in `notEquiv` dice `Equiv.cast rfl = notEquiv`, cioè `Equiv.refl Bool = notEquiv`, contro la @prop:idty-bool-equivs. In Lean:

```lean
theorem not_univalence_bool (ua : (Bool ≃ Bool) → Bool = Bool)
    (h : ∀ e, Equiv.cast (ua e) = e) : False :=
  refl_ne_not ((proof_irrel (ua notEquiv) rfl ▸ h notEquiv : Equiv.cast rfl = notEquiv))
```

∎
:::

::: lean thm:idty-not-lean
:::

Il teorema richiede solo la metà dell'univalenza che rende $\mathrm{idtoeqv}$ suriettiva su `Bool`. Il comando `#print axioms not_univalence_bool` elenca `propext`, `Classical.choice` e `Quot.sound`, i tre assiomi di Lean che il Capitolo 12 studia. L'argomento della dimostrazione non ne usa nessuno: il passo decisivo è l'irrilevanza delle dimostrazioni, una regola del kernel. La @fig:idty-lean mostra dove si trova `Eq`.

::: figure fig:idty-lean {fig=f7-idty-lean width=1.0}
Dove si trova `Eq` in Lean. L'universo `Prop` contiene `a = b` per ogni coppia di termini, e i suoi termini sono dimostrazioni senza contenuto, quindi `Eq` soddisfa UIP e l'assioma K per definizione. Al di sopra, gli universi `Type u` contengono `α ≃ β`, un tipo con molti termini. L'univalenza collegherebbe `Bool = Bool` in `Prop` a `Bool ≃ Bool` in `Type`, e i due numeri di elementi sono diversi.
:::

Quindi Lean e la teoria omotopica dei tipi si separano alla prima scelta della Sezione 11.4. Lean pone `Eq` in `Prop` e ottiene UIP, l'estensionalità funzionale per quozienti e un kernel più semplice. La teoria omotopica dei tipi conserva i cammini e ottiene l'univalenza. Mathlib ottiene per altre vie una parte di ciò che dà l'univalenza. Un enunciato su un tipo si porta a mano su un tipo equivalente, con `Equiv` come dato. Mathlib ha funzioni che trasportano una struttura lungo un'equivalenza, come `Equiv.group`, che dà a `α` una struttura di gruppo a partire da un gruppo su `β` e da `α ≃ β`. L'univalenza darebbe tutti questi passaggi con il solo trasporto.

::: check chk:idty-lean
1. Perché la dimostrazione del @thm:idty-not-lean non funziona con un'ipotesi su `ua (Equiv.refl Bool)`?
2. `Fintype.card (Bool ≃ Bool) = 2` è coerente con l'univalenza?
:::
