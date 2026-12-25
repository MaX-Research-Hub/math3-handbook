---
title: La moda e tre indici di posizione centrale
source: content/S13-data-and-chance/03-mean-median-mode/03-mid-mode.md
source_hash: "b79378b4"
translator: agent
reviewed_by: ""
---

Il negozio della scuola vende magliette nelle taglie S, M, L e XL. Il mese scorso ne ha vendute 12 in taglia S, 31 in taglia M, 20 in taglia L e 7 in taglia XL. Per ordinare nuove magliette, il negoziante vuole sapere quale taglia si vende di più. Una taglia media non ha senso, perché le taglie sono categorie. La risposta è M, la taglia con la frequenza maggiore.

## Il valore più frequente

::: definition def:mid-mode (Moda e indice di posizione centrale) {lean="none: the school names for a value of greatest frequency in data, and for the mean, the median and the mode as one-number summaries of where the data lie"}
La **moda** dei dati è un valore con la frequenza maggiore. I dati possono avere più di una moda, quando due o più valori hanno la frequenza maggiore. La media, la mediana e la moda sono tutte e tre un **indice di posizione centrale**: un numero che indica dove si trova il centro dei dati.
:::

La moda funziona per i dati qualitativi e per i dati quantitativi. La media e la mediana funzionano solo per i dati quantitativi, perché sommano o ordinano i valori. Per i gol della @fig:mid-table la moda è 1 gol, con 6 partite. Nella paghetta all'inizio del capitolo, la moda è 10.

::: example ex:mid-two-modes (Due mode)
I numeri di scarpa di 9 alunni sono 35, 36, 36, 37, 38, 38, 39, 40, 41. I valori 36 e 38 hanno entrambi frequenza 2, e nessun valore ne ha di più. Quindi i dati hanno due mode, 36 e 38.
:::

::: example ex:mid-no-mode (Un controesempio: una moda che non dice nulla)
Le altezze di 5 alunni sono 141, 147, 150, 153 e 160 cm. Ogni valore ha frequenza 1, quindi per la definizione ogni valore è una moda. Se tutti i valori sono mode, la moda non dice nulla sul centro. Quando pochi valori si ripetono, usa la mediana o la media.
:::

## Spostare tutti i valori

La classe di Ben ha fatto una verifica, e l'insegnante aggiunge un bonus di 3 punti a ogni alunno. Che cosa succede ai tre indici di posizione centrale? La @fig:mid-shift mostra dati piccoli prima e dopo: tutto il diagramma a punti si sposta di 3 verso destra.

::: figure fig:mid-shift {fig=s13-mid-shift width=0.85}
I dati 2, 3, 3, 4, 6 e gli stessi dati con 3 aggiunto a ogni valore. Il diagramma a punti si sposta di 3 verso destra, e così anche la media, da 3.6 a 6.6.
:::

::: proposition prop:mid-shift (Aggiungere un numero a ogni valore)
Quando si aggiunge lo stesso numero $k$ a ogni dato, la media, la mediana e ogni moda aumentano di $k$.
:::

::: proof
Siano i dati $x_1, x_2, \ldots, x_n$. La nuova somma è $(x_1 + k) + (x_2 + k) + \cdots + (x_n + k) = (x_1 + x_2 + \cdots + x_n) + n \times k$. Dividiamo per $n$: la nuova media è la vecchia media più $k$. Aggiungere $k$ non cambia l'ordine dei valori, perché $x_i \leq x_j$ esattamente quando $x_i + k \leq x_j + k$. Quindi i valori nei posti centrali sono quelli vecchi più $k$, e lo stesso vale per la mediana, anche quando è la media di due valori. Infine, il valore $x + k$ compare nei nuovi dati tante volte quante $x$ compare nei vecchi. Quindi anche i valori di frequenza maggiore si spostano di $k$.
:::

Lo stesso tipo di dimostrazione mostra che moltiplicare ogni valore per un numero positivo $k$ moltiplica la media, la mediana e ogni moda per $k$. Per esempio, se tutti i prezzi aumentano del 10%, ogni prezzo viene moltiplicato per 1.1, e lo stesso succede alla media e alla mediana.

::: example ex:mid-bonus (Usare la regola)
I punti di una verifica hanno media 61, mediana 58 e moda 55. Ogni alunno riceve un bonus di 3 punti. Trova i nuovi indici di posizione centrale senza usare i dati.

Passo 1. Il bonus aggiunge $k = 3$ a ogni valore.

Passo 2. Per la @prop:mid-shift, la nuova media è $61 + 3 = 64$, la nuova mediana è $58 + 3 = 61$, e la nuova moda è $55 + 3 = 58$.
:::

::: pitfall pit:mid-mode-frequency (La moda è un valore, non una frequenza)
Minh dice: «La moda dei gol è 6.» Ma 6 è il numero di partite con 1 gol, non un numero di gol. La moda è il valore, 1 gol. La sua frequenza, 6, dice quante volte la moda si presenta.
:::

::: check chk:mid-mode
1. Trova la moda dei colori rosso, blu, rosso, verde, blu, rosso, giallo.
2. Trova le mode di 4, 7, 7, 2, 4, 9, 1.
3. Perché per le taglie del negozio di questa sezione c'è una moda, ma non una media?
4. La media di alcune temperature è 12 gradi e la mediana è 11 gradi. Ogni temperatura scende di 5 gradi. Trova la nuova media e la nuova mediana.
:::
