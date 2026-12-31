---
title: Prendi il più grande
source: content/D11-olympiad-combinatorics/04-extremal/01-xtr-largest.md
source_hash: "33c3b9a5"
translator: agent
reviewed_by: ""
---

Il metodo di questo capitolo si regge su due fatti. Un insieme finito non vuoto di numeri reali ha un elemento massimo e un elemento minimo: confronta i numeri due alla volta e tieni il vincitore. Un insieme non vuoto di numeri naturali ha un [[least-element|elemento minimo]], per il [[well-ordering-principle|principio del buon ordinamento]] del Capitolo 7 di F1, anche quando l'insieme è infinito. Altri insiemi possono non avere elementi estremali. L'insieme dei numeri reali positivi non ha elemento minimo, e l'insieme dei numeri naturali non ha massimo.

## Il metodo

::: definition def:xtr-extremal-principle (Il principio dell'estremo)
Per dimostrare che esiste un oggetto con una data proprietà, o che una configurazione non può esistere, segui tre passi.

1. Scegli una quantità che misuri gli oggetti: una dimensione, una lunghezza, una distanza, un conteggio.
2. Verifica che qualche oggetto renda la quantità massima, oppure minima. Questo è garantito quando gli oggetti sono in numero finito, oppure quando la quantità assume valori nei numeri naturali.
3. Prendi uno di questi oggetti estremali e dimostra che ha la proprietà. La dimostrazione abituale è per assurdo: se l'oggetto estremale non avesse la proprietà, una piccola modifica darebbe un oggetto con un valore maggiore, oppure minore.
:::

::: lean def:xtr-extremal-principle
:::

Il metodo si chiama **principio dell'estremo**. Il passo 2 è quello che si dimentica più spesso. Un ragionamento che prende «il più grande» di un insieme infinito di numeri reali non dimostra niente, poiché il massimo potrebbe non esistere. Il passo 1 è dove nascono le idee. Lo stesso problema può cedere a una scelta di quantità e resistere a un'altra, e gran parte di questo capitolo riguarda quale quantità scegliere.

Il principio è vicino ai monovarianti del Capitolo 3. Lì facevamo scorrere un processo e guardavamo una quantità calare finché si fermava. Qui saltiamo direttamente a un oggetto in cui la quantità è già minima, e dimostriamo che un altro passo la ridurrebbe ancora. La Sezione 5 mostra la stessa dimostrazione raccontata in entrambi i modi.

## Numeri su una circonferenza

::: example ex:xtr-circle (Medie su una circonferenza)
I numeri reali $x_1, \dots, x_n$ sono disposti lungo una circonferenza, con $n \ge 3$. Ciascuno di essi è la media dei suoi due vicini. Dimostra che sono tutti uguali.
:::

I numeri sono in numero finito, quindi uno di essi è il massimo. Chiamiamolo $M = x_i$. I suoi vicini $x_{i-1}$ e $x_{i+1}$ sono al più $M$, e la loro media è $M$. Se uno di essi fosse minore di $M$, la media sarebbe minore di $M$. Quindi entrambi i vicini sono uguali a $M$. Lo stesso ragionamento si applica a ogni vicino, poiché anch'esso è un numero massimo, e passo dopo passo $M$ si diffonde lungo tutta la circonferenza. Tutti i numeri sono uguali a $M$.

Qui l'oggetto estremale è un numero massimo, e la piccola modifica del passo 3 consiste nel guardare i suoi vicini. Il ragionamento ha un'altra caratteristica che ritorna spesso: un oggetto estremale trasmette la sua proprietà ai vicini, e la connessione completa il lavoro.

## Numeri su una scacchiera infinita

::: example ex:xtr-board (Medie su una scacchiera)
Ogni casella di una scacchiera infinita contiene un numero naturale. Ciascun numero è la media dei quattro numeri nelle caselle adiacenti: sopra, sotto, a sinistra e a destra. Dimostra che tutti i numeri sono uguali.
:::

Ora i numeri sono infiniti, e un massimo potrebbe non esistere. Ma i numeri sono naturali, quindi per il principio del buon ordinamento uno di essi è il minimo. Chiamiamolo $m$, nella casella $s$. I quattro vicini di $s$ contengono numeri almeno $m$ con media $m$, quindi tutti e quattro sono uguali a $m$. Ogni casella della scacchiera è raggiungibile da $s$ con passi verso caselle vicine. Lungo un tale cammino ogni casella contiene $m$, per lo stesso ragionamento, quindi ogni casella contiene $m$.

La parola «naturale» regge tutta la dimostrazione. Se le caselle potessero contenere numeri interi qualsiasi, l'enunciato sarebbe falso. Numera le colonne con gli interi e metti in ogni casella il numero della sua colonna. Una casella nella colonna $c$ ha vicini $c$, $c$, $c - 1$ e $c + 1$, con media $c$. I numeri non sono tutti uguali, e non ce n'è uno minimo. Qui il passo 2 del metodo non funziona, e infatti anche il risultato è falso.

## Un primo problema olimpico

Il metodo dimostra anche che qualcosa è impossibile. Ecco un caso breve.

::: example ex:xtr-sums (Somme di altri elementi)
Un insieme finito non vuoto $A$ di interi positivi ha la proprietà che ogni elemento di $A$ è la somma di altri due elementi di $A$, non necessariamente distinti tra loro. Dimostra che un insieme così non esiste.
:::

Sia $a$ l'elemento minimo di $A$. Se $a = b + c$ con $b$ e $c$ in $A$, allora $b$ e $c$ sono positivi, quindi $b < a$, e $a$ non è minimo. Quindi $a$ non è una somma di questo tipo, e la proprietà non vale.

La dimostrazione non richiede che $A$ sia finito. Ogni insieme non vuoto di interi positivi ha un elemento minimo. Se gli elementi possono essere interi qualsiasi, l'enunciato è di nuovo falso: nell'insieme $\{-2, -1, 1, 2\}$ si ha $-2 = (-1) + (-1)$, $-1 = (-2) + 1$, $1 = 2 + (-1)$ e $2 = 1 + 1$. In ciascuno dei tre esempi il risultato regge o cade con il passo 2.

::: check chk:xtr-largest
1. Dove la dimostrazione dell'@ex:xtr-circle usa la circonferenza? I numeri sono in fila, e ogni numero diverso dai due estremi è la media dei suoi due vicini. Devono essere uguali?
2. Numeri reali sono posti nei vertici di un grafo finito connesso, e ciascuno è la media dei numeri nei suoi vicini. Dimostra che sono tutti uguali.
3. Dai un insieme di numeri reali positivi in cui ogni elemento è la somma di altri due elementi.
:::
