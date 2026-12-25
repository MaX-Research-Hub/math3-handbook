---
title: "La logica del secondo ordine come tipi"
source: content/F7-type-theory/05-system-f/04-sysf-logic.md
source_hash: "047c180c"
translator: agent
reviewed_by: ""
---

Nel Capitolo 3 abbiamo letto i tipi semplici come formule e i termini come dimostrazioni. La stessa lettura del Sistema F dà una logica in cui una variabile di tipo $X$ è una variabile proposizionale e $\forall X.A$ dice che $A$ vale per ogni proposizione $X$.

## La logica

La **logica proposizionale del secondo ordine** ha le formule della @def:sysf-types, con $X, Y, \dots$ lette come variabili proposizionali. Le sue regole in deduzione naturale sono quelle per $\to$ del Capitolo 3 più due per $\forall$. Da $A$, con $X$ non libera in nessuna ipotesi aperta, deduci $\forall X.A$, e da $\forall X.A$ deduci $A[X := B]$ per ogni formula $B$. Queste sono le regole di tipizzazione del Sistema F con i termini cancellati. La condizione di ${\forall}\mathrm{I}$ è la condizione sulla variabile propria di F2 (@def:fnd-eigenvariable), per una variabile che percorre le proposizioni. La dimostrazione del @thm:cuho-curry-howard funziona con le due nuove regole: una formula $A$ è deducibile dalle ipotesi $B_1, \dots, B_k$ esattamente quando esiste un termine $M$ tale che $x_1 : B_1, \dots, x_k : B_k \vdash M : A$.

L'istanza $B$ in ${\forall}\mathrm{E}$ può essere una formula qualsiasi, anche una che contiene $\forall X.A$ stessa (@sec:sysf-impredicative).

## I connettivi

La logica ha solo $\to$ e $\forall$. Gli altri connettivi sono i tipi della @def:sysf-encoding, letti come formule: $A \wedge B$ è il prodotto, $A \vee B$ la somma e $\bot$ il tipo vuoto. In più c'è il quantificatore esistenziale:
$$ \exists Y.A = \forall X.(\forall Y.A \to X) \to X, \qquad X \text{ non libera in } A. $$
Ogni definizione dice a che cosa serve il connettivo. Una dimostrazione di $A \vee B$ è un modo di dimostrare un qualsiasi $X$ a partire da una dimostrazione di $X$ da $A$ e una dimostrazione di $X$ da $B$. Una dimostrazione di $\exists Y.A$ dimostra un qualsiasi $X$ che segue da $A$ per un $Y$ arbitrario.

::: proposition prop:sysf-connectives (Connettivi definiti)
Con queste definizioni, le regole di introduzione ed eliminazione di $\wedge$, $\vee$, $\bot$ ed $\exists$ sono deducibili nel Sistema F. In termini:
1. Se $\Gamma \vdash M : A$ e $\Gamma \vdash N : B$, allora $\Gamma \vdash \Lambda X.\lambda k{:}A \to B \to X.k\,M\,N : A \wedge B$. Se $\Gamma \vdash P : A \wedge B$, allora $\Gamma \vdash P\,[A]\,(\lambda a{:}A.\lambda b{:}B.a) : A$, e $B$ nello stesso modo.
2. Se $\Gamma \vdash M : A$, allora $\Gamma \vdash \Lambda X.\lambda f{:}A \to X.\lambda g{:}B \to X.f\,M : A \vee B$, e $B$ nello stesso modo. Se $\Gamma \vdash P : A \vee B$, $\Gamma, x : A \vdash N_1 : C$ e $\Gamma, y : B \vdash N_2 : C$, allora $\Gamma \vdash P\,[C]\,(\lambda x{:}A.N_1)\,(\lambda y{:}B.N_2) : C$.
3. Se $\Gamma \vdash P : \bot$, allora $\Gamma \vdash P\,[C] : C$.
4. Se $\Gamma \vdash M : A[Y := B]$, allora $\Gamma \vdash \Lambda X.\lambda k{:}(\forall Y.A \to X).k\,[B]\,M : \exists Y.A$. Se $\Gamma \vdash P : \exists Y.A$ e $\Gamma, y : A \vdash N : C$ con $Y$ non libera in $\Gamma$ o in $C$, allora $\Gamma \vdash P\,[C]\,(\Lambda Y.\lambda y{:}A.N) : C$.

Le deviazioni del Capitolo 3 si riducono per $\beta$ e $\beta\forall$; per $\exists$, l'eliminazione di un'introduzione si riduce a $N[Y := B][y := M]$.
:::

::: proof
Scegliamo la variabile legata $X$ in modo che non sia libera in $\Gamma$, $A$, $B$, $C$, $M$ e $N$. Nella parte 1, $k\,M\,N : X$ nel contesto $\Gamma, k : A \to B \to X$; allora ${\to}\mathrm{I}$ e ${\forall}\mathrm{I}$ danno $A \wedge B$, poiché $X \notin \operatorname{FTV}(\Gamma)$. L'istanza $P\,[A]$ ha tipo $(A \to B \to A) \to A$. La parte 2 è uguale, con $A \to X$ e $B \to X$, e l'istanza $P\,[C]$ di tipo $(A \to C) \to (B \to C) \to C$. La parte 3 è una sola ${\forall}\mathrm{E}$. Nella parte 4, $k\,[B] : A[Y := B] \to X$, quindi $k\,[B]\,M : X$. Per l'eliminazione, $\Gamma \vdash \lambda y{:}A.N : A \to C$, e ${\forall}\mathrm{I}$ si applica, poiché $Y$ non è libera in $\Gamma$, e dà $\Lambda Y.\lambda y{:}A.N : \forall Y.A \to C$, dato che $Y$ non è libera in $C$. L'istanza $P\,[C]$ ha tipo $(\forall Y.A \to C) \to C$.

Per le riduzioni di $\wedge$ e $\vee$, vedi la @sec:sysf-encodings. Per $\exists$, il termine $(\Lambda X.\lambda k.k\,[B]\,M)\,[C]\,(\Lambda Y.\lambda y{:}A.N)$ compie un passo $\beta\forall$ e un passo $\beta$ fino a $(\Lambda Y.\lambda y{:}A.N)\,[B]\,M$, poi un passo $\beta\forall$ e un passo $\beta$ fino a $N[Y := B][y := M]$.
:::

::: lean prop:sysf-connectives
:::

Le definizioni danno le regole e le riduzioni delle deviazioni, ma non ogni equazione che un tipo prodotto potrebbe avere. Per una variabile $p$ di tipo $A \wedge B$, la coppia di $\mathrm{fst}\,p$ e $\mathrm{snd}\,p$ ha forma normale $\Lambda X.\lambda k.k\,(p\,[A]\,(\lambda a.\lambda b.a))\,(p\,[B]\,(\lambda a.\lambda b.b))$, con i tipi di $k$, $a$ e $b$ omessi. Questa forma non è $p$, quindi per il @thm:sysf-church-rosser non è $\beta$-uguale a $p$.

La formula $\bot = \forall X.X$ dice che ogni proposizione vale. Un termine chiuso in forma normale di quel tipo sarebbe $\Lambda X.N$ con $\vdash N : X$ e $N$ chiuso e in forma normale, quindi $N$ sarebbe una $\lambda$ o una $\Lambda$, e nessuna delle due ha tipo $X$. Quindi $\bot$ non ha termini chiusi in forma normale. Quando il Capitolo 6 mostrerà che ogni termine ha una forma normale, ne verrà la coerenza della logica proposizionale del secondo ordine, come dalla @prop:cuho-consistency per la logica del Capitolo 3.

## Le stesse definizioni in Lean

In Lean una proposizione può quantificare su tutte le proposizioni (@sec:sysf-impredicative). Possiamo quindi scrivere le definizioni in Lean e dimostrarne l'equivalenza con i connettivi di Lean senza assiomi:

```lean
def ImpAnd (A B : Prop) : Prop := ∀ C : Prop, (A → B → C) → C
def ImpFalse : Prop := ∀ C : Prop, C

theorem impAnd_iff (A B : Prop) : ImpAnd A B ↔ A ∧ B :=
  Iff.intro (fun h => h (A ∧ B) (fun a b => ⟨a, b⟩))
    (fun ⟨a, b⟩ _ k => k a b)

theorem impFalse_iff : ImpFalse ↔ False :=
  Iff.intro (fun h => h False) (fun h => h.elim)

#print axioms impAnd_iff  -- does not depend on any axioms
```

La prima direzione di `impAnd_iff` è l'istanza in $C = A \wedge B$, con la coppia come argomento.

::: check chk:sysf-logic
1. Scrivi il termine di tipo $A \wedge B \to B \wedge A$ con le definizioni qui sopra.
2. Trova un termine chiuso di tipo $\exists Y.Y$, e spiega perché questa formula vale.
3. Perché $Y$ non deve essere libera in $C$ nell'eliminazione di $\exists$?
:::
