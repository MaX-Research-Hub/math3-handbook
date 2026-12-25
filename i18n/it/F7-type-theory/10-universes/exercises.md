---
title: Esercizi
source: content/F7-type-theory/10-universes/exercises.md
source_hash: "b0eb4fcc"
translator: agent
reviewed_by: ""
---

::: exercise exr:univ-nat-prop {level=1}
Trova gli universi di `ℕ → Prop` e di `ℕ → ℕ → Prop` con la regola della @def:univ-imax. Quale di questi stampa Lean per `#check ℕ → Prop`?
:::

::: exercise exr:univ-poly-id {level=1}
Trova l'universo di `∀ α : Type, α → α`. Poi trova l'universo di `∀ α : Sort u, α → α` come espressione di livello e semplificala con la @prop:univ-imax-prop.
:::

::: exercise exr:univ-imax-1-0 {level=1}
Calcola $\mathrm{imax}\,1\,0$ e $\mathrm{imax}\,0\,1$. Per ciascuno, dai un tipo Π di Lean il cui universo sia `Sort` di quel livello.
:::

::: exercise exr:univ-constraint-fails {level=2}
Decidi ciascuna disuguaglianza con l'@alg:univ-levels. Per ciascuna che fallisce, dai una valutazione in cui fallisce.

1. $2 \le \max\,1\,(u + 1)$.
2. $\max\,u\,(v + 1) \le \mathrm{imax}\,u\,(v + 1)$.
3. $\mathrm{imax}\,u\,(\mathrm{imax}\,v\,w) \le \mathrm{imax}\,(\mathrm{imax}\,u\,v)\,w$.
:::

::: exercise exr:univ-ulift {level=2}
Dai gli universi di `ULift.{2} Bool`, `ULift.{0} (Type 1)` e `PLift (2 + 2 = 4)`. Scrivi le applicazioni tra `Bool` e `ULift.{2} Bool` in entrambe le direzioni, e indica per ciascuna andata e ritorno la regola che la fa valere con `rfl`.
:::

::: exercise exr:univ-or-large {level=2}
Sia `Ev : ℕ → Prop` con i costruttori `zero : Ev 0` e `add_two : (n : ℕ) → Ev n → Ev (n + 2)`, come nel Capitolo 8. Spiega perché la dimostrazione del @thm:univ-no-large-or non si applica a `Ev 4`. Lean assegna a `Ev.rec` un motivo in `Sort u`?
:::

::: exercise exr:univ-subsingleton-test {level=2}
Applica la @def:univ-subsingleton-elim a ciascuna dichiarazione e indica il motivo.

1. `inductive Box : Prop | mk : (p : Prop) → Box`
2. `inductive Wrap (a : Prop) : Prop | mk : (h : a) → Wrap a`
3. `inductive Pt (α : Type) : α → Prop | mk : (x : α) → Pt α x`
4. `inductive Sq (α : Type) : α → Prop | mk : (x : α) → (y : α) → Sq α x`
:::

::: exercise exr:univ-pand {level=2}
Definisci `POr (a b : Prop) : Prop` nello stile di `PAnd` della @prop:univ-prop-impredicative, e dimostra `POr a b ↔ a ∨ b`. Una dimostrazione di `POr a b` si può usare per calcolare un `Bool` che indica quale lato vale?
:::

::: exercise exr:univ-compute-levels {level=2 compute=true}
Le dichiarazioni `def Arr.{w, z} (α : Type w) (β : Type z) : Type (max w z) := α → β`, `def Fam.{w} : Type (w + 1) := Type w → Type w` e `def Pred.{w} (α : Sort w) : Type := α → Prop` richiedono ciascuna che l'universo del corpo sia quello dichiarato. Scrivi ciascuna richiesta come equazione tra livelli, ed esegui `univ -leq l -than m` in entrambe le direzioni su di essa. Quale dichiarazione Lean rifiuta, e con quale livello?
:::

::: exercise exr:univ-compute-hurkens {level=2 compute=true}
Esegui `univ -hurkens 20000 -every 1000`. Riporta la dimensione del termine all'inizio e ogni mille passi. La dimensione cresce da una riga all'altra? Che cosa dice l'uscita sul termine in λC, e perché?
:::

::: exercise exr:univ-lean-prop {level=2 lean=true}
Verifica in Lean `example : (∀ p : Prop, p → p) = (∀ p : Prop, p → p) := rfl` e `#check (∀ α : Type, α → α)`. Spiega perché il primo enunciato è un'equazione tra termini di `Prop`, e perché il tipo nel secondo non sta in `Type`.
:::

::: lean exr:univ-lean-prop
:::

::: exercise exr:univ-lean-lift {level=2 lean=true}
In Lean, `example (α : Type) : Type 1 := α` non funziona. Riparalo con `ULift`, e dimostra `∀ (p : Prop) (h₁ h₂ : p), h₁ = h₂` una volta con `proof_irrel` e una volta con `rfl`.
:::

::: lean exr:univ-lean-lift
:::

::: exercise exr:univ-imax-prop-proof {level=3}
Dimostra la @prop:univ-imax-prop. Poi mostra che $\mathrm{imax}$ non è associativa: trova i numeri naturali $a$, $b$ e $c$ tali che $\mathrm{imax}\,a\,(\mathrm{imax}\,b\,c) \ne \mathrm{imax}\,(\mathrm{imax}\,a\,b)\,c$. Mostra inoltre che $\mathrm{imax}\,a\,(\max\,b\,c) = \max\,(\mathrm{imax}\,a\,b)\,(\mathrm{imax}\,a\,c)$ per tutti gli $a$, $b$ e $c$.
:::

::: exercise exr:univ-level-decidable-proof {level=3}
Dimostra integralmente il @thm:univ-level-decidable. Mostra per induzione su $l$ che in un caso $Z$ la forma del passo 2 dell'@alg:univ-levels ha il valore di $l$ per ogni valutazione del caso. Poi dai la valutazione che confuta $l \le m$ quando il passo 3 fallisce.
:::

::: exercise exr:univ-subsingleton-proof {level=3}
Dimostra il @thm:univ-subsingleton. Poi mostra che per `h : a = a` e `x : C a`, il trasporto `h ▸ x` è uguale per definizione a `x`, e indica le due regole che la dimostrazione usa.
:::

::: exercise exr:univ-hurkens-steps {level=3}
Segui il @thm:univ-hurkens passo per passo. Verifica i quattro passi β dietro l'@eq:univ-sigma-tau, e dai il tipo di ciascuna sottoespressione di $\ell_1$. Quale regola di λU⁻ dà il tipo a $U$, e quale dà il tipo a $\mathcal{P}\mathcal{P}U \to U$?
:::

::: exercise exr:univ-girard1972 {level=4 source=girard1972}
La tesi di Girard del 1972 formalizza il paradosso di Burali-Forti nel suo sistema U, che ha i sort, gli assiomi e le regole di λU⁻ più una regola aggiuntiva, $(\triangle, *)$. Leggi la parte della tesi sul paradosso, e indica quale ordine risulta minore di sé stesso. Perché il termine di Hurkens non ha bisogno della regola $(\triangle, *)$?
:::

::: exercise exr:univ-hurkens1995 {level=4 source=hurkens1995}
L'articolo di Hurkens del 1995 costruisce un universo $U$ con applicazioni $\sigma$ e $\tau$ che soddisfano un'equazione, e poi dimostra e confuta che un punto di $U$ è ben fondato. Scrivi l'equazione nella notazione degli insiemi, e mostra che i termini dell'@eq:univ-hurkens-defs la soddisfano a meno di β.
:::
