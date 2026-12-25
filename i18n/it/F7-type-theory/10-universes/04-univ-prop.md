---
title: "Il Prop impredicativo"
source: content/F7-type-theory/10-universes/04-univ-prop.md
source_hash: "8146e3e8"
translator: agent
reviewed_by: ""
---

Per la @prop:univ-imax-prop, un tipo Π in `Prop` è una proposizione qualunque sia il suo dominio. Quindi `Prop` viola la regola della torre, per cui un quantificatore su un universo sale di livello. Questa sezione espone la regola, mostra che cosa se ne ricava e qual è il prezzo: la maggior parte delle proposizioni non può essere smontata per ottenere dati.

## Un universo che contiene i propri quantificatori

Un universo $U$ è un **universo impredicativo** se $\Pi x{:}A.\,B : U$ ogni volta che $B : U$ sotto $x : A$, per ogni tipo $A$ di ogni universo. Il sort $*$ del calcolo delle costruzioni è impredicativo per la regola $(\square, *)$ (@def:dept-coc), e `Prop` ne occupa il posto in Lean.

::: proposition prop:univ-prop-impredicative (Prop è impredicativo)
Se $\Gamma \vdash A : \mathrm{Sort}\,u$ e $\Gamma, x : A \vdash B : \mathrm{Prop}$, allora $\Gamma \vdash \Pi x{:}A.\,B : \mathrm{Prop}$, per ogni livello $u$. In particolare `∀ p : Prop, p → p` è una proposizione, e anche
```lean
def PAnd (a b : Prop) : Prop := ∀ c : Prop, (a → b → c) → c
```
con `PAnd a b ↔ a ∧ b` per ogni proposizione `a` e `b`.
:::

::: proof
Per la @def:univ-imax il tipo Π vive in `Sort (imax u 0)`, e $\mathrm{imax}\,u\,0 = 0$, quindi vive in `Prop`. Il corpo di `PAnd` è un tipo Π su `c : Prop` il cui codominio è una proposizione, quindi è una proposizione, benché `Prop : Type`. Per l'equivalenza, una dimostrazione `h` di `PAnd a b` dà `h (a ∧ b) And.intro : a ∧ b`. Viceversa, da `x : a` e `y : b` il termine `fun c k => k x y` dimostra `PAnd a b`.
:::

::: lean prop:univ-prop-impredicative
:::

La @fig:univ-prop mette a confronto le due specie di quantificatore.

::: figure fig:univ-prop {fig=f7-univ-prop width=1.0}
Dove finisce un tipo Π. A sinistra, `∀ α : Type, α → α` quantifica su `Type` e finisce in `Type 1`, un livello più in alto, disegnato con una freccia verso l'alto lungo la torre. A destra, `∀ α : Type, Nonempty α → Nonempty α` prende la variabile da `Type` e finisce in `Prop`, con una freccia verso il basso, e `∀ p : Prop, p → p` prende la variabile da `Prop` e vi resta, con un anello.
:::

## Il guadagno

Le codifiche del Capitolo 5 funzionano dentro `Prop`. I connettivi della @prop:sysf-connectives, con $A \wedge B = \forall X.\,(A \to B \to X) \to X$ e $\bot = \forall X.\,X$, diventano le proposizioni `PAnd a b` e `∀ c : Prop, c` di Lean, con le stesse dimostrazioni. Il Sistema F è il sistema λ2 del cubo, e λ2 sta dentro il calcolo delle costruzioni, quindi ogni tipo del Sistema F è una proposizione di `Prop`.

La regola permette anche a un enunciato di quantificare su tutti gli enunciati. Il principio del terzo escluso, `∀ p : Prop, p ∨ ¬p`, è una proposizione, quindi può essere un assioma o un'ipotesi come qualsiasi altra cosa.

## Il costo

Reynolds mostrò che i tipi del Sistema F non hanno un modello in cui ogni tipo sia l'insieme di tutti i suoi valori (@thm:sysf-reynolds). Per `Prop` Lean evita il problema: le dimostrazioni non portano informazioni, e un modello può leggere ogni proposizione come un insieme con al massimo un elemento. Un prodotto di questi insiemi ha al massimo un elemento, quindi lì la regola impredicativa è innocua. Questa lettura vieta una cosa: una funzione che manda le dimostrazioni di una proposizione in dati e distingue due dimostrazioni.

Il ricursore di un tipo induttivo manda i suoi termini in un motivo. Per un tipo in `Prop`, un motivo in `Sort u` con $u \ge 1$ manderebbe le dimostrazioni in dati. L'eliminazione di una proposizione induttiva in un universo diverso da `Prop` è un'**eliminazione grande**. Lean la consente solo per le proposizioni della @sec:univ-irrelevance. Per le altre, il motivo del ricursore deve stare in `Prop`: il tipo di `@Or.rec` che Lean stampa inizia con `∀ {a b : Prop} {motive : a ∨ b → Prop}`.

::: theorem thm:univ-no-large-or (Nessuna eliminazione grande per Or)
Aggiungiamo a Lean un ricursore per `Or` con un motivo in ogni sort e con le sue due regole ι. Allora `true ≡ false` in `Bool`, e ogni tipo ha un termine.
:::

::: proof
Sia `f : True ∨ True → Bool` il ricursore con motivo `fun _ => Bool` e casi `fun _ => true` e `fun _ => false`. Per le regole ι, `f (Or.inl trivial) ≡ true` e `f (Or.inr trivial) ≡ false`. Le due dimostrazioni `Or.inl trivial` e `Or.inr trivial` hanno lo stesso tipo, una proposizione, quindi sono uguali per definizione per l'irrilevanza delle dimostrazioni (@sec:univ-irrelevance). Quindi `true ≡ f (Or.inl trivial) ≡ f (Or.inr trivial) ≡ false`. Allora `rfl : true = false`, e la funzione `Bool.rec False True : Bool → Prop`, con motivo `fun _ => Prop`, manda `true` in `True` e `false` in `False`, quindi trasforma una dimostrazione di `True` in una dimostrazione di `False`. Da `False`, `False.rec` dà un termine di ogni tipo.
:::

::: lean thm:univ-no-large-or
:::

La dimostrazione usa solo l'irrilevanza delle dimostrazioni e due dimostrazioni chiuse distinte. Con la sola irrilevanza proposizionale (@prop:typ-proof-irrelevance) si ottiene `true = false` con `congrArg f`, e la conclusione è la stessa. Il Capitolo 8 ha incontrato lo stesso argomento per `Or` in `Type` (@exr:indt-paulinmohring1993). Quindi Lean deve scegliere: o le dimostrazioni sono irrilevanti, oppure le proposizioni con due costruttori si possono eliminare in `Type`. Sceglie l'irrilevanza.

::: check chk:univ-prop
1. In quale universo sta `∀ α : Type 3, Nonempty α`?
2. Scrivi `∃ x, p x` come proposizione impredicativa, nello stile di `PAnd`.
:::
