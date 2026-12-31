---
title: Trasversalità
source: content/G9-differential-topology/02-transversality/index.md
source_hash: "44a0ce37"
translator: agent
reviewed_by: ""
---

La retta $y = 1/2$ taglia la parabola $y = x^2$ in due punti, mentre la retta $y = -1/2$ non la incontra. Se sposti di poco una di queste rette, il numero di punti non cambia. La retta $y = 0$ tocca la parabola in un punto. Quasi ogni spostamento dà due punti oppure nessuno, come mostra la @fig:trnv-opening. Le figure del primo tipo sopravvivono a un piccolo cambiamento, e una figura del secondo tipo si può cambiare in una del primo.

::: figure fig:trnv-opening {fig=g9-trnv-opening width=1.0}
Una parabola con le rette $y = c$ per $c = 1/2$, $0$ e $-1/2$, e il numero di punti comuni come funzione di $c$. (a) La retta $y = 1/2$ incontra la parabola in due punti. (b) La retta $y = 0$ la tocca. (c) La retta $y = -1/2$ non la incontra. (d) Il numero di punti è costante in un intorno di ogni $c \neq 0$, e salta in $c = 0$.
:::

In questo capitolo trasformiamo tutte e due le osservazioni in teoremi per applicazioni tra varietà. Con essi stabiliamo come appare un'applicazione in posizione generale. Ogni capitolo successivo di questo libro usa questi strumenti per portare qualcosa in posizione generale.

## Obiettivi

Dopo questo capitolo potrai:

- stabilire se un'applicazione di una varietà con bordo è trasversale a una sottovarietà, e determinare la sua controimmagine con il bordo corretto;
- sostituire un'applicazione continua con una liscia vicina, e un'omotopia di applicazioni lisce con un'omotopia liscia;
- deformare un'applicazione fino a renderla trasversale a una sottovarietà, tenendola fissa vicino a un insieme chiuso in cui è già trasversale;
- determinare come è connesso il complementare di una sottovarietà, e trasformare un'applicazione di una superficie in un embedding in dimensione 5 o più;
- dimostrare che le immersioni, gli embedding e le applicazioni trasversali di una varietà compatta sopravvivono a piccole perturbazioni con derivate prime piccole;
- usare i getti per elencare i punti singolari che un'applicazione in posizione generale può avere;
- contare gli incroci di due curve chiuse con un programma, e verificare che il conteggio sia corretto.

## Prerequisiti

Da G4 servono le applicazioni [[transverse-maps|trasversali]] con le loro controimmagini e le famiglie (@def:pou-transverse, @prop:pou-transversality, @prop:pou-parametric), le [[smooth-homotopy|omotopie lisce]] (@def:pou-smooth-homotopy), le [[smooth-partition-of-unity|partizioni dell'unità]] (@thm:pou-partition-exists) e il teorema di Sard (@thm:pou-sard). Servono inoltre le [[manifold-with-boundary|varietà con bordo]] (@def:smf-manifold-with-boundary) e il [[normal-bundle|fibrato normale]] (@def:vbd-normal-bundle). Dal Capitolo 1 servono le controimmagini con bordo (@thm:msrd-preimage-boundary) e gli embedding chiusi (@thm:msrd-whitney). La @sec:trnv-complement usa il [[fundamental-group|gruppo fondamentale]] di G5 (@def:fgrp-fundamental-group). Un lettore che omette quella sezione non ha bisogno dei gruppi di omotopia.
