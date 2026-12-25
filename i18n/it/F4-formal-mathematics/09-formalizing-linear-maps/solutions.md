---
title: Soluzioni
source: content/F4-formal-mathematics/09-formalizing-linear-maps/solutions.md
source_hash: "bfdaeeee"
translator: agent
reviewed_by: ""
---

## Risposte alle verifiche

::: answer chk:fla-plan
1. Il verificatore trova una dimostrazione che non dimostra il suo enunciato. Non può trovare una definizione diversa da quella del libro, né un enunciato che dice qualcosa di diverso dal libro, poiché non sa che cosa intende il libro.
2. Due frecce: una dal @cor:injective-iff-surjective al @thm:rank-nullity-maps, e una da quest'ultimo alla @prop:kernel-injective.
3. Il teorema conta la dimensione di `V`, del nucleo e dell'immagine. Il nucleo è un sottospazio di `V`, e l'immagine è l'immagine di `V`, quindi entrambi hanno dimensione finita quando ce l'ha `V`. Lo spazio `W` non gioca alcun ruolo, e può avere dimensione infinita, come nota A1 dopo il teorema.
:::

::: answer chk:fla-maps
1. La funzione `toFun : V → W` non menziona `K`; solo la legge `map_smul` lo fa. Lo stesso gruppo può essere uno spazio vettoriale su più campi. Per esempio, `ℂ` è uno spazio vettoriale su `ℂ` e su `ℝ`. Un'applicazione può essere lineare su `ℝ` ma non su `ℂ`, come la coniugazione complessa.
2. I campi `map_add` e `map_smul` sono dimostrazioni. Due dimostrazioni della stessa proposizione sono uguali per irrilevanza delle dimostrazioni, quindi `congr` chiude queste uguaglianze senza aiuto.
3. `σ` è un omomorfismo di anelli dagli scalari di `V` agli scalari di `W`. In `V →ₗ[K] W` è `RingHom.id K`, e `σ m` si riduce a `m`.
:::

::: answer chk:fla-kernel-image
1. `LinearMap.ker T` ha come insieme sostegno `{v | T v = 0}`, lo stesso insieme di `kernel T`, quindi le due strutture coincidono per calcolo. `LinearMap.range T` è costruito come immagine di `⊤` tramite `T`, il cui insieme sostegno è `{w | ∃ v, v ∈ ⊤ ∧ T v = w}`. Ha i medesimi elementi di `image T`, ma è un termine diverso, quindi la dimostrazione confronta gli elementi.
2. Il vettore `![1, 0, 0]`. Ogni vettore $(x, y, z)$ con $x + y = 1$ funziona, per esempio `![0, 1, 7]`.
3. Il lemma `map_sub` di Mathlib. Sostituisce `LinMap.map_sub` della Sezione 9.2.
:::

::: answer chk:fla-matrices
1. Stampa `![3, 7]`. Il vettore `![1, 1]` è $\mathbf{e}_0 + \mathbf{e}_1$, e il prodotto per un versore è una colonna, quindi il risultato è la somma delle due colonne $(1, 3)$ e $(2, 4)$.
2. Un semplice `rw [hx]` sostituisce ogni `x` nell'obiettivo, anche l'`x` in `matrixOf T *ᵥ x` nel membro destro. Allora il membro destro diventa a sua volta una somma lunga, e l'ultimo `simp` non vede le coordinate di `matrixOf T *ᵥ x`. `conv_lhs` limita la riscrittura al membro sinistro.
3. La parte di unicità di `matrix_of_map`. Riduce l'affermazione ai valori dell'applicazione sui vettori, e `Matrix.mulVec_mulVec` completa il resto.
:::

::: answer chk:fla-dimension
1. È `0`. Lo spazio `ℕ → ℝ` ha dimensione infinita, e `finrank` assegna il valore convenzionale `0` a uno spazio di questo tipo.
2. Ogni retta per $\mathbf{0}$ che non giace nel piano $x + y = 0$, per esempio la retta per $(0, 1, 0)$ o per $(1, 1, 1)$.
3. Ogni campo è un anello a divisione. Mathlib ha un'istanza che dà un `DivisionRing K` da un `Field K`, e la ricerca di istanze la trova quando un lemma richiede un anello a divisione.
:::

::: answer chk:fla-rank-nullity
1. Il passo `hspan : C.map T = LinearMap.range T`.
2. L'ordine `≤` sui sottospazi è l'inclusione, quindi l'obiettivo si sviluppa in `∀ w, w ∈ LinearMap.range T → w ∈ C.map T`. La tattica `rintro` introduce `w` e una dimostrazione di `∃ v, T v = w`, e il pattern `⟨v, rfl⟩` smonta la dimostrazione e sostituisce `w` con `T v`.
3. Conosce le uguaglianze `hdim` e `hCdim`, in cui `finrank K C` è un'incognita numerica in più. L'obiettivo segue dalle due uguaglianze per aritmetica lineare, che `omega` gestisce.
:::

::: answer chk:fla-corollaries
1. Il tipo `V ≃ₗ[K] W` è un dato: i suoi termini sono equivalenze lineari. Un enunciato deve essere una proposizione, e `Nonempty (V ≃ₗ[K] W)` è la proposizione che il tipo ha un termine.
2. `Module.finBasis K W` è indicizzato da `Fin (finrank K W)`, e `Module.Basis.constr` richiede i vettori di `W` indicizzati dallo stesso tipo della base di `V`, cioè `Fin (finrank K V)`. Questi due tipi sono uguali solo per l'ipotesi `hd`, non per calcolo, quindi la dimostrazione chiede a Mathlib una base di `W` con il tipo di indice giusto.
3. La parte della Sezione 9.3, con 67 righe per circa 1300 parole di A1. Costruisce a mano ciò che Mathlib dà: il nucleo e l'immagine come insiemi, la dimostrazione che sono sottospazi, e gli stessi insiemi di nuovo come sottospazi di Mathlib. A1 ha bisogno di poche righe per queste definizioni e la dimostrazione.
:::

## Soluzioni

::: solution exr:fla-state-five
Il codice Lean di tutte le soluzioni forma un unico file. Inizia con le variabili comuni e con la definizione `LinMap` della Sezione 9.2 e la sua coercione.

```lean
open Module Matrix

variable {K V W U : Type*} [Field K] [AddCommGroup V] [Module K V]
  [AddCommGroup W] [Module K W] [AddCommGroup U] [Module K U]

namespace F4.Sol

structure LinMap (K V W : Type*) [Field K] [AddCommGroup V] [Module K V]
    [AddCommGroup W] [Module K W] where
  toFun : V → W
  map_add : ∀ u v, toFun (u + v) = toFun u + toFun v
  map_smul : ∀ (c : K) (v : V), toFun (c • v) = c • toFun v

instance : CoeFun (LinMap K V W) (fun _ => V → W) := ⟨LinMap.toFun⟩
```

Ogni enunciato è una definizione di tipo `Prop`. Lean verifica i tipi e i nomi, e `#check` mostra che si tratta di una proposizione.

```lean
section
variable (K V W)

def FibersStatement : Prop :=
  ∀ (T : V →ₗ[K] W) (v₀ v : V) (w : W), T v₀ = w → (T v = w ↔ v - v₀ ∈ LinearMap.ker T)

def DimensionBoundStatement : Prop :=
  FiniteDimensional K V → FiniteDimensional K W →
    ∀ T : V →ₗ[K] W, Function.Injective T → finrank K V ≤ finrank K W

def MapFromBasisStatement : Prop :=
  ∀ (n : ℕ) (b : Module.Basis (Fin n) K V) (w : Fin n → W),
    ∃! T : V →ₗ[K] W, ∀ i, T (b i) = w i

def InverseLinearStatement : Prop :=
  ∀ T : V →ₗ[K] W, Function.Bijective T →
    ∃ S : W →ₗ[K] V, (∀ w, T (S w) = w) ∧ ∀ v, S (T v) = v

def SimilarTraceStatement : Prop :=
  ∀ (n : ℕ) (A P : Matrix (Fin n) (Fin n) K), IsUnit P → (P⁻¹ * A * P).trace = A.trace

end

#check FibersStatement
```

```text
F4.Sol.FibersStatement.{u_1, u_2, u_3} (K : Type u_1) (V : Type u_2) (W : Type u_3) [Field K] [AddCommGroup V]
  [Module K V] [AddCommGroup W] [Module K W] : Prop
```

Nel punto (b) le ipotesi di dimensione finita appaiono come premesse di un'implicazione, poiché una definizione di tipo `Prop` non può accettare argomenti di istanza dopo `:=`. Un altro modo è inserirle nella riga `variable`.
:::

::: solution exr:fla-read-statement
Tenta di formalizzare la seconda metà del @cor:injective-iff-surjective, il caso di un operatore. Manca l'ipotesi `[FiniteDimensional K V]`. Nello spazio `ℕ → K` di tutte le successioni, lo spostamento a destra `fun f n => if n = 0 then 0 else f (n - 1)` è lineare e iniettivo. Non è suriettivo, poiché ogni valore ha l'elemento `0` in posizione `n = 0`. A1 dà questo esempio dopo il corollario.
:::

::: solution exr:fla-eval-matrix
```lean
#eval !![1, 2; 3, 4] *ᵥ ![2, -1]
#eval (!![1, 2; 3, 4] * !![0, 1; 1, 0] : Matrix (Fin 2) (Fin 2) ℚ)
#eval (Matrix.mulVecLin !![1, 2; 3, 4] : (Fin 2 → ℚ) →ₗ[ℚ] (Fin 2 → ℚ)) ![2, 5]
```

```text
![0, 2]
!![2, 1; 4, 3]
![12, 26]
```

Il primo è $2$ volte la prima colonna meno la seconda colonna. Il prodotto con la matrice che scambia due coordinate scambia le due colonne. L'ultimo è $2 (1, 3) + 5 (2, 4)$.
:::

::: solution exr:fla-ker-member
```lean
example : ![2, 1, -1] ∈ LinearMap.ker (Matrix.mulVecLin !![(1 : ℚ), -1, 1; 0, 1, 1]) := by
  rw [LinearMap.mem_ker]
  ext i
  fin_cases i <;> norm_num

example : ![1, 0] ∈ LinearMap.range (Matrix.mulVecLin !![(1 : ℚ), -1, 1; 0, 1, 1]) :=
  ⟨![1, 0, 0], by
    ext i
    fin_cases i <;> simp⟩
```

Il vettore `![1, 0]` è la prima colonna, quindi `![1, 0, 0]` va in quel vettore.
:::

::: solution exr:fla-linear-map-rules
```lean
theorem LinMap.map_zero (T : LinMap K V W) : T 0 = 0 := by
  have h := T.map_smul 0 0
  rwa [zero_smul, zero_smul] at h

theorem LinMap.map_finsum (T : LinMap K V W) {ι : Type*} (s : Finset ι) (f : ι → V) :
    T (∑ i ∈ s, f i) = ∑ i ∈ s, T (f i) := by
  classical
  induction s using Finset.induction_on with
  | empty => simpa using T.map_zero
  | insert a s ha ih => rw [Finset.sum_insert ha, Finset.sum_insert ha, T.map_add, ih]

theorem LinMap.map_combination (T : LinMap K V W) {n : ℕ} (c : Fin n → K) (v : Fin n → V) :
    T (∑ i, c i • v i) = ∑ i, c i • T (v i) := by
  rw [T.map_finsum]
  simp only [T.map_smul]
```

L'induzione sugli insiemi finiti ha due casi. Per l'insieme finito vuoto entrambi i membri sono `T 0` e `0`. Per `insert a s` con `a ∉ s`, entrambe le somme staccano il termine in `a`, e `map_add` insieme all'ipotesi induttiva completa il resto.
:::

::: solution exr:fla-projection-kernel
```lean
def proj : LinMap K (K × K) (K × K) where
  toFun p := (p.1, 0)
  map_add p q := by simp
  map_smul c p := by simp

example : {p | proj (K := K) p = 0} = {p | p.1 = 0} := by
  ext p
  show (p.1, (0 : K)) = 0 ↔ p.1 = 0
  simp [Prod.ext_iff]

example : {w | ∃ p, proj (K := K) p = w} = {p | p.2 = 0} := by
  ext w
  constructor
  · rintro ⟨p, rfl⟩
    exact rfl
  · intro hw
    have hw' : w.2 = 0 := hw
    exact ⟨w, Prod.ext rfl hw'.symm⟩
```

L'argomento `(K := K)` nomina il campo, che Lean non riesce a trovare da sé dall'insieme.
:::

::: solution exr:fla-rotation
```lean
def ofMatrix {m n : ℕ} (A : Matrix (Fin m) (Fin n) K) : LinMap K (Fin n → K) (Fin m → K) where
  toFun x := A *ᵥ x
  map_add x y := Matrix.mulVec_add A x y
  map_smul c x := Matrix.mulVec_smul A c x

noncomputable def rot (θ : ℝ) : LinMap ℝ (Fin 2 → ℝ) (Fin 2 → ℝ) :=
  ofMatrix !![Real.cos θ, -Real.sin θ; Real.sin θ, Real.cos θ]

example (θ : ℝ) : rot θ ![1, 0] = ![Real.cos θ, Real.sin θ] := by
  ext i
  fin_cases i <;> simp [rot, ofMatrix]

example (θ φ : ℝ) (x : Fin 2 → ℝ) : rot θ (rot φ x) = rot (θ + φ) x := by
  ext i
  fin_cases i <;> simp [rot, ofMatrix, Real.cos_add, Real.sin_add] <;> ring
```

Dopo `simp` con le formule di addizione, ogni coordinata è un'equazione tra polinomi in $\cos\theta$, $\sin\theta$, $\cos\varphi$, $\sin\varphi$ e le coordinate di $\mathbf{x}$, e `ring` la dimostra.
:::

::: solution exr:fla-zero-map
```lean
def zeroMap : LinMap K V W where
  toFun _ := 0
  map_add _ _ := by simp
  map_smul _ _ := by simp

example : {v | (zeroMap : LinMap K V W) v = 0} = Set.univ := by
  ext v
  simp only [Set.mem_univ, iff_true]
  exact rfl

example : {w | ∃ v, (zeroMap : LinMap K V W) v = w} = {0} := by
  ext w
  simp only [Set.mem_singleton_iff]
  constructor
  · rintro ⟨v, rfl⟩
    exact rfl
  · rintro rfl
    exact ⟨0, rfl⟩
```

La parte 4 dell'@ex:kernel-image enuncia entrambi i fatti. L'immagine è il sottospazio nullo, quindi il rango è $0$, e il nucleo è tutto $V$, quindi la nullità è $\dim V$. Il teorema rango-nullità diventa $\dim V = \dim V + 0$.
:::

::: solution exr:fla-equiv-id
```lean
def LinMap.id : LinMap K V V where
  toFun v := v
  map_add _ _ := rfl
  map_smul _ _ := rfl

def LinMap.comp (S : LinMap K W U) (T : LinMap K V W) : LinMap K V U where
  toFun v := S (T v)
  map_add u v := by rw [T.map_add, S.map_add]
  map_smul c v := by rw [T.map_smul, S.map_smul]

def LinMap.toLinearMap (T : LinMap K V W) : V →ₗ[K] W where
  toFun := T
  map_add' := T.map_add
  map_smul' := T.map_smul

def LinMap.ofLinearMap (T : V →ₗ[K] W) : LinMap K V W where
  toFun := T
  map_add := T.map_add
  map_smul := T.map_smul

example : (LinMap.id : LinMap K V V).toLinearMap = LinearMap.id := rfl

example (S : W →ₗ[K] U) (T : V →ₗ[K] W) :
    LinMap.ofLinearMap (S ∘ₗ T) = (LinMap.ofLinearMap S).comp (LinMap.ofLinearMap T) := rfl
```

Entrambi i membri sono strutture costruite dalla stessa funzione, `fun v => v` oppure `fun v => S (T v)`, e da dimostrazioni. Le funzioni coincidono sviluppando le definizioni, e le dimostrazioni coincidono per irrilevanza delle dimostrazioni, che il kernel usa nella verifica dell'uguaglianza definizionale.
:::

::: solution exr:fla-dimension-bounds
```lean
theorem rank_nullity [FiniteDimensional K V] (T : V →ₗ[K] W) :
    finrank K V = finrank K (LinearMap.ker T) + finrank K (LinearMap.range T) := by
  have h1 := Submodule.finrank_quotient_add_finrank (LinearMap.ker T)
  have h2 := LinearEquiv.finrank_eq (LinearMap.quotKerEquivRange T)
  omega

theorem le_of_injective [FiniteDimensional K V] [FiniteDimensional K W] (T : V →ₗ[K] W)
    (h : Function.Injective T) : finrank K V ≤ finrank K W := by
  have h1 := rank_nullity T
  have h2 := Submodule.finrank_le (LinearMap.range T)
  rw [LinearMap.ker_eq_bot.mpr h, finrank_bot] at h1
  omega

theorem le_of_surjective [FiniteDimensional K V] (T : V →ₗ[K] W)
    (h : Function.Surjective T) : finrank K W ≤ finrank K V := by
  have h1 := rank_nullity T
  rw [LinearMap.range_eq_top.mpr h, finrank_top] at h1
  omega
```

Per un'applicazione iniettiva il nucleo è `⊥`, di dimensione $0$, quindi $\dim V = \dim \operatorname{im} T \le \dim W$. Per un'applicazione suriettiva l'immagine è `⊤`, di dimensione $\dim W$, quindi $\dim V = \dim \ker T + \dim W$. La seconda metà non richiede la dimensione finita di `W`: segue dall'uguaglianza.
:::

::: solution exr:fla-map-from-basis
```lean
theorem map_from_basis {n : ℕ} (b : Module.Basis (Fin n) K V) (w : Fin n → W) :
    ∃! T : V →ₗ[K] W, ∀ i, T (b i) = w i := by
  refine ⟨b.constr K w, fun i => b.constr_basis K w i, ?_⟩
  intro S hS
  apply b.ext
  intro i
  rw [hS, b.constr_basis]
```

`b.constr K w` è l'applicazione di A1: manda $\sum c_i \mathbf{b}_i$ in $\sum c_i \mathbf{w}_i$. Per l'unicità, `Module.Basis.ext` afferma che due applicazioni lineari che coincidono su una base sono uguali.
:::

::: solution exr:fla-matrix-rank-nullity
`#print Matrix.rank` mostra che `A.rank` è `finrank R ↥A.mulVecLin.range`, la dimensione dello spazio delle colonne.

```lean
theorem matrix_rank_nullity {m n : ℕ} (A : Matrix (Fin m) (Fin n) K) :
    A.rank + finrank K (LinearMap.ker A.mulVecLin) = n := by
  rw [Matrix.rank, LinearMap.finrank_range_add_finrank_ker, Module.finrank_fin_fun]
```

Questo è il conteggio di A1, Capitolo 2, per un sistema $A\mathbf{x} = \mathbf{0}$ con $n$ incognite. Il rango più il numero di variabili libere è $n$, e le variabili libere danno una base dello spazio nullo.
:::

::: solution exr:fla-nonzero-kernel
```lean
theorem exists_ne_zero_of_lt [FiniteDimensional K V] [FiniteDimensional K W]
    (T : V →ₗ[K] W) (h : finrank K W < finrank K V) : ∃ v, v ≠ 0 ∧ T v = 0 := by
  have h1 := rank_nullity T
  have h2 := Submodule.finrank_le (LinearMap.range T)
  have h3 : LinearMap.ker T ≠ ⊥ := by
    intro hk
    rw [hk, finrank_bot] at h1
    omega
  obtain ⟨v, hv, hne⟩ := Submodule.exists_mem_ne_zero_of_ne_bot h3
  exact ⟨v, hne, hv⟩
```

Per una matrice con $m$ righe e $n > m$ colonne, prendi `T = A.mulVecLin` da `Kⁿ` a `Kᵐ`. Allora il sistema $A\mathbf{x} = \mathbf{0}$ ha una soluzione $\mathbf{x} \neq \mathbf{0}$.
:::

::: solution exr:fla-inverse-linear
```lean
noncomputable def LinMap.inverse (T : LinMap K V W) (h : Function.Bijective T) :
    LinMap K W V where
  toFun := Function.surjInv h.2
  map_add u w := by
    apply h.1
    rw [T.map_add]
    simp only [Function.surjInv_eq h.2]
  map_smul c w := by
    apply h.1
    rw [T.map_smul]
    simp only [Function.surjInv_eq h.2]
```

`Function.surjInv h.2` sceglie per ogni `w` un vettore che `T` manda in `w`, con l'assioma della scelta, quindi la definizione è `noncomputable`. Per dimostrare un'equazione tra vettori di `V`, `apply h.1` richiede la stessa equazione dopo `T`. Lì entrambi i membri diventano `u + w`, per `map_add` e per la proprietà `Function.surjInv_eq` dei vettori scelti. Questa è la dimostrazione di A1.
:::

::: solution exr:fla-change-of-basis
```lean
theorem change_of_basis {n : ℕ} (b b' : Module.Basis (Fin n) K V) (T : V →ₗ[K] V) :
    LinearMap.toMatrix b' b' T =
      (b.toMatrix b')⁻¹ * LinearMap.toMatrix b b T * b.toMatrix b' := by
  have hinv : (b.toMatrix b')⁻¹ = b'.toMatrix b :=
    Matrix.inv_eq_left_inv (b'.toMatrix_mul_toMatrix_flip b)
  rw [hinv, basis_toMatrix_mul_linearMap_toMatrix_mul_basis_toMatrix]
```

La matrice `b.toMatrix b'` ha come colonna `j` le coordinate di `b' j` in `b`, che è la matrice $P$ di A1. La sua inversa è la matrice nell'altro verso, `b'.toMatrix b`, poiché il prodotto delle due è l'identità per `Module.Basis.toMatrix_mul_toMatrix_flip`. Il lemma `basis_toMatrix_mul_linearMap_toMatrix_mul_basis_toMatrix` è il cambio di base per un'applicazione tra due spazi con due basi ciascuno, e il nostro caso è quello in cui tutte e quattro le basi vivono in `V`. La ricerca `rw?` o Loogle con `LinearMap.toMatrix, Module.Basis.toMatrix` lo trova.
:::

::: solution exr:fla-section-six
In A1 un isomorfismo è un'applicazione lineare biiettiva. In Lean lo enunciamo come un predicato, e l'inversa deriva da `LinearEquiv.ofBijective`, che incapsula l'applicazione insieme alla sua inversa.

```lean
def IsIsomorphism (T : V →ₗ[K] W) : Prop := Function.Bijective T

noncomputable def inverseOf (T : V →ₗ[K] W) (h : IsIsomorphism T) : W →ₗ[K] V :=
  (LinearEquiv.ofBijective T h).symm.toLinearMap

example (T : V →ₗ[K] W) (h : IsIsomorphism T) (w : W) : T (inverseOf T h w) = w :=
  (LinearEquiv.ofBijective T h).apply_symm_apply w

theorem isomorphic_iff_finrank [FiniteDimensional K V] [FiniteDimensional K W] :
    Nonempty (V ≃ₗ[K] W) ↔ finrank K V = finrank K W :=
  FiniteDimensional.nonempty_linearEquiv_iff_finrank_eq

theorem invertible_matrix {n : ℕ} (A : Matrix (Fin n) (Fin n) K) :
    (Function.Injective A.mulVecLin ↔ Function.Surjective A.mulVecLin) ∧
      (Function.Injective A.mulVec ↔ IsUnit A) ∧ (IsUnit A ↔ IsUnit A.det) :=
  ⟨LinearMap.injective_iff_surjective_of_finrank_eq_finrank rfl,
    Matrix.mulVec_injective_iff_isUnit, Matrix.isUnit_iff_isUnit_det A⟩

end F4.Sol
```

La Sezione 9.7 dimostra il @thm:isomorphic-iff-dimension a mano. Mathlib lo ha come `FiniteDimensional.nonempty_linearEquiv_iff_finrank_eq`, per moduli liberi di rango finito su anelli con la «strong rank condition», la condizione forte sul rango. La parte del @thm:invertible-matrix sulle applicazioni iniettive e suriettive è `LinearMap.injective_iff_surjective_of_finrank_eq_finrank`, per anelli a divisione, e la dimostrazione `rfl` dà le dimensioni uguali, poiché entrambi i membri sono `finrank K (Fin n → K)`. Mathlib enuncia l'invertibilità di una matrice come `IsUnit A`. Gli altri enunciati del teorema di A1 derivano da `Matrix.mulVec_injective_iff_isUnit` e `Matrix.isUnit_iff_isUnit_det`, e il determinante compare solo in A1, Capitolo 7. Mathlib enuncia la maggior parte di questi fatti per anelli commutativi, non solo per campi, e con un qualsiasi tipo finito di indici al posto di `Fin n`.
:::
