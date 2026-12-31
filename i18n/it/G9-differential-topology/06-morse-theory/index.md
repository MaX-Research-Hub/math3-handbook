---
title: Teoria di Morse
source: content/G9-differential-topology/06-morse-theory/index.md
source_hash: "def82fd3"
translator: agent
reviewed_by: ""
---

Un anello sta in piedi su un tavolo dentro una vasca vuota. L'acqua entra lentamente e a ogni istante tu guardi solo la parte dell'anello che è sott'acqua. Per la maggior parte del tempo questa parte cresce senza cambiare forma. In quattro momenti, e in nessun altro, qualcosa le succede, come nella @fig:mrse-opening. Quanto di una varietà puoi conoscere da un elenco di momenti come questo?

::: figure fig:mrse-opening {fig=g9-mrse-opening width=1.0}
Un toro a cinque livelli dell'acqua, con i quattro punti critici dell'altezza. La parte sott'acqua è un disco, poi una corona circolare, poi un toro con un buco, e infine il toro intero. In (c) la curva di livello ha un punto doppio. I punti tratteggiati stanno sul lato che non vediamo.
:::

Questo capitolo risponde alla domanda per una funzione su una qualsiasi varietà i cui punti critici sono non degeneri. Tra i valori critici la forma resta invariata e in un punto critico si attacca una cella. Così un elenco di punti critici dà un complesso di celle, limiti per l'omologia e, in alcuni casi, l'omologia stessa.

## Obiettivi

Dopo questo capitolo potrai:

- trovare i punti critici di una funzione su una varietà, decidere se sono non degeneri e calcolare i loro indici;
- modificare leggermente una funzione in modo che diventi una funzione di Morse con valori critici distinti;
- confrontare due varietà di sottolivello con il flusso di un campo di tipo gradiente;
- descrivere la variazione in un punto critico come attaccamento di una cella e costruire un complesso di celle finito da una funzione di Morse;
- usare le disuguaglianze di Morse in tutti e due i sensi: per limitare l'omologia e per limitare il numero di punti critici;
- calcolare l'omologia degli spazi proiettivi, di $SO(3)$ e dei fibrati in sfere a partire da un'unica funzione;
- sostituire una funzione su una griglia con un gradiente discreto e calcolare l'omologia dalle celle critiche.

## Prerequisiti

Dal Capitolo 1 ti servono il teorema di Sard (@thm:msrd-morse-sard), gli insiemi di sottolivello (@prop:msrd-sublevel) e l'embedding chiuso di una varietà (@thm:msrd-whitney). Dal Capitolo 5 ti servono il collare del bordo (@thm:tubn-collar), l'incollaggio di varietà (@prop:tubn-gluing) e il doppio (@def:tubn-double). Da G4 ti servono i flussi (@thm:vff-fundamental-flows), le [[smooth-partition-of-unity|partizioni dell'unità]] e le [[exhaustion-function|funzioni di esaustione]]. Da G5 ti servono le [[cell-attachment|celle attaccate]], i [[cw-complex|complessi CW]] con l'[[cellular-approximation-theorem|approssimazione cellulare]] (@thm:cell-approximation) e l'omologia cellulare (@thm:cell-cellular-singular). La legge d'inerzia per le forme quadratiche è il @thm:form-sylvester.
