---
title: I campioni variano
source: content/S13-data-and-chance/06-samples/04-smp-vary.md
source_hash: "e85a9ab8"
translator: agent
reviewed_by: ""
---

Mai sceglie un secondo campione casuale di 40 alunni e la sua media del tempo di lettura è 66 minuti, non 72. Ha fatto un errore? No. Campioni casuali diversi contengono alunni diversi, quindi danno risultati diversi.

## Molti campioni da una popolazione

::: definition def:smp-variation (Variabilità campionaria) {lean="none: the school name for the differences between the results of different samples from the same population"}
La **variabilità campionaria** è la differenza tra i risultati, come le medie o le mediane, di campioni diversi della stessa popolazione.
:::

Per vedere la variabilità campionaria, possiamo prendere molti campioni casuali da una popolazione che conosciamo. La @fig:smp-means usa i 60 alunni di prima media, la cui media è 70 minuti. Un computer ha estratto 30 campioni casuali di 4 alunni e 30 campioni casuali di 16 alunni, e ha trovato la media di ogni campione.

::: figure fig:smp-means {fig=s13-smp-means width=1}
Le medie di 30 campioni casuali di 4 alunni (in alto) e di 30 campioni casuali di 16 alunni (in basso) presi dai 60 alunni di prima media, arrotondate a multipli di 5 minuti. La linea tratteggiata è la media di tutti i 60 alunni, 70 minuti.
:::

La figura mostra due fatti. Primo, le medie dei campioni stanno da una parte e dall'altra di 70, senza pendere da un lato: i campioni casuali non sono distorti. Secondo, le medie dei campioni più grandi sono molto più vicine tra loro. Le medie dei campioni di 4 vanno da 30 a 145 minuti, e le medie dei campioni di 16 solo da 50 a 85 minuti. Un campione casuale più grande di solito dà una stima più vicina al vero.

Qui il secondo fatto viene dall'esperienza. I volumi successivi lo dimostrano con il linguaggio della probabilità. Ma una parte si può già dimostrare: le medie possibili dei campioni di $n$ elementi stanno tutte in un intervallo che si stringe al crescere di $n$.

::: proposition prop:smp-narrow (Le medie campionarie possibili si restringono)
Una popolazione ha $N$ valori. Per $n$ da 1 a $N$, sia $L_n$ la media degli $n$ valori più piccoli e $H_n$ la media degli $n$ valori più grandi. Allora:

1. la media di ogni campione di $n$ elementi sta tra $L_n$ e $H_n$;
2. $L_n \leq L_{n+1}$ e $H_{n+1} \leq H_n$ per $n$ minore di $N$;
3. $L_N$ e $H_N$ sono entrambi uguali alla media della popolazione.
:::

::: proof
Metti in ordine i valori della popolazione: $x_1 \leq x_2 \leq \dots \leq x_N$.

1. Metti in ordine i valori di un campione di $n$ elementi: $y_1 \leq y_2 \leq \dots \leq y_n$. Per ogni $i$, i valori $y_1, \dots, y_i$ sono $i$ valori della popolazione minori o uguali a $y_i$. Quindi l'$i$-ésimo valore più piccolo della popolazione è al massimo $y_i$, cioè $x_i \leq y_i$. Sommando, $y_1 + \dots + y_n \geq x_1 + \dots + x_n$, e dividendo per $n$ si ottiene che la media del campione è almeno $L_n$. Allo stesso modo, è al massimo $H_n$.
2. Il valore $x_{n+1}$ è almeno ciascuno tra $x_1, \dots, x_n$, quindi è almeno la loro media $L_n$. Allora $L_{n+1} = \dfrac{n \times L_n + x_{n+1}}{n + 1} \geq \dfrac{n \times L_n + L_n}{n + 1} = L_n$. Allo stesso modo, $H_{n+1} \leq H_n$.
3. Gli $N$ valori più piccoli sono tutti i valori della popolazione, e lo stesso vale per gli $N$ valori più grandi.
:::

La @fig:smp-funnel mostra gli intervalli da $L_n$ a $H_n$ per una popolazione di 10 valori con media 9.

::: figure fig:smp-funnel {fig=s13-smp-funnel width=1}
La popolazione 2, 3, 5, 6, 8, 9, 11, 12, 15, 19 con media 9. Per ogni $n$, la barra va da $L_n$ a $H_n$: ogni campione di $n$ elementi ha la sua media su questa barra. Le barre si accorciano al crescere di $n$, fino al punto 9 per $n = 10$.
:::

::: example ex:smp-narrow (L'intervallo per i campioni di 5)
Per la popolazione della @fig:smp-funnel, trova l'intervallo delle medie dei campioni di 5 elementi.

Passo 1. I 5 valori più piccoli sono 2, 3, 5, 6, 8, con somma 24. Quindi $L_5 = 24 \div 5 = 4.8$.

Passo 2. I 5 valori più grandi sono 9, 11, 12, 15, 19, con somma 66. Quindi $H_5 = 66 \div 5 = 13.2$.

Passo 3. Per la @prop:smp-narrow, ogni campione di 5 elementi ha la sua media tra 4.8 e 13.2. Per i campioni di 1 elemento, l'intervallo andava da 2 a 19.
:::

::: example ex:smp-not-variation (Un controesempio: un errore non è variabilità campionaria)
Due campioni casuali di 10 alunni danno i tempi medi di lettura 68 e 95 minuti. Mai controlla il secondo campione e scopre che un alunno aveva detto 30 minuti, ma lei ha scritto 300. Con il valore giusto, la media è 68 minuti. La differenza di 27 minuti era un errore nei dati, non variabilità campionaria. La variabilità campionaria dipende solo dalla scelta di elementi diversi.
:::

::: pitfall pit:smp-one-small (Fidarsi di un campione piccolo)
Sam prende un campione casuale di 4 alunni e trova la media 135 minuti. Dice alla classe che gli alunni di prima media leggono circa 135 minuti a settimana. Nella @fig:smp-means, alcuni campioni di 4 hanno medie lontane da 70. Un campione piccolo può essere molto lontano dal vero, anche se è casuale. Usa un campione più grande, oppure di' chiaramente quanto era piccolo il campione.
:::

::: check chk:smp-vary
1. Due campioni casuali di 10 alunni hanno le altezze medie 151 cm e 155 cm. Questo mostra che qualcuno ha fatto un errore?
2. Nella @fig:smp-means, qual è il campo di variazione delle medie dei campioni di 4, e di quelli di 16?
3. La popolazione è 1, 2, 3, 4, 5. Quali sono la media minima e la media massima possibili di un campione di 2 elementi?
4. Mai prende un campione di tutti i 600 alunni. La sua media può essere diversa dalla media della popolazione?
:::
