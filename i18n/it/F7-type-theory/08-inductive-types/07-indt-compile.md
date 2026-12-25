---
title: "Dal pattern matching ai ricursori"
source: content/F7-type-theory/08-inductive-types/07-indt-compile.md
source_hash: "6da30a4d"
translator: agent
reviewed_by: ""
---

Un utente di Lean definisce una funzione con il pattern matching, con chiamate ricorsive su argomenti più piccoli. Lean trasforma la definizione in un termine costruito a partire dal ricursore, così il kernel controlla soltanto ricursori e passi ι. Questa sezione segue la traduzione per la [[structural-recursion|ricorsione strutturale]] e per la ricorsione ben fondata.

## Ricorsione strutturale tramite `brecOn`

Prendi la definizione per casi

```lean
def double : Nat → Nat
  | 0 => 0
  | n + 1 => double n + 2
#print double   -- def double : ℕ → ℕ := fun x => Nat.brecOn x double._f
```

e stampa la funzione `double._f` che Lean costruisce strada facendo (@fig:indt-compile). La chiamata ricorsiva `double n` è diventata `x.1`, la prima voce di `x : Nat.below (n + 1)`. Il tipo `Nat.below` è definito dal ricursore come `Nat.rec PUnit (fun n n_ih => motive n ×' n_ih)`, quindi `Nat.below n` contiene i valori della funzione in `n - 1`, ..., `0`. `Nat.brecOn` calcola il valore in `n` insieme a quella n-upla, con un singolo passo di `Nat.rec`, e il match diventa `Nat.casesOn`.

::: figure fig:indt-compile {fig=f7-indt-compile width=1.0}
Una definizione per casi e il termine con il ricursore che Lean ne ricava. La chiamata ricorsiva `double n` diventa la prima voce `x.1` della tabella `x : Nat.below (n + 1)`, e `Nat.brecOn` riempie la tabella con `Nat.rec`.
:::

La tabella contiene i valori in tutti i numeri più piccoli, quindi una chiamata può scendere di più di un costruttore. Per le liste, `List.below l` è `List.rec PUnit (fun head tail tail_ih => motive tail ×' tail_ih) l`, i valori in tutte le code di `l`.

::: proposition prop:indt-compile (Ricorsione strutturale tramite il ricursore)
Sia `motive : List α → Sort v` e `F : (l : List α) → List.below l → motive l`. Definiamo $\mathit{go} : (l : \mathrm{List}\,\alpha) \to \mathrm{motive}\,l \times \mathrm{List.below}\,l$ per mezzo di `List.rec` con
$$ \mathit{go}\,[\,] = \langle F\,[\,]\,(), () \rangle, \qquad \mathit{go}\,(x :: t) = \langle F\,(x :: t)\,(\mathit{go}\,t),\ \mathit{go}\,t \rangle, $$
e sia $g\,l$ la prima voce di $\mathit{go}\,l$. Siano $b_{[\,]} = ()$ e $b_{x :: t} = \langle g\,t, b_t \rangle$. Allora, per passi ι e proiezioni, $\mathit{go}\,l$ si riduce a $\langle g\,l, b_l \rangle$ per ogni lista $l$ data da costruttori, e
$$ g\,l \equiv F\,l\,b_l. $$
:::

::: proof
La seconda voce di $\mathit{go}\,(x :: t)$ ha tipo $\mathrm{motive}\,t \times \mathrm{List.below}\,t$, che è $\mathrm{List.below}\,(x :: t)$ per un passo ι, quindi la definizione ha un tipo. Dimostriamo $\mathit{go}\,l \equiv \langle g\,l, b_l \rangle$ per induzione sulla lunghezza di $l$. Per $[\,]$, la regola ι dà $\mathit{go}\,[\,] \equiv \langle F\,[\,]\,(), () \rangle$, la cui prima voce è $g\,[\,]$, e $b_{[\,]} = ()$. Per $x :: t$, la regola ι dà $\mathit{go}\,(x :: t) \equiv \langle F\,(x :: t)\,(\mathit{go}\,t), \mathit{go}\,t \rangle$, e per ipotesi $\mathit{go}\,t \equiv \langle g\,t, b_t \rangle = b_{x :: t}$. Quindi la prima voce è $g\,(x :: t) \equiv F\,(x :: t)\,b_{x :: t}$ e la seconda è $b_{x :: t}$.
:::

::: lean prop:indt-compile
:::

Quindi una definizione le cui chiamate ricorsive risono su code dell'argomento diventa $g$ per un opportuno $F$. Una chiamata sulla $k$-esima coda legge la prima voce di $b$ dopo $k - 1$ passi nella seconda voce. Lean costruisce `List.brecOn` in questo modo. Per

```lean
def alt : List Int → Int
  | [] => 0
  | [a] => a
  | a :: b :: l => a - b + alt l
example : alt [5, 3, 2] = 4 := rfl
```

la chiamata `alt l` è sulla seconda coda di `a :: b :: l`, e `#print alt._f` la mostra come `x.2.1`. Il `rfl` riesce perché ogni passo è un passo ι o una proiezione.

## Ricorsione ben fondata

La funzione che conta le cifre binarie di `n` chiama sé stessa su `n / 2`, che non è una parte di `n` costruita da un costruttore. Lean chiede una misura che diminuisce, e costruisce la funzione dalla buona fondazione di `<` su ℕ:

```lean
def bits (n : Nat) : Nat :=
  if n = 0 then 0 else bits (n / 2) + 1
termination_by n
decreasing_by omega
example : bits 6 = 3 := by simp [bits]
```

Qui `#print bits` mostra `@[irreducible] def bits : ℕ → ℕ := WellFounded.Nat.fix ...`, e né `rfl` né `decide` dimostrano `bits 6 = 3`; `simp` usa l'equazione che Lean dimostra per la definizione. Il motivo sta nel predicato dietro le relazioni ben fondate, l'accessibilità:

```text
inductive Acc {α : Sort u} (r : α → α → Prop) : α → Prop where
  | intro (x : α) (h : (y : α) → r y x → Acc r y) : Acc r x
```

Un elemento è accessibile quando tutti gli elementi sotto di lui lo sono, e `WellFounded r` afferma che ogni elemento è accessibile. Una dimostrazione di `Acc r x` è un albero con radice `x` e un sottoalbero `Acc r y` per ogni `y` con `r y x` (@fig:indt-acc).

::: figure fig:indt-acc {fig=f7-indt-acc width=1.0}
L'albero di accessibilità di 3 rispetto a `<` su ℕ. Ogni nodo $n$ ha un ramo verso ogni $m < n$, e ogni ramo termina nella foglia 0. Il ricursore di `Acc` procede lungo l'albero.
:::

::: proposition prop:indt-acc (Ricorsione sull'accessibilità)
Sia `r : α → α → Prop` e `C : α → Sort v`.
1. Se `Acc r x`, non esiste una successione $x = x_0, x_1, x_2, \dots$ con $r\,x_{i+1}\,x_i$ per ogni $i$.
2. Sia $\mathit{wf} : \mathrm{WellFounded}\,r$ e $F : (x : \alpha) \to ((y : \alpha) \to r\,y\,x \to C\,y) \to C\,x$. Allora la funzione $\mathit{fix}$, data da `Acc.rec` con il caso $\lambda x\,h\,\mathit{ih}.\,F\,x\,\mathit{ih}$ applicata alla dimostrazione $\mathit{wf}\,x$, soddisfa
$$ \mathit{fix}\,x = F\,x\,(\lambda y\,\_.\,\mathit{fix}\,y) $$
per ogni $x$, come uguaglianza proposizionale.
:::

::: proof
1. Usiamo `Acc.rec` in `Prop` con il motivo «nessuna successione discendente parte da $x$». Nel caso `intro x h ih`, una successione che parte da $x$ ha $r\,x_1\,x$, e $\mathit{ih}\,x_1$ afferma che nessuna successione discendente parte da $x_1$, ma $x_1, x_2, \dots$ è proprio una di queste.
2. Scriviamo $\phi\,x\,a = \mathrm{Acc.rec}\,(\lambda x\,h\,\mathit{ih}.\,F\,x\,\mathit{ih})\,a$ per $a : \mathrm{Acc}\,r\,x$, così che $\mathit{fix}\,x = \phi\,x\,(\mathit{wf}\,x)$. La regola ι di `Acc` dà $\phi\,x\,(\mathrm{intro}\,x\,h) \equiv F\,x\,(\lambda y\,p.\,\phi\,y\,(h\,y\,p))$. Dimostriamo $\phi\,x\,a = F\,x\,(\lambda y\,\_.\,\mathit{fix}\,y)$ per ogni $a : \mathrm{Acc}\,r\,x$ con un'analisi per casi su $a$ in `Prop`, e poi prendiamo $a = \mathit{wf}\,x$. Per $a = \mathrm{intro}\,x\,h$, le dimostrazioni $h\,y\,p$ e $\mathit{wf}\,y$ di `Acc r y` sono uguali per definizione, poiché l'irrilevanza delle dimostrazioni è una regola dell'uguaglianza definizionale di Lean. Quindi $\lambda y\,p.\,\phi\,y\,(h\,y\,p) \equiv \lambda y\,\_.\,\mathit{fix}\,y$, e la regola ι dà la tesi.
:::

::: lean prop:indt-acc
:::

L'equazione della parte 2 è un teorema, non un passo: la regola ι di `Acc` scatta solo su una dimostrazione `intro x h`, e $\mathit{wf}\,x$ può usare lemmi e assiomi che non si riducono a `intro`. Lean ha `WellFounded.fix` e l'equazione `WellFounded.fix_eq`, e la funzione `bits` qui sopra usa una variante per ℕ. A mano:

```lean
noncomputable def bits' : Nat → Nat :=
  WellFounded.fix (wellFounded_lt (α := Nat)) fun n r =>
    if h : n = 0 then 0 else r (n / 2) (Nat.div_lt_self (Nat.pos_of_ne_zero h) (by decide)) + 1
theorem bits'_eq (n : Nat) : bits' n = if n = 0 then 0 else bits' (n / 2) + 1 := by
  rw [bits', WellFounded.fix_eq]
  split <;> rfl
```

Qui `rfl` non riesce su `bits' 6 = 3`, ma quattro riscritture con `bits'_eq` e poi `decide` lo dimostrano: la ricorsione strutturale di `alt` si calcola nel kernel, mentre la ricorsione ben fondata di `bits'` solo tramite la sua equazione. Per questo Lean segna queste definizioni come irriducibili e preferisce la ricorsione strutturale. Il Capitolo 10 torna su `Acc`, che si può eliminare in qualsiasi `Sort` pur vivendo in `Prop`.
