---
title: Soluzioni
source: content/F4-formal-mathematics/04-structures-and-classes/solutions.md
source_hash: "eb9b5016"
translator: agent
reviewed_by: ""
---

## Risposte alle verifiche

::: answer chk:cls-structures
1. `F4.Point.mk 2 3`, `⟨2, 3⟩` e `{ x := 2, y := 3 }`, ciascuno con il tipo `F4.Point` noto dal contesto.
2. Il termine `⟨1, 2⟩` è `F4.Point.mk 1 2`, e la proiezione `y` di un costruttore si calcola nel campo: `F4.Point.y (F4.Point.mk 1 2)` si riduce a `2`. I due membri sono uguali per calcolo, quindi `rfl` è una dimostrazione.
3. No. Il costruttore richiede un terzo argomento di tipo `0 < 0`, e questa proposizione è falsa, quindi nessuna tattica la dimostra e nessun termine ne ha il tipo.
:::

::: answer chk:cls-subtypes
1. `F4.seven : {n : ℕ // n.Prime}`, che Lean stampa come `{ n // Nat.Prime n }`, e `F4.seven.val : ℕ`.
2. No. Il sottotipo è un tipo, un termine di `Type`. L'insieme `{n : ℕ | n.Prime}` è un termine di `Set ℕ`, che è un predicato su `ℕ`. Un elemento dell'insieme è un numero naturale, e l'appartenenza è una proposizione su di esso. Un elemento del sottotipo è una coppia di un numero naturale e una dimostrazione.
3. Il risultato ha tipo `{k : ℕ // Even k}`, e `m.val + n.val` ha tipo `ℕ`. Lean non ha una coercione da `ℕ` al sottotipo, poiché una coercione non può dare la dimostrazione che il numero è pari. È la funzione che deve dare la dimostrazione.
:::

::: answer chk:cls-classes
1. Chi chiama dà `a`. Lean ottiene `α` dal tipo di `a`, per unificazione, e trova l'argomento `[Double α]` con la ricerca di istanze.
2. L'errore `failed to synthesize instance of type class Double Float`. Lean pone `α` uguale a `Float` da `1.5 : Float`, e poi cerca nella tabella `Double Float`. Solo `ℕ` e `String` hanno istanze, quindi la ricerca fallisce.
3. `ℕ`. Nulla fissa il tipo di `x`, quindi i numerali `3` e `1` prendono l'istanza predefinita, che è `ℕ`, e la moltiplicazione rende `x` un numero naturale. Lean stampa `fun x => x * 3 + 1 : ℕ → ℕ`.
:::

::: answer chk:cls-search
1. `Pi.module` per l'obiettivo, poi per le sue tre necessità: `Ring.toSemiring`, `CommRing.toRing`, `Field.toCommRing` per `Semiring ℝ`; `AddCommGroup.toAddCommMonoid` e `Ring.toAddCommGroup` per `AddCommMonoid ℝ`, con `Ring ℝ` dalla tabella; e `Semiring.toModule` per `Module ℝ ℝ`, con `Semiring ℝ` dalla tabella.
2. La prima regola per `AddCommMonoid ℕ` richiede `AddCommGroup ℕ`, che richiede `Ring ℕ`, e quella ricerca fallisce su `Field ℕ`. La regola successiva richiede `Semiring ℕ`, e la sua prima regola richiede di nuovo `Ring ℕ`. La tabella contiene solo gli obiettivi già risolti, quindi il fallimento di `Ring ℕ` non viene memorizzato.
3. Un lemma enunciato con un'istanza non si applica a un obiettivo enunciato con l'altra. Per applicare il lemma, Lean deve unificare le due istanze, e l'unificazione usa l'uguaglianza definizionale, non una dimostrazione. L'errore mostra due termini che si stampano allo stesso modo e non si unificano.
:::

::: answer chk:cls-hierarchy
1. Un'istanza di `DivInvMonoid G`, che contiene la moltiplicazione, l'uno, l'inverso, la divisione, le potenze e i loro assiomi, e la dimostrazione `inv_mul_cancel` che $a^{-1} a = 1$ per ogni $a$.
2. `Module R M` richiede solo un semianello `R`, quindi una sola classe copre i moduli su anelli, i gruppi additivi come moduli su `ℤ`, e gli spazi vettoriali, dove `R` è un campo. Ogni lemma sui moduli è dimostrato una volta sola e vale in ogni caso. Uno spazio vettoriale è `Module K V` con `Field K`.
3. Per ricerca di istanze attraverso le proiezioni dei genitori. Da `AddCommGroup V` passa ad `AddCommMonoid V`, poi ad `AddCommSemigroup V`, e poi ad `AddCommMagma V`. Ogni passo è un'istanza come `AddCommGroup.toAddCommMonoid`.
:::

::: answer chk:cls-coercions
1. Due conversioni: `Nat.cast` da `ℕ` a `ℤ`, e poi `Int.cast` da `ℤ` a `ℚ`. Lean stampa `↑↑n`.
2. Mathlib ha un'istanza di `CoeFun` per le applicazioni lineari, attraverso la classe `FunLike`. Dove serve una funzione, Lean inserisce `DFunLike.coe f`, che è il campo `toFun` della struttura.
3. Esattamente quando $a \le b$. Se $a \le b$, entrambi i membri sono $b - a$. Se $a > b$, il membro sinistro è la conversione di $0$, che è $0$, e il membro destro è $b - a < 0$.
:::

::: answer chk:cls-decidable
1. Un booleano `decide`, e una dimostrazione `reflects_decide` che il booleano è `true` quando `p` vale e `false` quando `p` non vale.
2. Il quantificatore limitato ha un'istanza che verifica i venti numeri $n < 20$ uno per uno. Un quantificatore su tutto `ℕ` richiederebbe un numero infinito di verifiche, e Lean non ha un'istanza per esso.
3. Il test `x = 0` richiede un'istanza di `Decidable (x = 0)`, e l'unica è `Real.decidableEq`, che deriva dall'assioma della scelta e non ha codice. Lean non può compilare `F4.f`, quindi riporta un errore. Con `noncomputable`, Lean non genera codice: la definizione resta una funzione nella logica, e puoi dimostrare fatti su di essa, ma non puoi usare `#eval`.
:::

## Soluzioni

::: solution exr:cls-point-frac
```lean
namespace F4
structure Interval where
  lo : ℝ
  hi : ℝ
  lo_le : lo ≤ hi
def I01 : Interval := ⟨0, 1, by norm_num⟩
def Interval.length (I : Interval) : ℝ := I.hi - I.lo
theorem Interval.length_nonneg (I : Interval) : 0 ≤ I.length := by
  unfold Interval.length
  linarith [I.lo_le]
structure PFrac where
  num : ℕ
  den : ℕ
  num_pos : 0 < num
  den_pos : 0 < den
def a₁ : PFrac := PFrac.mk 3 4 (by norm_num) (by norm_num)
def a₂ : PFrac := ⟨3, 4, by norm_num, by norm_num⟩
def a₃ : PFrac := { num := 3, den := 4, num_pos := by norm_num, den_pos := by norm_num }
end F4
```

La dimostrazione di `length_nonneg` prende il campo `I.lo_le` dall'intervallo e lo dà a `linarith`. Ogni intervallo porta con sé questa dimostrazione, quindi il lemma non richiede ipotesi.
:::

::: solution exr:cls-add-zero
```lean
namespace F4
structure IVec where
  x : ℤ
  y : ℤ
deriving Repr
instance : Add IVec := ⟨fun v w => ⟨v.x + w.x, v.y + w.y⟩⟩
instance : Zero IVec := ⟨⟨0, 0⟩⟩
#eval (⟨1, 2⟩ + ⟨3, 4⟩ : IVec)
theorem IVec.add_zero' (v : IVec) : v + 0 = v := by
  show (⟨v.x + 0, v.y + 0⟩ : IVec) = v
  simp
theorem IVec.add_comm' (v w : IVec) : v + w = w + v := by
  show (⟨v.x + w.x, v.y + w.y⟩ : IVec) = ⟨w.x + v.x, w.y + v.y⟩
  rw [Int.add_comm v.x, Int.add_comm v.y]
end F4
```

```text
{ x := 4, y := 6 }
```

Ogni `show` sviluppa le istanze nel costruttore anonimo, a cui sono uguali per definizione. Poi le dimostrazioni riguardano i numeri interi. Nella prima, `simp` elimina il `+ 0`, e la regola eta chiude `⟨v.x, v.y⟩ = v`.
:::

::: solution exr:cls-synth-five
```lean
#synth Mul ℤ
#synth LinearOrder ℝ
#synth CommRing ℤ
#synth Fintype Bool
#synth DecidableEq String
```

```text
Int.instMul
Real.linearOrder
Int.instCommRing
Bool.fintype
instDecidableEqString
```

`Int.instMul` dà la moltiplicazione degli interi, che ogni `*` tra interi usa. `Real.linearOrder` dà l'ordine dei numeri reali con i suoi assiomi, e il lemma che due numeri qualsiasi sono confrontabili; `linarith` ne ha bisogno. `Int.instCommRing` dà gli assiomi dell'anello `ℤ`, che `ring` richiede. `Bool.fintype` dà la lista finita dei valori di `Bool`, che `decide` usa per un enunciato `∀ b : Bool, ...`. `instDecidableEqString` dà un test di uguaglianza tra stringhe, che `if s = "a" then ... else ...` richiede.
:::

::: solution exr:cls-read-print
(a) I dati sono `One.one`, `Mul.mul` e `NPow.npow`. Gli altri cinque campi sono dimostrazioni: i loro tipi sono proposizioni. (b) `NPow.npow` ha il valore predefinito `npowRecAuto`, la potenza per moltiplicazione ripetuta, e le due dimostrazioni `npow_zero` e `npow_succ` hanno il valore predefinito `by intros; rfl`. (c) Le dimostrazioni `mul_assoc`, `one_mul` e `mul_one`. L'istanza di `NPow M` è trovata per ricerca, e `Monoid` ne ottiene una dal proprio predefinito; le ultime due dimostrazioni sono riempite dalla loro tattica. (d) Un tipo può avere una potenza più veloce della moltiplicazione ripetuta, come la potenza dei numeri naturali nella libreria base. Con un campo, l'istanza per quel tipo mette la propria funzione nel campo, e i due assiomi assicurano che coincida con la definizione. Questo è lo schema dell'@exr:cls-forgetful.
:::

::: solution exr:cls-subtype
```lean
def F4.double (n : ℕ) : {k : ℕ // Even k} := ⟨2 * n, even_two_mul n⟩
#eval (F4.double 21).val
```

```text
42
```

La definizione `F4.bad` richiede una dimostrazione di `Even 3`, e `decide` calcola l'istanza di `Decidable (Even 3)` come `false`. Quindi riporta che la proposizione è falsa:

```text
error: Tactic `decide` proved that the proposition
  Even 3
is false
```
:::

::: solution exr:cls-complex
```lean
@[ext] structure F4.Complex' where
  re : ℝ
  im : ℝ
namespace F4.Complex'
instance : Zero Complex' := ⟨⟨0, 0⟩⟩
instance : One Complex' := ⟨⟨1, 0⟩⟩
instance : Add Complex' := ⟨fun z w => ⟨z.re + w.re, z.im + w.im⟩⟩
instance : Neg Complex' := ⟨fun z => ⟨-z.re, -z.im⟩⟩
instance : Mul Complex' := ⟨fun z w => ⟨z.re * w.re - z.im * w.im, z.re * w.im + z.im * w.re⟩⟩
def i : Complex' := ⟨0, 1⟩
example : i * i = -1 := by
  ext
  · show (0 : ℝ) * 0 - 1 * 1 = -1
    norm_num
  · show (0 : ℝ) * 1 + 1 * 0 = -0
    norm_num
end F4.Complex'
```

`ext` suddivide l'equazione nelle due parti, grazie al lemma creato dall'attributo. Ogni `show` enuncia la parte dopo lo sviluppo delle istanze, e `norm_num` la calcola.
:::

::: solution exr:cls-zmod5
```lean
structure F4.Z5 where
  val : Fin 5
deriving DecidableEq, Fintype
namespace F4.Z5
instance : Mul Z5 := ⟨fun a b => ⟨a.val + b.val⟩⟩
instance : One Z5 := ⟨⟨0⟩⟩
instance : Inv Z5 := ⟨fun a => ⟨-a.val⟩⟩
instance : Group Z5 := Group.ofLeftAxioms (by decide) (by decide) (by decide)
end F4.Z5
#eval ((⟨3⟩ : F4.Z5) * ⟨4⟩).val
```

```text
2
```

Ogni assioma è un enunciato `∀ a b c : Z5, ...` su un tipo finito con un test di uguaglianza. L'istanza `Fintype Z5` dà la lista dei cinque valori, e `DecidableEq Z5` il test, quindi l'enunciato è decidibile, e `decide` verifica le $125$ associatività e le $5$ verifiche di ciascuno degli altri assiomi. Il prodotto di `⟨3⟩` e `⟨4⟩` è $3 + 4 = 7 = 2$ in `Fin 5`.
:::

::: solution exr:cls-push-cast
```lean
example (n : ℕ) : (n : ℝ) * 2 = ((2 * n : ℕ) : ℝ) := by push_cast; ring
example (n : ℕ) : (((n + 1) ^ 2 : ℕ) : ℝ) = (n : ℝ) ^ 2 + 2 * n + 1 := by push_cast; ring
```

`push_cast` trasforma le conversioni di prodotti, somme e potenze in prodotti, somme e potenze di conversioni, e `ring` chiude ciò che resta. Per `((n - 1 : ℕ) : ℝ) = n - 1` non esiste un lemma di questo tipo, poiché l'enunciato è falso per $n = 0$: il membro sinistro è $0$ e il membro destro è $-1$. Con un'ipotesi `h : 1 ≤ n`, `push_cast [h]` funziona.
:::

::: solution exr:cls-decidable-pred
`List.filter` prende una funzione a `Bool`. Lean trasforma un predicato in una funzione di questo tipo con `decide`, ma solo quando trova un'istanza di `Decidable`. Senza un'istanza, riporta che i tipi non corrispondono:

```text
def F4.IsSmall (n : ℕ) : Prop := n < 10
#eval (List.range 15).filter F4.IsSmall
```

```text
error: Application type mismatch: The argument
  F4.IsSmall
has type
  ℕ → Prop
but is expected to have type
  ℕ → Bool
in the application
  List.filter F4.IsSmall
```

La ricerca di istanze non sviluppa la definizione di `F4.IsSmall`, quindi non vede `n < 10`. L'istanza glielo dice:

```lean
def F4.IsSmall (n : ℕ) : Prop := n < 10
instance : DecidablePred F4.IsSmall := fun n => inferInstanceAs (Decidable (n < 10))
#eval F4.IsSmall 7
example : F4.IsSmall 7 := by decide
#eval (List.range 15).filter F4.IsSmall
```

```text
true
[0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
```

`inferInstanceAs` cerca un'istanza di `Decidable (n < 10)` e le dà il tipo `Decidable (F4.IsSmall n)`, che è lo stesso tipo dopo sviluppo.
:::

::: solution exr:cls-coefun
```lean
structure F4.Affine where
  a : ℝ
  b : ℝ
instance : CoeFun F4.Affine (fun _ => ℝ → ℝ) := ⟨fun f x => f.a * x + f.b⟩
example : (⟨2, 1⟩ : F4.Affine) 3 = 7 := by
  show (2 : ℝ) * 3 + 1 = 7
  norm_num
set_option pp.coercions false in
#check fun (f : F4.Affine) => f 3
```

```text
fun f => (fun x => f.a * x + f.b) (OfNat.ofNat 3) : F4.Affine → ℝ
```

Il secondo argomento di `CoeFun` dà il tipo della funzione per ogni valore; qui è `ℝ → ℝ` per tutti. Lean inserisce la funzione dell'istanza davanti a `3`, e la sviluppa nell'output, poiché l'istanza è una funzione semplice e non una proiezione come `DFunLike.coe`.
:::

::: solution exr:cls-search-fails
Una seconda tabella contiene gli obiettivi falliti. La ricerca la controlla prima di provare le regole, e ci aggiunge un obiettivo quando nessuna regola funziona:

```go file=examples/F4/instances/fails.go region=fails
// Search finds a derivation of goal. It remembers the goals that fail.
func (s *FailSearcher) Search(goal *Term) (*Node, bool) {
    if s.solved == nil {
        s.solved = map[string]bool{}
        s.failed = map[string]bool{}
    }
    return s.search(goal, 0)
}

func (s *FailSearcher) search(goal *Term, depth int) (*Node, bool) {
    key := goal.String()
    if s.solved[key] {
        return &Node{Goal: goal, Again: true}, true
    }
    if s.failed[key] {
        return nil, false
    }
    if depth > MaxDepth {
        return nil, false
    }
    for _, r := range s.Rules {
        sub := map[string]*Term{}
        if !match(r.Head, goal, sub) {
            continue
        }
        s.Tried++
        node := &Node{Goal: goal, Rule: r.Name}
        ok := true
        for _, need := range r.Needs {
            kid, found := s.search(subst(need, sub), depth+1)
            if !found {
                ok = false
                break
            }
            node.Kids = append(node.Kids, kid)
        }
        if ok {
            s.solved[key] = true
            return node, true
        }
    }
    s.failed[key] = true
    return nil, false
}
```

```go file=examples/F4/instances/fails_test.go region=fails-run
s := &FailSearcher{Searcher: Searcher{Rules: table}}
node, _ := s.Search(C("AddCommMonoid", nat))
node.Print(os.Stdout)
fmt.Println("rules tried:", s.Tried)
```

```text
AddCommMonoid ℕ  by Semiring.toAddCommMonoid
  Semiring ℕ  by CommSemiring.toSemiring
    CommSemiring ℕ  by Nat.instCommSemiring
rules tried: 8
```

La ricerca ora prova $8$ regole invece di $10$: la seconda visita a `Ring ℕ` non costa nulla, e quindi le regole `CommRing.toRing` e `Field.toCommRing` non vengono provate di nuovo. Il test `TestFailSame` verifica che le risposte non cambino su sei obiettivi.

Sì, può accadere. Con un ciclo, la ricerca può percorrerlo fino al limite sulla profondità, e incontrare un obiettivo $G$ per la prima volta lì. Se un obiettivo richiesto da $G$ si trova sotto il limite, quel ramo viene tagliato, e $G$ viene segnato come fallito, anche se $G$ ha una derivazione. Ogni ricerca successiva di $G$, a qualsiasi profondità, fallisce allora. La ricerca semplice non commette questo errore, poiché cerca di nuovo $G$. Lean 4 non richiede un limite sulla profondità per i cicli. Mantiene una tabella degli obiettivi che ha già iniziato. Quando un ramo torna a un obiettivo già iniziato, attende le risposte di quell'obiettivo invece di girare di nuovo il ciclo [@selsam2020].
:::

::: solution exr:cls-monoid-class
```lean
class F4.MonoidC (α : Type) where
  op : α → α → α
  e : α
  op_assoc : ∀ a b c, op (op a b) c = op a (op b c)
  e_op : ∀ a, op e a = a
  op_e : ∀ a, op a e = a
instance (β : Type) : F4.MonoidC (List β) where
  op := List.append
  e := []
  op_assoc := List.append_assoc
  e_op := List.nil_append
  op_e := List.append_nil
theorem F4.MonoidC.e_unique {α : Type} [F4.MonoidC α] (f : α) (h : ∀ a, F4.MonoidC.op f a = a) :
    f = F4.MonoidC.e := by
  calc f = F4.MonoidC.op f F4.MonoidC.e := (F4.MonoidC.op_e f).symm
    _ = F4.MonoidC.e := h _
#check F4.MonoidC.e_unique (α := List ℕ)
```

```text
F4.MonoidC.e_unique : ∀ (f : List ℕ), (∀ (a : List ℕ), F4.MonoidC.op f a = a) → f = F4.MonoidC.e
```

La dimostrazione è quella su carta: $f = f e = e$. Usa solo i campi della classe, quindi vale per ogni istanza, e per le liste Lean trova l'istanza da solo.
:::

::: solution exr:cls-module-q2
```lean
@[instance_reducible]
def F4.myModule : Module ℚ (Fin 2 → ℚ) where
  smul c v := fun i => c * v i
  one_smul v := by funext i; exact one_mul (v i)
  mul_smul c d v := by funext i; exact mul_assoc c d (v i)
  smul_zero c := by funext i; exact mul_zero c
  smul_add c v w := by funext i; exact mul_add c (v i) (w i)
  add_smul c d v := by funext i; exact add_mul c d (v i)
  zero_smul v := by funext i; exact zero_mul (v i)
example : F4.myModule = Pi.Function.module (Fin 2) ℚ ℚ := rfl
```

Ogni assioma è un'equazione tra funzioni, quindi `funext` la riduce a un'equazione tra numeri razionali per ogni `i`, che è un assioma del campo `ℚ`. I due valori sono uguali per `rfl`. La moltiplicazione scalare di Mathlib è la stessa funzione `fun i => c * v i`, e le dimostrazioni sono uguali poiché due dimostrazioni qualsiasi di una proposizione sono uguali per definizione. Quindi l'istanza di Mathlib, che la ricerca di istanze costruisce tramite `Pi.Function.module`, è il modulo di A1 con le operazioni voce per voce.
:::

::: solution exr:cls-diamond
```lean
example : (AddCommGroup.toIntModule ℤ) = Semiring.toModule := by rfl
#check (inferInstance : Subsingleton (Module ℤ ℤ))
```

```text
inferInstance : Subsingleton (Module ℤ ℤ)
```

Il `rfl` vale poiché entrambe le moltiplicazioni scalari si riducono alla moltiplicazione di `ℤ`. Senza calcolo: un modulo su `ℤ` è determinato dalla sua addizione, poiché $1 \cdot x = x$, e $n \cdot x$ per $n > 0$ è $x + \dots + x$ per la distributività, e $(-n) \cdot x = -(n \cdot x)$. Quindi due strutture qualsiasi di `ℤ`-modulo su un dato gruppo additivo sono uguali, e Mathlib lo ha come istanza `Subsingleton (Module ℤ M)`. Questo dà una dimostrazione di uguaglianza, non un'uguaglianza definizionale, e Lean ha bisogno della seconda per unificare; ecco perché le istanze sono costruite in modo che `rfl` funzioni.
:::

::: solution exr:cls-bundled
```lean
example (f g : ℝ → ℝ) (hf : IsLinearMap ℝ f) (hg : IsLinearMap ℝ g) :
    IsLinearMap ℝ (fun x => f x + g x) := by
  constructor
  · intro x y
    rw [hf.map_add, hg.map_add]
    ring
  · intro c x
    rw [hf.map_smul, hg.map_smul, smul_add]
example (f g : ℝ →ₗ[ℝ] ℝ) : ℝ →ₗ[ℝ] ℝ := f + g
example (f g : ℝ →ₗ[ℝ] ℝ) (x : ℝ) : (f + g) x = f x + g x := rfl
```

La forma non incapsulata richiede una dimostrazione di entrambe le regole per la somma. Nella forma incapsulata, `f + g` è già un'applicazione lineare: Mathlib ha un'istanza di `Add (ℝ →ₗ[ℝ] ℝ)`, e la dimostrazione delle due regole è dentro quell'istanza, scritta una volta per tutti i moduli. Il valore della somma in `x` vale per `rfl`, poiché l'istanza definisce la funzione di `f + g` come `fun x => f x + g x`.
:::

::: solution exr:cls-forgetful
Ogni monoide commutativo additivo `M` è un modulo su `ℕ`, con $n \cdot x = x + \dots + x$. Per `M = ℤ` esiste un secondo modulo su `ℕ`: l'anello `ℤ` è un modulo su sé stesso, e `ℕ` agisce attraverso la conversione, $n \cdot x = \uparrow n \cdot x$. Entrambe le istanze sono in Mathlib, e ogni lemma sui moduli su `ℕ` può incontrare l'una o l'altra. Quindi devono essere uguali per definizione.

Se il multiplo fosse definito dall'addizione, per ricorsione su $n$, la prima istanza calcolerebbe $x + \dots + x$, e la seconda calcolerebbe un prodotto. I due sono uguali per una dimostrazione per induzione, non per definizione. Il campo `nsmul` risolve questo. L'istanza di `AddMonoid ℤ` mette la moltiplicazione degli interi nel campo, e il modulo su `ℕ` usa il campo. Allora entrambi i percorsi danno la stessa funzione:

```lean
#check @NSMul.nsmul
example (n : ℕ) (x : ℤ) : n • x = n * x := nsmul_eq_mul n x
example : (AddCommMonoid.toNatModule : Module ℕ ℤ) = Semiring.toModule.compHom ℤ (Nat.castRingHom ℤ) := by
  exact Subsingleton.elim _ _
```

```text
@NSMul.nsmul : {M : Type u_1} → [self : NSMul M] → ℕ → M → M
```

L'ultimo esempio mostra le due istanze uguali per `Subsingleton.elim`, poiché un modulo su `ℕ` ha un solo valore. Gli assiomi `nsmul_zero` e `nsmul_succ` della classe fanno sì che ogni valore del campo coincida con l'addizione ripetuta. Questa è l'ereditarietà dimenticante [@affeldt2020]: la proiezione da un anello a un monoide additivo dimentica la struttura e conserva i dati, e non costruisce nulla di nuovo. Mathlib usa lo stesso schema per `zsmul`, per `npow`, e per le conversioni `natCast` e `intCast` [@mathlib2020].
:::

::: solution exr:cls-outparam
```lean
class F4.Container (C : Type) (E : outParam Type) where
  elems : C → List E
instance : F4.Container String Char := ⟨String.toList⟩
#eval F4.Container.elems "abc"
```

```text
['a', 'b', 'c']
```

Senza `outParam`, lo stesso `#eval` fallisce:

```text
class F4.Container2 (C : Type) (E : Type) where
  elems : C → List E
instance : F4.Container2 String Char := ⟨String.toList⟩
#eval F4.Container2.elems "abc"
```

```text
error: typeclass instance problem is stuck
  F4.Container2 String ?m.3

Note: Lean will not try to resolve this typeclass instance problem because the second type argument to `F4.Container2` is a metavariabili. This argument must be fully determined before Lean will try to resolve the typeclass.

Hint: Adding type annotations and supplying implicit arguments to functions can give Lean more information for typeclass resolution. For example, if you have a variable `x` that you intend to be a `Nat`, but Lean reports it as having an unresolved type like `?m`, replacing `x` with `(x : Nat)` can get typeclass resolution un-stuck.
```

Lean attende che ogni argomento di una classe sia noto prima di cercare, a meno che l'argomento non sia un output. Con `outParam`, la ricerca inizia con `E` sconosciuto, e l'istanza lo fissa a `Char`. Senza, il tipo del risultato deve venire da altrove, come in `(F4.Container2.elems "abc" : List Char)`, che funziona. In `HAdd α β γ`, il tipo `γ` della somma è un output per lo stesso motivo. In `a + b`, i tipi di `a` e `b` sono noti, e l'istanza dice quale è il tipo della somma.
:::
