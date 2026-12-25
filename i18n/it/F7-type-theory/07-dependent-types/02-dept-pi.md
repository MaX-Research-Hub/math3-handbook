---
title: "I tipi Π"
source: content/F7-type-theory/07-dependent-types/02-dept-pi.md
source_hash: "1a53a24f"
translator: agent
reviewed_by: ""
---

Con i tipi dipendenti un tipo può contenere variabili, quindi oltre a $\Gamma \vdash t : A$ (@def:stlc-typing) un giudizio $\Gamma \vdash A : \mathrm{Type}$ afferma che $A$ è un tipo nel contesto $\Gamma$. Un contesto $x_1 : A_1, \dots, x_n : A_n$ dichiara ogni variabile una sola volta, e ogni $A_i$ è un tipo nel contesto che lo precede, quindi $A_i$ può contenere $x_1, \dots, x_{i-1}$.

::: definition def:dept-pi (Tipo Π)
Sia $\Gamma \vdash A : \mathrm{Type}$ e sia $B$ un tipo nel contesto $\Gamma, x : A$. Il **tipo Π** $\Pi x{:}A.B$ è il tipo delle funzioni che mandano ogni $a : A$ in un termine di $B[x := a]$. Le sue regole di formazione, introduzione ed eliminazione sono
$$ \begin{gathered} \dfrac{\Gamma \vdash A : \mathrm{Type} \quad \Gamma, x : A \vdash B : \mathrm{Type}}{\Gamma \vdash \Pi x{:}A.B : \mathrm{Type}}\ \Pi\mathrm{F} \qquad \dfrac{\Gamma, x : A \vdash b : B}{\Gamma \vdash \lambda x{:}A.b : \Pi x{:}A.B}\ \Pi\mathrm{I} \\[8pt] \dfrac{\Gamma \vdash f : \Pi x{:}A.B \quad \Gamma \vdash a : A}{\Gamma \vdash f\,a : B[x := a]}\ \Pi\mathrm{E} \end{gathered} $$
e la sua regola di calcolo è la regola β $(\lambda x{:}A.b)\,a \to_\beta b[x := a]$. La variabile $x$ è legata in $B$ e in $b$.
:::

::: lean def:dept-pi
:::

La @fig:dept-pi mette le quattro regole una accanto all'altra. In $\Pi\mathrm{E}$ il tipo di $f\,a$ dipende dall'argomento $a$, non solo dal suo tipo. Per $\mathrm{cons}$ e l'argomento $\mathrm{succ}\,\mathrm{zero}$, essa dà
$$ \mathrm{cons}\,(\mathrm{succ}\,\mathrm{zero}) : \mathrm{Nat} \to \mathrm{Vec}\,(\mathrm{succ}\,\mathrm{zero}) \to \mathrm{Vec}\,(\mathrm{succ}\,(\mathrm{succ}\,\mathrm{zero})). $$

::: figure fig:dept-pi {fig=f7-dept-pi width=1.0}
Le regole di formazione, introduzione, eliminazione e calcolo del tipo Π. La striscia in basso mostra il caso in cui $x$ non è libera in $B$: il tipo Π è la freccia, con le regole del calcolo con tipi semplici.
:::

L'ordine di un contesto conta: in $n : \mathrm{Nat}, v : \mathrm{Vec}\,n$ le dichiarazioni non possono cambiare posto. Finché la @sec:dept-cube non enuncia la regola di conversione, due tipi uguali a meno del calcolo contano come lo stesso tipo.

::: proposition prop:dept-arrow (La freccia è un tipo Π)
Sia $x$ una variabile non libera in $B$ e scrivi $A \to B$ per $\Pi x{:}A.B$. Allora le regole $\Pi\mathrm{F}$, $\Pi\mathrm{I}$ e $\Pi\mathrm{E}$ per $A \to B$ sono le regole del tipo funzione, e le regole $\to\mathrm{I}$ e $\to\mathrm{E}$ del calcolo con tipi semplici ne sono istanze.
:::

::: proof
Poiché $x$ non è libera in $B$, la sostituzione $B[x := a]$ è $B$. Quindi $\Pi\mathrm{E}$ deduce $f\,a : B$ da $f : A \to B$ e $a : A$, che è $\to\mathrm{E}$. La regola $\Pi\mathrm{I}$ deduce $\lambda x{:}A.b : A \to B$ da $\Gamma, x : A \vdash b : B$, che è $\to\mathrm{I}$. In $\Pi\mathrm{F}$ il tipo $B$ non usa $x$, quindi la premessa $\Gamma, x : A \vdash B : \mathrm{Type}$ vale esattamente quando vale $\Gamma \vdash B : \mathrm{Type}$. Questo usa l'indebolimento e il rafforzamento, che toglie una dichiarazione non usata, che valgono in tutti i sistemi di questo capitolo [@barendregt1992].
:::

::: lean prop:dept-arrow
:::

In Lean, `(x : A) → B x` è $\Pi x{:}A.B$, e `∀ n : Nat, P n` è lo stesso termine di `(n : Nat) → P n` (@sec:typ-dependent):

```lean
example : (∀ n : Nat, n + 0 = n) = ((n : Nat) → n + 0 = n) := rfl
example (P : Nat → Prop) (h : ∀ n, P n) : P 3 := h 3
```

Quindi con proposizioni come tipi (@def:typ-propositions-as-types) il quantificatore universale è un tipo Π con codominio in `Prop`.

::: proposition prop:dept-forall-rules (Le regole per ∀ sono le regole per Π)
Sia $A$ un tipo e sia $P$ una famiglia di proposizioni su $A$, in modo che $\Gamma, x : A \vdash P\,x : \mathrm{Prop}$. Leggi $\forall x{:}A.\,P\,x$ come $\Pi x{:}A.\,P\,x$ e una dimostrazione come un termine della proposizione. Allora la regola ${\forall}\mathrm{E}$ della @def:fnd-forall-rules è $\Pi\mathrm{E}$, e la regola ${\forall}\mathrm{I}$, con la sua condizione sulla variabile propria (@def:fnd-eigenvariable), è $\Pi\mathrm{I}$.
:::

::: proof
Per $f : \Pi x{:}A.\,P\,x$ e $a : A$, la regola $\Pi\mathrm{E}$ dà $f\,a : P\,a$, che è ${\forall}\mathrm{E}$. La sostituzione evita la cattura (@sec:ulc-substitution), quindi il termine è sempre sostituibile.

Per ${\forall}\mathrm{I}$, sia $b$ una dimostrazione di $P\,x$ nel contesto $\Gamma, x : A$. Le sue ipotesi aperte sono variabili di dimostrazione $h : C$ in $\Gamma$, e $x$ viene dopo tutto $\Gamma$, quindi $x$ non è libera in alcun $C$: questa è la condizione sulla variabile propria. Allora $\Pi\mathrm{I}$ dà $\lambda x{:}A.b : \Pi x{:}A.\,P\,x$. Viceversa, se $x$ è libera in un'ipotesi aperta $h : C$, allora $x$ è dichiarata prima di $h$, e $\Pi\mathrm{I}$ lega solo l'ultima variabile del contesto. Quindi la regola non può legare $x$, come esige la condizione sulla variabile propria.
:::

::: lean prop:dept-forall-rules
:::

::: check chk:dept-pi
1. Trova il tipo di $\mathrm{cons}\,\mathrm{zero}\,\mathrm{zero}\,\mathrm{nil}$, indicando ogni uso di $\Pi\mathrm{E}$.
2. $\Pi n{:}\mathrm{Nat}.\,\mathrm{Vec}\,n \to \mathrm{Nat}$ è un tipo freccia?
3. Perché non può comparire il contesto $v : \mathrm{Vec}\,n, n : \mathrm{Nat}$?
:::
