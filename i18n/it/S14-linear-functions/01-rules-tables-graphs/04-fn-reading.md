---
title: Leggere un grafico
source: content/S14-linear-functions/01-rules-tables-graphs/04-fn-reading.md
source_hash: "11963bbb"
translator: agent
reviewed_by: ""
---

Un grafico risponde alle domande senza alcun calcolo. Nel grafico del noleggio delle biciclette nella @fig:fn-read, parti da 5 sull'asse delle ore, sali fino alla retta e poi vai in orizzontale fino all'asse del costo. Leggi il costo 26. Alla domanda di Mai all'inizio del capitolo, il costo di 7 ore, si risponde nello stesso modo. Per la domanda di Leo si procede al contrario. Parti da 30 sull'asse del costo, vai in orizzontale fino alla retta e poi scendi fino all'asse delle ore. Leggi 6 ore.

::: figure fig:fn-read {fig=s14-fn-read width=0.7}
Leggere il grafico di $c = 4h + 6$ in entrambi i sensi. In colore: dal valore in ingresso 5 si sale fino alla retta e poi si va in orizzontale fino al valore in uscita 26. In nero: dal valore in uscita 30 si va in orizzontale fino alla retta e poi si scende fino al valore in ingresso 6.
:::

## Due modi di leggere

La prima lettura parte da un valore in ingresso e arriva al suo valore in uscita. È come fare il calcolo $4 \times 5 + 6 = 26$. La seconda lettura parte da un valore in uscita e torna a un valore in ingresso. È come risolvere l'[[equation|equazione]] $4h + 6 = 30$. In S11 l'hai risolta come $4h = 24$ e $h = 6$. Un grafico risolve l'equazione a occhio.

Leggere un valore da un grafico spesso non è esatto. Su carta millimetrata puoi leggere con una precisione di circa mezzo quadratino. Per questo usiamo il grafico per una risposta rapida o una stima, e la formula per la risposta esatta. Se le due risposte sono molto diverse, c'è un errore nel grafico o nel calcolo.

::: example ex:fn-read (Lettura del serbatoio d'acqua)
Il serbatoio della @fig:fn-dots-or-line contiene $y = 4t + 10$ litri dopo $t$ minuti ed è pieno a 34 litri.

1. Dopo 3 minuti: il grafico dà circa 22 litri, e la formula dà $4 \times 3 + 10 = 22$ litri.
2. Quando il serbatoio contiene 30 litri? Il grafico dà 5 minuti. L'equazione $4t + 10 = 30$ dà $4t = 20$, quindi $t = 5$.
3. Quando il serbatoio è pieno? L'equazione $4t + 10 = 34$ dà $t = 6$ minuti. Dopo, la regola non vale più, perché l'acqua trabocca.
:::

## In salita o in discesa

La @fig:fn-up-down mostra due rette. Man mano che ci si sposta da sinistra a destra, la retta di $y = 2x - 1$ sale, mentre la retta di $y = -x + 3$ scende. Il segno di $m$ determina la direzione.

::: figure fig:fn-up-down {fig=s14-fn-up-down width=0.6}
Il grafico di $y = 2x - 1$ (linea piena) sale da sinistra a destra, perché $m = 2$ è positivo. Il grafico di $y = -x + 3$ (linea tratteggiata) scende, perché $m = -1$ è negativo. I punti indicano i valori in ingresso 1 e 2.
:::

::: proposition prop:fn-up-down (Il segno di m)
Sia $y = mx + b$ una funzione lineare e siano $x_1 < x_2$ due valori in ingresso con i rispettivi valori in uscita $y_1$ e $y_2$.

1. Se $m > 0$, allora $y_1 < y_2$: un valore in ingresso maggiore dà un valore in uscita maggiore.
2. Se $m < 0$, allora $y_1 > y_2$: un valore in ingresso maggiore dà un valore in uscita minore.
3. Se $m = 0$, allora $y_1 = y_2$: tutti i valori in uscita sono uguali.
:::

::: proof
Sia $h = x_2 - x_1$. Poiché $x_1 < x_2$, il numero $h$ è positivo. Per la @prop:fn-equal-steps, $y_2 - y_1 = m \times h$. Se $m > 0$, allora $m \times h$ è il prodotto di due numeri positivi, quindi è positivo, e $y_2 > y_1$. Se $m < 0$, allora $m \times h$ è un numero negativo per un numero positivo, quindi è negativo, e $y_2 < y_1$. Se $m = 0$, allora $m \times h = 0$, e $y_2 = y_1$.
:::

Il grafico di $y = b$, con $m = 0$, è una retta orizzontale all'altezza $b$. Ogni valore in ingresso ha lo stesso valore in uscita. Il biglietto del cinema a 9 per ogni età è un esempio.

::: example ex:fn-up-down (Cresce, decresce o è costante)
1. $y = 7x - 100$ cresce, perché $m = 7 > 0$. I valori in uscita sono negativi per i valori in ingresso piccoli, ma crescono comunque.
2. $y = 50 - 3x$ decresce, perché $m = -3 < 0$.
3. $y = -4$ è costante, perché $m = 0$. Il suo grafico è la retta orizzontale 4 unità sotto l'asse $x$.
4. La candela $y = 20 - 2t$ decresce. Una candela che brucia si accorcia.
:::

::: example ex:fn-up-then-down (Un controesempio)
Leo registra la temperatura ogni 3 ore in una giornata di primavera: 8, 6, 9, 15, 17, 14, 10 e 8 °C alle ore 0, 3, 6, 9, 12, 15, 18 e 21. I punti prima scendono, poi salgono, poi scendono di nuovo. Per la @prop:fn-up-down, una funzione lineare cresce ovunque, decresce ovunque oppure è costante. Quindi la temperatura di questa giornata non è una funzione lineare del tempo. È una regola, ma il suo grafico non è una retta.
:::

## Da un grafico a una formula

Quando il grafico di una funzione lineare passa per i nodi della griglia, possiamo leggere la sua formula dal grafico. Ci servono $b$, il valore in uscita per il valore in ingresso 0, e $m$, la variazione del valore in uscita per ogni passo di 1 nel valore in ingresso.

::: example ex:fn-method-read-formula (Leggere la formula di una retta)
Una retta passa per i punti $(0, -2)$ e $(1, 1)$, e per $(2, 4)$. Trova la sua formula.

Passo 1. Leggi il valore in uscita per il valore in ingresso 0. La retta interseca l'asse $y$ in $(0, -2)$, quindi $b = -2$.

Passo 2. Leggi la variazione per un passo in avanti. Da $(0, -2)$ a $(1, 1)$ la retta avanza di 1 e sale di 3, quindi $m = 3$.

Passo 3. Scrivi la formula: $y = 3x - 2$.

Passo 4. Verifica con un terzo punto. Per $x = 2$, $3 \times 2 - 2 = 4$, e la retta passa per $(2, 4)$.
:::

Il Capitolo 2 mostra un modo per trovare $m$ a partire da due punti qualsiasi della retta, non solo da due punti distanti un passo. Il Capitolo 3 studia in dettaglio i due numeri $m$ e $b$ del grafico.

::: pitfall pit:fn-wrong-axis (Partire dall'asse sbagliato)
Mai vuole il costo di 4 ore nella @fig:fn-read. Trova 4 sull'asse dei costi e va verso destra. Il percorso non incontra la retta, perché la retta parte dal costo 6, e Mai resta senza risposta. È partita dall'asse sbagliato. Il valore in ingresso va sempre sull'asse orizzontale. Per trovare un valore in uscita, parti dall'asse orizzontale e vai verso l'alto. Per trovare un valore in ingresso, parti dall'asse verticale e vai verso destra. Pronuncia il nome di ciascun asse prima di cominciare: «ore in orizzontale, costo in verticale».
:::

::: check chk:fn-reading
1. Nella @fig:fn-read, leggi il costo di 2 ore. Verifica con la formula $c = 4h + 6$.
2. Usa la formula per trovare il numero di ore corrispondente al costo 38.
3. Il grafico di $y = -\tfrac{1}{2}x + 4$ sale o scende da sinistra a destra? Spiega perché.
4. Una retta passa per $(0, 5)$ e $(1, 3)$. Trova la sua formula.
:::
