---
title: Tabelle e regolarità
source: content/S11-expressions-and-equations/01-letters/04-tables-and-patterns.md
source_hash: "032f1463"
translator: agent
reviewed_by: ""
---

Disponi fiammiferi su un tavolo per formare quadrati in fila, come nella @fig:let-matches. Per un quadrato servono 4 fiammiferi. Per due quadrati ne servono 7, perché il secondo ha un lato in comune con il primo. Per tre quadrati ne servono 10. Quanti fiammiferi servono per 100 quadrati?

::: figure fig:let-matches {fig=s11-let-matches width=0.85}
Quadrati di fiammiferi in fila. Ogni nuovo quadrato, disegnato in colore, richiede 3 fiammiferi nuovi, perché ha un lato in comune con il quadrato precedente.
:::

Potresti disporre 100 quadrati e contare, ma c'è un modo più breve. Guarda come cresce la figura. Il primo quadrato ha un lato sinistro, e poi ogni quadrato aggiunge 3 fiammiferi: uno in alto, uno in basso e uno a destra. Quindi $n$ quadrati richiedono $1 + 3n$ fiammiferi, che scriviamo come $3n + 1$. Per $n = 100$ servono $301$ fiammiferi.

::: definition def:let-table (Tabella dei valori) {lean="none: a way to show values, not a statement"}
Una **tabella dei valori** di un'espressione elenca nella riga in alto alcuni numeri per la lettera e, sotto ogni numero, il valore dell'espressione per quel numero.
:::

La @fig:let-match-table è la tabella dei valori di $3n + 1$ da $n = 1$ a $6$. Controlla che ogni valore sia il numero di fiammiferi nella @fig:let-matches. Da ogni colonna alla successiva il valore aumenta di 3, cioè del numero di fiammiferi che ogni nuovo quadrato aggiunge.

::: figure fig:let-match-table {fig=s11-let-match-table width=0.75}
La tabella dei valori di $3n + 1$. Quando $n$ aumenta di 1, il valore aumenta di 3. Il 3 davanti a $n$ è l'incremento della tabella.
:::

## Da una tabella a un disegno

Ogni colonna di una tabella è una coppia di numeri: $n$ e il valore. Se disegni ogni coppia come un punto, con $n$ in orizzontale e il valore in verticale, ottieni la @fig:let-points. I punti stanno su una retta. Il motivo è l'incremento della tabella: a ogni passo di 1 verso destra si sale di 3, da qualsiasi punto si parta.

::: figure fig:let-points {fig=s11-let-points width=0.6}
I punti con $n$ in orizzontale e $3n + 1$ in verticale, da $n = 0$ a $6$. A ogni passo di $1$ verso destra si sale di $3$, quindi i punti stanno su una retta.
:::

## Da una tabella a un'espressione

Quando i valori di una tabella aumentano sempre della stessa quantità, puoi trovare un'espressione che li dà.

::: example ex:let-find-rule (Trova la regola di una tabella)
Una tabella ha i numeri $n = 1, 2, 3, 4$ e i valori $5, 9, 13, 17$. Trova un'espressione per i valori.

Passo 1. Trova l'incremento. I valori aumentano di $4$ ogni volta, quindi l'espressione inizia con $4n$.

Passo 2. Confronta. Per $n = 1$, $4n$ è $4$, ma il valore è $5$. Il valore è $1$ in più di $4n$.

Passo 3. Scrivi l'espressione: $4n + 1$.

Passo 4. Controlla un'altra colonna. Per $n = 4$, $4 \cdot 4 + 1 = 17$. Corrisponde.
:::

Uno stagno quadrato ha lato $n$ metri. Lo circonda un sentiero di piastrelle quadrate, larghe 1 metro, come nella @fig:let-border.

::: figure fig:let-border {fig=s11-let-border width=0.3}
Uno stagno quadrato di lato $n = 4$ con un bordo di piastrelle. Contale: sono $20$, e $4n + 4 = 20$.
:::

::: example ex:let-border (Piastrelle intorno a uno stagno)
Quante piastrelle ci sono intorno allo stagno della @fig:let-border?

Accanto a ogni lato dello stagno ci sono $n$ piastrelle, in tutto $4n$. I quattro angoli ne aggiungono altre $4$. Quindi il bordo ha $4n + 4$ piastrelle. Per $n = 4$ sono $20$, come nel conteggio della figura. Per uno stagno di lato $10$ sono $44$.
:::

::: pitfall pit:let-pattern-guess (Una tabella mostra una regolarità, ma non la dimostra)
Una tabella controlla solo i numeri che contiene. L'espressione $n^2 - n + 41$ dà un numero primo per $n = 1, 2, 3$ e per tutti gli altri $n$ fino a $40$. Ma per $n = 41$ il suo valore è $41^2$, che non è primo. Per essere sicuri che una regola valga per ogni $n$, dai un motivo dal disegno o dalle lettere, come abbiamo fatto per i fiammiferi.
:::

::: check chk:let-tables
1. Costruisci la tabella dei valori di $2n + 5$ da $n = 0$ a $5$. Qual è l'incremento?
2. Una tabella ha i numeri $n = 1, 2, 3$ e i valori $3, 8, 13$. Trova un'espressione per i valori.
3. Quanti fiammiferi servono per 20 quadrati in fila?
:::
