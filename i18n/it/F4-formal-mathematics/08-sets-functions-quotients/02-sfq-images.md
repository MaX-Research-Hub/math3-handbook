---
title: Immagini e controimmagini
source: content/F4-formal-mathematics/08-sets-functions-quotients/02-sfq-images.md
source_hash: "379fedf7"
translator: agent
reviewed_by: ""
---

La Sezione 5.2 di F1 ha definito l'immagine $f(S)$ e la controimmagine $f^{-1}(T)$ di insiemi tramite una funzione, e ne ha dimostrato le proprietà. Questa sezione dà le forme in Lean, dimostra di nuovo le proprietà e mostra l'unico schema di dimostrazione che serve per quasi tutte.

## Le due definizioni

Per `f : α → β`, `s : Set α` e `t : Set β`, Mathlib scrive `f '' s` per l'immagine e `f ⁻¹' t` per la controimmagine. I simboli `''` e `⁻¹'` le distinguono dal valore `f x` e da una funzione inversa. Ecco le definizioni al pin:

```lean
#print Set.image
#print Set.preimage
```

```text
def Set.image.{u, v} : {α : Type u} → {β : Type v} → (α → β) → Set α → Set β :=
fun {α} {β} f s => {x | ∃ a ∈ s, f a = x}
@[implicit_reducible] def Set.preimage.{u, v} : {α : Type u} → {β : Type v} → (α → β) → Set β → Set α :=
fun {α} {β} f s => {x | f x ∈ s}
```

Sono la @def:fun-image e la @def:preimage. L'immagine di `s` è l'insieme degli `x` per cui esiste un `a ∈ s` tale che `f a = x`. La controimmagine di `t` è l'insieme degli `x` per cui `f x ∈ t`. La @fig:sfq-image-preimage mostra entrambe per un'applicazione tra due piccoli insiemi.

::: figure fig:sfq-image-preimage {fig=f4-sfq-image-preimage width=1.0}
L'immagine e la controimmagine rispetto alla stessa funzione `f`. A sinistra: l'insieme `s = {1, 3}` e la sua immagine `f '' s = {a, b}`. A destra: l'insieme `t = {a, d}` e la sua controimmagine `f ⁻¹' t = {1, 2}`. Nessun elemento viene mandato in `d`, quindi l'immagine della controimmagine è `{a}`, più piccolo di `t`.
:::

L'immagine di `f` è `Set.range f`, l'insieme di tutti i suoi valori. È l'immagine dell'intero tipo: `Set.image_univ` dice `f '' Set.univ = Set.range f`.

## Un unico schema di dimostrazione

Per dimostrare `y ∈ f '' s`, dai un elemento di `s` e l'equazione. Per usare `hy : y ∈ f '' s`, lo scomponi in un `x`, una dimostrazione `hx : x ∈ s` e una dimostrazione di `f x = y`. Il pattern `rfl` in `rintro` fa di più: sostituisce `y` con `f x` ovunque. Ecco la prima inclusione della @prop:fun-image-preimage:

```lean
example (α β : Type) (f : α → β) (t : Set β) : f '' (f ⁻¹' t) ⊆ t := by
  rintro y ⟨x, hx, rfl⟩
  exact hx
```

Dopo `rintro`, l'obiettivo è `f x ∈ t`, e `hx : x ∈ f ⁻¹' t` è lo stesso enunciato per definizione di controimmagine. La seconda inclusione costruisce un'appartenenza a un'immagine:

```lean
example (α β : Type) (f : α → β) (s : Set α) : s ⊆ f ⁻¹' (f '' s) := by
  intro x hx
  exact ⟨x, hx, rfl⟩
```

L'obiettivo `x ∈ f ⁻¹' (f '' s)` significa `f x ∈ f '' s`, e la terna `⟨x, hx, rfl⟩` dà l'elemento `x`, la dimostrazione che appartiene a `s` e la dimostrazione di `f x = f x`.

## Le proprietà

::: theorem thm:sfq-image-preimage (Proprietà delle immagini e delle controimmagini)
Sia `f : α → β`, siano `s s₁ s₂ : Set α` e siano `t t₁ t₂ : Set β`. Allora:

1. `f '' (f ⁻¹' t) ⊆ t` e `s ⊆ f ⁻¹' (f '' s)`;
2. `f ⁻¹' (t₁ ∪ t₂) = f ⁻¹' t₁ ∪ f ⁻¹' t₂` e `f ⁻¹' (t₁ ∩ t₂) = f ⁻¹' t₁ ∩ f ⁻¹' t₂`;
3. `f ⁻¹' tᶜ = (f ⁻¹' t)ᶜ`;
4. `f '' (s₁ ∪ s₂) = f '' s₁ ∪ f '' s₂`;
5. `f '' (s₁ ∩ s₂) ⊆ f '' s₁ ∩ f '' s₂`.
:::

::: proof
La Parte 1 è dimostrata sopra. Le Parti 2 e 3 valgono per definizione, come spiega F1: l'appartenenza a una controimmagine è l'appartenenza di `f x`, quindi ogni `∨`, `∧` e `¬` passa attraverso. Lean accetta `rfl` come dimostrazione:

```lean
example (α β : Type) (f : α → β) (t₁ t₂ : Set β) :
    f ⁻¹' (t₁ ∩ t₂) = f ⁻¹' t₁ ∩ f ⁻¹' t₂ := rfl
example (α β : Type) (f : α → β) (t₁ t₂ : Set β) :
    f ⁻¹' (t₁ ∪ t₂) = f ⁻¹' t₁ ∪ f ⁻¹' t₂ := rfl
```

La Parte 4 richiede lo schema di dimostrazione in entrambe le direzioni:

```lean
example (α β : Type) (f : α → β) (s₁ s₂ : Set α) :
    f '' (s₁ ∪ s₂) = f '' s₁ ∪ f '' s₂ := by
  ext y
  constructor
  · rintro ⟨x, hx | hx, rfl⟩
    · exact Or.inl ⟨x, hx, rfl⟩
    · exact Or.inr ⟨x, hx, rfl⟩
  · rintro (⟨x, hx, rfl⟩ | ⟨x, hx, rfl⟩)
    · exact ⟨x, Or.inl hx, rfl⟩
    · exact ⟨x, Or.inr hx, rfl⟩
```

La Parte 5 è l'@exr:sfq-image-laws. ∎
:::

In Mathlib le parti sono `Set.image_preimage_subset`, `Set.subset_preimage_image`, `Set.preimage_union`, `Set.preimage_inter`, `Set.preimage_compl`, `Set.image_union` e `Set.image_inter_subset`. I nomi seguono le convenzioni della Sezione 5.5: il nome si legge dal membro sinistro dell'enunciato, e `subset` indica un'inclusione.

La Parte 5 è un'inclusione e non un'uguaglianza. La funzione costante lo mostra: gli insiemi `{0}` e `{1}` hanno intersezione vuota, ma ciascuno ha immagine `{0}`.

```lean
example : ∃ (s₁ s₂ : Set ℕ),
    (fun _ : ℕ => 0) '' (s₁ ∩ s₂) ≠ (fun _ : ℕ => 0) '' s₁ ∩ (fun _ : ℕ => 0) '' s₂ := by
  refine ⟨{0}, {1}, ?_⟩
  intro h
  have : (0 : ℕ) ∈ (fun _ : ℕ => 0) '' ({0} ∩ {1}) := by
    rw [h]
    exact ⟨⟨0, rfl, rfl⟩, ⟨1, rfl, rfl⟩⟩
  obtain ⟨x, ⟨h0, h1⟩, -⟩ := this
  simp at h0 h1
  omega
```

La dimostrazione suppone l'uguaglianza `h`, mostra che allora `0` appartiene al membro sinistro e ne scompone l'appartenenza. Si ottiene un `x` con `x = 0` e `x = 1`, e `omega` trova la contraddizione.

## Immagini di insiemi concreti

Per un'applicazione concreta e un insieme concreto, l'immagine è un calcolo. L'immagine dell'intervallo $[0, 1]$ tramite $x \mapsto 2x$ è $[0, 2]$:

```lean
example : (fun x : ℝ => 2 * x) '' Set.Icc 0 1 = Set.Icc 0 2 := by
  ext y
  simp only [Set.mem_image, Set.mem_Icc]
  constructor
  · rintro ⟨x, ⟨h0, h1⟩, rfl⟩
    constructor <;> linarith
  · rintro ⟨h0, h1⟩
    exact ⟨y / 2, ⟨by linarith, by linarith⟩, by ring⟩
```

La prima direzione verifica che i valori appartengano a $[0, 2]$. La seconda direzione è il vero lavoro: per ogni `y` indica l'elemento `y / 2`, che viene mandato in `y`. Questo è lo stesso lavoro di una dimostrazione di suriettività su $[0, 2]$, e l'@exr:sfq-interval-images ne chiede altri.

::: check chk:sfq-images
1. Che cosa fa `rintro y ⟨x, hx, rfl⟩` con un obiettivo `f '' s ⊆ t`?
2. Perché `f ⁻¹' (t₁ ∩ t₂) = f ⁻¹' t₁ ∩ f ⁻¹' t₂` è dimostrato con `rfl`, mentre `f '' (s₁ ∪ s₂) = f '' s₁ ∪ f '' s₂` no?
3. Da' un'applicazione e due insiemi per cui `f '' (s₁ ∩ s₂)` è più piccolo di `f '' s₁ ∩ f '' s₂`.
:::
