---
title: Classi di tipi
source: content/F4-formal-mathematics/04-structures-and-classes/03-cls-classes.md
source_hash: "739ca7d5"
translator: agent
reviewed_by: ""
---

Scrivi `a + b` per numeri naturali, interi, numeri reali, vettori e matrici, e ogni volta l'addizione è un'altra funzione. Lean sceglie quella giusta dai tipi di `a` e `b`. Il meccanismo è la classe di tipi: una struttura i cui valori Lean trova da sé.

## Classi e istanze

```lean
namespace F4
class Double (α : Type) where
  double : α → α
instance : Double ℕ where
  double n := 2 * n
instance : Double String where
  double s := s ++ s
#eval Double.double 21
#eval Double.double "ab"
end F4
```

```text
42
"abab"
```

::: definition def:cls-type-class (Classe di tipi) {lean="none: a command of Lean that declares a structure"}
Una **classe di tipi** è una struttura dichiarata con `class` al posto di `structure`. Le sue proiezioni prendono il valore della struttura come argomento di istanza, scritto tra parentesi quadre, che Lean riempie da sé.
:::

::: definition def:cls-instance (Istanza) {lean="none: a command of Lean that declares a value"}
Un'**istanza** di una classe `C` è un valore di tipo `C α` dichiarato con `instance`. Lean conserva le istanze in una tabella e cerca nella tabella per riempire ogni argomento di istanza.
:::

La proiezione `Double.double` ha il valore della classe come argomento tra parentesi quadre:

```lean
namespace F4
#check @Double.double
def quad {α : Type} [Double α] (a : α) : α := Double.double (Double.double a)
#eval quad 5
end F4
```

```text
@Double.double : {α : Type} → [self : Double α] → α → α
20
```

Una funzione come `quad` funziona per ogni tipo che ha un'istanza. L'argomento `[Double α]` dice: chi chiama non lo dà, e Lean lo trova. Per `quad 5`, Lean vede che `α` è `ℕ` e cerca nella tabella un valore di `Double ℕ`. Quando non ce n'è nessuno, segnala un errore:

```text
error: failed to synthesize instance of type class
  Double Float

Hint: Type class instance resolution failures can be inspected with the `set_option trace.Meta.synthInstance true` command.
```

Una classe può contenere anche dimostrazioni. La maggior parte delle classi di Mathlib contiene operazioni e gli assiomi su di esse, come le strutture della Sezione 4.1. La sola differenza rispetto a una struttura è che Lean trova il valore.

## Notazione tramite classi

Il `+` di Lean è la notazione per una funzione di una classe. Con `pp.notation false` Lean la mostra, e con `pp.explicit true` mostra anche le istanze:

```lean
set_option pp.notation false in
#check fun a b : ℕ => a + b
set_option pp.explicit true in
#check fun a b : ℕ => a + b
```

```text
fun a b => HAdd.hAdd a b : Nat → Nat → Nat
fun a b => @HAdd.hAdd Nat Nat Nat (@instHAdd Nat instAddNat) a b : Nat → Nat → Nat
```

La @fig:cls-notation segue `a + b` fino all'addizione dei numeri naturali. `HAdd α β γ` è la classe di un'addizione di un `α` e un `β` con risultato in `γ`; permette somme di due tipi, come un punto e un vettore. L'istanza `instHAdd` costruisce un `HAdd α α α` a partire da un `Add α`, e `instAddNat` è l'`Add ℕ` della libreria base, il cui campo è la funzione `Nat.add` del Capitolo 2.

::: figure fig:cls-notation {fig=f4-cls-notation width=1.0}
Il percorso da `a + b` a `Nat.add a b`. La notazione dà `HAdd.hAdd a b`. La ricerca di istanze riempie l'argomento di `HAdd ℕ ℕ ℕ` con `instHAdd`, che richiede un `Add ℕ`, e la tabella dà `instAddNat`. Sviluppando le istanze si ottiene la funzione del Capitolo 2.
:::

Così puoi dare al tuo tipo un `+` tramite un'istanza di `Add`. Ecco un esempio per i punti della Sezione 4.1:

```lean
namespace F4
structure Point where
  x : ℝ
  y : ℝ
instance : Add Point where
  add p q := ⟨p.x + q.x, p.y + q.y⟩
instance : Zero Point where
  zero := ⟨0, 0⟩
example (p q : Point) : (p + q).x = p.x + q.x := rfl
end F4
```

La dimostrazione è `rfl`: `p + q` si sviluppa tramite le istanze nel costruttore anonimo, e la sua proiezione `x` è `p.x + q.x`.

## Numeri e istanze predefinite

Anche un numero è una notazione. `(2 : ℝ)` è `OfNat.ofNat 2`, con un'istanza della classe `OfNat ℝ 2`:

```lean
set_option pp.explicit true in
#check (2 : ℝ)
```

```text
@OfNat.ofNat Real (nat_lit 2) (@instOfNatAtLeastTwo Real (nat_lit 2) Real.instNatCast ⋯) : Real
```

Quando nulla fissa il tipo di un numero, Lean usa un'istanza predefinita, e quella per i numeri sceglie `ℕ`:

```lean
#check 2
#check 2 + 2
#check fun n => n + 1
#check (1 : ℝ) + 2
```

```text
2 : ℕ
2 + 2 : ℕ
fun n => n + 1 : ℕ → ℕ
1 + 2 : ℝ
```

Nell'ultima riga, il tipo di `1` è fissato, e il `2` prende lo stesso tipo tramite `HAdd`. Un numero senza tipo è una causa comune di sorprese. Nell'enunciato qui sotto, i numeri sono numeri naturali, e l'enunciato è vero, perché la sottrazione su `ℕ` si ferma a `0`:

```lean
example : 2 - 3 = 0 := rfl
```

::: check chk:cls-classes
1. In `def quad {α : Type} [Double α] (a : α)`, quali argomenti dà chi chiama e quali trova Lean?
2. Che cosa segnala Lean per `#eval F4.quad (1.5 : Float)` e perché?
3. Qual è il tipo di `x` in `fun x => x * 3 + 1`, se nulla altro lo fissa?
:::
