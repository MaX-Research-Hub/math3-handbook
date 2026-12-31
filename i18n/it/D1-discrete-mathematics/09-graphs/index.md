---
title: Grafi
source: content/D1-discrete-mathematics/09-graphs/index.md
source_hash: "6e84c02e"
translator: agent
reviewed_by: ""
---

Nella città di Königsberg un fiume circonda un'isola e si divide in due rami. Sette ponti uniscono le quattro zone di terra, come nella @fig:konigsberg. Gli abitanti della città si fecero una domanda: si può attraversare la città passando per ogni ponte esattamente una volta? Eulero vi rispose nel 1736. Vide che la forma della terra, la lunghezza dei ponti e l'ordine delle strade non contano. Conta una sola cosa: quale ponte unisce quali due zone di terra. Così sostituì ogni zona di terra con un punto e ogni ponte con una linea fra due punti.

::: figure fig:konigsberg {fig=d1-konigsberg width=0.95}
I sette ponti di Königsberg. Nel primo riquadro: il fiume, l'isola $A$, le sponde $B$ e $C$, e la terra $D$ fra i due rami. Nel secondo: un vertice per ogni zona di terra e un arco per ogni ponte. Il vertice $A$ ha 5 archi, e $B$, $C$ e $D$ ne hanno 3 ciascuno.
:::

Il secondo disegno è un grafo: un insieme di punti, i vertici, e un insieme di linee, gli archi, ciascuna fra due vertici. Con questa idea Eulero vide subito la risposta. Una passeggiata che attraversa ogni ponte una volta entra in una zona di terra tante volte quante ne esce, tranne all'inizio e alla fine. Quindi tutte le zone di terra, tranne al più due, devono toccare un numero pari di ponti. A Königsberg tutte e quattro ne toccano un numero dispari, e una passeggiata così non esiste.

Questo capitolo apre la parte del volume dedicata ai grafi. Presenta le definizioni che i Capitoli da 10 a 14 utilizzano: grafi semplici, gradi, i grafi speciali con un nome, sottografi, complementi e isomorfismo. Il primo teorema è il lemma delle strette di mano del Capitolo 1 nelle parole dei grafi. Porta a chiedersi quali liste di numeri siano i gradi di un grafo, e a un algoritmo che vi risponde. Il capitolo si chiude con i due modi di memorizzare un grafo nel computer, e con il tipo Go per i grafi che i programmi dei Capitoli da 9 a 14 condividono.

## Obiettivi

Dopo questo capitolo potrai:

- modellare un problema con un grafo, e dire che cosa rappresentano i vertici e gli archi;
- usare il linguaggio dei grafi: vertice, arco, adiacente, vicino, grado, regolare;
- dimostrare che la somma dei gradi è il doppio del numero degli archi, e usarla per dimostrare che un grafo con certi gradi non esiste;
- decidere con l'algoritmo di Havel-Hakimi se una lista di numeri è la sequenza dei gradi di un grafo, e costruire un grafo di questo tipo;
- nominare e disegnare i grafi completi, i cammini, i cicli, i grafi bipartiti completi, gli ipercubi e il grafo di Petersen, e contare i loro archi;
- distinguere un sottografo da un sottografo indotto, e trovare il complementare di un grafo;
- dimostrare che due grafi sono isomorfi con una biiezione, e dimostrare che non lo sono con un invariante;
- memorizzare un grafo come liste di adiacenza o come una matrice di 0 e 1, e leggere un grafo da un file di testo con un programma.

## Prerequisiti

Ti serve il Capitolo 1: il conteggio delle strette di mano (@prop:handshake-count) e il [[double-counting|doppio conteggio]]. Dal Capitolo 2 ti serve il coefficiente binomiale $\binom{n}{2}$ come numero di 2-sottoinsiemi di un insieme con $n$ elementi. Da F1 ti servono [[relation|relazioni]] e [[symmetric-relation|relazioni simmetriche]] (F1, Capitolo 6), le funzioni [[bijective|biiettive]] (F1, Capitolo 5), le [[equivalence-relation|relazioni di equivalenza]] (F1, Capitolo 6) e il [[pigeonhole-principle|principio dei cassetti]] (F1, Capitolo 10). L'ultima sezione contiene un collegamento con A1 sui prodotti di matrici; puoi saltarla.
