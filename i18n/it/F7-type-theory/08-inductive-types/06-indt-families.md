---
title: "Famiglie induttive e strutture"
source: content/F7-type-theory/08-inductive-types/06-indt-families.md
source_hash: "0a65f41d"
translator: agent
reviewed_by: ""
---

Un vettore porta la propria lunghezza nel tipo: `Vec α 3` è il tipo delle liste di lunghezza 3, e `cons` prende un vettore in `Vec α n` e ne dà uno in `Vec α (n + 1)`. I tipi `Vec α n` per ogni `n` sono dichiarati tutti insieme, con la lunghezza come indice.

::: definition def:indt-family (Famiglia induttiva)
Una **famiglia induttiva** è una dichiarazione `inductive T (p⃗ : P⃗) : (ı⃗ : I⃗) → Sort u` i cui costruttori restituiscono $T\,\vec{p}\,\vec{e}$ per termini indice $\vec{e}$ che possono variare da costruttore a costruttore. I parametri $\vec{p}$ sono gli stessi in ogni costruttore e in ogni argomento ricorsivo. Gli indici $\vec{\imath}$ possono essere termini qualsiasi in cui $T$ non compare.
:::

::: lean def:indt-family
:::

Un parametro è fisso per l'intera dichiarazione, mentre un indice fa parte di ciò che i costruttori costruiscono: in `Vec α n` il tipo `α` è un parametro e `n` è un indice. La @def:indt-positive ammette già gli indici, e la ricetta della @def:indt-recursor cambia in due punti. Il motivo prende gli indici, $\mathrm{motive} : (\vec{\imath} : \vec{I}) \to T\,\vec{p}\,\vec{\imath} \to \mathrm{Sort}\,v$, e ogni caso termina in $\mathrm{motive}\,\vec{e}\,(c\,\vec{a})$, con gli indici dati dal costruttore. Per `Vec` il caso di `cons` è `(a : α) → {n : Nat} → (v : Vec α n) → motive n v → motive (n + 1) (Vec.cons a v)`, sia nel programma sia in `#check @Vec.rec`. La @fig:indt-families disegna la famiglia.

::: figure fig:indt-families {fig=f7-indt-families width=1.0}
`Vec α n` come famiglia di tipi su ℕ. Sopra ogni numero $n$ si trova il tipo `Vec α n`; `nil` sta in `Vec α 0`, e `cons a` porta ogni tipo nel tipo sopra il numero successivo.
:::

Oltre a `Vec`, il capitolo usa due famiglie. `Fin n` contiene i numeri minori di `n`: `zero` appartiene a `Fin (n + 1)`, e `succ` porta `Fin n` in `Fin (n + 1)`, quindi `Fin 0` è vuoto. Il predicato di parità `Ev n` è una famiglia di proposizioni, con una dimostrazione di `Ev 0` e un passo da `Ev n` a `Ev (n + 2)`. Il `Vector` di Lean è una struttura sugli array e `Even n` di Mathlib è definito come `∃ r, n = r + r`, quindi il capitolo dichiara le proprie versioni:

```lean
inductive Vec (α : Type) : Nat → Type where
  | nil : Vec α 0
  | cons (a : α) {n : Nat} (v : Vec α n) : Vec α (n + 1)
def Vec.head {α : Type} {n : Nat} : Vec α (n + 1) → α
  | .cons a _ => a

inductive Fin' : Nat → Type where
  | zero {n : Nat} : Fin' (n + 1)
  | succ {n : Nat} (i : Fin' n) : Fin' (n + 1)
example : Fin' 0 → False := fun i => nomatch i

inductive Ev : Nat → Prop where
  | zero : Ev 0
  | add_two (n : Nat) (h : Ev n) : Ev (n + 2)
example : Ev 4 := .add_two 2 (.add_two 0 .zero)
theorem not_ev_one : ¬ Ev 1 := fun h => nomatch h
```

La funzione `Vec.head` non ha un caso per `nil`, poiché `nil` ha indice `0` mentre l'argomento ha indice `n + 1`. Le dimostrazioni con `nomatch` funzionano allo stesso modo: nessun costruttore di `Fin'` dà indice 0, e nessuno di `Ev` dà indice 1. Dietro ciascuna c'è il ricursore con un motivo che è falso per l'indice impossibile: `Ev.rec` con il motivo `fun k _ => k ≠ 1` richiede $0 \ne 1$ per `zero` e $n + 2 \ne 1$ per `add_two n h`. Il ricursore di `Ev` in `Prop` è ciò che in logica si chiama induzione sulle regole.

## Strutture

Una struttura è un tipo induttivo con un solo costruttore e nessun argomento ricorsivo, i cui argomenti sono i campi.

::: proposition prop:indt-projection (Proiezioni)
Supponiamo che `S` abbia un unico costruttore $\mathrm{mk} : (a_1 : A_1) \to \cdots \to (a_m : A_m) \to S$ senza argomenti ricorsivi. Per $j = 1, \dots, m$, uno dopo l'altro, definiamo
$$ \mathrm{proj}_j = \lambda s.\,S.\mathrm{rec}\,(\lambda a_1 \cdots a_m.\,a_j)\,s : (s : S) \to A_j[a_1 := \mathrm{proj}_1\,s, \dots, a_{j-1} := \mathrm{proj}_{j-1}\,s], $$
con il motivo $\lambda s.\,A_j[a_i := \mathrm{proj}_i\,s]$. Allora la definizione ha un tipo, $\mathrm{proj}_j\,(\mathrm{mk}\,\vec{a}) \to_\iota a_j$, e $\mathrm{mk}\,(\mathrm{proj}_1\,s) \cdots (\mathrm{proj}_m\,s) = s$ per ogni $s : S$.
:::

::: proof
Per induzione su $j$. Il caso $\lambda \vec{a}.\,a_j$ ha tipo $(\vec{a} : \vec{A}) \to A_j$, e il ricursore richiede $(\vec{a} : \vec{A}) \to A_j[a_i := \mathrm{proj}_i\,(\mathrm{mk}\,\vec{a})]$. Per $i < j$, il passo precedente dà $\mathrm{proj}_i\,(\mathrm{mk}\,\vec{a}) \to_\iota a_i$, quindi i due tipi sono uguali per definizione e $\mathrm{proj}_j$ ha il suo tipo. Il suo passo ι è $S.\mathrm{rec}\,(\lambda \vec{a}.\,a_j)\,(\mathrm{mk}\,\vec{a}) \to (\lambda \vec{a}.\,a_j)\,\vec{a} \to_\beta a_j$. Per l'ultima affermazione, usiamo il ricursore in proposizioni con motivo $\lambda s.\,\mathrm{mk}\,(\mathrm{proj}_1\,s) \cdots (\mathrm{proj}_m\,s) = s$. Per $s = \mathrm{mk}\,\vec{a}$ il membro di sinistra si riduce a $\mathrm{mk}\,\vec{a}$ per i passi ι, quindi il caso è una dimostrazione di $\mathrm{mk}\,\vec{a} = \mathrm{mk}\,\vec{a}$ per riflessività.
:::

::: lean prop:indt-projection
:::

I [[structure-type|tipi struttura]] di F4 sono questi tipi. Lean rende le proiezioni primitive: `#print Point.x` mostra `fun self => self.1`, e il kernel riduce `(Point.mk x y).1` a `x`, come fa il passo ι qui sopra. L'ultima affermazione della @prop:indt-projection vale in Lean per definizione, una regola detta η per strutture:

```lean
structure Point where
  x : Nat
  y : Nat
example (p : Point) : Point.mk p.x p.y = p := rfl
```
