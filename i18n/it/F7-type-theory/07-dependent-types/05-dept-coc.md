---
title: "Il calcolo delle costruzioni"
source: content/F7-type-theory/07-dependent-types/05-dept-coc.md
source_hash: "bd0b0993"
translator: agent
reviewed_by: ""
---

Il vertice più alto del cubo ha tutte e tre le forme di dipendenza. Coquand e Huet lo introdussero come sistema unificato per programmi, proposizioni e dimostrazioni [@coquand1988], e la logica di Lean ne discende.

::: definition def:dept-coc (Calcolo delle costruzioni)
Il **calcolo delle costruzioni** $\lambda C$ è il sistema di tipi puro con i sort $*$ e $\square$, l'assioma $* : \square$, e le quattro regole $(*, *)$, $(\square, *)$, $(*, \square)$ e $(\square, \square)$.
:::

::: lean def:dept-coc
:::

In $\lambda C$ il sort $*$ ha il ruolo di `Prop`, e anche i tipi di dati come $\mathrm{Nat}$ vivono in $*$. La regola $(\square, *)$ rende $*$ impredicativo (@sec:sysf-impredicative): $\Pi P{:}*.\,P \to P$ quantifica su tutte le proposizioni, compresa sé stessa, ed è a sua volta una proposizione. Il `Prop` di Lean è impredicativo per la regola $(s, \mathrm{Prop}, \mathrm{Prop})$ della @fig:dept-pts, e i suoi universi `Type u` sono predicativi. I sort `LeanSorts` di `examples/F7/dept` mostrano la differenza:

```text
Π(P : Prop). P → P : Prop
Π(A : Type0). A → A : Type1
Π(A : Type0). Prop : Type1
```

Il Sistema F vive dentro $\lambda C$ (@prop:dept-system-f), e così pure la logica del secondo ordine. Un predicato su $A$ è un termine $P : A \to *$, per la regola $(*, \square)$, un predicato su predicati ha il genere $(A \to *) \to *$, per la regola $(\square, \square)$, e un quantificatore su predicati usa la regola $(\square, *)$. I connettivi hanno le codifiche del Sistema F (@sec:sysf-logic):
$$ \begin{gathered} \bot := \Pi C{:}*.\,C, \qquad A \wedge B := \Pi C{:}*.\,(A \to B \to C) \to C, \\ \exists x{:}A.\,P\,x := \Pi C{:}*.\,(\Pi x{:}A.\,P\,x \to C) \to C. \end{gathered} $$ {#eq:dept-hol}

Leibniz chiamava uguali due cose quando ogni proprietà dell'una è una proprietà dell'altra. In $\lambda C$ questa è una definizione:
$$ \mathrm{Eq} := \lambda A{:}*.\,\lambda x{:}A.\,\lambda y{:}A.\,\Pi P{:}A \to *.\,P\,x \to P\,y, \qquad \mathrm{refl} := \lambda A{:}*.\,\lambda x{:}A.\,\lambda P{:}A \to *.\,\lambda h{:}P\,x.\,h. $$ {#eq:dept-leibniz}
Il verificatore tipizza entrambi, con i loro vertici:

```text
λ(A : *). λ(x : A). λ(y : A). Π(P : A → *). P x → P y
  : Π(A : *). A → A → *
  in λC
λ(A : *). λ(x : A). λ(P : A → *). λ(h : P x). h
  : Π(A : *). Π(x : A). Π(P : A → *). P x → P x
  in λP2, λC
```

L'uguaglianza richiede tutte e quattro le regole: $A \to *$ usa $(*, \square)$, il quantificatore su $P$ usa $(\square, *)$, e il genere $\Pi A{:}*.\,A \to A \to *$ usa $(\square, \square)$. La riflessività è una dimostrazione, quindi non richiede $(\square, \square)$. In Lean, con `Prop` al posto di $*$:

```lean
namespace Dept
def Leibniz {A : Type} (x y : A) : Prop := ∀ P : A → Prop, P x → P y
theorem Leibniz.refl {A : Type} (x : A) : Leibniz x x := fun _ h => h
theorem Leibniz.trans {A : Type} {x y z : A} (h : Leibniz x y) (k : Leibniz y z) :
    Leibniz x z :=
  fun P px => k P (h P px)
end Dept
```

La simmetria richiede una proprietà scelta apposta (@exr:dept-leibniz).

::: theorem thm:dept-coc-sn (Normalizzazione forte del calcolo delle costruzioni) {lean="none: the proof of strong normalization for the calculus of constructions is long"}
Ogni termine che ha un tipo in $\lambda C$ è fortemente normalizzante.
:::

Enunciamo il teorema senza dimostrazione. La dimostrazione di Coquand e Huet estende i candidati di riducibilità del Capitolo 6 (@thm:girsn-girard) [@coquand1988]. Per la parte 1 del @thm:dept-cube, il teorema copre tutti e otto i vertici. Esso rende $\lambda C$ coerente, poiché nessun termine chiuso in forma normale ha tipo $\bot$ (@exr:dept-coquand1988), e rende decidibile la conversione (@sec:dept-checking).

::: check chk:dept-coc
1. $\Pi P{:}*.\,P$ è un termine di sort $*$ o di sort $\square$ in $\lambda C$?
2. Scrivi $A \vee B$ nello stile dell'@eq:dept-hol.
3. Quale regola di $\lambda C$ si usa per il genere di $\mathrm{Eq}\,A$?
:::
