---
title: Aritmetica degli ordinali in Lean
source: content/F3-set-theory/05-ordinal-arithmetic/08-oar-lean.md
source_hash: "5e3a6693"
translator: agent
reviewed_by: ""
---

Questa sezione mostra come Mathlib enuncia l'aritmetica di questo capitolo. Come in F1, puoi leggerla senza eseguire Lean, e il testo spiega ogni riga. Tutti i listati sono stati verificati con Lean 4 e Mathlib.

Gli ordinali di Mathlib sono i buoni ordinamenti a meno di isomorfismo, come nella @sec:wo-lean. Mathlib definisce la somma e il prodotto come i tipi degli ordini della @def:oar-ordered-sum e della @def:oar-ordered-product, e dimostra le equazioni di ricorsione della @def:oar-addition e della @def:oar-multiplication come teoremi. Quindi passa dai disegni degli ordini alla ricorsione, il contrario di quello che facciamo noi. Mathlib scrive $\omega$ come `ω`, una notazione per `Ordinal.omega0`, che la riga `open Ordinal in` rende disponibile.

## Addizione

```lean
open Ordinal in
example {α β : Type} (r : α → α → Prop) (s : β → β → Prop)
    [IsWellOrder α r] [IsWellOrder β s] :
    type (Sum.Lex r s) = type r + type s :=
  type_sum_lex r s

open Ordinal in
example : (1 : Ordinal) + ω = ω := one_add_omega0

open Ordinal in
example : (1 : Ordinal) + ω ≠ ω + 1 := by
  rw [one_add_omega0]
  exact (Order.lt_add_one_iff.mpr le_rfl).ne

example (a b c : Ordinal) (h : a + b = a + c) : b = c :=
  add_left_cancel h
```

Il tipo `α ⊕ β` contiene una copia di `α` e una copia di `β`. L'ordine `Sum.Lex r s` usa `r` sulla prima copia e `s` sulla seconda, e pone ogni elemento della prima copia sotto ogni elemento della seconda. Quindi il primo esempio è la @prop:oar-add-type. Il secondo e il terzo esempio sono $1 + \omega = \omega \ne \omega + 1$. Nel terzo, `rw` trasforma $1 + \omega$ in $\omega$, e l'obiettivo diventa $\omega \ne \omega + 1$. Il lemma `Order.lt_add_one_iff` dice che $a < b + 1$ esattamente quando $a \le b$. Con `le_rfl`, la dimostrazione di $\omega \le \omega$, si ottiene $\omega < \omega + 1$, e `.ne` trasforma una disuguaglianza stretta in $\ne$. L'ultimo esempio è la cancellazione a sinistra, il punto 4 della @prop:oar-add-laws. Mathlib la dimostra una volta sola per tutte le strutture ordinate di questo tipo, ed è per questo che il nome non ha `Ordinal.` davanti.

## Moltiplicazione

```lean
open Ordinal in
example {α β : Type} (r : α → α → Prop) (s : β → β → Prop)
    [IsWellOrder α r] [IsWellOrder β s] :
    type (Prod.Lex s r) = type r * type s :=
  type_prod_lex r s

open Ordinal in
example : (2 : Ordinal) * ω = ω :=
  mul_omega0 (by norm_num) (ofNat_lt_omega0 2)

open Ordinal in
example : ω * 2 = ω + ω := Ordinal.mul_two ω

example (a b c : Ordinal) : a * (b + c) = a * b + a * c := mul_add a b c
```

L'ordine `Prod.Lex s r` sulle coppie in `β × α` confronta le prime coordinate con `s`, e poi le seconde coordinate con `r`. Il suo tipo è $\operatorname{type}(r) \cdot \operatorname{type}(s)$, con i fattori nell'ordine inverso rispetto alle coordinate. Questa è la @prop:oar-mul-type, dove $A \otimes B$ confronta anch'esso la coordinata in $B$ per prima. Il lemma `mul_omega0` dice che $a \cdot \omega = \omega$ per $0 < a < \omega$, e le sue due ipotesi per $a = 2$ derivano da `norm_num` e `ofNat_lt_omega0`. Il terzo esempio è $\omega \cdot 2 = \omega + \omega$, che non è $\omega$. L'ultimo è la distributività a sinistra, il punto 3 della @prop:oar-mul-laws. Mathlib non ha la distributività a destra per gli ordinali, perché è falsa.

## Elevazione a potenza

```lean
open Ordinal in
example (a : Ordinal) : a ^ (0 : Ordinal) = 1 := opow_zero a

open Ordinal in
example (a b : Ordinal) : a ^ (b + 1) = a ^ b * a := opow_add_one a b

open Ordinal in
example {a b : Ordinal} (ha : a ≠ 0) (hb : Order.IsSuccLimit b) :
    a ^ b = ⨆ x : Set.Iio b, a ^ x.1 :=
  opow_limit ha hb

open Ordinal in
example : (2 : Ordinal) ^ ω = ω := ofNat_opow_omega0 2

open Ordinal in
example (a b c : Ordinal) : a ^ (b + c) = a ^ b * a ^ c := opow_add a b c

open Ordinal in
example (a b c : Ordinal) : a ^ (b * c) = (a ^ b) ^ c := opow_mul a b c
```

I primi tre esempi sono i tre casi della @def:oar-exponentiation. Il caso successore è `opow_add_one`. Mathlib lo enuncia anche come `Ordinal.opow_succ`, con `Order.succ b` al posto di `b + 1`, ma ora segnala quel nome come superato. Nel caso limite, `Set.Iio b` è l'insieme degli ordinali minori di `b`, e `⨆ x : Set.Iio b, a ^ x.1` è l'estremo superiore di $a^x$ su quegli $x$. L'ipotesi $a \ne 0$ serve perché $0^\lambda = 0$ non è l'estremo superiore dei valori $0^x$, che includono $0^0 = 1$. Il quarto esempio è $2^\omega = \omega$, e gli ultimi due sono i punti 2 e 3 della @prop:oar-exp-laws.

## Divisione e forma normale

```lean
open Ordinal in
example (a b : Ordinal) : b * (a / b) + a % b = a := div_add_mod a b

open Ordinal in
example (a b : Ordinal) (hb : b ≠ 0) : a % b < b := mod_lt a hb

open Ordinal in
example (b o : Ordinal) :
    (CNF b o).foldr (fun p r ↦ b ^ p.1 * p.2 + r) 0 = o :=
  CNF.foldr b o

open Ordinal in
example : CNF ω (ω ^ (2 : Ordinal) * 2 + 3) = [(2, 2), (0, 3)] := by
  have h3 : (3 : Ordinal) < ω := ofNat_lt_omega0 3
  rw [CNF.opow_mul_add one_lt_omega0 (by norm_num) (ofNat_lt_omega0 2)
      (h3.trans_le (left_le_opow ω (by norm_num)))]
  rw [CNF.of_lt (by norm_num) h3]
```

I primi due esempi sono il @thm:oar-division: `a / b` è il quoziente $q$ e `a % b` è il resto $r$ di $a = b \cdot q + r$. La funzione `CNF b o` restituisce la forma normale in base $b$ di $o$ come una lista di coppie $(\beta_i, c_i)$, gli esponenti e i coefficienti della @def:oar-normal-form. Il terzo esempio dice che dalla lista si riottiene $o$: `foldr` scorre la lista da destra, e aggiunge $b^{\beta_i} \cdot c_i$ davanti alla somma ottenuta fin lì. Questa è la parte di esistenza del @thm:oar-cantor-normal-form.

L'ultimo esempio calcola la forma normale di $\omega^2 \cdot 2 + 3$. Il lemma `CNF.opow_mul_add` dice che la forma di $b^e \cdot c + r$, per $0 < c < b$ e $r < b^e$, è la coppia $(e, c)$ davanti alla forma di $r$. Le sue quattro ipotesi sono $1 < \omega$, $2 \ne 0$, $2 < \omega$ e $3 < \omega^2$. Il lemma `CNF.of_lt` dà poi la forma $[(0, 3)]$ del numero $3 < \omega$. L'esponente è scritto `(2 : Ordinal)`; un `2` semplice sarebbe un numero naturale, e il lemma non corrisponderebbe.

## Che cosa non c'è in Mathlib

Mathlib ha i numeri epsilon, come `Ordinal.epsilon` nel file sulle funzioni di Veblen, con `ε₀` per $\varepsilon_0$. Ha anche un tipo `NONote` di notazioni per gli ordinali minori di $\varepsilon_0$ in forma normale di Cantor, con il confronto, la somma e il prodotto della @sec:oar-computing. Non ha la notazione ereditaria in base $b$ né le successioni di Goodstein, quindi il @thm:oar-goodstein non è in Mathlib.
