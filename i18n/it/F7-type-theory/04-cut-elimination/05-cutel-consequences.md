---
title: Conseguenze dell'eliminazione del taglio
source: content/F7-type-theory/04-cut-elimination/05-cutel-consequences.md
source_hash: "6f8b2270"
translator: agent
reviewed_by: ""
---

Una derivazione priva di tagli costruisce il suo sequente finale a partire dalle parti delle sue formule e da nient'altro. Questa sezione trae quattro conseguenze: la proprietà della sottoformula, la coerenza insieme alla proprietà della disgiunzione, la decidibilità e il teorema di interpolazione di Craig. Il Capitolo 3 ha dimostrato le prime tre a partire dai termini di prova in forma normale; qui vengono dalla forma delle regole.

## La proprietà della sottoformula

::: proposition prop:cutel-subformula (Proprietà della sottoformula)
Ogni formula di una derivazione in LJ è una sottoformula di una formula del suo sequente finale.
:::

::: proof
Per ogni regola di LJ, ogni formula di una premessa è una sottoformula di una formula della conclusione. Le regole destre e le regole sinistre per $\wedge$ e $\vee$ sostituiscono una formula con le sue parti. Le premesse di $\mathrm{L}{\to}$ hanno $A$ a destra e $B$ a sinistra, entrambe parti di $A \to B$. L'induzione sull'altezza dà l'enunciato per l'intera derivazione.
:::

::: lean prop:cutel-subformula
:::

Con il @thm:cutel-hauptsatz, un sequente derivabile in LJ + Cut ha una derivazione in cui ogni formula è una sottoformula del sequente finale.

## Coerenza e proprietà della disgiunzione

Il sequente $\Rightarrow \bot$ non è derivabile in LJ + Cut. Per il @thm:cutel-hauptsatz sarebbe derivabile in LJ. Ma nessuna regola di LJ termina con $\Rightarrow \bot$. Un assioma e $\mathrm{L}{\bot}$ richiedono una formula a sinistra, una regola sinistra ne richiede una su cui agire, e una regola destra produce una formula composta a destra. Quindi LJ + Cut è coerente, e per il @thm:cutel-translation lo è anche la deduzione naturale intuizionistica.

::: proposition prop:cutel-disjunction (Proprietà della disgiunzione)
Se $\Rightarrow A \vee B$ è derivabile in LJ + Cut, allora $\Rightarrow A$ oppure $\Rightarrow B$ è derivabile.
:::

::: proof
Prendiamo una derivazione in LJ, per il @thm:cutel-hauptsatz. Il lato sinistro del suo sequente finale è vuoto, quindi la sua ultima regola non è un assioma, $\mathrm{L}{\bot}$ né una regola sinistra. È una regola destra per $\vee$, e la sua premessa è $\Rightarrow A$ oppure $\Rightarrow B$.
:::

::: lean prop:cutel-disjunction
:::

La dimostrazione considera solo l'ultima regola. Confronta la @prop:cuho-disjunction, che richiedeva la forma di tutti i termini in forma normale.

## Decidibilità

La proprietà della sottoformula limita le formule, ma non il numero di copie di una formula a sinistra, e la regola $\mathrm{L}{\to}$ mantiene la sua formula principale nella premessa sinistra. Quindi la ricerca della @sec:cutel-sequents può andare avanti all'infinito, e la @sec:cutel-g4ip mostra un sequente su cui questo accade. Le regole strutturali della @sec:cutel-structural danno un limite all'altezza fino a cui bisogna cercare.

::: proposition prop:cutel-decidable (LJ è decidibile) {lean="none: the proof needs the equivalence of G4ip and LJ or the Hauptsatz, which are not yet in Lean"}
Esiste un algoritmo che decide, per ogni sequente, se è derivabile in LJ.
:::

::: proof
Fissiamo un sequente $S$, sia $\mathrm{Sub}$ l'insieme delle sottoformule delle sue formule, e sia $s$ il numero di elementi di $\mathrm{Sub}$. Per la @prop:cutel-subformula, ogni sequente $\Gamma \Rightarrow C$ in una derivazione di $S$ ha le sue formule in $\mathrm{Sub}$. Per un sequente derivabile, sia $h^*(\Gamma \Rightarrow C)$ l'altezza minima delle sue derivazioni.

Il valore $h^*(\Gamma \Rightarrow C)$ dipende solo dall'insieme delle formule di $\Gamma$ e da $C$, non dal numero di copie. Infatti, se $\Gamma$ e $\Gamma'$ hanno le stesse formule, la contrazione porta $\Gamma$ all'insieme delle sue formule e l'indebolimento porta questo insieme a $\Gamma'$, ed entrambi mantengono l'altezza (@lem:cutel-weaken, @thm:cutel-admissible).

Costruiamo ora per ogni sequente derivabile $T$ una derivazione $e(T)$, per induzione su $h^*(T)$. Prendiamo una derivazione di $T$ di altezza minima, e sostituiamo la derivazione di ogni premessa $T'$ della sua ultima regola con $e(T')$. Poiché $h^*(T') \leq h^*(T) - 1$, l'induzione mostra che $e(T)$ ha altezza $h^*(T)$, e che lungo ogni ramo di $e(T)$ il valore di $h^*$ decresce strettamente a ogni passo. Due sequenti su un ramo hanno quindi valori diversi di $h^*$, così differiscono nell'insieme delle formule a sinistra o nella formula a destra. Ci sono al massimo $2^s$ insiemi e $s$ lati destri, quindi un ramo ha al massimo $s \cdot 2^s$ sequenti, e $h^*(S) \leq s \cdot 2^s$.

Quindi $S$ è derivabile se e solo se ha una derivazione di altezza al massimo $s \cdot 2^s$. Ogni sequente è la conclusione di un numero finito di istanze delle regole, quindi queste derivazioni sono in numero finito, e una ricerca tra tutte decide la questione.
:::

## Interpolazione

Se $A \to B$ è una tautologia della logica classica e $A$ e $B$ condividono alcuni atomi, allora esiste una formula $I$ negli atomi condivisi tale che $A \to I$ e $I \to B$ sono tautologie. Prendi come $I$ la formula che dice «una qualche assegnazione degli atomi di $A$ esterni a $B$ rende $A$ vera», scritta con $\vee$ sulle scelte possibili, che sono in numero finito. Craig dimostrò il teorema per la logica del primo ordine con un calcolo privo di taglio [@craig1957]. Per la logica intuizionistica le tavole di verità non sono disponibili, ma la derivazione priva di tagli fornisce la formula.

::: theorem thm:cutel-interpolation (Interpolazione di Craig) {lean="none: the proof needs the Hauptsatz, which is not yet in Lean"}
Sia $\Gamma_1, \Gamma_2 \Rightarrow C$ derivabile in LJ. Allora esiste una formula $I$ tale che $\Gamma_1 \Rightarrow I$ e $\Gamma_2, I \Rightarrow C$ sono derivabili in LJ, e ogni atomo di $I$ compare sia in $\Gamma_1$ sia in $\Gamma_2, C$. In particolare, se $A \Rightarrow B$ è derivabile, esiste una formula $I$ con $A \Rightarrow I$ e $I \Rightarrow B$ derivabili, i cui atomi compaiono sia in $A$ sia in $B$.
:::

La formula $I$ è un **interpolante**, e il teorema è l'**interpolazione di Craig**. Può non avere alcun atomo; in tal caso è costruito da $\bot$ e dalla formula $\top$, che definiamo come $\bot \to \bot$. Il sequente $\Gamma \Rightarrow \top$ è derivabile per ogni $\Gamma$, con $\mathrm{R}{\to}$ sotto $\mathrm{L}{\bot}$. La dimostrazione è di Maehara, e risale una derivazione priva di tagli tenendo separate le due parti del lato sinistro.

::: proof
Procediamo per induzione sull'altezza di una derivazione $d$ in LJ di $\Gamma_1, \Gamma_2 \Rightarrow C$, per tutti i modi di dividere il lato sinistro in $\Gamma_1$ e $\Gamma_2$. Diciamo che una formula del lato sinistro è *nella parte 1* o *nella parte 2*. In ogni caso diamo $I$ e lasciamo al lettore la verifica che i suoi atomi siano nel posto giusto, che segue dalla stessa proprietà degli interpolanti delle premesse.

*Assioma* $\Gamma, p \Rightarrow p$. Se $p$ è nella parte 1, prendiamo $I = p$: allora $\Gamma_1 \Rightarrow p$ e $\Gamma_2, p \Rightarrow p$ sono assiomi. Se $p$ è nella parte 2, prendiamo $I = \top$: allora $\Gamma_1 \Rightarrow \top$, e $\Gamma_2, \top \Rightarrow p$ è un assioma. Per la regola $\mathrm{L}{\bot}$ è lo stesso, con $I = \bot$ se $\bot$ è nella parte 1 e $I = \top$ altrimenti.

*Regole destre.* Per $\mathrm{R}{\wedge}$, le premesse danno $I_1$ e $I_2$ con la stessa divisione, e $I = I_1 \wedge I_2$: si ottiene $\Gamma_1 \Rightarrow I_1 \wedge I_2$ per $\mathrm{R}{\wedge}$, e $\Gamma_2, I_1 \wedge I_2 \Rightarrow A \wedge B$ per $\mathrm{L}{\wedge}$, $\mathrm{R}{\wedge}$ e indebolimento. Per $\mathrm{R}{\vee}$, prendiamo l'interpolante della premessa. Per $\mathrm{R}{\to}$, mettiamo $A$ nella parte 2: un interpolante $I$ di $\Gamma_1 \mid \Gamma_2, A \Rightarrow B$ dà $\Gamma_2, I \Rightarrow A \to B$ per $\mathrm{R}{\to}$, e i suoi atomi in $\Gamma_2, A, B$ sono in $\Gamma_2, A \to B$.

*Regole sinistre per $\wedge$ e $\vee$.* I pezzi della formula principale vanno nella parte in cui stava la formula. Per $\mathrm{L}{\wedge}$, la premessa dà $I$ per la conclusione. Per $\mathrm{L}{\vee}$ su $A \vee B$ nella parte 1, le premesse danno $I_1$ e $I_2$, e $I = I_1 \vee I_2$: si ottiene $\Gamma_1 \Rightarrow I_1 \vee I_2$ per $\mathrm{L}{\vee}$ e $\mathrm{R}{\vee}$, e $\Gamma_2, I_1 \vee I_2 \Rightarrow C$ per $\mathrm{L}{\vee}$. Nella parte 2, $I = I_1 \wedge I_2$.

*$\mathrm{L}{\to}$ su $A \to B$ nella parte 2.* La premessa sinistra $\Gamma, A \to B \Rightarrow A$, con la stessa divisione, dà $J$ con $\Gamma_1 \Rightarrow J$ e $\Gamma_2, J \Rightarrow A$. La premessa destra, con $B$ nella parte 2, dà $K$ con $\Gamma_1 \Rightarrow K$ e $\Gamma_2', B, K \Rightarrow C$, dove $\Gamma_2 = \Gamma_2', A \to B$. Prendiamo $I = J \wedge K$. Allora $\Gamma_1 \Rightarrow J \wedge K$, e $\Gamma_2, J \wedge K \Rightarrow C$ segue per $\mathrm{L}{\wedge}$ e $\mathrm{L}{\to}$ su $A \to B$ dai due sequenti sopra, indeboliti.

*$\mathrm{L}{\to}$ su $A \to B$ nella parte 1.* Qui la premessa sinistra ha $A$ a destra, e $A$ proviene dalla parte 1, quindi dividiamo al contrario. Con $\Gamma_2$ come prima parte, la premessa dà $J$ con $\Gamma_2 \Rightarrow J$ e $\Gamma_1, J \Rightarrow A$. La premessa destra, con $B$ nella parte 1, dà $K$ con $\Gamma_1', B \Rightarrow K$ e $\Gamma_2, K \Rightarrow C$, dove $\Gamma_1 = \Gamma_1', A \to B$. Prendiamo $I = J \to K$. Per $\Gamma_1 \Rightarrow J \to K$, applichiamo $\mathrm{R}{\to}$ e poi $\mathrm{L}{\to}$ su $A \to B$ a $\Gamma_1, J \Rightarrow A$ e a $\Gamma_1', J, B \Rightarrow K$. Per $\Gamma_2, J \to K \Rightarrow C$, applichiamo $\mathrm{L}{\to}$ su $J \to K$ a $\Gamma_2, J \to K \Rightarrow J$ (da $\Gamma_2 \Rightarrow J$ per indebolimento) e a $\Gamma_2, K \Rightarrow C$. Gli atomi di $J$ compaiono in $\Gamma_2$ e in $\Gamma_1, A$, quindi in $\Gamma_1$, e quelli di $K$ compaiono in $\Gamma_1$ e in $\Gamma_2, C$.

Per l'ultimo enunciato, prendiamo $\Gamma_1 = A$ e $\Gamma_2$ vuoto.
:::

La funzione `Interpolate` è questa dimostrazione. In più semplifica con le leggi di $\top$ e $\bot$, come $\top \wedge A = A$, così gli interpolanti restano piccoli; la formula semplificata è equivalente a quella della dimostrazione e non ha atomi nuovi. Ecco la sua distinzione dei casi sull'ultima regola, dove `in1` indica che la formula principale è in $\Gamma_1$, e `sub` e `two` prendono gli interpolanti delle premesse per la $\Gamma_1$ data:

```go file=examples/F7/seq/interp.go region=cutel-interpolate
switch d.Rule {
case Ax:
    if index(g1, c) >= 0 {
        return c, nil
    }
    return Top(), nil
case LBot:
    if index(g1, cuho.Falsum()) >= 0 {
        return cuho.Falsum(), nil
    }
    return Top(), nil
case RAnd:
    return two(g1, g1, cuho.Cj)
case ROr1, ROr2, RImp:
    return sub(0, g1)
case LAnd:
    if in1 {
        return sub(0, with(without(g1, m), m.A, m.B))
    }
    return sub(0, g1)
case LOr:
    if in1 {
        rest := without(g1, m)
        return two(with(rest, m.A), with(rest, m.B), cuho.Dj)
    }
    return two(g1, g1, cuho.Cj)
case LImp:
    if in1 { // J with Γ2 ⇒ J and Γ1, J ⇒ A; K from the right premise; I = J → K
        return two(g2, with(without(g1, m), m.B), cuho.Im)
    }
    return two(g1, g1, cuho.Cj)
}
```

Il comando `seq -interpolate` prende un sequente con una barra tra $\Gamma_1$ e $\Gamma_2$. Trova una derivazione con il dimostratore della @sec:cutel-g4ip, la traduce in LJ, elimina i tagli, legge l'interpolante e lo stampa dopo `interpolant:`. Sei esempi:

| ingresso | interpolante |
|---|---|
| `p ∧ q \| q → r ⇒ r ∨ s` | `q` |
| `p → q, p \| q → r ⇒ r` | `q` |
| `p ∨ q, ¬p \| q → r ⇒ r` | `q` |
| `p \| p → q ∧ r ⇒ q` | `p` |
| `s ∧ (p ∨ q) \| (p → r) ∧ (q → r) ⇒ r ∨ t` | `p ∨ q` |
| `p → q \| (p → q) → r ⇒ r` | `p → q` |

Nella terza riga, $p \vee q$ e $\neg p$ insieme danno $q$, e $q$ è tutto ciò di cui la parte destra ha bisogno. Nella quinta, l'atomo $s$ è solo nella parte 1 e $t$ solo a destra, e nessuno dei due è nell'interpolante. L'ultima riga usa entrambi i casi di $\mathrm{L}{\to}$. La regola su $(p \to q) \to r$ nella parte 2 dà $I = J \wedge K$, con $K = \top$, poiché la sua premessa destra ha $r$ nella parte 2. Nella sua premessa sinistra, $\mathrm{R}{\to}$ mette $p$ nella parte 2, e la regola su $p \to q$ nella parte 1 dà l'implicazione $J = p \to q$. Il programma scrive $(p \to q) \wedge \top$ come $p \to q$.

::: check chk:cutel-consequences
1. Perché non può esistere una derivazione priva di tagli di $\Rightarrow p \vee q$? Usa la dimostrazione della @prop:cutel-disjunction.
2. Dai un interpolante di $p \wedge q \mid \;\Rightarrow q \vee r$.
3. Nella dimostrazione della @prop:cutel-decidable, quanto vale $s$ per il sequente $\Rightarrow p \to p$, e qual è il limite sull'altezza?
:::
