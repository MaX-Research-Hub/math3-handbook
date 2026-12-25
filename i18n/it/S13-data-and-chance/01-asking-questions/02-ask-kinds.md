---
title: Parole e numeri
source: content/S13-data-and-chance/01-asking-questions/02-ask-kinds.md
source_hash: "7487b9d4"
translator: agent
reviewed_by: ""
---

Mai costruisce una tabella su sei alunni della sua classe, nella @fig:ask-kinds. Per ogni alunno scrive il mezzo con cui va a scuola, i minuti che impiega, il numero di fratelli e sorelle, il mese di nascita e il numero della scarpa. Alcune risposte sono parole, come «autobus» o «maggio». Le altre sono numeri. Mai può trovare la media dei minuti, ma non può trovare la media dei mezzi. Qual è la media tra «a piedi» e «autobus»? Il tipo di dati decide che cosa possiamo farci.

::: figure fig:ask-kinds {fig=s13-ask-kinds width=1}
Dati su sei alunni. Ogni riga è un alunno e ogni colonna è una domanda. Le due colonne evidenziate, il mezzo e il mese di nascita, contengono dati qualitativi. Le altre colonne contengono dati quantitativi.
:::

## Due tipi di dati

::: definition def:ask-kinds (Dati qualitativi e dati quantitativi) {lean="none: the school names for data whose values are names of groups and for data whose values are counts or measurements"}
I dati sono **dati qualitativi** quando ogni valore è il nome di una categoria, per esempio un colore, un mese o un mezzo di trasporto. I dati sono **dati quantitativi** quando ogni valore è un numero che conta o misura qualcosa, per esempio il numero di animali, un tempo o una lunghezza.
:::

Nella tabella di Mai, il mezzo e il mese di nascita sono dati qualitativi. I minuti per arrivare a scuola, il numero di fratelli e sorelle e il numero della scarpa sono dati quantitativi. I nomi degli alunni non rispondono a nessuna domanda. Servono solo a distinguere le righe.

Con i dati quantitativi possiamo fare calcoli. Possiamo sommare i minuti, trovare la loro media, oppure dire che Leo impiega 13 minuti più di Mai. Con i dati qualitativi possiamo solo contare. Possiamo dire che due alunni su sei vengono in autobus e che in questa tabella «a piedi» è frequente quanto «autobus». Non possiamo sommare due mezzi di trasporto.

I dati quantitativi hanno due forme. Un conteggio, come il numero di fratelli e sorelle di un alunno, è sempre un numero intero. Una misura, come un tempo o una lunghezza, può essere qualunque numero in un intervallo, e la arrotondiamo all'unità che scegliamo, per esempio un minuto o un centimetro.

::: example ex:ask-sort-data (Classificare i dati)
Di' se ogni insieme di dati è qualitativo o quantitativo.

1. La frutta preferita di ogni alunno di una classe.
2. La massa di ogni mela in una scatola, in grammi.
3. Il numero di gol in ogni partita di un campionato di calcio.
4. Il colore di ogni macchina in un parcheggio.

I dati del punto 1 e del punto 4 sono qualitativi, perché ogni valore è il nome di un gruppo. I dati del punto 2 e del punto 3 sono quantitativi. Le masse sono misure e i gol sono conteggi.
:::

::: example ex:ask-numbers-names (Un controesempio: numeri che sono nomi)
Ogni giocatore di una squadra di calcio ha un numero sulla maglia, per esempio 7 o 10. Questi numeri sono dati qualitativi, anche se sono scritti con le cifre. Il numero serve a riconoscere il giocatore e non conta né misura nulla. La media dei numeri di maglia di una squadra non significa niente: due squadre possono avere gli stessi giocatori con numeri diversi. I numeri di telefono, le linee degli autobus e i numeri civici sono nomi di questo tipo.
:::

## Scegliere il tipo

La stessa domanda può dare dati di tipo diverso, a seconda di come la poniamo. «Come vai a scuola?» dà dati qualitativi. «Quanti minuti ti servono per andare a scuola?» dà dati quantitativi. A volte trasformiamo i dati quantitativi in categorie apposta, per esempio «meno di 10 minuti», «da 10 a 19 minuti» e «20 minuti o più». Nel Capitolo 2 lo facciamo per disegnare un istogramma.

::: example ex:ask-plan-kind (Che tipo di dati, e che cosa possiamo farci?)
Sam fa tre domande a ogni alunno della sua classe: «In che mese sei nato?», «Quanti libri hai letto il mese scorso?» e «Quanto sei alto, in centimetri?». Di' che tipo di dati dà ogni domanda e una cosa che Sam può farci.

Passo 1. Il mese di nascita è qualitativo. Sam può contare quanti alunni sono nati in ogni mese e trovare il mese più comune.

Passo 2. Il numero di libri è quantitativo, ed è un conteggio. Sam può trovare il numero totale di libri e la media per alunno.

Passo 3. L'altezza è quantitativa, ed è una misura. Sam può trovare l'alunno più alto e quello più basso, e la differenza tra le loro altezze.
:::

::: pitfall pit:ask-mean-of-names (La media di categorie)
Minh scrive i mesi di nascita dei suoi amici con i numeri: gennaio è 1, febbraio è 2, e così via. I suoi amici sono nati in gennaio, febbraio e dicembre, quindi ottiene i numeri 1, 2 e 12, con media 5. Dice: «In media, i miei amici sono nati in maggio». Ma nessun amico è nato vicino a maggio, e dicembre è accanto a gennaio. I numeri da 1 a 12 sono solo nomi per i mesi, quindi la media di quei numeri non ci dice niente. I dati qualitativi si contano; non ci si fanno calcoli.
:::

::: check chk:ask-kinds
1. Il numero della scarpa di un alunno è qualitativo o quantitativo? La marca delle scarpe è qualitativa o quantitativa?
2. Scrivi una domanda statistica che dà dati qualitativi e una che dà dati quantitativi, tutte e due sugli animali domestici.
3. Leo somma i numeri civici degli alunni della sua classe e divide per il numero degli alunni. Perché il suo risultato non significa niente?
4. «Il numero dell'autobus che prende ogni alunno» è qualitativo o quantitativo?
:::
