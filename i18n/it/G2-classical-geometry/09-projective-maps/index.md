---
title: Trasformazioni proiettive, il birapporto e il teorema fondamentale
source: content/G2-classical-geometry/09-projective-maps/index.md
source_hash: "007f2904"
translator: agent
reviewed_by: ""
---

Scatta una fotografia di un pavimento piastrellato, come nella @fig:pmap-opening. Le piastrelle quadrate diventano quadrilateri di dimensioni diverse, e nessuna lunghezza e nessun angolo del pavimento sopravvive. Le rette restano rette, però, e un punto su una retta resta su quella retta. Un'applicazione del piano proiettivo trasforma il pavimento nella fotografia. È determinata dalle immagini di quattro angoli, quindi quattro punti nella fotografia bastano per ricostruire tutto il pavimento.

::: figure fig:pmap-opening {fig=g2-pmap-opening width=0.9}
Una fotografia di un pavimento di piastrelle quadrate $4 \times 3$, e il pavimento stesso. Una trasformazione proiettiva trasforma il pavimento nella fotografia. È determinata dai quattro angoli e trasforma la piastrella in grigio nella piastrella in grigio.
:::

Questo capitolo studia queste applicazioni. Provengono da matrici invertibili e formano il gruppo lineare proiettivo. Quattro punti in posizione generale fissano un'applicazione del piano e, sui numeri reali, ogni biiezione che conserva le rette è una di queste applicazioni. Le lunghezze e i rapporti tra lunghezze si perdono, ma sopravvive un numero legato a quattro punti di una retta: il birapporto. Con esso si confrontano punti su rette diverse e si costruiscono le coniche a partire dalle rette. L'ultima sezione dimostra il teorema di Pascal su sei punti di una conica e il suo duale, il teorema di Brianchon.

## Obiettivi

Dopo questo capitolo saprai:

- trovare la matrice della trasformazione proiettiva che manda quattro punti dati in altri quattro punti dati;
- spiegare perché una matrice e i suoi multipli non nulli danno la stessa applicazione, e descrivere $\mathrm{PGL}_3(F)$;
- enunciare e usare il teorema fondamentale per le biiezioni di $\mathbb{RP}^2$ che conservano le rette;
- calcolare un birapporto, elencare i suoi sei valori al variare dell'ordine e costruire con la riga il quarto armonico;
- scrivere una trasformazione proiettiva tra due rette come prodotto di prospettività;
- portare una conica reale con un punto nella forma normale $xz = y^2$ e parametrizzarla con una retta;
- trovare la polare di un punto e dimostrare i teoremi di Pascal e Brianchon;
- raddrizzare un piano fotografato con un programma e verificare il teorema di Pascal su ogni esagono inscritto in una piccola conica.

## Prerequisiti

Dal Capitolo 8 servono il piano proiettivo $\mathbf{P}^2(F)$, le coordinate omogenee, la congiungente e l'intersezione tramite prodotto vettoriale (@thm:rpp-join-meet), le carte affine (@def:rpp-affine-chart) e la dualità (@sec:rpp-duality). Dal Capitolo 5 servono le trasformazioni affini e il teorema fondamentale della geometria affine (@thm:afg-fundamental). Da A2 servono le forme quadratiche e la legge d'inerzia di Sylvester (@thm:form-sylvester). Da A3 servono le azioni di gruppo (@def:act-action) e il primo teorema di isomorfismo (@thm:hom-first-isomorphism).
