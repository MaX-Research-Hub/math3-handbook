---
title: Frecce che si sommano
source: content/S23-vectors-and-complex-numbers/01-arrows-that-add/index.md
source_hash: "1355ca15"
translator: agent
reviewed_by: ""
---

Una barca parte dal punto $P$ su una sponda del fiume e punta dritta verso l'altra sponda a 4 km/h. L'acqua la trascina a valle a 3 km/h. In un'ora la barca compie due spostamenti contemporaneamente: 4 km verso l'altra sponda e 3 km lungo il fiume. La @fig:river-opening disegna i due spostamenti come frecce. La barca non approda esattamente di fronte a $P$. Approda in $Q$, e il suo percorso è la terza freccia, da $P$ a $Q$. Per il teorema di Pitagora questa freccia è lunga $\sqrt{4^2 + 3^2} = 5$ km, quindi la barca si muove a 5 km/h.

::: figure fig:river-opening {fig=s23-river-opening width=0.75}
In un'ora la barca percorre 4 km verso l'altra sponda e il fiume la trascina di 3 km a valle. I due spostamenti insieme la portano da $P$ a $Q$: una freccia di lunghezza 5.
:::

Due frecce possono quindi sommarsi in una terza freccia, e la lunghezza della somma non è la somma delle lunghezze. Questo capitolo rende esatta questa idea. Risponde anche a una domanda che chi guida una barca si pone ogni giorno: in quale direzione deve puntare la barca per approdare esattamente di fronte a $P$? Trovi la risposta nella @sec:combinations.

Una freccia di questo tipo è un vettore. I vettori descrivono spostamenti, forze e velocità, e si sommano secondo una regola che si può disegnare. In questo capitolo lavoriamo solo con disegni; nel Capitolo 2 gli stessi vettori ricevono delle coordinate.

## Obiettivi

Dopo questo capitolo saprai:

1. disegnare la somma di due vettori con la regola del triangolo e con la regola del parallelogramma;
2. calcolare con somme, differenze e multipli di vettori, giustificando ogni passo con una regola;
3. stabilire se tre punti sono allineati con i multipli di un vettore;
4. scrivere un vettore come combinazione di due vettori non paralleli;
5. dimostrare fatti di geometria piana con i vettori, come il punto d'incontro delle mediane di un triangolo.

## Che cosa ti serve

Dai volumi precedenti servono le traslazioni del piano, il parallelogramma e le sue diagonali, i triangoli simili e il teorema di Pitagora. Il capitolo richiama ogni fatto nel punto in cui serve.

::: note {for=teachers}
Il capitolo costruisce i vettori come spostamenti del piano (traslazioni) prima ancora di introdurre le coordinate, così un vettore ha una direzione e una lunghezza ma nessuna posizione. L'errore più comune a questo stadio è trattare un vettore come un punto con una posizione fissa; il @pit:vector-has-no-place e l'@exr:vector-or-point lo affrontano, e il Capitolo 2 ci torna con i vettori posizione. Un secondo errore comune è sommare le lunghezze invece delle frecce (@pit:sum-of-lengths). Le dimostrazioni usano fatti sui parallelogrammi e sui triangoli simili dei volumi di geometria; una classe può trattare i casi in cui tutti i punti sono allineati come una breve discussione. Le Sezioni 1 e 2 occupano ciascuna una lezione; la Sezione 4, con le mediane di un triangolo, è la prima occasione in cui i vettori dimostrano un teorema di geometria, e merita una lezione intera.
:::
