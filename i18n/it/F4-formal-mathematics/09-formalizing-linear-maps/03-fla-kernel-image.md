---
title: Nucleo e immagine
source: content/F4-formal-mathematics/09-formalizing-linear-maps/03-fla-kernel-image.md
source_hash: "eddb55a7"
translator: agent
reviewed_by: ""
---

A1 definisce il nucleo di $T$ come l'insieme dei vettori che $T$ manda in $\mathbf{0}$, e l'immagine come l'insieme dei valori di $T$ (la @def:kernel e la @def:image). Poi dimostra che entrambi sono sottospazi e che $T$ è iniettiva esattamente quando il suo nucleo è $\{\mathbf{0}\}$. Questa sezione fa lo stesso in Lean e confronta il risultato con `LinearMap.ker` e `LinearMap.range` di Mathlib.

## Nucleo e immagine come insiemi

Seguiamo A1 e definiamo il nucleo e l'immagine come insiemi prima di tutto. Il Capitolo 8 ha mostrato che un insieme è un predicato, e la notazione `{v | ...}` lo costruisce.

::: definition def:fla-kernel (Nucleo, formale) {lean="none: the definition kernel of this chapter, below"}
Per `T : V →ₗ[K] W`, l'insieme `kernel T : Set V` è `{v | T v = 0}`. Formalizza la @def:kernel.
:::

::: definition def:fla-image (Immagine, formale) {lean="none: the definition image of this chapter, below"}
Per `T : V →ₗ[K] W`, l'insieme `image T : Set W` è `{w | ∃ v, T v = w}`. Formalizza la @def:image.
:::

```lean
variable {K V W : Type*} [Field K] [AddCommGroup V] [Module K V]
  [AddCommGroup W] [Module K W]

namespace F4

def kernel (T : V →ₗ[K] W) : Set V := {v | T v = 0}

def image (T : V →ₗ[K] W) : Set W := {w | ∃ v, T v = w}
```

## Entrambi sono sottospazi

A1 mostra che un insieme è un sottospazio con il criterio per i sottospazi, il @thm:subspace-test: contiene $\mathbf{0}$, ed è chiuso rispetto a somme e multipli scalari. Scriviamo le tre condizioni come un unico predicato `IsSubspace K S` ed enunciamo la @prop:kernel-image-subspaces con esso.

::: theorem thm:fla-kernel-image-subspaces (Il nucleo e l'immagine sono sottospazi, formale) {lean="none: the theorem kernel_image_subspaces of this chapter, below"}
Per ogni `T : V →ₗ[K] W`, valgono sia `IsSubspace K (kernel T)` sia `IsSubspace K (image T)`. Formalizza la @prop:kernel-image-subspaces.
:::

```lean
variable (K) in
def IsSubspace {X : Type*} [AddCommGroup X] [Module K X] (S : Set X) : Prop :=
  (0 : X) ∈ S ∧ (∀ u v, u ∈ S → v ∈ S → u + v ∈ S) ∧ ∀ (c : K) v, v ∈ S → c • v ∈ S

theorem kernel_image_subspaces (T : V →ₗ[K] W) :
    IsSubspace K (kernel T) ∧ IsSubspace K (image T) := by
  refine ⟨⟨map_zero T, ?_, ?_⟩, ⟨⟨0, map_zero T⟩, ?_, ?_⟩⟩
  · intro u v hu hv
    have hu' : T u = 0 := hu
    have hv' : T v = 0 := hv
    show T (u + v) = 0
    rw [map_add, hu', hv', add_zero]
  · intro c v hv
    have hv' : T v = 0 := hv
    show T (c • v) = 0
    rw [map_smul, hv', smul_zero]
  · rintro _ _ ⟨u, rfl⟩ ⟨v, rfl⟩
    exact ⟨u + v, map_add T u v⟩
  · rintro c _ ⟨v, rfl⟩
    exact ⟨c • v, map_smul T c v⟩
```

La dimostrazione ha i quattro casi di A1: somme e multipli, nel nucleo e nell'immagine. Per il nucleo, le righe `have hu' : T u = 0 := hu` sviluppano l'appartenenza tramite calcolo, e la tattica `show` fa lo stesso per l'obiettivo. Per l'immagine, il pattern `⟨u, rfl⟩` della Sezione 8.2 scompone un'appartenenza `∃ u, T u = w`, e sostituisce `w` con `T u`.

## Da un insieme a un sottospazio

Il predicato `IsSubspace` è nostro. In Mathlib un sottospazio di `V` è un termine della struttura `Submodule K V`: un insieme `carrier` con le tre dimostrazioni di chiusura. Il nostro teorema dà esattamente queste dimostrazioni, così il nucleo diventa un `Submodule`.

```lean
def kerSub (T : V →ₗ[K] W) : Submodule K V where
  carrier := kernel T
  zero_mem' := (kernel_image_subspaces T).1.1
  add_mem' := (kernel_image_subspaces T).1.2.1 _ _
  smul_mem' := (kernel_image_subspaces T).1.2.2

def rangeSub (T : V →ₗ[K] W) : Submodule K W where
  carrier := image T
  zero_mem' := (kernel_image_subspaces T).2.1
  add_mem' := (kernel_image_subspaces T).2.2.1 _ _
  smul_mem' := (kernel_image_subspaces T).2.2.2

example (T : V →ₗ[K] W) : kerSub T = LinearMap.ker T := rfl

example (T : V →ₗ[K] W) : rangeSub T = LinearMap.range T := by
  ext w
  rfl
```

Il primo `example` dice che il nostro nucleo è il nucleo di Mathlib, per calcolo. Due sottospazi sono uguali quando i loro insiemi sostegno sono uguali, ed entrambi si sviluppano in `{v | T v = 0}`. Il secondo richiede prima `ext`, poiché Mathlib costruisce `LinearMap.range T` come immagine dell'intero spazio `⊤` tramite `T`, che è un termine diverso con i medesimi elementi. D'ora in poi il file usa `LinearMap.ker T` e `LinearMap.range T`, che in Mathlib hanno molti lemmi.

## Un esempio

La @fig:fla-kernel-image mostra l'applicazione $T \colon \mathbb{R}^3 \to \mathbb{R}^2$ con $T(x, y, z) = (x + y,\, 2x + 2y)$. Il suo nucleo è il piano $x + y = 0$, e la sua immagine è la retta per $(1, 2)$. Lean può verificare elementi di entrambi. L'applicazione è una matrice per un vettore, come spiega la Sezione 9.4, e `fin_cases` verifica l'uguaglianza dei vettori coordinata per coordinata.

::: figure fig:fla-kernel-image {fig=f4-fla-kernel-image width=1.0}
L'applicazione $T(x, y, z) = (x + y, 2x + 2y)$. A sinistra: in $\mathbb{R}^3$, il piano $x + y = 0$ è `LinearMap.ker T`, e il vettore $(1, -1, 5)$ vi appartiene. A destra: in $\mathbb{R}^2$, la retta per $(1, 2)$ è `LinearMap.range T`. Il punto $(1, 0, 0)$ a sinistra va nel punto $(1, 2)$ a destra. L'intero piano va nell'origine.
:::

```lean
noncomputable def T3 : (Fin 3 → ℝ) →ₗ[ℝ] (Fin 2 → ℝ) :=
  Matrix.mulVecLin !![1, 1, 0; 2, 2, 0]

example : ![1, -1, 5] ∈ LinearMap.ker T3 := by
  rw [LinearMap.mem_ker]
  ext i
  fin_cases i <;> simp [T3]

example : ![1, 2] ∈ LinearMap.range T3 := ⟨![1, 0, 0], by
  ext i
  fin_cases i <;> simp [T3]⟩
```

La definizione è `noncomputable`, poiché i numeri reali di Mathlib non sono calcolabili. Le dimostrazioni non richiedono calcolo: `simp` valuta ogni coordinata tramite riscrittura.

## Applicazioni iniettive

L'ultimo teorema di questa parte è la @prop:kernel-injective. In Lean, `{0}` è l'insieme con l'unico elemento `0`.

::: theorem thm:fla-kernel-injective (Iniettiva esattamente quando il nucleo è nullo, formale) {lean="none: the theorem kernel_injective of this chapter, below"}
Per ogni `T : V →ₗ[K] W`, `Function.Injective T ↔ kernel T = {0}`. Formalizza la @prop:kernel-injective.
:::

```lean
theorem kernel_injective (T : V →ₗ[K] W) :
    Function.Injective T ↔ kernel T = {0} := by
  constructor
  · intro h
    ext v
    constructor
    · intro hv
      have hv' : T v = T 0 := by rw [map_zero]; exact hv
      exact h hv'
    · intro hv
      rw [Set.mem_singleton_iff] at hv
      rw [hv]
      exact map_zero T
  · intro h u v huv
    have hk : u - v ∈ kernel T := by
      show T (u - v) = 0
      rw [map_sub, huv, sub_self]
    rw [h, Set.mem_singleton_iff] at hk
    exact sub_eq_zero.mp hk

end F4
```

La dimostrazione segue A1 riga per riga. Se $T$ è iniettiva e $T\mathbf{v} = \mathbf{0} = T\mathbf{0}$, allora $\mathbf{v} = \mathbf{0}$. Viceversa, se $T\mathbf{u} = T\mathbf{v}$, allora $\mathbf{u} - \mathbf{v}$ appartiene al nucleo, quindi è $\mathbf{0}$. Mathlib ha lo stesso teorema nella forma `LinearMap.ker_eq_bot : LinearMap.ker f = ⊥ ↔ Function.Injective f`. Lì il sottospazio nullo è `⊥`, l'elemento minimo del reticolo dei sottospazi.

::: check chk:fla-kernel-image
1. Perché `rangeSub T = LinearMap.range T` richiede `ext`, mentre `kerSub T = LinearMap.ker T` è `rfl`?
2. Quale vettore di `ℝ³` richiede Lean, nel secondo `example`, per mostrare che `![1, 2]` è nell'immagine? Danne un altro che funzioni.
3. In `kernel_injective`, quale lemma di Mathlib trasforma `T (u - v)` in `T u - T v`? Quale lemma della Sezione 9.2 sostituisce?
:::
