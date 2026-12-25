---
title: Tabelle dei rapporti
source: content/S9-ratio-and-rate/02-equal-ratios/03-ratio-tables.md
source_hash: "dad3d4ad"
translator: agent
reviewed_by: ""
---

I pancake del Capitolo 1 usano 2 uova per ogni 3 tazze di farina. Mai vuole cucinare per 2 persone, per 8 persone e per un'intera classe di 30. Le serve un elenco delle quantità di uova e farina che danno lo stesso impasto. Una tabella raccoglie tutti questi rapporti equivalenti in un posto solo, e Mai può leggerci ogni quantità.

## Righe, colonne e mosse

::: definition def:eqr-table (Tabella dei rapporti) {lean="none: a layout of equivalent ratios; the propositions of this section give the content"}
Una **tabella dei rapporti** è una tabella con due righe, una per ciascuna grandezza. Ogni colonna contiene una coppia di numeri, e tutte le colonne sono nello stesso rapporto.
:::

La @fig:eqr-table è una tabella dei rapporti per i pancake. La colonna evidenziata è la ricetta, $2 : 3$. Ogni altra colonna si ottiene da questa con una mossa, indicata dai salti. In alto, $\div 2$ dà 1 uovo e 1.5 tazze, e $\times 2$ dà 4 uova e 6 tazze. Un altro $\times 2$ dà 8 uova e 12 tazze. Sotto la tabella, $\times 5$ dà 10 uova e 15 tazze.

::: figure fig:eqr-table {fig=s9-eqr-table width=1}
Una tabella dei rapporti: 2 uova per ogni 3 tazze di farina. La colonna evidenziata è la ricetta. Ogni salto moltiplica o divide entrambe le righe per lo stesso numero, così ogni colonna è nel rapporto $2 : 3$.
:::

Un salto agisce sempre sull'intera colonna. Quando moltiplichi le uova per 2, devi moltiplicare anche le tazze per 2. È quello che dice la @prop:eqr-same-mix, quindi ogni nuova colonna è nello stesso rapporto della precedente. Le colonne non devono essere per forza in ordine, e la tabella può anche non iniziare dalla ricetta.

C'è una terza mossa. Guarda le colonne con 4 uova e con 6 uova. La prima è $4 : 6$ e la seconda è $6 : 9$. Sommale: $4 + 6 = 10$ uova e $6 + 9 = 15$ tazze. Anche la colonna $10 : 15$ è nella tabella. La @fig:eqr-add-columns mostra questa somma.

::: figure fig:eqr-add-columns {fig=s9-eqr-add-columns width=0.7}
Somma di due colonne di una tabella dei rapporti. $4 : 6$ e $6 : 9$ sono entrambi nel rapporto $2 : 3$, e anche la loro somma $10 : 15$ è nel rapporto $2 : 3$.
:::

::: proposition prop:eqr-add-columns (Somma di due colonne)
Se due colonne di una tabella dei rapporti sono nel rapporto $a : b$, allora anche la colonna che si ottiene sommandole è nel rapporto $a : b$.
:::

::: proof
La prima colonna è nel rapporto $a : b$, quindi è un certo numero $s$ di gruppi di $a : b$. I suoi due numeri sono $s \times a$ e $s \times b$. Allo stesso modo, la seconda colonna è $t$ gruppi di $a : b$, con i numeri $t \times a$ e $t \times b$. Mettiamo insieme tutti i gruppi. Ci sono $s + t$ gruppi di $a : b$, quindi la riga superiore ha $(s + t) \times a$ e la riga inferiore ha $(s + t) \times b$. È la somma delle due colonne, ed è fatta di $s + t$ gruppi di $a : b$. Quindi è nel rapporto $a : b$.
:::

Nei pancake, $4 : 6$ sono 2 gruppi di $2 : 3$ e $6 : 9$ sono 3 gruppi. La loro somma è 5 gruppi, cioè $10 : 15$. Due impasti uguali versati in una ciotola danno una quantità maggiore dello stesso impasto. Allo stesso modo, puoi sottrarre una colonna più piccola da una più grande: $10 : 15$ meno $4 : 6$ è $6 : 9$.

Quindi una tabella dei rapporti ha tre mosse:

- moltiplica entrambi i numeri di una colonna per lo stesso numero;
- dividi entrambi i numeri di una colonna per lo stesso numero;
- somma due colonne, oppure sottrai una colonna più piccola da una più grande.

## Il metodo di costruzione

Puoi usare le mosse per trovare un valore mancante. Parti dalla colonna che conosci e costruisci fino al numero che vuoi.

::: example ex:eqr-build-up (Penne)
4 penne costano 10 monete. Quanto costano 14 penne?

Passo 1. Scrivi la colonna nota: 4 penne e 10 monete. La @fig:eqr-build-up mostra tutta la tabella.

Passo 2. Crea colonne facili da sommare. $\times 2$ dà 8 penne e 20 monete. Dividi questa colonna per 4: ottieni 2 penne e 5 monete.

Passo 3. Trova le colonne in cui le penne danno come somma 14. $14 = 8 + 4 + 2$.

Passo 4. Somma quelle colonne. $20 + 10 + 5 = 35$, quindi 14 penne costano 35 monete.
:::

::: figure fig:eqr-build-up {fig=s9-eqr-build-up width=1}
Il metodo di costruzione. Da 4 penne per 10 monete ottieni 8 penne per 20 monete e 2 penne per 5 monete. Le 14 penne sono $8 + 4 + 2$, quindi costano $20 + 10 + 5 = 35$ monete.
:::

Ci sono altri modi per arrivare a 14. Puoi dividere $4 : 10$ per 2, e hai 2 penne per 5 monete, e poi moltiplicare per 7, e hai 14 penne per 35 monete. Spesso conviene arrivare a 1: 1 penna costa $10 \div 4 = 2.5$ monete, quindi 14 penne costano $14 \times 2.5 = 35$ monete. Tutti i modi danno la stessa risposta, perché ogni mossa mantiene il rapporto.

::: example ex:eqr-table-flour (Pancake per una classe)
Quanta farina serve per 30 uova, con 2 uova per ogni 3 tazze?

Passo 1. Trova una colonna con un numero facile di uova. La tabella della @fig:eqr-table ha 10 uova e 15 tazze.

Passo 2. Moltiplica quella colonna per 3. $10 \times 3 = 30$ uova e $15 \times 3 = 45$ tazze.

Passo 3. Controlla il rapporto. $30 \div 2 = 15$ e $45 \div 3 = 15$, quindi la colonna è fatta di 15 gruppi di $2 : 3$. Per la classe servono 45 tazze di farina.
:::

## Una tabella che non è una tabella dei rapporti

Non ogni tabella con due righe è una tabella dei rapporti. Guarda questa tabella.

| prima riga | 2 | 4 | 6 | 8 |
| --- | --- | --- | --- | --- |
| seconda riga | 3 | 5 | 7 | 9 |

In ogni colonna si aggiunge 2 a entrambi i numeri della colonna precedente. La prima colonna è $2 : 3$, ma la seconda colonna $4 : 5$ non è equivalente a $2 : 3$, come abbiamo mostrato nella @sec:same-mix. Quindi questa non è una tabella dei rapporti. Per controllare una tabella, dividi ogni numero della seconda riga per il numero che gli sta sopra. In una tabella dei rapporti questi quozienti sono tutti uguali.

::: pitfall pit:eqr-table-add (Le mosse agiscono su entrambe le righe)
Mai ha una colonna con 4 uova e 6 tazze. Vuole 5 uova, quindi aggiunge 1 uovo e 1 tazza e scrive 5 e 7. È l'errore del @pit:eqr-add-same. Sommare è una mossa valida solo quando sommi un'intera colonna della tabella. Qui Mai può sommare la colonna con 1 uovo e 1.5 tazze, e ottenere 5 uova e 7.5 tazze.
:::

::: check chk:eqr-ratio-tables
1. Copia e completa la tabella dei rapporti, con 3 tazze di riso per ogni 5 tazze d'acqua: riso 3, 6, 9, 1.5, 30; acqua 5, ?, ?, ?, ?.
2. Una tabella dei rapporti ha le colonne $6 : 4$ e $9 : 6$. Usa una mossa per creare una colonna con 15 nella riga superiore.
3. 6 bottiglie di succo costano 15 monete. Usa il metodo di costruzione per trovare il costo di 10 bottiglie.
4. Questa è una tabella dei rapporti? Prima riga 2, 3, 4; seconda riga 6, 9, 13.
:::
