---
title: Namespace e notazione con punto
source: content/F4-formal-mathematics/05-mathlib-layout/04-mlib-namespaces.md
source_hash: "125f6eb8"
translator: agent
reviewed_by: ""
---

I nomi completi in Mathlib sono lunghi: `LinearMap.finrank_range_add_finrank_ker`, `Nat.Prime.two_le`. Le parti iniziali di un simile nome dicono di cosa tratta la dichiarazione, e Lean ha tre strumenti che permettono di ometterle: i namespace, il comando `open` e la notazione con punto.

## Namespace

::: definition def:mlib-namespace (Namespace) {lean="none: a part of the names of Lean, not a declaration"}
Un **namespace** è un prefisso di nomi. Tra `namespace N` ed `end N`, una dichiarazione `x` prende il nome completo `N.x`, e i nomi della forma `N.y` possono essere scritti `y`.
:::

I namespace possono essere annidati: `Nat.Prime.two_le` è la dichiarazione `two_le` nel namespace `Nat.Prime`, che a sua volta si trova nel namespace `Nat`. Anche un nome con punti può essere dichiarato fuori dal proprio namespace: `theorem Nat.foo` dichiara `foo` in `Nat`. Questo libro mette le proprie dichiarazioni nel namespace `F4`, così che non entrino in conflitto con i nomi di Mathlib.

```lean
namespace F4

/-- Twice a natural number. -/
def double (n : ℕ) : ℕ := 2 * n

theorem double_add (m n : ℕ) : double (m + n) = double m + double n := by
  unfold double
  ring

#check double_add

end F4

#check F4.double_add
```

```text
F4.double_add (m n : ℕ) : double (m + n) = double m + double n
F4.double_add (m n : ℕ) : F4.double (m + n) = F4.double m + F4.double n
```

Dentro il namespace, Lean stampa `double` e accetta `double_add`. Fuori, servono i nomi completi. Un nome dentro un namespace può nascondere un nome che sta fuori. Mathlib ha `lt_irrefl` per ogni preordine, e un `lt_irrefl` dichiarato in `F4` lo nasconde all'interno di `F4`. Il prefisso `_root_` indica quello esterno:

```lean
namespace F4

theorem lt_irrefl (n : ℕ) : ¬ n < n := Nat.lt_irrefl n

#check lt_irrefl
#check _root_.lt_irrefl

end F4
```

```text
F4.lt_irrefl (n : ℕ) : ¬n < n
_root_.lt_irrefl.{u_1} {α : Type u_1} [Preorder α] (a : α) : ¬a < a
```

## Aprire un namespace

Il comando `open N` permette di scrivere i nomi di `N` senza il prefisso, fino alla fine della sezione o del file. La forma `open N in` agisce solo sul comando successivo, e `open N (x y)` apre solo i nomi `x` e `y`. Un namespace può contenere anche notazioni e istanze che sono attive solo quando è aperto. Queste sono *con ambito*. Il simbolo `π` per `Real.pi` è una notazione con ambito in `Real`, e `open scoped Real` attiva la notazione senza aprire i nomi.

```lean
open F4 in
#check double_add

open Nat (succ_le_iff) in
#check succ_le_iff

open scoped Real in
#check π
```

```text
F4.double_add (m n : ℕ) : double (m + n) = double m + double n
Nat.succ_le_iff {m n : ℕ} : m.succ ≤ n ↔ m < n
π : ℝ
```

Nei tuoi file apri pochi namespace. Due namespace aperti possono contenere lo stesso nome breve, e allora il nome breve diventa ambiguo.

## Sezioni e variabili

Una `section` con `end` limita l'effetto dei comandi che contiene: `open`, `variable` e le opzioni valgono fino all'`end`. Il comando `variable` dichiara degli argomenti una volta per tutte le teoremi della sezione. Un teorema prende come argomenti le variabili che il suo enunciato o la sua dimostrazione usano, nello stesso ordine e con le stesse parentesi quadre.

```lean
section

variable {α : Type*} [LinearOrder α] (a b : α)

theorem F4.max_comm' : max a b = max b a := max_comm a b

end

#check F4.max_comm'
```

```text
F4.max_comm'.{u_1} {α : Type u_1} [LinearOrder α] (a b : α) : max a b = max b a
```

Mathlib usa `variable` in quasi ogni file, così la riga sorgente di un teorema nasconde una parte del suo enunciato. Usa `#check` per vederlo tutto.

## Notazione con punto

::: definition def:mlib-dot-notation (Notazione con punto) {lean="none: a rule of the elaborator, not a declaration"}
Sia `e` un termine il cui tipo, dopo riduzione, ha la forma `C a₁ a₂ ... aₖ` per una costante `C`. Allora `e.f` sta per `C.f`, con `e` dato come primo argomento esplicito di `C.f` il cui tipo ha testa `C`. Questa è la *notazione con punto*.
:::

Una dimostrazione `h` di `a < b` ha tipo `LT.lt a b`, quindi `h.le` è `LT.lt.le h`, e `h.trans h'` è `LT.lt.trans h h'`. Un'applicazione lineare `f : V →ₗ[ℝ] W` ha tipo `LinearMap (RingHom.id ℝ) V W`, quindi `f.ker` è `LinearMap.ker f`. La @fig:mlib-dot-notation mostra i due passaggi.

::: figure fig:mlib-dot-notation {fig=f4-mlib-dot-notation width=0.9}
Come Lean legge la notazione con punto. Prende la testa del tipo del termine prima del punto, aggiunge il nome dopo il punto e inserisce il termine come argomento. Gli esempi che terminano con `rfl` qui sotto verificano entrambi i risultati.
:::

```lean
section

variable (a b c : ℕ) (h : a < b) (h' : b < c)

#check h.le
#check h.trans h'
example : h.trans h' = LT.lt.trans h h' := rfl

end

section

variable {V W : Type} [AddCommGroup V] [Module ℝ V] [AddCommGroup W] [Module ℝ W]
variable (f : V →ₗ[ℝ] W)

#check f.ker
example : f.ker = LinearMap.ker f := rfl

end
```

```text
LT.lt.le h : a ≤ b
LT.lt.trans h h' : a < c
f.ker : Submodule ℝ V
```

Lean stampa `h.le` come `LT.lt.le h`, la sua forma elaborata, ma stampa `f.ker` di nuovo con il punto. Le dimostrazioni `rfl` valgono per il significato della notazione: i due membri sono lo stesso termine. In Mathlib, `LT.lt.le` è un alias di `le_of_lt`, dichiarato in `Mathlib/Order/Basic.lean` dalla riga

```text
@[to_dual self] alias LT.lt.le := le_of_lt
```

quindi `h.le` e `le_of_lt h` sono la stessa dimostrazione.

::: proposition prop:mlib-dot-notation (`h.le` è `le_of_lt h`)
Siano `a b` elementi di un preordine e `h : a < b`. Allora `h.le` è il termine `le_of_lt h`.
:::

::: proof
Per la @def:mlib-dot-notation, il tipo di `h` è `LT.lt a b`, con testa `LT.lt`, quindi `h.le` è `LT.lt.le h`. Un alias è un secondo nome per la stessa dichiarazione: `LT.lt.le` si riduce a `le_of_lt`. Dunque `h.le` si riduce a `le_of_lt h`.
:::

```lean
example {α : Type*} [Preorder α] {a b : α} (h : a < b) : h.le = le_of_lt h := rfl
```

Qui `rfl` varrebbe anche per due dimostrazioni qualsiasi di `a ≤ b`, per irrilevanza delle dimostrazioni (la @prop:typ-proof-irrelevance), quindi l'esempio verifica meno di quanto dice la proposizione; l'output `LT.lt.le h` qui sopra mostra il primo passaggio. Gli alias di questa forma fanno sì che la notazione con punto funzioni per i lemmi generali sugli ordini. Una dimostrazione `h : a ≤ b` ha tipo `LE.le a b`, quindi `h.trans_lt h'` è `LE.le.trans_lt h h'`, un alias di `lt_of_le_of_lt`. Il nome ti dice il tipo di `h`, e un punto dopo `h` ti evita di cercare il nome generale.

```lean
example (a b c : ℝ) (h : a ≤ b) (h' : b < c) : a < c := h.trans_lt h'
example (a b c : ℝ) (h : a ≤ b) (h' : b < c) : a < c := lt_of_le_of_lt h h'
example (p : ℕ) (hp : p.Prime) : 2 ≤ p := hp.two_le
example (n : ℕ) : n.succ ≤ n + 1 := le_refl n.succ
```

Le ultime due righe mostrano la notazione con punto su termini che non sono dimostrazioni. `p.Prime` è `Nat.Prime p`, poiché `p` ha tipo `ℕ`, che è `Nat`. E `hp.two_le` è `Nat.Prime.two_le hp`, poiché `hp` ha tipo `Nat.Prime p`.

::: check chk:mlib-namespaces
1. Nel namespace `F4`, che cosa significa il nome `double`, e come si scrive lo stesso nome fuori di esso?
2. Sia `hf : Function.Injective f`. Che cosa sta per `hf.comp hg`?
3. Perché `h.trans h'` non ha bisogno del nome `lt_trans`?
:::
