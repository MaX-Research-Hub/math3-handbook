---
title: Quozienti
source: content/F4-formal-mathematics/08-sets-functions-quotients/06-sfq-quotients.md
source_hash: "8cd45448"
translator: agent
reviewed_by: ""
---

La Sezione 6.5 di F1 ha costruito l'insieme quoziente $A/{\sim}$ di una relazione di equivalenza (la @def:quotient-set), i cui elementi sono le classi. Una funzione su di esso è ben definita quando assegna lo stesso valore a elementi equivalenti (la @prop:well-defined-quotient-map). In Lean una classe non è un insieme di elementi. Il quoziente è un nuovo tipo, che il kernel dà con quattro costanti. Questa sezione le presenta e costruisce con esse gli interi modulo $n$ e i razionali.

## Setoide e tipi quoziente

::: definition def:sfq-setoid (Setoide) {lean="none: the class Setoid of Lean core"}
Un **setoide** su un tipo `α` è un termine `s : Setoid α`. Contiene una relazione `s.r : α → α → Prop` e una dimostrazione `s.iseqv` che è una relazione di equivalenza. Per `a b : α`, la notazione `a ≈ b` significa `s.r a b`.
:::

::: definition def:sfq-quotient-type (Tipo quoziente) {lean="none: the constants Quot and Quotient of Lean core"}
Dato un setoide `s` su `α`, il **tipo quoziente** `Quotient s` è un tipo con un'applicazione `Quotient.mk s : α → Quotient s`. Per `a b : α`, la regola `Quotient.sound` dà `Quotient.mk s a = Quotient.mk s b` da `a ≈ b`.
:::

Il termine `Quotient.mk s a` svolge il ruolo della classe $[a]$ di F1, e si scrive anche `⟦a⟧`. La regola `Quotient.sound` dice che elementi equivalenti danno classi uguali. Il suo viceversa `Quotient.exact` vale anch'esso: da `⟦a⟧ = ⟦b⟧` dà `a ≈ b`. Per definizione, `Quotient s` è `Quot s.r`, e il tipo `Quot` è una delle primitive del kernel:

```lean
#print Quot
#check @Quot.mk
#check @Quot.ind
#print Quot.lift
#check @Quot.sound
```

```text
Quotient primitive Quot.{u} : {α : Sort u} → (α → α → Prop) → Sort u
@Quot.mk : {α : Sort u_1} → (r : α → α → Prop) → α → Quot r
@Quot.ind : ∀ {α : Sort u_1} {r : α → α → Prop} {β : Quot r → Prop}, (∀ (a : α), β (Quot.mk r a)) → ∀ (q : Quot r), β q
Quotient primitive Quot.lift.{u, v} : {α : Sort u} →
  {r : α → α → Prop} → {β : Sort v} → (f : α → β) → (∀ (a b : α), r a b → f a = f b) → Quot r → β
@Quot.sound : ∀ {α : Sort u_1} {r : α → α → Prop} {a b : α}, r a b → Quot.mk r a = Quot.mk r b
```

I primi quattro sono costanti con una regola di calcolo, e Lean le aggiunge insieme ai tipi quoziente. Il quinto, `Quot.sound`, è un assioma: è uno dei tre della Sezione 3.7 (la @def:tac-standard-axioms). `Quot.ind` dice che ogni termine del quoziente è una classe `Quot.mk r a`, quindi una proprietà di tutte le classi segue da una proprietà di tutti gli elementi.

## Funzioni su un quoziente

::: definition def:sfq-quotient-lift (Sollevamento al quoziente) {lean="none: the constant Quotient.lift of Lean core"}
Sia `s` un setoide su `α`, sia `f : α → β`, e sia `h` una dimostrazione di `∀ a b, a ≈ b → f a = f b`. Il **sollevamento al quoziente** `Quotient.lift f h : Quotient s → β` è l'applicazione tale che `Quotient.lift f h ⟦a⟧ = f a` per ogni `a`.
:::

La dimostrazione `h` è la condizione affinché `f` sia ben definita sulle classi. Lean la richiede prima di dare l'applicazione, quindi una funzione su un quoziente che non è ben definita non si può proprio scrivere. La @fig:sfq-quotient-lift mostra il triangolo di applicazioni.

::: figure fig:sfq-quotient-lift {fig=f4-sfq-quotient-lift width=1.0}
Una funzione su un quoziente. Il tipo `α` è suddiviso in tre classi del setoide `s`, e `Quotient.mk` manda ogni elemento nella sua classe. L'applicazione `f` è costante su ogni classe. Il sollevamento manda ogni classe nel valore comune, e il triangolo commuta: prima `Quotient.mk` e poi il sollevamento dà `f`.
:::

::: theorem thm:sfq-lift (Proprietà universale del quoziente)
Sia `f : α → β` costante sulle classi di `s`. Allora esiste un unico `g : Quotient s → β` tale che `g ⟦a⟧ = f a` per ogni `a : α`.
:::

::: proof
Esistenza: `g = Quotient.lift f h`, e `g ⟦a⟧ = f a` vale per la regola di calcolo del sollevamento. Unicità: sia `g` l'applicazione con la proprietà data. Per l'estensionalità delle funzioni basta mostrare che `g q` e il sollevamento coincidono in ogni `q`, e per `Quot.ind` basta mostrarlo in ogni `⟦a⟧`. Lì entrambi valgono `f a`. ∎
:::

La dimostrazione di unicità in Lean è di tre righe:

```lean
theorem F4.lift_unique {α β : Type} (s : Setoid α) (f : α → β)
    (h : ∀ a b, a ≈ b → f a = f b) (g : Quotient s → β)
    (hg : ∀ a, g (Quotient.mk s a) = f a) : g = Quotient.lift f h := by
  funext q
  induction q using Quotient.ind with
  | _ a => exact hg a
```

`#print axioms F4.lift_unique` riporta `[Quot.sound]`. L'assioma viene da `funext`, come spiega la Sezione 8.7.

## Gli interi modulo n

Ecco l'@ex:rel-integers-mod-n in Lean. La relazione è l'uguaglianza dei resti, che è la congruenza secondo la @prop:pc-same-remainder:

```lean
def F4.modRel (n : ℤ) : Setoid ℤ where
  r a b := a % n = b % n
  iseqv := ⟨fun _ => rfl, fun h => h.symm, fun h1 h2 => h1.trans h2⟩

def F4.Mod (n : ℤ) : Type := Quotient (F4.modRel n)

def F4.Mod.mk (n : ℤ) (a : ℤ) : F4.Mod n := Quotient.mk (F4.modRel n) a
```

La dimostrazione `iseqv` dà riflessività, simmetria e transitività, ciascuna dalla corrispondente proprietà di `=`. La @fig:sfq-zmod disegna le classi per $n = 5$.

::: figure fig:sfq-zmod {fig=f4-sfq-zmod width=0.6}
Gli interi da $-5$ a $9$ su una spirale che fa un giro ogni cinque numeri. I numeri su un raggio hanno lo stesso resto modulo 5, quindi ogni raggio è una classe di `F4.modRel 5`. La classe `⟦2⟧` contiene $-3$, $2$ e $7$.
:::

L'opposto di una classe è la classe dell'opposto. Per sollevare `fun a => F4.Mod.mk n (-a)`, bisogna dimostrare che numeri congruenti hanno opposti congruenti:

```lean
def F4.Mod.neg {n : ℤ} : F4.Mod n → F4.Mod n :=
  Quotient.lift (fun a => F4.Mod.mk n (-a)) (by
    intro a b h
    apply Quotient.sound
    exact Int.ModEq.neg h)

example : F4.Mod.neg (F4.Mod.mk 5 2) = F4.Mod.mk 5 3 := Quotient.sound rfl
example (n a : ℤ) : F4.Mod.neg (F4.Mod.mk n a) = F4.Mod.mk n (-a) := rfl
```

Dopo `apply Quotient.sound`, l'obiettivo è `-a ≈ -b`, cioè `-a % n = -b % n`. Questo è `Int.ModEq n (-a) (-b)` per la definizione di `Int.ModEq`, quindi il lemma `Int.ModEq.neg` lo chiude. Il primo esempio richiede `Quotient.sound`, poiché `⟦-2⟧` e `⟦3⟧` sono uguali solo per la relazione. Il secondo vale per `rfl`: il sollevamento calcola su una classe. Per una funzione di due classi, come l'addizione, Lean ha `Quotient.lift₂`, e l'@exr:sfq-mod-add la richiede.

Non ogni funzione è ben definita. L'applicazione `fun a => a` su `ℤ` non è costante sulle classi, e la dimostrazione che `Quotient.lift` richiede sarebbe una dimostrazione di `a % n = b % n → a = b`, che è falsa. Questa è la situazione dell'@ex:rel-not-well-defined. Un'applicazione che sceglie un elemento di ogni classe deve scegliere lo stesso elemento per tutti i membri della classe. Il resto `fun a => a % n` lo fa, e si solleva.

Mathlib non definisce gli interi modulo $n$ in questo modo. Definisce `ZMod n` per casi:

```lean
#print ZMod
```

```text
def ZMod : ℕ → Type :=
fun x =>
  match x with
  | 0 => ℤ
  | n.succ => Fin (n + 1)
```

Quindi `ZMod 5` è `Fin 5` con l'aritmetica modulo 5, e calcola: `#eval (3 : ZMod 5) + 4` stampa `2`. La costruzione del quoziente e il tipo `ZMod n` sono collegati da un'equivalenza: Mathlib ha `Int.quotientZMultiplesNatEquivZMod`, che identifica il quoziente di `ℤ` per i multipli di $n$ con `ZMod n`. Anche l'applicazione dal nostro quoziente a `ZMod n` è un sollevamento:

```lean
def F4.Mod.toZMod (n : ℕ) : F4.Mod n → ZMod n :=
  Quotient.lift (fun a => (a : ZMod n)) (by
    intro a b h
    exact (ZMod.intCast_eq_intCast_iff' a b n).2 h)
```

## I razionali

F1 ha costruito i razionali come classi di coppie (la @def:rat-pair). In Lean una coppia con secondo elemento non nullo è una struttura, e la relazione è l'uguaglianza dei prodotti in croce:

```lean
structure F4.Frac where
  num : ℤ
  den : ℤ
  den_ne : den ≠ 0

def F4.fracRel : Setoid F4.Frac where
  r p q := p.num * q.den = q.num * p.den
  iseqv := by
    refine ⟨fun p => rfl, fun h => h.symm, ?_⟩
    intro p q r h1 h2
    have hq := q.den_ne
    have : (p.num * r.den) * q.den = (r.num * p.den) * q.den := by
      linear_combination r.den * h1 + p.den * h2
    exact mul_right_cancel₀ hq this

def F4.Q : Type := Quotient F4.fracRel
```

La dimostrazione della transitività è quella di F1: moltiplicare, combinare e cancellare il `q.den` non nullo con `mul_right_cancel₀`. Il passo «combinare» è un unico `linear_combination` (Sezione 7.3). La @fig:sfq-rationals mostra le classi come rette.

::: figure fig:sfq-rationals {fig=f4-sfq-rationals width=0.6}
Le coppie `⟨a, b, _⟩` di `F4.Frac`, disegnate nei punti $(b, a)$. Due coppie sono correlate da `F4.fracRel` quando i loro punti giacciono su una retta per l'origine, quindi ogni retta è una classe di `F4.Q`. Sono disegnate le rette di $1/2$, $2$ e $-1$. Nessuna coppia giace sull'asse verticale tratteggiato, poiché `den_ne` esclude $b = 0$.
:::

Il valore di una frazione come numero razionale di Mathlib è ben definito, e la dimostrazione elimina i denominatori:

```lean
def F4.Q.toRat : F4.Q → ℚ :=
  Quotient.lift (fun p => (p.num : ℚ) / p.den) (by
    intro p q h
    have h' : p.num * q.den = q.num * p.den := h
    have hp : (p.den : ℚ) ≠ 0 := by exact_mod_cast p.den_ne
    have hq : (q.den : ℚ) ≠ 0 := by exact_mod_cast q.den_ne
    rw [div_eq_div_iff hp hq]
    exact_mod_cast h')
```

Il numeratore non è ben definito. Le coppie $(1, 2)$ e $(2, 4)$ sono correlate, e i loro numeratori differiscono:

```lean
example : ¬ ∀ p q : F4.Frac, F4.fracRel.r p q → p.num = q.num := by
  intro h
  have := h ⟨1, 2, by norm_num⟩ ⟨2, 4, by norm_num⟩
    (by show (1 : ℤ) * 4 = 2 * 2; norm_num)
  norm_num at this
```

Il tipo `ℚ` di Mathlib non è questo quoziente. È una struttura che contiene una frazione ridotta ai minimi termini, con denominatore positivo, quindi ogni numero razionale ha esattamente una rappresentazione (la @prop:nq-lowest-terms). L'uguaglianza su un tipo di questo genere è l'uguaglianza dei campi, che un programma può verificare. Un quoziente è lo strumento giusto per dimostrare che una costruzione esiste, mentre una forma normale è spesso migliore per il calcolo.

## Multinsiemi

La Sezione 8.4 ha stampato la definizione di `Multiset α` come `Quotient (List.isSetoid α)`: la relazione è `List.Perm`, «è una permutazione di». Quindi una funzione su multinsiemi è una funzione su liste che non dipende dall'ordine. La somma ne è un esempio:

```lean
def F4.msum : Multiset ℕ → ℕ :=
  Quotient.lift (fun l : List ℕ => l.sum) (by
    intro l₁ l₂ h
    exact List.Perm.sum_eq h)

example : F4.msum ([3, 1, 4] : Multiset ℕ) = 8 := rfl
example : ([3, 1, 4] : Multiset ℕ) = [4, 3, 1] := by decide
```

Il lemma `List.Perm.sum_eq` dice che una permutazione non cambia la somma. Il primo esempio calcola per `rfl`, poiché il sollevamento calcola su una classe. Il secondo è decidibile, poiché Mathlib decide se due liste sono permutazioni l'una dell'altra.

::: check chk:sfq-quotients
1. Qual è la differenza tra `Quotient.sound` e `Quotient.exact`?
2. Perché `Quotient.lift (fun a => a)` non dà nessuna applicazione `F4.Mod 5 → ℤ`? Quale applicazione `ℤ → ℤ` si solleva e manda ogni classe in uno dei suoi elementi?
3. Il denominatore `fun p : F4.Frac => p.den` è ben definito su `F4.Q`? Da' una ragione.
:::
