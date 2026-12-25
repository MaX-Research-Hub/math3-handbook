---
title: Coercioni
source: content/F4-formal-mathematics/04-structures-and-classes/06-cls-coercions.md
source_hash: "50879ee0"
translator: agent
reviewed_by: ""
---

Su carta, un numero naturale è un numero reale, e $\mathbb{N} \subseteq \mathbb{Z} \subseteq \mathbb{Q} \subseteq \mathbb{R} \subseteq \mathbb{C}$. In Lean questi sono cinque tipi, e nessun termine appartiene a due di essi. Il numero naturale `3 : ℕ` e il numero reale `3 : ℝ` sono termini diversi. Quando un termine di un tipo viene usato dove è atteso un altro tipo, Lean inserisce una funzione tra i tipi. Questa sezione presenta tali funzioni e le tattiche che le fanno muovere dentro un enunciato.

## La freccia

```lean
#check fun (n : ℕ) => (n : ℝ)
set_option pp.coercions false in
#check fun (n : ℕ) => (n : ℝ)
#check @Nat.cast
```

```text
fun n => ↑n : ℕ → ℝ
fun n => n.cast : ℕ → ℝ
@Nat.cast : {R : Type u_1} → [NatCast R] → ℕ → R
```

L'annotazione di tipo `(n : ℝ)` richiede un numero reale. Il termine `n` è un numero naturale, quindi Lean inserisce `Nat.cast` e lo stampa come una freccia verso l'alto `↑n`. Con `pp.coercions false` Lean mostra la funzione. `Nat.cast` è la proiezione della classe `NatCast R`, quindi ogni tipo con un'istanza di `NatCast` ha la propria conversione da `ℕ`.

::: definition def:cls-coercion (Coercione) {lean="none: a step of the elaborator, not a declaration"}
Una **coercione** da un tipo $\alpha$ a un tipo $\beta$ è una funzione $\alpha \to \beta$ che Lean inserisce da sé quando un termine di tipo $\alpha$ viene usato dove è atteso un termine di tipo $\beta$. Lean la trova mediante ricerca di istanze, in classi come `Coe α β` e `NatCast β`, e la mostra come `↑`.
:::

I numeri di Mathlib formano una catena di conversioni di questo tipo. Con `pp.coercions false`, Lean le nomina tutte:

```lean
set_option pp.coercions false in
#check fun (n : ℕ) => (n : ℤ)
set_option pp.coercions false in
#check fun (z : ℤ) => (z : ℚ)
set_option pp.coercions false in
#check fun (q : ℚ) => (q : ℝ)
set_option pp.coercions false in
#check fun (x : ℝ) => (x : ℂ)
#check fun (n : ℕ) => ((n : ℤ) : ℚ)
```

```text
fun n => n.cast : ℕ → ℤ
fun z => z.cast : ℤ → ℚ
fun q => q.cast : ℚ → ℝ
fun x => Complex.ofReal x : ℝ → ℂ
fun n => ↑↑n : ℕ → ℚ
```

Le prime tre sono `Nat.cast`, `Int.cast` e `Rat.cast`, le proiezioni delle classi `NatCast`, `IntCast` e `RatCast`. L'ultima riga ha due frecce: un numero naturale passa a `ℤ` e poi a `ℚ`. Esiste anche una conversione diretta da `ℕ` a `ℚ`, e la @fig:cls-coercion-arrows mostra che le due vie coincidono.

::: figure fig:cls-coercion-arrows {fig=f4-cls-coercion-arrows width=1.0}
Le conversioni tra i tipi di numeri di Mathlib, con la funzione che Lean inserisce su ciascuna freccia. La freccia curva in alto è la conversione diretta da `ℕ` a `ℚ`, e quella in basso è la conversione diretta da `ℤ` a `ℝ`. Il lemma `Int.cast_natCast` dice che la prima coincide con il percorso attraverso `ℤ`, e `Rat.cast_intCast` dice che la seconda coincide con il percorso attraverso `ℚ`.
:::

```lean
#check @Int.cast_natCast
#check @Rat.cast_intCast
example (n : ℕ) : ((n : ℤ) : ℝ) = n := Int.cast_natCast n
```

```text
@Int.cast_natCast : ∀ {R : Type u_1} [inst : AddGroupWithOne R] (n : ℕ), ↑↑n = ↑n
@Rat.cast_intCast : ∀ {α : Type u_1} [inst : DivisionRing α] (n : ℤ), ↑↑n = ↑n
```

Queste sono equazioni, non definizioni, quindi una dimostrazione deve usarle. Su carta non vedi mai questo passaggio, poiché $\mathbb{N} \subseteq \mathbb{Z}$ rende i due membri lo stesso numero.

La classe generale è `Coe`, e la classe `CoeFun` fa sì che un termine si comporti come una funzione:

```lean
#check @Coe
#check @CoeFun
```

```text
Coe : semiOutParam (Sort u_1) → Sort u_2 → Sort (max (max 1 u_1) u_2)
CoeFun : (α : Sort u_1) → outParam (α → Sort u_2) → Sort (max (max 1 u_1) u_2)
```

Un'applicazione lineare `f : ℝ →ₗ[ℝ] ℝ` è una struttura, come mostrato nella Sezione 4.2, ma scrivi `f 3` come per una funzione. Lean inserisce la coercione `DFunLike.coe`, che estrae la funzione dalla struttura:

```lean
set_option pp.coercions false in
#check fun (f : ℝ →ₗ[ℝ] ℝ) => f 3
```

```text
fun f => DFunLike.coe f (OfNat.ofNat 3) : (ℝ →ₗ[ℝ] ℝ) → ℝ
```

Lo stesso meccanismo porta da un sottotipo al suo tipo base: per `x : {n : ℕ // Even n}`, il termine `(x : ℕ)` è `x.val`.

## Conversioni e operazioni

Un enunciato sui numeri naturali spesso richiede numeri reali nella sua dimostrazione, per dividere o per estrarre una radice. Allora ogni operazione dell'enunciato deve attraversare la conversione. L'addizione lo fa:

::: proposition prop:cls-cast-add (La conversione rispetta l'addizione) {lean="none: Mathlib's Nat.cast_add"}
Sia $R$ un tipo dotato di un'addizione, uno zero e un uno, che formano un monoide additivo con uno. Per tutti i numeri naturali $m$ e $n$, $\uparrow(m + n) = \uparrow m + \uparrow n$ in $R$.
:::

::: proof
La conversione è definita per ricorsione: $\uparrow 0 = 0$ e $\uparrow(n + 1) = \uparrow n + 1$. Usa l'induzione su $n$. Per $n = 0$, entrambi i membri sono $\uparrow m$, poiché $\uparrow 0 = 0$ e $0$ è l'elemento neutro a destra dell'addizione. Per il passo induttivo, $\uparrow(m + (n + 1)) = \uparrow((m + n) + 1) = \uparrow(m + n) + 1 = \uparrow m + \uparrow n + 1 = \uparrow m + \uparrow(n + 1)$, con l'ipotesi induttiva nel terzo passaggio e l'associatività nell'ultimo.
:::

Mathlib enuncia questo fatto come `Nat.cast_add`:

```lean
#check @Nat.cast_add
example (m n : ℕ) : ((m + n : ℕ) : ℝ) = m + n := Nat.cast_add m n
```

```text
@Nat.cast_add : ∀ {R : Type u_1} [inst : AddMonoidWithOne R] (m n : ℕ), ↑(m + n) = ↑m + ↑n
```

Esistono lemmi analoghi per il prodotto, le potenze, l'ordine e le altre conversioni. Raramente li nomini. La tattica `push_cast` li usa tutti per spingere le conversioni verso l'interno, verso le variabili. La tattica `norm_cast` le spinge verso l'esterno e chiude l'obiettivo se può farlo, e `exact_mod_cast h` chiude un obiettivo che è `h` a meno delle conversioni.

```lean
example (m n : ℕ) : ((m + n : ℕ) : ℝ) = m + n := by push_cast; ring
example (a b : ℕ) : ((a * b : ℕ) : ℝ) = (a : ℝ) * b := by norm_cast
example (m n : ℕ) (h : (m : ℝ) < n) : m < n := by exact_mod_cast h
```

Il terzo esempio è il caso più comune: un fatto dimostrato in `ℝ` viene riportato a `ℕ`. La conversione di un numero naturale è monotona e iniettiva, quindi `exact_mod_cast` può rimuoverla da entrambi i membri.

## Sottrazione

Un'operazione non attraversa la conversione. In `ℕ`, la sottrazione si ferma a zero, quindi `5 - 7 = 0`:

```lean
#eval ((5 - 7 : ℕ) : ℤ)
#eval (5 - 7 : ℤ)
```

```text
0
-2
```

La conversione di `b - a` è `↑b - ↑a` solo quando `a ≤ b`. `push_cast` usa questo fatto quando gli dai l'ipotesi:

```lean
example (a b : ℕ) (h : a ≤ b) : ((b - a : ℕ) : ℝ) = b - a := by push_cast [h]; ring
```

Senza l'ipotesi la conversione non si sposta, poiché l'enunciato può essere falso. Per $n = 0$, il membro di sinistra qui sotto è $-1$ e quello di destra è $0$:

```text
example (n : ℕ) : (n - 1 : ℤ) = ((n - 1 : ℕ) : ℤ) := by
  push_cast
```

```text
error: unsolved goals
n : ℕ
⊢ ↑n - 1 = ↑(n - 1)
```

L'obiettivo che resta è l'enunciato stesso, con la conversione di `n` spostata e la conversione di `n - 1` lasciata com'era. Quando un obiettivo con conversioni non si chiude, cerca per prima cosa una sottrazione o una divisione tra numeri naturali.

::: check chk:cls-coercions
1. Quale funzione inserisce Lean in `((n : ℤ) : ℚ)` per `n : ℕ`?
2. Perché `f 3` funziona per un'applicazione lineare `f`, che è una struttura?
3. Per `a b : ℕ`, quando è vero che `((b - a : ℕ) : ℝ) = b - a`?
:::
