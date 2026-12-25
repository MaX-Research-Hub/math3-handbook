---
title: Esercizi
source: content/F4-formal-mathematics/04-structures-and-classes/exercises.md
source_hash: "ecc00246"
translator: agent
reviewed_by: ""
---

::: exercise exr:cls-point-frac {level=1 lean=true}
(a) Definisci una struttura `F4.Interval` per gli intervalli chiusi di $\mathbb{R}$: due campi reali `lo` e `hi`, e una dimostrazione che `lo ≤ hi`. Costruisci l'intervallo $[0, 1]$. Definisci la lunghezza `hi - lo` di un intervallo e dimostra che non è mai negativa.

(b) Definisci una struttura `F4.PFrac` per le frazioni positive: due numeri naturali `num` e `den`, con dimostrazioni che entrambi sono positivi. Scrivi la frazione $3/4$ nei tre modi della Sezione 4.1.
:::

::: exercise exr:cls-add-zero {level=1 lean=true}
Definisci una struttura `F4.IVec` di vettori del piano con coordinate intere `x` e `y`, con `deriving Repr`. Dagli istanze di `Add` e `Zero`, e calcola la somma di $(1, 2)$ e $(3, 4)$ con `#eval`. Poi dimostra `v + 0 = v` e `v + w = w + v` per tutti i vettori.
:::

::: exercise exr:cls-synth-five {level=1 lean=true}
Esegui `#synth` su `Mul ℤ`, `LinearOrder ℝ`, `CommRing ℤ`, `Fintype Bool` e `DecidableEq String`. Per ogni istanza, di' cosa dà e indica una tattica o un comando di questo libro che la richiede.
:::

::: exercise exr:cls-read-print {level=1}
Ecco la risposta di `#print Monoid`.

```text
class Monoid.{u_2} (M : Type u_2) : Type u_2
number of parameters: 1
parents:
  Monoid.toOne : One M
  Monoid.toMul : Mul M
  Monoid.toSemigroup : Semigroup M
  Monoid.toMulOneClass : MulOneClass M
  Monoid.toNPow : NPow M
fields:
  One.one : M
  Mul.mul : M → M → M
  Semigroup.mul_assoc : ∀ (a b c : M), a * b * c = a * (b * c)
  MulOneClass.one_mul : ∀ (a : M), 1 * a = a
  MulOneClass.mul_one : ∀ (a : M), a * 1 = a
  NPow.npow : ℕ → M → M :=
    npowRecAuto
  Monoid.npow_zero : ∀ (x : M), x ^ 0 = 1 := by
    intros; rfl
  Monoid.npow_succ : ∀ (n : ℕ) (x : M), x ^ (n + 1) = x ^ n * x := by
    intros; rfl
constructor:
  Monoid.mk.{u_2} {M : Type u_2} [toOne : One M] [toMul : Mul M] (mul_assoc : ∀ (a b c : M), a * b * c = a * (b * c))
    (one_mul : ∀ (a : M), 1 * a = a) (mul_one : ∀ (a : M), a * 1 = a) [toNPow : NPow M]
    (npow_zero : ∀ (x : M), x ^ 0 = 1 := by intros; rfl)
    (npow_succ : ∀ (n : ℕ) (x : M), x ^ (n + 1) = x ^ n * x := by intros; rfl) : Monoid M
field notation resolution order:
  Monoid, One, Mul, Semigroup, MulOneClass, NPow, MulOne
```

(a) Quali campi sono dati e quali sono dimostrazioni? (b) Quali campi hanno un valore predefinito, e qual è? (c) Quali argomenti devi dare a `Monoid.mk` quando costruisci un'istanza a partire da un `One M` e un `Mul M`? (d) Perché la potenza $x^n$ è un campo, quando può essere definita a partire dalla moltiplicazione?
:::

::: exercise exr:cls-subtype {level=1 lean=true}
Definisci una funzione `F4.double : ℕ → {k : ℕ // Even k}` che manda $n$ in $2n$, e calcola il valore di `F4.double 21`. Poi spiega perché `def F4.bad : {k : ℕ // Even k} := ⟨3, by decide⟩` viene rifiutato.
:::

::: exercise exr:cls-complex {level=2 lean=true}
Definisci una struttura `F4.Complex'` con due campi reali `re` e `im`, e l'attributo `@[ext]`. Dalle istanze di `Zero`, `One`, `Add`, `Neg` e `Mul`, con la moltiplicazione $(a + bi)(c + di) = (ac - bd) + (ad + bc)i$. Definisci `i` e dimostra `i * i = -1`.
:::

::: exercise exr:cls-zmod5 {level=2 lean=true}
Definisci `F4.Z5` come una struttura con un campo `val : Fin 5`, con `deriving DecidableEq, Fintype`. Fai in modo che l'addizione di `Fin 5` sia la moltiplicazione di `Z5`, con l'uno `⟨0⟩` e l'inverso `⟨-a.val⟩`. Dai un'istanza di `Group Z5` con `Group.ofLeftAxioms` e dimostra i tre assiomi con `decide`. Perché `decide` funziona qui?
:::

::: exercise exr:cls-push-cast {level=2 lean=true}
Dimostra per ogni `n : ℕ`, con `push_cast`:

```lean
example (n : ℕ) : (n : ℝ) * 2 = ((2 * n : ℕ) : ℝ) := sorry
example (n : ℕ) : (((n + 1) ^ 2 : ℕ) : ℝ) = (n : ℝ) ^ 2 + 2 * n + 1 := sorry
```

Poi di' perché lo stesso metodo non funziona per `((n - 1 : ℕ) : ℝ) = n - 1`.
:::

::: exercise exr:cls-decidable-pred {level=2 lean=true}
Definisci `F4.IsSmall (n : ℕ) : Prop := n < 10`. Il termine `(List.range 15).filter F4.IsSmall` viene rifiutato all'inizio. Dai un'istanza di `DecidablePred F4.IsSmall` con `inferInstanceAs`, in modo che il filtro funzioni, e dimostra `F4.IsSmall 7` con `decide`.
:::

::: exercise exr:cls-coefun {level=2 lean=true}
Definisci una struttura `F4.Affine` con due campi reali `a` e `b`, per l'applicazione $x \mapsto ax + b$. Dai un'istanza di `CoeFun`, in modo che `f 3` abbia senso per `f : F4.Affine`, e dimostra che l'applicazione con $a = 2$ e $b = 1$ manda $3$ in $7$. Mostra la coercione con `pp.coercions false`.
:::

::: exercise exr:cls-search-fails {level=2 compute=true}
La ricerca in `examples/F4/instances` mantiene una tabella di obiettivi risolti, ma non di obiettivi falliti, quindi prova `Ring ℕ` due volte nella ricerca di `AddCommMonoid ℕ`. Aggiungi una tabella di obiettivi falliti. Quante regole prova ora la ricerca di `AddCommMonoid ℕ`? La tabella di fallimenti può dare una risposta sbagliata quando la tabella di regole ha un ciclo?
:::

::: exercise exr:cls-monoid-class {level=3 lean=true}
Definisci una classe `F4.MonoidC` con un'operazione `op`, un'unità `e`, e i tre assiomi di un monoide. Dai un'istanza per `List β`, con `List.append` e la lista vuota. Poi dimostra una volta sola, per ogni tipo con un'istanza, che l'unità è unica: se `op f a = a` per ogni `a`, allora `f = e`. Applica il lemma alle liste di numeri naturali.
:::

::: exercise exr:cls-module-q2 {level=3 lean=true}
Costruisci un valore di `Module ℚ (Fin 2 → ℚ)` a partire dai campi della classe, con la moltiplicazione scalare `fun i => c * v i`. Poi confrontalo con l'istanza di Mathlib: i due valori sono uguali per `rfl`? Che cosa ti dice questo sull'istanza di Mathlib?
:::

::: exercise exr:cls-diamond {level=3 lean=true}
Il tipo `ℤ` ottiene un'istanza di `Module ℤ ℤ` in due modi: dal suo gruppo additivo, tramite `AddCommGroup.toIntModule`, e dal suo anello, tramite `Semiring.toModule`. Dimostra che i due coincidono per `rfl`. Poi trova un motivo per cui devono coincidere per ogni gruppo additivo, senza calcolo.
:::

::: exercise exr:cls-bundled {level=3 lean=true}
Dimostra che la somma di due applicazioni lineari di `ℝ` è lineare, due volte. Nella forma non incapsulata, `f g : ℝ → ℝ` con `IsLinearMap ℝ f` e `IsLinearMap ℝ g`, dimostra `IsLinearMap ℝ (fun x => f x + g x)`. Nella forma incapsulata, `f g : ℝ →ₗ[ℝ] ℝ`, scrivi la somma e dimostra `(f + g) x = f x + g x`. Quale forma richiede più lavoro, e dove va a finire il lavoro?
:::

::: exercise exr:cls-forgetful {level=4 lean=true source=affeldt2020}
La classe `AddMonoid` ha un campo `nsmul : ℕ → M → M` per il multiplo $n \cdot x$, con un valore predefinito che somma $x$ a sé stesso $n$ volte. Spiega perché Mathlib mette questa funzione nella classe, con il rombo di `Module ℕ ℤ` come esempio. Usa il lemma `nsmul_eq_mul`, e il fatto che `Module ℕ ℤ` ha un solo valore. L'articolo di Affeldt e altri chiama questo schema ereditarietà dimenticante.
:::

::: exercise exr:cls-outparam {level=4 lean=true source=avigad2024tpil}
Definisci una classe `F4.Container (C : Type) (E : outParam Type)` con un campo `elems : C → List E`, dai un'istanza per `String` con gli elementi `Char`, e calcola `F4.Container.elems "abc"`. Poi rimuovi `outParam` e ricalcola. Spiega la differenza con il terzo argomento di `HAdd`, che è anch'esso un `outParam`.
:::
