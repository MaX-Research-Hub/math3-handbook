---
title: Strutture
source: content/F4-formal-mathematics/04-structures-and-classes/01-cls-structures.md
source_hash: "b937350e"
translator: agent
reviewed_by: ""
---

Un punto del piano è una coppia di numeri reali. Una frazione è un intero, un numero naturale e una dimostrazione che il numero naturale non è zero. In Lean, ciascuno di questi è una struttura: un tipo induttivo con un unico costruttore, i cui argomenti hanno un nome.

## Campi, costruttore e proiezioni

```lean
namespace F4
structure Point where
  x : ℝ
  y : ℝ
#check Point.mk
#check Point.x
end F4
```

```text
F4.Point.mk (x y : ℝ) : Point
F4.Point.x (self : Point) : ℝ
```

::: definition def:cls-structure (Struttura) {lean="none: a command of Lean that declares an inductive type"}
Una **struttura** è un tipo induttivo con un unico costruttore. Gli argomenti del costruttore sono i campi della struttura, e ogni campo ha un nome e un tipo. Per ogni campo, Lean definisce una proiezione: una funzione dalla struttura al tipo del campo.
:::

Lean rende disponibile il costruttore `F4.Point.mk` e una proiezione per ogni campo, `F4.Point.x` e `F4.Point.y`. Ci sono tre modi per scrivere un punto: con il costruttore, con le parentesi angolari oppure con i nomi dei campi. Con la notazione col punto, `p.x` equivale a `Point.x p`.

```lean
namespace F4
def p₀ : Point := Point.mk 1 2
def p₁ : Point := ⟨3, -1⟩
def p₂ : Point := { x := 0, y := 5 }
example : p₀.x = 1 := rfl
example (p : Point) : p = ⟨p.x, p.y⟩ := rfl
end F4
```

L'ultima riga vale per `rfl`. Un punto coincide con il punto costruito dalle sue proiezioni: è la regola eta per le strutture, e il kernel la usa come uguaglianza definizionale. Con l'attributo `@[ext]`, Lean dimostra inoltre che due strutture con campi uguali sono uguali, e la tattica `ext` usa questo lemma.

```lean
namespace F4
@[ext] structure Vec2 where
  x : ℝ
  y : ℝ
#check Vec2.ext
end F4
```

```text
F4.Vec2.ext {x y : Vec2} : x.x = y.x → x.y = y.y → x = y
```

## Dimostrazioni tra i campi

Un campo può avere un tipo in `Prop`. Allora ogni valore della struttura porta con sé una dimostrazione, e non si può costruire un valore senza di essa.

```lean
namespace F4
structure Frac where
  num : ℤ
  den : ℕ
  den_pos : 0 < den
#print Frac
def half : Frac := ⟨1, 2, by norm_num⟩
end F4
```

```text
structure F4.Frac : Type
number of parameters: 0
fields:
  F4.Frac.num : ℤ
  F4.Frac.den : ℕ
  F4.Frac.den_pos : 0 < self.den
constructor:
  F4.Frac.mk (num : ℤ) (den : ℕ) (den_pos : 0 < den) : Frac
```

Il tipo del terzo campo dipende dal secondo: `self.den` è il campo `den` del valore stesso. Quindi una struttura è una coppia dipendente con i nomi, come nel Capitolo 2. La @fig:cls-structure-box disegna `F4.Frac` accanto ai numeri razionali di Lean, dove `#print Rat` mostra due campi di dati e due dimostrazioni:

```text
structure Rat : Type
number of parameters: 0
fields:
  Rat.num : ℤ
  Rat.den : ℕ :=
    1
  Rat.den_nz : self.den ≠ 0 := by
    decide
  Rat.reduced : self.num.natAbs.Coprime self.den := by
    decide
constructor:
  Rat.mk' (num : ℤ) (den : ℕ) (den_nz : den ≠ 0 := by decide) (reduced : num.natAbs.Coprime den := by decide) : ℚ
```

::: figure fig:cls-structure-box {fig=f4-cls-structure-box width=0.85}
Due strutture come scatole di campi. I dati stanno sopra la linea, le dimostrazioni sotto. In `Rat`, il campo `den` ha il valore predefinito `1`, e le due dimostrazioni hanno il valore predefinito `by decide`, che Lean esegue quando le si omette.
:::

Un valore di `Rat` è una frazione ridotta ai minimi termini, quindi due numeri razionali uguali hanno campi uguali. Ecco perché Mathlib inserisce la dimostrazione `reduced` nella struttura: l'uguaglianza tra numeri razionali diventa allora l'uguaglianza dei campi, cosa che un programma può verificare. Le dimostrazioni non occupano spazio durante l'esecuzione, poiché Lean le cancella quando compila.

## Estendere una struttura

Una struttura può estenderne un'altra. Riceve così i campi della struttura genitore, e Lean aggiunge una proiezione verso il genitore.

```lean
namespace F4
structure Point3 extends Point where
  z : ℝ
def q : Point3 := { x := 1, y := 2, z := 3 }
#check q.x
#check q.toPoint
end F4
```

```text
q.x : ℝ
q.toPoint : Point
```

Una struttura può estendere due genitori che condividono un campo. In tal caso il campo compare una sola volta. La @fig:cls-extends mostra il caso che Mathlib incontra per primo: un monoide è un semigruppo, con una moltiplicazione associativa, e ha un'unità rispetto alla stessa moltiplicazione.

```lean
namespace F4
structure Semigroup' (α : Type) where
  mul : α → α → α
  mul_assoc : ∀ a b c, mul (mul a b) c = mul a (mul b c)
structure Unital' (α : Type) where
  mul : α → α → α
  one : α
  one_mul : ∀ a, mul one a = a
  mul_one : ∀ a, mul a one = a
structure Monoid' (α : Type) extends Semigroup' α, Unital' α
#print Monoid'
end F4
```

```text
structure F4.Monoid' (α : Type) : Type
number of parameters: 1
parents:
  F4.Monoid'.toSemigroup' : Semigroup' α
  F4.Monoid'.toUnital' : Unital' α
fields:
  F4.Semigroup'.mul : α → α → α
  F4.Semigroup'.mul_assoc : ∀ (a b c : α), self.mul (self.mul a b) c = self.mul a (self.mul b c)
  F4.Unital'.one : α
  F4.Unital'.one_mul : ∀ (a : α), self.mul self.one a = a
  F4.Unital'.mul_one : ∀ (a : α), self.mul a self.one = a
constructor:
  F4.Monoid'.mk {α : Type} (toSemigroup' : Semigroup' α) (one : α) (one_mul : ∀ (a : α), toSemigroup'.mul one a = a)
    (mul_one : ∀ (a : α), toSemigroup'.mul a one = a) : Monoid' α
field notation resolution order:
  F4.Monoid', F4.Semigroup', F4.Unital'
```

::: figure fig:cls-extends {fig=f4-cls-extends width=0.9}
`Monoid'` estende `Semigroup'` e `Unital'`. Il campo `mul` è presente in entrambi i genitori, ma compare una sola volta in `Monoid'`. Il costruttore prende un intero `Semigroup'`, più i campi di `Unital'` che lì non compaiono.
:::

I due genitori non sono trattati allo stesso modo. Il primo genitore è un campo del costruttore, quindi `toSemigroup'` è una proiezione. Il secondo genitore si sovrappone al primo, quindi Lean conserva i suoi altri campi e definisce `toUnital'` come una funzione che ci costruisce sopra un `Unital'`. Le dimostrazioni `one_mul` e `mul_one` parlano della `mul` del primo genitore. Questo conta nella Sezione 4.4, dove due strade verso una struttura devono dare lo stesso valore.

::: check chk:cls-structures
1. Scrivi il punto $(2, 3)$ di `F4.Point` nei tre modi di questa sezione.
2. Perché vale `example : (⟨1, 2⟩ : F4.Point).y = 2 := rfl`?
3. Riesci a costruire un valore di `F4.Frac` con `den := 0`? Che cosa te lo impedisce?
:::
