---
title: "Prismi e cilindri"
source: content/S12-geometry-and-transformations/11-prisms-and-cylinders/index.md
source_hash: "d6f6c721"
translator: agent
reviewed_by: ""
---

Lan ha due pile di 12 monete uguali. Una pila sta dritta. Spinge l'altra, in modo che ogni moneta si trovi un po' a destra della moneta che ha sotto, come nella @fig:cyl-opening. Ora la seconda pila è inclinata e il suo fianco sembra più lungo del fianco della prima pila.

::: figure fig:cyl-opening {fig=s12-cyl-opening width=0.6}
Due pile di 12 monete uguali, con la stessa altezza. La prima pila sta dritta. Nella seconda pila ogni moneta è spostata un po' a destra della moneta che ha sotto.
:::

Quale pila ha più metallo? Ogni moneta è uguale, quindi la risposta deve essere «nessuna delle due». Ma la pila inclinata è un nuovo tipo di solido. Non è una scatola da riempire di cubetti e il suo fianco è più lungo. In questo capitolo scopri perché la risposta «nessuna delle due» è corretta e cosa questa idea ci dice sui volumi degli altri solidi.

Una pila di monete è un cilindro e una pila di fogli di carta quadrati è un prisma. Hai incontrato entrambi i solidi in S7. In S7, Capitolo 10, hai trovato il volume di una scatola a strati. Qui usi ancora gli strati, per ogni prisma e per ogni cilindro. Impari perché un prisma e un cilindro hanno volume «area della base per l'altezza», anche quando sono inclinati. Alla fine trovi quanto cartoncino o metallo serve per fare una scatola o una lattina.

::: note {for=teachers}
Il capitolo estende la regola «base per altezza» di S7 dalle scatole a tutti i prismi e ai cilindri. Per i prismi retti si dimostra con il taglio: una scatola tagliata lungo un piano diagonale dà due prismi triangolari, ogni triangolo si divide in due triangoli rettangoli e ogni poligono si divide in triangoli. Per i prismi obliqui e per i cilindri si usa il principio di Cavalieri, che il capitolo prende come fatto fondamentale e rende credibile con una pila di carta. Il cilindro è confrontato con una scatola la cui base ha area $\pi r^2$, così la formula $V = \pi r^2 h$ usa l'area del cerchio di S7, Capitolo 9. Attenzione a quattro errori abituali: prendere lo spigolo obliquo per l'altezza, prendere la faccia a terra per la base, usare il diametro al posto del raggio, mescolare unità quadrate e unità cubiche. Jacobs [@jacobs2003] e il libro giapponese per la prima media [@kodaira1992] trattano gli stessi solidi.
:::

## Obiettivi

Dopo questo capitolo saprai:

- indicare la base e l'altezza di un prisma, anche quando è appoggiato su un fianco, e descrivere una sezione parallela alla base;
- dimostrare che un prisma retto ha volume $V = Bh$, dividendolo in prismi triangolari;
- enunciare il principio di Cavalieri e usarlo per trovare il volume di un prisma obliquo;
- trovare il volume di un cilindro con $V = \pi r^2 h$, in unità cubiche e in litri, e trovare un raggio o un'altezza che manca;
- trovare l'area della superficie di un prisma e di un cilindro a partire dallo sviluppo piano.

## Prima di cominciare

Da S7, Capitolo 10, ti serve il [[volume|volume]] di un [[cuboid|parallelepipedo rettangolo]]: lunghezza per larghezza per altezza, cioè l'area della base per l'altezza. Ti serve la [[capacity|capacità]] in [[litre|litri]], con $1\ \text{L} = 1000\ \text{cm}^3$. Da S7, Capitolo 11, ti servono il [[prism|prisma]], il suo [[net|sviluppo]] e la sua [[surface-area-of-solid|area della superficie]]. Da S7, Capitoli 8 e 9, ti servono il [[radius|raggio]] di una circonferenza e la sua lunghezza ([[circumference|circonferenza]]) $2\pi r$, il numero [[pi-ratio|$\pi$]] e l'area $\pi r^2$ di un cerchio. Da S11 ti serve risolvere un'[[equation|equazione]] come $12h = 300$.
