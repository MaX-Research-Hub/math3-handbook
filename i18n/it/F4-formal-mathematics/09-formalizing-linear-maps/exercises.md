---
title: Esercizi
source: content/F4-formal-mathematics/09-formalizing-linear-maps/exercises.md
source_hash: "369f5027"
translator: agent
reviewed_by: ""
---

Tutti gli esercizi usano Lean con Mathlib, al pin di questo libro. Dove un esercizio usa `LinMap`, copia la sua definizione dalla Sezione 9.2 nel tuo file.

::: exercise exr:fla-state-five {level=1 lean=true}
Scrivi cinque enunciati formali come definizioni di tipo `Prop`, senza dimostrazioni, e verifica ciascuno con `#check`. (a) La @prop:fibers: se $T\mathbf{v}_0 = \mathbf{w}$, allora $T\mathbf{v} = \mathbf{w}$ esattamente quando $\mathbf{v} - \mathbf{v}_0$ appartiene al nucleo. (b) La prima metà del @cor:dimension-bounds. (c) La @prop:map-from-basis, per una base indicizzata da `Fin n`. (d) La @prop:inverse-linear. (e) La @prop:similar-trace, solo per la traccia. Usa `def Nome : Prop := ...` con le variabili `K`, `V` e `W` esplicite.
:::

::: exercise exr:fla-read-statement {level=1 lean=true}
Quale enunciato di A1 cerca di formalizzare il testo Lean qui sotto? È falso. Quale ipotesi manca? Dai un'applicazione che mostra che è falso senza quell'ipotesi.

```text
theorem claim (T : V →ₗ[K] V) (h : Function.Injective T) : Function.Surjective T
```
:::

::: exercise exr:fla-eval-matrix {level=1 lean=true}
Indovina che cosa stampa ogni riga. Poi eseguila con `open Matrix` sopra, e confronta.

```text
#eval !![1, 2; 3, 4] *ᵥ ![2, -1]
#eval (!![1, 2; 3, 4] * !![0, 1; 1, 0] : Matrix (Fin 2) (Fin 2) ℚ)
#eval (Matrix.mulVecLin !![1, 2; 3, 4] : (Fin 2 → ℚ) →ₗ[ℚ] (Fin 2 → ℚ)) ![2, 5]
```
:::

::: exercise exr:fla-ker-member {level=1 lean=true}
Sia `M : (Fin 3 → ℚ) →ₗ[ℚ] (Fin 2 → ℚ)` la matrice `Matrix.mulVecLin !![1, -1, 1; 0, 1, 1]`. Dimostra che `![2, 1, -1] ∈ LinearMap.ker M` e che `![1, 0] ∈ LinearMap.range M`, come nella Sezione 9.3.
:::

::: exercise exr:fla-linear-map-rules {level=2 lean=true}
Dimostra la regola per le combinazioni lineari della @prop:linear-map-rules per `LinMap`. Prima dimostra `T (∑ i ∈ s, f i) = ∑ i ∈ s, T (f i)` per un finset `s`, per induzione su `s` con `Finset.induction_on`, usando solo `map_add` e `map_zero`. Poi dimostra `T (∑ i, c i • v i) = ∑ i, c i • T (v i)` per `c : Fin n → K` e `v : Fin n → V`.
:::

::: exercise exr:fla-projection-kernel {level=2 lean=true}
Definisci la proiezione `proj : LinMap K (K × K) (K × K)` con `proj (x, y) = (x, 0)`. Dimostra che il suo nucleo, nel senso di `{v | proj v = 0}`, è `{p | p.1 = 0}`, e che la sua immagine è `{p | p.2 = 0}`.
:::

::: exercise exr:fla-rotation {level=2 lean=true}
Definisci `ofMatrix A : LinMap K (Fin n → K) (Fin m → K)` per una matrice `A`, con i valori `A *ᵥ x`. Poi definisci la rotazione `rot θ` del piano mediante la matrice con righe $(\cos\theta, -\sin\theta)$ e $(\sin\theta, \cos\theta)$. Dimostra che `rot θ` manda `![1, 0]` in `![Real.cos θ, Real.sin θ]`, e che `rot θ (rot φ x) = rot (θ + φ) x`.
:::

::: exercise exr:fla-zero-map {level=2 lean=true}
Definisci l'applicazione nulla come `LinMap K V W`. Dimostra che il suo nucleo è `Set.univ` e la sua immagine è `{0}`. Quale esempio di A1 enuncia questi due fatti? Che cosa danno nel teorema rango-nullità?
:::

::: exercise exr:fla-equiv-id {level=2 lean=true}
Dimostra che `toLinearMap` della Sezione 9.2 manda `LinMap.id` in `LinearMap.id`, e che `ofLinearMap` manda `S ∘ₗ T` in `(ofLinearMap S).comp (ofLinearMap T)`. Spiega perché `rfl` dimostra entrambi.
:::

::: exercise exr:fla-dimension-bounds {level=3 lean=true}
Dimostra entrambe le metà della @cor:dimension-bounds dal teorema rango-nullità della Sezione 9.6, senza i lemmi di Mathlib sulle applicazioni iniettive e suriettive: se `T` è iniettiva, allora `finrank K V ≤ finrank K W`; se `T` è suriettiva, allora `finrank K W ≤ finrank K V`.
:::

::: exercise exr:fla-map-from-basis {level=3 lean=true}
Dimostra la @prop:map-from-basis: per una base `b : Module.Basis (Fin n) K V` e vettori `w : Fin n → W`, esiste esattamente un `T : V →ₗ[K] W` tale che `T (b i) = w i` per ogni `i`. Usa `Module.Basis.constr`, `Module.Basis.constr_basis` e `Module.Basis.ext`.
:::

::: exercise exr:fla-matrix-rank-nullity {level=3 lean=true}
Per una matrice `A : Matrix (Fin m) (Fin n) K`, dimostra che `A.rank + finrank K (LinearMap.ker A.mulVecLin) = n`. Cerca prima la definizione di `Matrix.rank` con `#print`. Quale teorema di A1, Capitolo 2 è questo?
:::

::: exercise exr:fla-nonzero-kernel {level=3 lean=true}
Dimostra: se `finrank K W < finrank K V`, allora ogni `T : V →ₗ[K] W` manda qualche vettore `v ≠ 0` in `0`. Usa il teorema rango-nullità e `Submodule.exists_mem_ne_zero_of_ne_bot`. Che cosa dice questo su un sistema omogeneo con più incognite che equazioni?
:::

::: exercise exr:fla-inverse-linear {level=3 lean=true}
Dimostra la @prop:inverse-linear per `LinMap`: per `T : LinMap K V W` e `h : Function.Bijective T`, costruisci `inverse T h : LinMap K W V` con `toFun := Function.surjInv h.2`. Dimostra entrambe le leggi applicando l'iniettività `h.1`.
:::

::: exercise exr:fla-change-of-basis {level=4 source=axler2024 lean=true}
Formalizza il @thm:change-of-basis. Per due basi `b` e `b'` di `V`, indicizzate da `Fin n`, e un operatore `T : V →ₗ[K] V`, sia `A` la matrice di `T` rispetto a `b` e sia `P = b.toMatrix b'`. Dimostra che la matrice di `T` rispetto a `b'` è `P⁻¹ A P`. Usa `LinearMap.toMatrix` per le matrici di `T`. Trova i lemmi necessari con le ricerche del Capitolo 6.
:::

::: exercise exr:fla-section-six {level=4 source=mathlib2020 lean=true}
Formalizza integralmente A1, Sezione 6.6: la @def:isomorphism, la @prop:inverse-linear, il @thm:isomorphic-iff-dimension e la parte del @thm:invertible-matrix che A1 dimostra con il @cor:injective-iff-surjective. Poi trova la forma di ciascun enunciato in Mathlib e confrontala con la tua: il nome, le ipotesi e la generalità.
:::
