---
title: Che cos'è una dimostrazione?
source: content/S16-euclidean-geometry/01-what-is-a-proof/index.md
source_hash: "77011059"
translator: agent
reviewed_by: ""
---

Segna alcuni punti su una circonferenza e unisci ogni coppia con un segmento. I segmenti dividono l'interno della circonferenza in regioni. Con 1 punto c'è 1 regione, con 2 punti ce ne sono 2, con 3 punti 4, con 4 punti 8 e con 5 punti 16 (@fig:prf-opening). Quante regioni ci sono con 6 punti?

::: figure fig:prf-opening {fig=s16-prf-opening width=1.0}
Da uno a cinque punti su una circonferenza, ogni coppia unita da un segmento. Il numero di regioni è 1, 2, 4, 8 e 16.
:::

I numeri raddoppiano ogni volta, quindi la risposta sembra 32. Disegna con cura e conta. Trovi 31, mai 32. E se metti i 6 punti ai vertici di un esagono regolare, trovi solo 30. Cinque figure hanno suggerito una regolarità, e la regolarità era falsa. In questo capitolo ci chiediamo come possiamo sapere che un enunciato di geometria è vero per ogni figura, e non solo per quelle che abbiamo disegnato. La risposta è una dimostrazione: una catena di ragionamenti che parte da pochi enunciati che accettiamo, gli assiomi.

## Obiettivi

Dopo questo capitolo saprai:

1. spiegare perché una regolarità o un disegno non dimostrano un enunciato;
2. distinguere un termine primitivo da uno definito, e controllare una definizione;
3. enunciare i primi quattro assiomi del libro, sulla retta, la distanza, l'ordine dei punti su una retta e la misura degli angoli;
4. dimostrare un teorema su due colonne, e dimostrare un teorema per assurdo;
5. scrivere il enunciato inverso di un enunciato, e decidere se è vero.

## Che cosa ti serve

Ti servono le parole punto, retta, segmento, semiretta e angolo, e la misura degli angoli in gradi, da S7 Figure, area e volume. Ti serve il valore assoluto $|x|$ di un numero da S10 Interi e numeri razionali. L'idea di controesempio viene da S11 Espressioni ed equazioni. S12 Geometria e trasformazioni ha dato i primi ragionamenti in geometria; questo capitolo ricomincia dall'inizio.

::: note {for=teachers}
Questo capitolo stabilisce le regole di tutto il libro, per questo è più lento degli altri. Gli assiomi seguono Birkhoff [@birkhoff1932]: un righello e un goniometro con i numeri fanno parte degli assiomi, così l'ordine dei punti e la somma degli angoli si riducono a fatti sui numeri. Gli studenti non devono imparare gli assiomi a memoria, ma devono imparare a citarli. I teoremi del capitolo sono facili di proposito: angoli opposti al vertice, due rette che si incontrano una volta, e la perpendicolare per un punto. Ciò che conta è la forma delle dimostrazioni. Gli errori più frequenti sono un motivo come «dalla figura», e una dimostrazione che usa la propria conclusione (@pit:prf-circular). La Sezione 6 sul enunciato inverso prepara un'abitudine che tutti i capitoli successivi usano. Le Sezioni 1 e 2 bastano per una lezione, le Sezioni 3 e 4 richiedono una lezione ciascuna, e la Sezione 5 ne merita due.
:::
