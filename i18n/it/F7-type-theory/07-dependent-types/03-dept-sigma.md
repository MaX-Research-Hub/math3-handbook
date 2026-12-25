---
title: "tipi Σ"
source: content/F7-type-theory/07-dependent-types/03-dept-sigma.md
source_hash: "b2d2d09a"
translator: agent
reviewed_by: ""
---

Un vettore di una certa lunghezza è una coppia formata da un numero $n$ e un vettore del tipo $\mathrm{Vec}\,n$. Il prodotto $A \times B$ non può esprimerlo, poiché il suo secondo tipo è fisso. Il tipo Σ è il prodotto con una seconda parte dipendente.

::: definition def:dept-sigma (tipo Σ)
Sia $\Gamma \vdash A : \mathrm{Type}$ e $\Gamma, x : A \vdash B : \mathrm{Type}$. Il **tipo Σ** $\Sigma x{:}A.B$ è il tipo delle coppie $(a, b)$ con $a : A$ e $b : B[x := a]$. Le sue regole sono
$$ \dfrac{\Gamma \vdash A : \mathrm{Type} \quad \Gamma, x : A \vdash B : \mathrm{Type}}{\Gamma \vdash \Sigma x{:}A.B : \mathrm{Type}}\ \Sigma\mathrm{F} \qquad \dfrac{\Gamma \vdash a : A \quad \Gamma \vdash b : B[x := a]}{\Gamma \vdash (a, b) : \Sigma x{:}A.B}\ \Sigma\mathrm{I} $$
$$ \dfrac{\Gamma \vdash p : \Sigma x{:}A.B}{\Gamma \vdash \mathrm{fst}\,p : A}\ \Sigma\mathrm{E}_1 \qquad \dfrac{\Gamma \vdash p : \Sigma x{:}A.B}{\Gamma \vdash \mathrm{snd}\,p : B[x := \mathrm{fst}\,p]}\ \Sigma\mathrm{E}_2 $$
con le regole di calcolo $\mathrm{fst}\,(a, b) \to a$ e $\mathrm{snd}\,(a, b) \to b$. L'eliminatore dipendente è la regola
$$ \dfrac{\Gamma, z : \Sigma x{:}A.B \vdash C : \mathrm{Type} \quad \Gamma, x : A, y : B \vdash c : C[z := (x, y)] \quad \Gamma \vdash p : \Sigma x{:}A.B}{\Gamma \vdash \mathrm{rec}_{z.C}(x.y.c,\ p) : C[z := p]}\ \Sigma\mathrm{E} $$
con la regola di calcolo $\mathrm{rec}_{z.C}(x.y.c,\ (a, b)) \to c[x := a, y := b]$. In $\mathrm{rec}_{z.C}(x.y.c,\ p)$ la variabile $z$ è legata in $C$, e $x, y$ sono legate in $c$.
:::

::: lean def:dept-sigma
:::

Quando $x$ non è libera in $B$, il tipo Σ coincide con il prodotto $A \times B$. Il tipo della seconda proiezione usa la prima. Per $p : \Sigma n{:}\mathrm{Nat}.\,\mathrm{Vec}\,n$, $\mathrm{snd}\,p : \mathrm{Vec}\,(\mathrm{fst}\,p)$. La @fig:dept-sigma rappresenta un tipo Σ come una famiglia di tipi.

::: figure fig:dept-sigma {fig=f7-dept-sigma width=1.0}
Il tipo Σ $(n : \mathrm{Nat}) \times \mathrm{Fin}\,(n + 1)$ come famiglia di fibre su $\mathrm{Nat}$. Su ogni $n$ sta il tipo $\mathrm{Fin}\,(n + 1)$, rappresentato come una colonna dei suoi $n + 1$ termini. Un termine del tipo Σ è un punto di una colonna: la coppia $(3, 2)$ si trova nella colonna sopra $3$, e $\mathrm{fst}$ scende al suo punto di base.
:::

L'eliminatore $\Sigma\mathrm{E}$ definisce una funzione su tutte le coppie tramite il suo valore su $(x, y)$, con un tipo $C$ che può dipendere dalla coppia.

::: proposition prop:dept-projections (Proiezioni dall'eliminatore)
In un sistema con $\Sigma\mathrm{F}$, $\Sigma\mathrm{I}$ e $\Sigma\mathrm{E}$, definisci
$$ \mathrm{fst}\,p := \mathrm{rec}_{z.A}(x.y.x,\ p), \qquad \mathrm{snd}\,p := \mathrm{rec}_{z.B[x := \mathrm{fst}\,z]}(x.y.y,\ p). $$
Allora valgono le regole $\Sigma\mathrm{E}_1$ e $\Sigma\mathrm{E}_2$, e anche le loro regole di calcolo.
:::

::: proof
Per $\mathrm{fst}$ prendi $C = A$. La premessa per $c$ è $\Gamma, x : A, y : B \vdash x : A$, e la conclusione è $\mathrm{fst}\,p : A$, e $\mathrm{fst}\,(a, b) = \mathrm{rec}_{z.A}(x.y.x,\ (a, b)) \to x[x := a, y := b] = a$.

Per $\mathrm{snd}$ prendi $C = B[x := \mathrm{fst}\,z]$. La premessa per $c$ richiede $y : B[x := \mathrm{fst}\,(x, y)]$, e $\mathrm{fst}\,(x, y)$ si calcola in $x$, quindi questo tipo è uguale a $B$ a meno del calcolo. La conclusione è $\mathrm{snd}\,p : B[x := \mathrm{fst}\,p]$, e $\mathrm{snd}\,(a, b)$ si calcola in $b$ nello stesso modo.
:::

::: lean prop:dept-projections
:::

Il viceversa richiede la regola η: $p$ è uguale a $(\mathrm{fst}\,p, \mathrm{snd}\,p)$ a meno del calcolo (@exr:dept-elim-from-proj). Un tipo Σ con le proiezioni, oppure con l'eliminatore dipendente, è la somma forte.

Con le proposizioni come tipi, un termine di $\Sigma x{:}A.\,P\,x$ è una dimostrazione che esiste un $x$ tale che $P\,x$, e $\mathrm{fst}$ restituisce il suo testimone. La somma debole ha solo l'eliminatore con un tipo $C$ in cui $z$ non è libera. Con $C := A$ dà comunque $\mathrm{fst}$, ma non dà $\mathrm{snd}$.

Lean ha quattro tipi Σ, che differiscono nei sort delle loro due parti:

```lean
example : (n : Nat) × Vector Nat n := ⟨2, #v[0, 0]⟩
example : (n : Nat) ×' Vector Nat n := ⟨2, #v[0, 0]⟩
example : { n : Nat // n > 2 } := ⟨3, by decide⟩
example : ∃ n : Nat, n > 2 := ⟨3, by decide⟩
example (h : ∃ n : Nat, n > 2) : ∃ n : Nat, n > 1 :=
  h.elim fun n hn => ⟨n, by omega⟩
```

`Sigma` ha le due parti negli universi `Type u` e `Type v`, `PSigma` ha parti in qualsiasi sort, `Subtype` mette insieme un termine e una dimostrazione che lo riguarda, e `Exists` è esso stesso una proposizione. I primi tre sono somme forti. `Exists` è più debole di una somma debole: `Exists.elim` dà solo dimostrazioni di proposizioni, quindi non si può estrarre nemmeno il testimone.

::: proposition prop:dept-exists (Exists non ha prima proiezione)
In Lean non esiste una funzione `w : (∃ n : Nat, True) → Nat` tale che `w ⟨n, trivial⟩ = n` per ogni `n : Nat`.
:::

::: proof
In Lean due dimostrazioni qualsiasi di una proposizione sono uguali (@prop:typ-proof-irrelevance), quindi le dimostrazioni `⟨0, trivial⟩` e `⟨1, trivial⟩` di `∃ n : Nat, True` sono uguali. Se `w` esistesse, allora `0 = w ⟨0, trivial⟩ = w ⟨1, trivial⟩ = 1`, ma `0 ≠ 1` in `Nat`.
:::

::: lean prop:dept-exists
:::

Un `match` che restituisce il testimone come numero non funziona: il ricursore `Exists.casesOn` si può eliminare solo in `Prop` (@exr:dept-exists-snd).

::: check chk:dept-sigma
1. Quali sono i tipi delle due proiezioni di $(\mathrm{zero}, \mathrm{nil})$ in $\Sigma n{:}\mathrm{Nat}.\,\mathrm{Vec}\,n$?
2. Quale tra `Sigma`, `PSigma`, `Subtype` ed `Exists` ammette una proposizione come tipo della prima parte?
:::
