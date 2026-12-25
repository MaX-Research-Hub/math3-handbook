---
title: Formule e tabelle
source: content/S11-expressions-and-equations/11-formulas/04-formulas-and-tables.md
source_hash: "c5c31a3e"
translator: agent
reviewed_by: ""
---

Alcuni trasformano a mente i gradi Celsius in Fahrenheit con una regola approssimata: raddoppia e poi aggiungi $30$. Quanto è buona questa regola? La @fig:for-temp-table mostra una [[table-of-values|tabella dei valori]] della formula esatta $1.8C + 32$ e della regola approssimata $2C + 30$.

::: figure fig:for-temp-table {fig=s11-for-temp-table width=0.9}
I valori di $1.8C + 32$ e di $2C + 30$ per otto temperature $C$. Le due righe coincidono solo nella colonna evidenziata, $C = 10$. Lontano da $10$ sono molto diverse.
:::

Vicino a $C = 10$ la regola approssimata è buona: per $C = 20$ dà $70$ invece di $68$. Per la febbre a $37$ gradi dà $104$ invece di $98.6$, e per l'acqua bollente $230$ invece di $212$. Ogni passo di $10$ in $C$ aggiunge $18$ alla riga esatta e $20$ alla riga approssimata. Quindi la differenza cresce di $2$ per ogni passo di $10$ allontanandosi da $C = 10$.

::: pitfall pit:for-rough-rule (Una regola che funziona per un valore può fallire per altri)
La regola approssimata e la formula coincidono per $C = 10$. Questo non basta a rendere giusta la regola. Una formula deve dare il valore giusto per ogni numero a cui si applica. Prova una regola con più di un valore, e lontano dal primo.
:::

## Leggere una tabella al contrario

Una tabella dei valori di $F = 1.8C + 32$ dà $F$ per ogni $C$ nella riga superiore. Puoi anche leggerla al contrario. Trova $F = 86$ nella seconda riga e leggi il $C$ sopra di esso: $C = 30$. Leggere al contrario equivale a ricavare l'altra lettera dalla formula. La formula $C = \frac{F - 32}{1.8}$ dà la stessa risposta: $\frac{86 - 32}{1.8} = \frac{54}{1.8} = 30$.

::: remark rem:for-same-table (Una tabella, due formule)
Le formule $F = 1.8C + 32$ e $C = \frac{F - 32}{1.8}$ hanno la stessa tabella. La prima la legge da $C$ a $F$, la seconda da $F$ a $C$. Questo è il significato della @prop:for-linear-subject: le due equazioni sono vere per le stesse coppie di numeri.
:::

## Leggere un grafico al contrario

Ogni colonna della tabella è una coppia di numeri $C$ e $F$. Disegna ogni coppia come un punto, con $C$ verso destra e $F$ verso l'alto. I punti stanno su una retta, il grafico della formula nella @fig:for-temp-graph.

::: figure fig:for-temp-graph {fig=s11-for-temp-graph width=0.7}
Il grafico di $F = 1.8C + 32$. Per leggerlo al contrario da $F = 86$, vai in orizzontale fino alla retta, poi in verticale fino all'asse $C$. Arrivi a $C = 30$.
:::

Il grafico mostra tutti i valori anche tra le colonne della tabella. Per trovare $C$ dato un $F$, vai in orizzontale da $F$ fino alla retta, poi in verticale. È come ricavare $C$ dalla formula, ma con un righello.

::: example ex:for-taxi-backward (Quanta strada con 19 euro)
Una corsa in taxi costa $19$ euro, con $C = 3 + 2k$. Quanti chilometri era lunga?

Dal grafico. Nella @fig:for-taxi-graph, vai in orizzontale da $19$ fino a un punto, poi in verticale. Il punto sta sopra $k = 8$.

Dalla formula. Ricava $k$ dalla formula: $C - 3 = 2k$, quindi $k = \frac{C - 3}{2}$. Poi $k = \frac{19 - 3}{2} = 8$.

Verifica: $3 + 2 \cdot 8 = 19$. La corsa era di $8$ km.
:::

::: figure fig:for-taxi-graph {fig=s11-for-taxi-graph width=0.6}
Il costo $C = 3 + 2k$ per corse da $k = 0$ a $10$ km. Leggi al contrario da $C = 19$: in orizzontale fino al punto, poi in verticale fino a $k = 8$.
:::

Un grafico dà una risposta approssimata: la precisione è quella dello spessore di una linea. La formula dà la risposta esatta. Usa il grafico per vedere la risposta e per controllare la formula, e usa la formula per calcolare.

::: check chk:for-tables
1. Usa la @fig:for-temp-table. Quale $C$ dà $F = 68$?
2. Costruisci una tabella di $C = 3 + 2k$ da $k = 0$ a $4$. Quale $k$ dà $C = 9$?
3. Con la regola approssimata $2C + 30$, quanto vale $C = 0$ in Fahrenheit? Di quanto si allontana dal valore esatto?
:::
