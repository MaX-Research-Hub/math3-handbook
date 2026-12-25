---
title: Matrici e applicazioni
source: content/F4-formal-mathematics/09-formalizing-linear-maps/04-fla-matrices.md
source_hash: "5ee60b4c"
translator: agent
reviewed_by: ""
---

A1 dimostra nel @thm:matrix-of-map che ogni applicazione lineare $T \colon K^n \to K^m$ è la moltiplicazione per un'unica matrice $m \times n$ $A$: la matrice la cui colonna $j$ è $T\mathbf{e}_j$. Questa sezione enuncia e dimostra il teorema in Lean, e poi dimostra che la matrice di una composizione è il prodotto delle matrici.

## Matrici in Mathlib

In Mathlib una matrice è una funzione di due indici.

```lean
#print Matrix
```

```text
def Matrix.{u, u', v} : Type u → Type u' → Type v → Type (max u u' v) :=
fun m n α => m → n → α
```

Così `Matrix (Fin m) (Fin n) K` è il tipo `Fin m → Fin n → K`, e `A i j` è l'elemento nella riga `i` e nella colonna `j`, con indici che partono da 0. Un vettore di `Kⁿ` è una funzione `Fin n → K`. Il prodotto di una matrice per un vettore è `A *ᵥ x`, e il suo elemento `i` è la somma su `j` di `A i j * x j`. La notazione `!![1, 2; 3, 4]` scrive una matrice riga per riga, e `![1, 0]` scrive un vettore.

```lean
open Matrix

#eval !![1, 2; 3, 4] *ᵥ ![1, 0]
#eval !![1, 2; 3, 4] *ᵥ ![0, 1]
```

```text
![1, 3]
![2, 4]
```

I due risultati sono le colonne della matrice. Questa è l'idea di tutta la sezione: una matrice moltiplicata per il versore $\mathbf{e}_j$ dà la colonna $j$. In Lean il versore $\mathbf{e}_j$ è `Pi.single j 1`: la funzione che vale `1` in `j` e `0` altrove.

L'applicazione $\mathbf{x} \mapsto A\mathbf{x}$ è lineare, e Mathlib la incapsula insieme alle sue dimostrazioni come `Matrix.mulVecLin A : (Fin n → K) →ₗ[K] (Fin m → K)`. I suoi valori sono i prodotti, per calcolo:

```lean
example (A : Matrix (Fin 2) (Fin 3) ℚ) (x : Fin 3 → ℚ) : A.mulVecLin x = A *ᵥ x := rfl
```

## La matrice di un'applicazione

Definiamo la matrice di un'applicazione lineare elemento per elemento, come fa A1: l'elemento `(i, j)` è la coordinata `i` di $T\mathbf{e}_j$.

```lean
open Matrix

variable {K : Type*} [Field K] {m n p : ℕ}

namespace F4

def matrixOf (T : (Fin n → K) →ₗ[K] (Fin m → K)) : Matrix (Fin m) (Fin n) K :=
  fun i j => T (Pi.single j 1) i
```

::: theorem thm:fla-matrix-of-map (La matrice di un'applicazione, formale) {lean="none: the theorem matrix_of_map of this chapter, below"}
Per ogni `T : (Fin n → K) →ₗ[K] (Fin m → K)`, `T x = matrixOf T *ᵥ x` per ogni `x`, e ogni matrice `A` con `T x = A *ᵥ x` per ogni `x` è `matrixOf T`. Formalizza il @thm:matrix-of-map.
:::

```lean
theorem matrix_of_map (T : (Fin n → K) →ₗ[K] (Fin m → K)) :
    (∀ x, T x = matrixOf T *ᵥ x) ∧
      ∀ A : Matrix (Fin m) (Fin n) K, (∀ x, T x = A *ᵥ x) → A = matrixOf T := by
  constructor
  · intro x
    have hx : x = ∑ j, x j • Pi.single j 1 := by
      ext i
      simp [Finset.sum_apply, Pi.single_apply]
    conv_lhs => rw [hx]
    rw [map_sum]
    ext i
    simp [Matrix.mulVec, dotProduct, matrixOf, Finset.sum_apply, mul_comm]
  · intro A hA
    ext i j
    simp [matrixOf, hA]
```

La dimostrazione di esistenza è la dimostrazione di A1. Il vettore $\mathbf{x}$ è la combinazione $\sum_j x_j \mathbf{e}_j$ dei versori, che è `hx`. La tattica `conv_lhs => rw [hx]` mette questa forma di `x` solo nel membro sinistro dell'obiettivo, poiché un semplice `rw [hx]` cambierebbe anche la `x` nel membro destro. Poi `map_sum` e `simp` con `map_smul` danno $T\mathbf{x} = \sum_j x_j\, T\mathbf{e}_j$. La coordinata `i` di questa somma è $\sum_j T(\mathbf{e}_j)_i\, x_j$, che è la coordinata `i` di `matrixOf T *ᵥ x`. L'ultimo `simp` lo vede dopo aver sviluppato `mulVec` e `dotProduct`, con `mul_comm` per l'ordine dei fattori.

La dimostrazione di unicità prende l'elemento `(i, j)` di `A`. Poiché `A *ᵥ Pi.single j 1` è la colonna `j` di `A`, l'ipotesi `hA` sul versore dice che questa colonna è $T\mathbf{e}_j$. Mathlib ha questo fatto sulle colonne come lemma per `simp`, e `simp` lo trova. La @fig:fla-matrix-map mostra entrambe le parti.

::: figure fig:fla-matrix-map {fig=f4-fla-matrix-map width=1.0}
La matrice dell'applicazione $T(x, y, z) = (x + 2y,\, y + 3z)$. A sinistra: i versori `Pi.single 0 1`, `Pi.single 1 1` e `Pi.single 2 1` di $\mathbb{Q}^3$. Al centro: la matrice `matrixOf T`, la cui colonna $j$ è $T\mathbf{e}_j$. A destra: un vettore $\mathbf{x}$ viene mandato in $T\mathbf{x}$, che è la combinazione delle colonne con pesi $x_0, x_1, x_2$.
:::

Una verifica con `#eval`: la matrice dell'applicazione di una matrice è di nuovo quella matrice.

```lean
def A0 : Matrix (Fin 2) (Fin 3) ℚ := !![1, 2, 0; 0, 1, 3]

#eval matrixOf A0.mulVecLin
#eval A0 *ᵥ ![1, 1, 1]
```

```text
!![1, 2, 0; 0, 1, 3]
![3, 4]
```

La prima riga calcola $T\mathbf{e}_j$ per ogni $j$ e costruisce la matrice dai risultati. La `#eval` funziona qui perché i numeri sono razionali.

## La matrice di una composizione

A1 dimostra il @thm:composition-matrix per basi di spazi qualsiasi. Qui lo dimostriamo per i versori di $K^n$, e prendiamo la forma generale da Mathlib più avanti. La dimostrazione usa la parte di unicità del @thm:fla-matrix-of-map: per mostrare che una matrice è la matrice di un'applicazione, basta mostrare che essa dà i valori dell'applicazione.

```lean
theorem matrixOf_comp (S : (Fin m → K) →ₗ[K] (Fin p → K))
    (T : (Fin n → K) →ₗ[K] (Fin m → K)) :
    matrixOf (S ∘ₗ T) = matrixOf S * matrixOf T := by
  symm
  apply (matrix_of_map (S ∘ₗ T)).2
  intro x
  rw [LinearMap.comp_apply, (matrix_of_map T).1 x, (matrix_of_map S).1, Matrix.mulVec_mulVec]

end F4
```

Dopo `symm` e `apply`, l'obiettivo è $S(T\mathbf{x}) = (AB)\mathbf{x}$ con $A$ e $B$ le matrici di $S$ e $T$. Le riscritture sostituiscono $T\mathbf{x}$ con $B\mathbf{x}$, poi $S(B\mathbf{x})$ con $A(B\mathbf{x})$, e il lemma `Matrix.mulVec_mulVec` trasforma $A(B\mathbf{x})$ in $(AB)\mathbf{x}$. A1 dimostra lo stesso fatto con il calcolo della colonna $j$ del prodotto. La dimostrazione qui non richiede calcoli sugli elementi, poiché il teorema della parte precedente ha già fatto quel lavoro.

## Le forme di Mathlib

Mathlib ha `matrixOf` col nome `LinearMap.toMatrix'`, e la sua inversa `Matrix.toLin'`. Insieme formano un'equivalenza lineare tra le applicazioni da `Fin n → K` a `Fin m → K` e le matrici. Per basi `b` di `V` e `c` di `W`, l'applicazione `LinearMap.toMatrix b c` dà la matrice di A1, della @def:matrix-of-map, e il lemma `LinearMap.toMatrix_comp` è il @thm:composition-matrix nella sua forma completa. L'@exr:fla-change-of-basis le usa per il cambio di base.

::: check chk:fla-matrices
1. Che cosa stampa `#eval !![1, 2; 3, 4] *ᵥ ![1, 1]`, e perché è la somma delle due colonne?
2. Perché la dimostrazione di `matrix_of_map` usa `conv_lhs => rw [hx]` e non `rw [hx]`?
3. La dimostrazione di `matrixOf_comp` non calcola mai un elemento di un prodotto. Quale teorema fa quel lavoro per lei?
:::
