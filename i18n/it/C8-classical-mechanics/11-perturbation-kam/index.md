---
title: Teoria delle perturbazioni e KAM
source: content/C8-classical-mechanics/11-perturbation-kam/index.md
source_hash: "2dd26dee"
translator: agent
reviewed_by: ""
---

Colpisci una ruota priva di attrito una volta al secondo, sempre con la stessa forza nella stessa direzione. L'effetto del colpo sulla rotazione dipende dal suo angolo. Girerà sempre più veloce? La regola è una riga di algebra, e la @fig:kam-opening mostra che cosa produce.

::: figure fig:kam-opening {fig=c8-kam-opening width=0.75}
Il rotore a colpi per $K = 0.97$: angolo $q$ e momento $p$ prima di ogni colpo, per molte condizioni iniziali. Le curve chiuse e le circonferenze ondulate mostrano l'ordine, mentre le regioni grigie mostrano il caos. Le due curve in evidenza sono circonferenze attorno a tutto il cilindro, con la frequenza aurea, trovate con il calcolo. Nessuna orbita può attraversarle.
:::

Senza colpi la ruota è un sistema integrabile, e il Capitolo 10 lo descrive completamente. Con colpi piccoli è solo vicino a un sistema integrabile. Da duecento anni gli astronomi incontrano lo stesso problema nel cielo: i pianeti si disturbano un poco a vicenda, e nessuno sapeva se questi piccoli effetti si accumulassero. Questo capitolo dà due risposte. Il metodo della media dice che cosa succede per un tempo lungo ma limitato. Il teorema di Kolmogorov, Arnold e Moser dice che la maggior parte dei tori invarianti sopravvive per sempre.

## Obiettivi

Dopo questo capitolo potrai:

- scrivere un sistema vicino a uno integrabile, e spiegare perché una serie di potenze in $\varepsilon$ può fallire;
- fare la media di un'oscillazione rapida, e stimare l'errore;
- spiegare perché un pendolo scosso rapidamente può restare in verticale;
- usare l'azione come invariante adiabatico;
- risolvere l'equazione omologica, e trovare i suoi piccoli divisori;
- decidere se un vettore di frequenze è diofanteo, e calcolare una serie di Lindstedt;
- enunciare il teorema KAM con le sue ipotesi, e dire che cosa non afferma;
- simulare il rotore a colpi, e stimare la larghezza di una risonanza.

## Prerequisiti

Dal Capitolo 10 servono le variabili azione-angolo (@thm:larn-action-angle), l'applicazione delle frequenze (@def:larn-frequency-map) e le orbite dense sui tori (@prop:larn-weyl). Dal Capitolo 9 servono le funzioni generatrici (@prop:hjac-generating), e dal Capitolo 7 il teorema di Liouville (@thm:hmec-liouville). Il Capitolo 4 dà il pendolo con il punto di appoggio mobile (@eq:sosc-pivot). Da N4 servono la disuguaglianza di Gronwall (@cor:dep-gronwall-affine) e il prolungamento delle soluzioni (@thm:exu-blowup). Da N3 serve la convergenza uniforme (@prop:nsp-m-test) e il teorema di Stone-Weierstrass complesso (@thm:sw-complex), e da N2 servono gli insiemi di misura nulla (@rem:mult-measure-zero).
