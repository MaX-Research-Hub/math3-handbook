---
title: Logica classica e controllo
source: content/F7-type-theory/03-curry-howard/07-cuho-classical.md
source_hash: "107afb71"
translator: agent
reviewed_by: ""
---

La logica intuizionistica è una parte della logica classica: ha meno teoremi. Questa sezione mostra che si può leggere anche al contrario, come una logica che contiene quella classica attraverso una traduzione. Dice poi che cosa dovrebbe fare un termine di prova per la RAA e che cosa fa invece Lean.

## La traduzione della doppia negazione

In logica classica $\neg\neg A$ e $A$ sono equivalenti, ma in logica intuizionistica $\neg\neg A$ è più debole: dice che $A$ non può essere confutata, non che esiste una costruzione di $A$. La traduzione inserisce le doppie negazioni in una formula nei punti in cui il ragionamento classico ne ha bisogno.

::: definition def:cuho-negative (Traduzione negativa)
La **traduzione negativa** $A^{\mathrm{N}}$ di una formula $A$ è definita per induzione su $A$:
$$ \begin{gathered} p^{\mathrm{N}} = \neg\neg p, \qquad \bot^{\mathrm{N}} = \bot, \qquad (A \wedge B)^{\mathrm{N}} = A^{\mathrm{N}} \wedge B^{\mathrm{N}}, \\ (A \to B)^{\mathrm{N}} = A^{\mathrm{N}} \to B^{\mathrm{N}}, \qquad (A \vee B)^{\mathrm{N}} = \neg(\neg A^{\mathrm{N}} \wedge \neg B^{\mathrm{N}}). \end{gathered} $$
Per un insieme $\Gamma$ di formule, $\Gamma^{\mathrm{N}}$ è l'insieme delle traduzioni delle sue formule.
:::

::: lean def:cuho-negative
:::

La traduzione conserva $\wedge$ e $\to$, e nel risultato non c'è nessuna $\vee$. Una disgiunzione diventa l'enunciato che i due membri non possono essere entrambi confutati, che è il significato classico di $\vee$ senza nessuna affermazione su quale membro valga. Poiché $\neg A$ è $A \to \bot$, $(\neg A)^{\mathrm{N}} = \neg A^{\mathrm{N}}$. Gödel e Gentzen trovarono la traduzione in modo indipendente nel 1933 [@sorensen2006]. Il pacchetto la calcola:

```go file=examples/F7/cuho/kripke.go region=cuho-negative
// Negative gives the double negation translation of Gödel and Gentzen: p becomes ¬¬p, ⊥ stays, ∧ and → are kept,
// and A ∨ B becomes ¬(¬A' ∧ ¬B'), where A' and B' are the translations of A and B.
func Negative(a *Prop) *Prop {
    switch a.Kind {
    case Atom:
        return Not(Not(a))
    case Bot:
        return a
    case Imp:
        return Im(Negative(a.A), Negative(a.B))
    case And:
        return Cj(Negative(a.A), Negative(a.B))
    }
    return Not(Cj(Not(Negative(a.A)), Not(Negative(a.B))))
}
```

La traduzione del terzo escluso $p \vee \neg p$ è $\neg(\neg\neg\neg p \wedge \neg\neg\neg\neg p)$, e la ricerca della @sec:cuho-inhabitation trova il termine
$$ \begin{aligned} &\lambda x_1{:}\neg\neg\neg p \wedge \neg\neg\neg\neg p.\operatorname{fst} x_1 \\ &\quad (\lambda x_2{:}\neg p.x_2(\operatorname{abort}_p(\operatorname{snd} x_1 (\lambda x_3{:}\neg\neg p.x_3(\lambda x_4{:}p.x_2 x_4))))). \end{aligned} $$
La traduzione di $\neg\neg p \to p$ è $\neg\neg\neg\neg p \to \neg\neg p$, con il termine $\lambda x_1{:}\neg\neg\neg\neg p.\lambda x_2{:}\neg p.x_2(\operatorname{abort}_p(x_1(\lambda x_3{:}\neg\neg p.x_3(\lambda x_4{:}p.x_2 x_4))))$.

Il passo che fa funzionare la traduzione è un lemma sulla doppia negazione. Una formula $B$ è *stabile* se $\vdash_{\mathrm{i}} \neg\neg B \to B$.

::: lemma lem:cuho-stable (Stabilità)
Per ogni formula $A$, la traduzione $A^{\mathrm{N}}$ è stabile.
:::

::: proof
Per induzione su $A$. Usiamo tre fatti con termini brevi: $\vdash_{\mathrm{i}} \neg\neg\neg C \to \neg C$, con $\lambda k.\lambda c.k(\lambda j.j\,c)$; $\vdash_{\mathrm{i}} \neg\neg(C \wedge D) \to \neg\neg C$, e lo stesso per $D$; e $\vdash_{\mathrm{i}} \neg\neg(C \to D) \to C \to \neg\neg D$.

Per una variabile, $p^{\mathrm{N}} = \neg\neg p$ è una negazione, e ogni negazione $\neg C$ è stabile per il primo fatto, che nel caso $C = \neg p$ è $\neg\neg\neg\neg p \to \neg\neg p$. La traduzione di una disgiunzione è pure una negazione, quindi è stabile. Per $\bot$, il termine $\lambda k{:}\neg\neg\bot.k(\lambda x{:}\bot.x)$ ha tipo $\neg\neg\bot \to \bot$. Per $A \wedge B$, da $\neg\neg(A^{\mathrm{N}} \wedge B^{\mathrm{N}})$ il secondo fatto dà $\neg\neg A^{\mathrm{N}}$ e $\neg\neg B^{\mathrm{N}}$, e l'ipotesi induttiva dà $A^{\mathrm{N}}$ e $B^{\mathrm{N}}$. Per $A \to B$, da $\neg\neg(A^{\mathrm{N}} \to B^{\mathrm{N}})$ e $A^{\mathrm{N}}$ il terzo fatto dà $\neg\neg B^{\mathrm{N}}$, e l'ipotesi induttiva dà $B^{\mathrm{N}}$; poi ${\to}\mathrm{I}$ dà l'implicazione.
:::

::: lean lem:cuho-stable
:::

::: proposition prop:cuho-double-negation (Traduzione della doppia negazione)
$\Gamma \vdash A$ nella logica classica se e solo se $\Gamma^{\mathrm{N}} \vdash_{\mathrm{i}} A^{\mathrm{N}}$.
:::

::: proof
Se $\Gamma^{\mathrm{N}} \vdash_{\mathrm{i}} A^{\mathrm{N}}$, allora $\Gamma^{\mathrm{N}} \vdash A^{\mathrm{N}}$ nella logica classica. In logica classica ogni formula è equivalente alla sua traduzione, per induzione sulla formula, poiché $\neg\neg p$ è equivalente a $p$ e $\neg(\neg B \wedge \neg C)$ a $B \vee C$. Basta quindi usare il taglio con $\Gamma \vdash B^{\mathrm{N}}$ per ogni $B \in \Gamma$ e con $A^{\mathrm{N}} \vdash A$ per ottenere $\Gamma \vdash A$.

Viceversa, mostriamo per induzione su una derivazione classica di $A$ da $\Gamma$ che $\Gamma^{\mathrm{N}} \vdash_{\mathrm{i}} A^{\mathrm{N}}$. Ogni regola per $\wedge$ e $\to$ si traduce nella stessa regola, poiché la traduzione conserva questi connettivi. Un'ipotesi si traduce in un'ipotesi. Per ${\bot}\mathrm{E}$, la stessa regola dà $A^{\mathrm{N}}$ da $\bot^{\mathrm{N}} = \bot$. Le altre tre regole richiedono un po' di lavoro.

${\vee}\mathrm{I}$: da $A^{\mathrm{N}}$, il termine $\lambda k.\operatorname{fst} k\,a$, dove $a$ è la dimostrazione data di $A^{\mathrm{N}}$, dimostra $\neg(\neg A^{\mathrm{N}} \wedge \neg B^{\mathrm{N}})$. La regola destra usa $\operatorname{snd}$.

${\vee}\mathrm{E}$: abbiamo $\neg(\neg A^{\mathrm{N}} \wedge \neg B^{\mathrm{N}})$, e $C^{\mathrm{N}}$ da $\Gamma^{\mathrm{N}}$ con $A^{\mathrm{N}}$ e con $B^{\mathrm{N}}$. Per il @lem:cuho-stable basta derivare $\neg\neg C^{\mathrm{N}}$. Supponiamo $\neg C^{\mathrm{N}}$. Allora $\neg A^{\mathrm{N}}$, poiché da $A^{\mathrm{N}}$ si ottiene $C^{\mathrm{N}}$ e quindi $\bot$; nello stesso modo $\neg B^{\mathrm{N}}$; e la coppia delle due contraddice la prima premessa. Allora ${\to}\mathrm{I}$ dà $\neg\neg C^{\mathrm{N}}$.

RAA: abbiamo $\bot$ da $\Gamma$ con $\neg A$, quindi per l'ipotesi induttiva $\bot$ da $\Gamma^{\mathrm{N}}$ con $(\neg A)^{\mathrm{N}} = \neg A^{\mathrm{N}}$. Poi ${\to}\mathrm{I}$ dà $\neg\neg A^{\mathrm{N}}$, e il @lem:cuho-stable dà $A^{\mathrm{N}}$.
:::

::: lean prop:cuho-double-negation
:::

La proposizione immerge la logica classica in quella intuizionistica: un teorema classico $A$ diventa il teorema intuizionistico $A^{\mathrm{N}}$, e non si perde nulla. Una conseguenza: se la logica classica dimostrasse $\bot$, allora la logica intuizionistica dimostrerebbe $\bot^{\mathrm{N}} = \bot$, cosa che la @prop:cuho-consistency esclude. Quindi il teorema di normalizzazione dimostra anche che la logica classica è coerente.

`TestNegative` verifica la proposizione su 300 formule casuali con $\vee$: la traduzione ha un termine, per la ricerca della @sec:cuho-inhabitation, esattamente quando la formula è una tautologia. Per il teorema di completezza di F2 (@thm:psc-completeness), una tautologia è una formula con una derivazione classica.

## Le dimostrazioni classiche come controllo

Un termine di prova di $\neg\neg A \to A$ trasformerebbe una funzione $k$ di tipo $\neg A \to \bot$ in una dimostrazione di $A$. Il λ-calcolo non ha un termine del genere, ma i linguaggi di programmazione hanno un'operazione di questo tipo. In Scheme, `call/cc f` chiama $f$ con la continuazione corrente, cioè il resto del calcolo, come argomento $k$. Se $f$ chiama $k$ con un valore $a$, il calcolo torna indietro e prosegue come se `call/cc f` avesse restituito $a$. Griffin osservò che in un linguaggio tipato con questa operazione i tipi degli operatori di controllo sono le leggi classiche. L'operatore `call/cc` ha il tipo $((A \to B) \to A) \to A$ della legge di Peirce, e l'operatore $\mathcal{C}$ di Felleisen ha il tipo $\neg\neg A \to A$ [@griffin1990].

## Che cosa fa Lean

La logica di Lean è classica, ma la sua teoria dei tipi non viene modificata per dare un contenuto di calcolo alle dimostrazioni classiche. Il terzo escluso è `Classical.em : ∀ (p : Prop), p ∨ ¬p`, un teorema che Lean dimostra dall'assioma `Classical.choice` con `propext` e `Quot.sound`, tramite l'argomento di Diaconescu (@prop:tac-em-from-choice); il Capitolo 12 dà la dimostrazione. La regola RAA è `Classical.byContradiction : (¬p → False) → p`, che Lean dimostra dagli stessi assiomi. Questi termini non calcolano. Un assioma è una costante con un tipo e nessuna definizione. Un termine che lo usa si blocca quando Lean lo riduce: non c'è alcun passo per `Classical.choice`, come non c'è alcun passo per $\operatorname{abort}$ applicato a una variabile.

Lean tiene traccia di questo. Per la dimostrazione della legge di Peirce per casi su `Classical.em`,

```lean
theorem peirce (A B : Prop) : ((A → B) → A) → A :=
  fun h => (Classical.em A).elim id (fun na => h (fun a => absurd a na))
#print axioms peirce
```

stampa che `peirce` dipende dagli assiomi `[propext, Classical.choice, Quot.sound]`, mentre la `syl` intuizionistica della @sec:cuho-connectives non ne dipende da nessuno.

::: check chk:cuho-classical
1. Calcola $((p \to q) \vee r)^{\mathrm{N}}$.
2. Dai un termine chiuso di $\neg\neg\bot \to \bot$ e uno di $\neg\neg\neg p \to \neg p$.
3. `theorem t (p : Prop) : ¬¬(p ∨ ¬p) := fun k => k (Or.inr (fun a => k (Or.inl a)))` dipende da qualche assioma?
:::
