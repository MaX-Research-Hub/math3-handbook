---
title: Estensionalità
source: content/F4-formal-mathematics/08-sets-functions-quotients/07-sfq-extensionality.md
source_hash: "d65276a8"
translator: agent
reviewed_by: ""
---

In F1, due funzioni con gli stessi valori in ogni punto sono uguali (la @prop:fun-equal-functions), e due enunciati che si implicano a vicenda sono equivalenti. In teoria dei tipi nessuno dei due fatti è gratuito: due termini sono uguali per calcolo quando si riducono allo stesso termine, e due funzioni con gli stessi valori possono essere termini diversi. Questa sezione presenta i due principi che colmano la lacuna, e perché Lean li possiede.

## Estensionalità delle funzioni

I termini `fun x : ℕ => 0 + x` e `fun x => x` hanno lo stesso valore in ogni numero. Non sono uguali per calcolo. Come ha mostrato la @sec:typ-defeq, l'addizione su `ℕ` ricorre sul secondo argomento, quindi `0 + x` non si riduce quando `x` è una variabile:

```text
example : (fun x : ℕ => 0 + x) = (fun x => x) := rfl
```

```text
error: Type mismatch
  rfl
has type
  ?m.11 = ?m.11
but is expected to have type
  (fun x => 0 + x) = fun x => x
```

::: definition def:sfq-funext (Estensionalità delle funzioni) {lean="none: the theorem funext of Lean core, printed below"}
**L'estensionalità delle funzioni** è il principio secondo cui due funzioni `f g : (x : α) → β x` sono uguali quando `f x = g x` per ogni `x : α`.
:::

In Lean è il teorema `funext`, e la tattica `funext x` lo applica:

```lean
example : (fun x : ℕ => 0 + x) = (fun x => x) := by
  funext x
  simp
```

Dopo `funext x`, l'obiettivo è `0 + x = x` per un `x`, e `simp` lo dimostra con il lemma `zero_add`. La @fig:sfq-funext mostra i due termini e i loro valori.

::: figure fig:sfq-funext {fig=f4-sfq-funext width=1.0}
Due termini e una funzione. I termini `fun x => 0 + x` e `fun x => x` sono diversi, e `rfl` non li dimostra uguali. Le loro tabelle dei valori coincidono in ogni numero, e `funext` conclude che i termini sono uguali.
:::

In molte teorie dei tipi, l'estensionalità delle funzioni è un assioma. In Lean è un teorema, e la dimostrazione usa i tipi quoziente della Sezione 8.6:

```lean
#print funext
```

```text
theorem funext.{u, v} : ∀ {α : Sort u} {β : α → Sort v} {f g : (x : α) → β x}, (∀ (x : α), f x = g x) → f = g :=
fun {α} {β} {f g} h =>
  let eqv := fun f g => ∀ (x : α), f x = g x;
  let extfunApp := fun f x => f.liftOn (fun f => f x) fun x_1 x_2 h => h x;
  congrArg extfunApp (Quot.sound h)
```

::: proposition prop:sfq-funext-from-quot (Estensionalità delle funzioni dai quozienti)
`Quot.sound` e la regola di calcolo di `Quot.lift` dimostrano l'estensionalità delle funzioni.
:::

::: proof
Supponiamo che `f` e `g` coincidano in ogni punto. Sia `r` la relazione «coincidono in ogni punto» sul tipo delle funzioni, e si formi il quoziente `Quot r`. Si definisce `app : Quot r → (x : α) → β x` ponendo `app q x = Quot.lift (fun h => h x) _ q`. Il sollevamento è lecito, poiché funzioni correlate hanno lo stesso valore in `x`. Per la regola di calcolo, `app (Quot.mk r f) = fun x => f x`, e Lean tratta questo termine e `f` come uguali per calcolo (regola η). Allo stesso modo, `app (Quot.mk r g)` è `g`. Ora `Quot.sound` dà `Quot.mk r f = Quot.mk r g`, poiché `f` e `g` sono correlati, quindi applicando `app` ai due membri si ottiene `f = g`. ∎
:::

La dimostrazione usa `Quot.sound` e nessun altro assioma. Perciò `#print axioms` di un teorema che usa `funext` elenca `Quot.sound`, come per `F4.lift_unique` nella Sezione 8.6. L'@exr:sfq-funext chiede la dimostrazione in Lean.

## Estensionalità delle proposizioni

Il secondo principio riguarda le proposizioni.

::: definition def:sfq-propext (Estensionalità delle proposizioni) {lean="none: the axiom propext of Lean core, checked by #check in Section 3.7"}
**L'estensionalità delle proposizioni** è il principio secondo cui due proposizioni `a b : Prop` con `a ↔ b` sono uguali: `a = b`.
:::

In Lean è l'assioma `propext`, il primo dei tre della Sezione 3.7. Con esso, un'equivalenza può sostituire un enunciato con un altro in qualsiasi contesto:

```lean
theorem F4.and_true' (p : Prop) : (p ∧ True) = p :=
  propext ⟨fun h => h.1, fun h => ⟨h, trivial⟩⟩
```

La tattica `rw` usa `propext` quando riscrive con un'equivalenza. Nell'esempio seguente, `not_lt` è l'enunciato `¬ a < b ↔ b ≤ a`:

```lean
theorem F4.rw_iff (a b : ℕ) (h : b ≤ a) : ¬ a < b := by
  rw [not_lt]
  exact h

#print axioms F4.rw_iff
```

```text
'F4.rw_iff' depends on axioms: [propext]
```

La dimostrazione di `Set.ext` nella Sezione 8.1 usava entrambi i principi. Due insiemi con gli stessi elementi hanno predicati che coincidono in ogni `x` a meno di `↔`. `propext` trasforma ogni `↔` in `=`, e `funext` trasforma le uguaglianze in ogni punto in un'uguaglianza di predicati. Poiché `Set` è una struttura con un solo campo, i due insiemi sono uguali. Gli assiomi che `#print axioms Set.ext` ha elencato sono proprio questi due.

## Perché i principi non sono gratuiti

Nella teoria dei tipi del Capitolo 2 senza assiomi, l'estensionalità delle funzioni non è dimostrabile. Lo stesso vale nella teoria dei tipi intensionale di Martin-Löf [@martinlof1984]. Esistono modelli di quella teoria in cui due funzioni con gli stessi valori non sono uguali. Perciò ogni assistente di dimostrazione deve scegliere. Lean aggiunge i tipi quoziente con `Quot.sound` al kernel, e l'estensionalità delle funzioni ne consegue. Altri sistemi aggiungono l'estensionalità delle funzioni come assioma, oppure adottano una teoria in cui è un teorema per altre ragioni.

Il prezzo è una perdita di calcolo. Una dimostrazione di un'uguaglianza che usa `Quot.sound` o `propext` non si riduce a `rfl`, quindi in casi rari `decide` e `#reduce` si fermano su una dimostrazione di questo tipo. Per la matematica questo prezzo è esiguo, e Mathlib usa entrambi i principi ovunque. Per esempio, `Equiv.ext` dimostra che due equivalenze sono uguali dai loro valori, per `funext` sulle applicazioni e irrilevanza delle dimostrazioni per le dimostrazioni.

::: check chk:sfq-extensionality
1. Perché `rfl` dimostra `(fun x : ℕ => x + 0) = (fun x => x)` ma non `(fun x : ℕ => 0 + x) = (fun x => x)`?
2. Quale assioma elenca `#print axioms` per un teorema la cui dimostrazione usa `funext` e nessun altro assioma?
3. Come fa la dimostrazione di `Set.ext` a usare `propext`?
:::
