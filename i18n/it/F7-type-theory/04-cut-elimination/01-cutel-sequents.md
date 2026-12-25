---
title: Sequenti
source: content/F7-type-theory/04-cut-elimination/01-cutel-sequents.md
source_hash: "8906e8e0"
translator: agent
reviewed_by: ""
---

Nella deduzione naturale un'eliminazione smonta una formula dall'alto: la regola ${\wedge}\mathrm{E}$ ricava $A$ da una derivazione di $A \wedge B$, che può essere grande. Gentzen voleva un calcolo in cui ogni regola costruisca una formula. Tenne le introduzioni e trasformò le eliminazioni in regole che introducono un connettivo in un'ipotesi. Una riga di una derivazione deve quindi elencare le sue ipotesi, e una riga così è un sequente.

## Sequenti e regole di LJ

Le formule sono quelle del Capitolo 3: gli atomi $p$, $q$, $r$, ..., la formula $\bot$, e $A \wedge B$, $A \vee B$ e $A \to B$, con $\neg A$ abbreviazione di $A \to \bot$.

::: definition def:cutel-sequent (Sequente)
Un **sequente** è una coppia $\Gamma \Rightarrow C$ formata da un multinsieme finito $\Gamma$ di formule, il suo *lato sinistro*, e una formula $C$, il suo *lato destro*. Lo leggiamo come «le formule di $\Gamma$ danno $C$». Scriviamo $\Gamma, A$ per $\Gamma$ con una copia in più di $A$, $\Gamma, \Delta$ per l'unione di due multinsiemi con le copie aggiunte, e $\Rightarrow C$ per un sequente il cui lato sinistro è vuoto.
:::

::: lean def:cutel-sequent
:::

Un multinsieme è un insieme in cui un elemento può comparire più di una volta: l'ordine di $p, q, p$ non conta, ma le due copie di $p$ sì. Perciò $p, q, p \Rightarrow r$ e $q, p, p \Rightarrow r$ sono lo stesso sequente, mentre $p, q \Rightarrow r$ è un altro.

::: definition def:cutel-lj (Il calcolo LJ)
Le regole del **calcolo dei sequenti** LJ sono queste, dove $p$ è un atomo, $\Gamma$ è un multinsieme qualsiasi e $A$, $B$, $C$ sono formule qualsiasi:
$$ \dfrac{}{\Gamma, p \Rightarrow p}\ \mathrm{Ax} \qquad \dfrac{}{\Gamma, \bot \Rightarrow C}\ \mathrm{L}{\bot} $$
$$ \dfrac{\Gamma \Rightarrow A \quad \Gamma \Rightarrow B}{\Gamma \Rightarrow A \wedge B}\ \mathrm{R}{\wedge} \qquad \dfrac{\Gamma, A, B \Rightarrow C}{\Gamma, A \wedge B \Rightarrow C}\ \mathrm{L}{\wedge} $$
$$ \dfrac{\Gamma \Rightarrow A}{\Gamma \Rightarrow A \vee B}\ \mathrm{R}{\vee}_1 \qquad \dfrac{\Gamma \Rightarrow B}{\Gamma \Rightarrow A \vee B}\ \mathrm{R}{\vee}_2 \qquad \dfrac{\Gamma, A \Rightarrow C \quad \Gamma, B \Rightarrow C}{\Gamma, A \vee B \Rightarrow C}\ \mathrm{L}{\vee} $$
$$ \dfrac{\Gamma, A \Rightarrow B}{\Gamma \Rightarrow A \to B}\ \mathrm{R}{\to} \qquad \dfrac{\Gamma, A \to B \Rightarrow A \quad \Gamma, B \Rightarrow C}{\Gamma, A \to B \Rightarrow C}\ \mathrm{L}{\to} $$
I sequenti sopra la linea sono le *premesse* e quello sotto è la *conclusione*. In una regola sinistra, la formula $A \wedge B$, $A \vee B$ o $A \to B$ della conclusione è la *formula principale*, e la regola *agisce su* di essa; in una regola destra, il lato destro della conclusione è principale. Il multinsieme $\Gamma$ è il *contesto*. Una *derivazione* è un albero finito di sequenti in cui ogni sequente, con quelli immediatamente sopra di esso, è un'istanza di una regola. È una derivazione del sequente alla sua radice, il *sequente finale*. Un sequente è *derivabile in LJ* se ha una derivazione.
:::

::: lean def:cutel-lj
:::

Le regole destre sono le introduzioni della deduzione naturale, con le ipotesi scritte a sinistra. Le regole sinistre fanno il lavoro delle eliminazioni. La regola $\mathrm{L}{\wedge}$ dice che tutto ciò che segue da $A$ e $B$ segue da $A \wedge B$, e $\mathrm{L}{\to}$ dice che se $\Gamma$ dà $A$, allora si può sostituire $A \to B$ con $B$. La premessa sinistra di $\mathrm{L}{\to}$ conserva $A \to B$, e nessun'altra premessa conserva la propria formula principale; la @sec:cutel-g4ip mostra perché questo conta per una ricerca.

L'LJ di Gentzen aveva anche regole che aggiungono una formula al lato sinistro, tolgono una seconda copia di essa o cambiano l'ordine delle formule [@gentzen1935]. Qui l'ordine è sparito perché $\Gamma$ è un multinsieme, e la @sec:cutel-structural mostra che delle altre due si può fare a meno come regole. Il calcolo in questa forma risale al calcolo G3 di Kleene [@kleene1952], e in [@troelstra2000] è chiamato G3ip. Noi gli lasciamo il nome LJ.

Ecco una derivazione di $p \wedge q \Rightarrow q \wedge p$:
$$ \dfrac{\dfrac{\dfrac{}{p, q \Rightarrow q}\ \mathrm{Ax} \qquad \dfrac{}{p, q \Rightarrow p}\ \mathrm{Ax}}{p, q \Rightarrow q \wedge p}\ \mathrm{R}{\wedge}}{p \wedge q \Rightarrow q \wedge p}\ \mathrm{L}{\wedge} $$
Letta dal basso verso l'alto, è una ricerca. Il sequente $p \wedge q \Rightarrow q \wedge p$ può finire solo con $\mathrm{L}{\wedge}$ su $p \wedge q$ oppure con $\mathrm{R}{\wedge}$, e in entrambi i casi la regola dice quali premesse cercare. Ogni formula in una premessa di una regola di LJ è una sottoformula di una formula della sua conclusione, così la ricerca non deve mai indovinare una formula. La @sec:cutel-consequences ne trae le conseguenze.

::: definition def:cutel-height (Altezza e dimensione)
L'*altezza* di una derivazione è il numero di regole sul suo ramo più lungo, e la sua *dimensione* è il numero delle sue regole. Un assioma $\mathrm{Ax}$ o $\mathrm{L}{\bot}$ da solo ha altezza $1$ e dimensione $1$.
:::

::: lean def:cutel-height
:::

La derivazione qui sopra ha altezza $3$ e dimensione $4$. Le dimostrazioni di questo capitolo procedono per induzione sull'altezza. Poiché una premessa di una regola ha una derivazione di altezza minore della sua conclusione, questa è l'induzione sulle derivazioni di F2 (@lem:pnd-induction-derivations) in un'altra forma.

L'assioma richiede un atomo, ma $\Gamma, A \Rightarrow A$ con $A$ composta resta derivabile: la derivazione smonta $A$ su entrambi i lati.

::: lemma lem:cutel-identity (Identità)
Per ogni multinsieme $\Gamma$ e formula $A$, il sequente $\Gamma, A \Rightarrow A$ è derivabile in LJ.
:::

::: proof
Per induzione su $A$. Se $A$ è un atomo, si usa $\mathrm{Ax}$, e se $A = \bot$, si usa $\mathrm{L}{\bot}$. Se $A = B \wedge C$, l'ipotesi induttiva dà $\Gamma, C, B \Rightarrow B$ e $\Gamma, B, C \Rightarrow C$; $\mathrm{R}{\wedge}$ dà $\Gamma, B, C \Rightarrow B \wedge C$ e $\mathrm{L}{\wedge}$ dà $\Gamma, B \wedge C \Rightarrow B \wedge C$. Se $A = B \vee C$, l'ipotesi dà $\Gamma, B \Rightarrow B$ e $\Gamma, C \Rightarrow C$, e $\mathrm{R}{\vee}_1$, $\mathrm{R}{\vee}_2$ e poi $\mathrm{L}{\vee}$ danno $\Gamma, B \vee C \Rightarrow B \vee C$. Se $A = B \to C$, l'ipotesi dà $\Gamma, B \to C, B \Rightarrow B$ e $\Gamma, B, C \Rightarrow C$, che sono le premesse di $\mathrm{L}{\to}$ con conclusione $\Gamma, B \to C, B \Rightarrow C$, e $\mathrm{R}{\to}$ dà $\Gamma, B \to C \Rightarrow B \to C$.
:::

::: lean lem:cutel-identity
:::

La funzione `Id` del pacchetto costruisce questa derivazione.

## Un verificatore di derivazioni

Il pacchetto `examples/F7/seq` usa le formule di `examples/F7/cuho`. Un `Sequent` ha una slice `Gamma`, trattata come multinsieme, e una formula `C`. Un `Deriv` ha il suo sequente finale, il nome della sua ultima regola, la formula principale (la formula di taglio per il taglio della @sec:cutel-structural) e le derivazioni delle sue premesse.

::: algorithm alg:cutel-lj (Verificare una derivazione in LJ) {lean="none: Lean checks derivations by their types, so a checker for raw derivation trees is not written"}
Ingressi: una derivazione $d$. Uscita: nulla se ogni passo di $d$ è un'istanza di una regola di LJ, altrimenti un passo che non lo è, con il motivo. Le premesse di una regola vengono verificate prima della regola, così sopra il passo segnalato i passi sono corretti.

1. Verifica le derivazioni delle premesse di $d$; se una di esse fallisce, restituisci il suo fallimento.
2. Verifica che l'ultima regola di $d$ abbia il numero giusto di premesse.
3. Per $\mathrm{Ax}$, verifica che il lato destro sia un atomo del lato sinistro, e per $\mathrm{L}{\bot}$, che $\bot$ sia a sinistra. Per una regola destra, verifica che il lato destro abbia il suo connettivo e che ogni premessa sia il sequente che la regola richiede, confrontando i fianchi sinistri come multinsiemi. Per una regola sinistra, verifica che la formula principale sia a sinistra con il connettivo della regola, togline una copia e confronta le premesse nello stesso modo.
:::

La funzione `Check` applica `checkStep` a ogni passo dopo le sue premesse. Ecco i casi delle regole sinistre e del taglio. Qui `left` verifica la formula principale e la toglie dal lato sinistro, `prem` confronta una premessa con un sequente, e `bad` fornisce l'errore:

```go file=examples/F7/seq/seq.go region=cutel-check
case LAnd:
    rest, ok := left(cuho.And)
    if !ok || !prem(0, with(rest, d.Main.A, d.Main.B), c) {
        return bad("the premise is not Γ, A, B ⇒ C")
    }
case LOr:
    rest, ok := left(cuho.Or)
    if !ok || !prem(0, with(rest, d.Main.A), c) || !prem(1, with(rest, d.Main.B), c) {
        return bad("the premises are not Γ, A ⇒ C and Γ, B ⇒ C")
    }
case LImp:
    rest, ok := left(cuho.Imp)
    if !ok || !prem(0, g, d.Main.A) || !prem(1, with(rest, d.Main.B), c) {
        return bad("the premises are not Γ, A → B ⇒ A and Γ, B ⇒ C")
    }
case Cut:
    if d.Main == nil || !prem(0, g, d.Main) || !prem(1, with(g, d.Main), c) {
        return bad("the premises are not Γ ⇒ D and Γ, D ⇒ C")
    }
```

La funzione `Show` stampa una derivazione dal sequente finale verso l'alto, una regola per riga, con le premesse di una regola rientrate sotto di essa. L'esempio `ExampleCheck` del pacchetto costruisce la derivazione qui sopra, la verifica e poi sostituisce l'assioma destro con un passo che afferma $q \Rightarrow p$:

```text
L∧   p ∧ q ⇒ q ∧ p
  R∧   p, q ⇒ q ∧ p
    Ax   p, q ⇒ q
    Ax   p, q ⇒ p
<nil>
Ax at q ⇒ p: the right side is not an atom of the left side
```

La prima verifica non restituisce alcun errore, che Go stampa come `<nil>`. La seconda fallisce in cima, poiché il verificatore controlla prima le premesse.

::: check chk:cutel-sequents
1. Trova una derivazione di $\Rightarrow p \to (q \to p)$ in LJ.
2. Quali regole di LJ possono concludere una derivazione di $p \vee q \Rightarrow q \vee p$? Quale di queste porta a una derivazione?
3. $p, p \Rightarrow q \wedge p$ è lo stesso sequente di $p \Rightarrow q \wedge p$? Uno dei due è derivabile?
:::
