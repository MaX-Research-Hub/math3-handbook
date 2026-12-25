---
title: "Due modi di dimostrare la coerenza"
source: content/F7-type-theory/13-strength/01-tstr-ways.md
source_hash: "039b13a3"
translator: agent
reviewed_by: ""
---

Una teoria dei tipi con un tipo vuoto $\bot$ è coerente quando nessun termine chiuso ha tipo $\bot$. Per la corrispondenza di Curry-Howard, un termine così è una dimostrazione del falso. Questa sezione presenta i due metodi che dimostrano la coerenza e dice perché ciascuno richiede una teoria più forte.

## Coerenza relativa

Il secondo teorema di Gödel limita ogni dimostrazione di coerenza. Per una teoria $T$ con un insieme di assiomi decidibile, F2 scriveva $\mathrm{Con}_T$ per l'enunciato aritmetico che afferma che $T$ non deriva $0 = 1$.

Una teoria $T$ è **relativamente coerente** rispetto a una teoria $S$, o coerente rispetto a $S$, quando l'aritmetica di Peano dimostra $\mathrm{Con}_S \to \mathrm{Con}_T$. Allora una contraddizione in $T$ darebbe, con un calcolo, una contraddizione in $S$. La **forza di coerenza** ordina le teorie secondo questa relazione. $S$ è almeno tanto forte quanto $T$ quando $T$ è coerente rispetto a $S$, e le due sono equicoerenti quando ciascuna è coerente rispetto all'altra. $S$ è più forte di $T$ quando $S$ dimostra $\mathrm{Con}_T$.

::: proposition prop:tstr-second-incompleteness (Una dimostrazione di coerenza richiede di più) {lean="none: Mathlib does not have the second incompleteness theorem"}
Sia $T$ una teoria coerente con un insieme di assiomi decidibile che interpreta l'aritmetica di Peano. Se una teoria $S$ dimostra $\mathrm{Con}_T$, allora $T$ non dimostra tutti gli enunciati aritmetici che $S$ dimostra. In particolare $T$ non dimostra $\mathrm{Con}_T$.
:::

::: proof
Se $T$ dimostrasse tutti gli enunciati aritmetici che $S$ dimostra, allora $T$ dimostrerebbe $\mathrm{Con}_T$. Questo contraddice il @thm:inc-second. Come per $\mathsf{PA}_2$ nel Capitolo 6, il teorema si applica a $T$ attraverso la sua interpretazione dell'aritmetica, poiché le condizioni di derivabilità valgono per ogni $T$ di questo tipo.
:::

## Normalizzazione e modelli

La @fig:tstr-two-ways mostra i due metodi.

::: figure fig:tstr-two-ways {fig=f7-tstr-two-ways width=1.0}
Due modi per dimostrare che nessun termine chiuso ha tipo $\bot$. A sinistra, con la normalizzazione: un termine chiuso si ridurrebbe a un termine chiuso in forma normale di tipo $\bot$, e la forma dei termini chiusi in forma normale lo esclude. A destra, con un modello: il termine avrebbe un valore nell'insieme che interpreta $\bot$, e questo insieme è vuoto. Sotto ciascun metodo c'è un esempio e la teoria in cui se ne scrive la dimostrazione.
:::

Il primo metodo usa le forme normali. Il Capitolo 3 dimostrava che il calcolo con tipi semplici non ha nessun termine chiuso di tipo $\bot$ (@prop:cuho-consistency), e il Capitolo 6 dimostrava lo stesso per il Sistema F (@thm:girsn-consistency). Il teorema seguente è la forma comune di queste dimostrazioni.

::: theorem thm:tstr-normalization-consistency (Coerenza dalla normalizzazione)
Sia $T$ una teoria dei tipi con un tipo induttivo $\bot$ che non ha costruttori. Supponiamo che:

1. ogni termine chiuso che ha un tipo si riduce a una forma normale;
2. la riduzione conserva i tipi (conservazione del tipo);
3. un termine chiuso in forma normale il cui tipo è un tipo induttivo ha un costruttore in testa.

Allora nessun termine chiuso ha tipo $\bot$.
:::

::: proof
Sia $t$ un termine chiuso di tipo $\bot$. Per la condizione 1, $t$ si riduce a una forma normale $t'$, e $t'$ è chiusa, poiché la riduzione non aggiunge variabili libere. Per la condizione 2, $t'$ ha tipo $\bot$. Per la condizione 3, la testa di $t'$ è un costruttore di $\bot$. Un costruttore così non esiste, quindi non esiste neanche $t$.
:::

::: lean thm:tstr-normalization-consistency
:::

Il secondo metodo usa un modello. Il modello interpreta ogni tipo come un insieme e ogni termine chiuso come un elemento dell'insieme del suo tipo, in modo che le regole valgano. Interpreta $\bot$ come l'insieme vuoto. Allora un termine chiuso di tipo $\bot$ sarebbe un elemento di $\emptyset$. La @sec:tstr-set-model costruisce modelli di questo tipo.

## Che cosa costa ciascun metodo

Per la @prop:tstr-second-incompleteness, ciascun metodo richiede una teoria $S$ che dimostra più di $T$. Per la normalizzazione, il costo è nella condizione 1. L'aritmetica di Peano non dimostra che tutti i termini del sistema T si normalizzano, poiché il sistema T definisce esattamente le sue funzioni dimostrabilmente totali (@thm:indt-system-t-pa). L'aritmetica del secondo ordine non dimostra che tutti i termini del Sistema F si normalizzano (@thm:girsn-unprovable). Per un modello, il costo è negli insiemi che servono agli universi. La @sec:tstr-strength mostra che il modello insiemistico di Lean richiede cardinali inaccessibili, e ZFC non può dimostrare che esistono.

::: check chk:tstr-ways
1. Perché la teoria dei tipi $T$ non può essere la teoria $S$ in cui è scritta la dimostrazione del @thm:tstr-normalization-consistency?
2. Una teoria $S$ dimostra $\mathrm{Con}_T$. Ne segue che $T$ è coerente rispetto a $S$?
:::
