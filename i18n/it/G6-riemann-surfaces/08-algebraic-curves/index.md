---
title: Le superfici di Riemann compatte sono curve algebriche
source: content/G6-riemann-surfaces/08-algebraic-curves/index.md
source_hash: "0657043b"
translator: agent
reviewed_by: ""
---

Una curva proiettiva liscia è una superficie di Riemann compatta. In questo capitolo dimostriamo il viceversa. Riemann-Roch dà abbastanza funzioni meromorfe per dare un embedding di una superficie compatta in uno spazio proiettivo (@fig:acrv-opening), e l'immagine è l'insieme degli zeri comuni di alcuni polinomi. Il campo delle funzioni meromorfe determina a sua volta la superficie. Quindi le superfici di Riemann compatte, le curve proiettive lisce su $\mathbb{C}$ e certi campi sono tre forme di un'unica teoria.

::: figure fig:acrv-opening {fig=g6-acrv-opening width=1}
Una superficie di genere $2$ e una parte della sua immagine. (a) La superficie come oggetto topologico. (b) I punti reali dell'immagine di $y^2 = x^5 - 1$ con $(1 : x : x^2 : y)$, una curva nello spazio. La curva grigia è la sua proiezione sul piano inferiore, un arco della parabola formata dai punti $(x, x^2)$.
:::

La Sezione 8.1 esamina tre curve note. La Sezione 8.2 studia il campo delle funzioni meromorfe. La Sezione 8.3 costruisce un embedding di $X$ con un divisore di grado grande, e la Sezione 8.4 dimostra che l'immagine è una curva algebrica liscia. La Sezione 8.5 mostra che le superfici e i campi di funzioni si determinano a vicenda. La Sezione 8.6 studia l'applicazione canonica e il genere delle curve piane, la Sezione 8.7 la legge di gruppo sulle cubiche. Le Sezioni 8.8 e 8.9 sono collegamenti con la teoria di Galois e con le curve ellittiche.

## Obiettivi

Dopo questo capitolo potrai:

- trovare un'equazione polinomiale tra due funzioni meromorfe, a mano e con il pacchetto Go `curves`;
- decidere con le dimensioni se un divisore dà un embedding;
- spiegare perché l'immagine di una superficie di Riemann compatta in $\mathbb{P}^n$ è data da polinomi;
- passare dalle applicazioni tra superfici agli omomorfismi tra campi di funzioni e viceversa;
- descrivere l'applicazione canonica di una superficie di genere almeno $2$, e distinguere il caso iperellittico dagli altri;
- trovare il genere di una curva piana a partire dal suo grado e dai numeri $\delta$ dei suoi punti singolari;
- sommare punti su una cubica liscia.

## Prerequisiti

Servono le curve piane lisce (@def:rsurf-projective-curve), il grado di un'applicazione (@thm:brc-degree), le superfici iperellittiche (@def:brc-hyperelliptic) e la superficie di una funzione algebrica (@thm:brc-algebraic-function). Servono anche il grado di un differenziale (@thm:sdf-degree), l'applicazione di un sistema lineare (@thm:divl-linear-system-map) e il teorema di Riemann-Roch con le sue conseguenze (@thm:rroc-riemann-roch). Solo la Sezione 8.7 usa il Capitolo 7, in particolare il teorema di Abel (@thm:ajac-abel) e il @thm:ajac-genus-one. Da A2 servono il grado di un'estensione di campi e la legge della torre (@thm:fld-tower), e da A4 i polinomi irriducibili su un campo delle frazioni (@prop:pring-irreducible-over-fraction-field).
