---
title: Il piano proiettivo
source: content/G2-classical-geometry/08-projective-plane/index.md
source_hash: "8384d265"
translator: agent
reviewed_by: ""
---

Disegna un pavimento di piastrelle quadrate come lo vede un artista, come nella @fig:rpp-opening. I lati delle piastrelle che si allontanano da te sono paralleli sul pavimento, ma nel disegno si incontrano in un punto $V$ all'orizzonte. Le diagonali delle piastrelle sono anch'esse parallele, e si incontrano in un altro punto $W$ dell'orizzonte. Nel disegno ogni classe di rette parallele acquista un punto comune, e questi punti riempiono una retta.

::: figure fig:rpp-opening {fig=g2-rpp-opening width=0.9}
Un pavimento di piastrelle quadrate in prospettiva. I lati che si allontanano dall'osservatore si incontrano nel punto $V$ dell'orizzonte. Le diagonali delle piastrelle, una in colore, si incontrano nel punto $W$. Nessun punto del pavimento è disegnato sull'orizzonte.
:::

Questo capitolo aggiunge questi punti al piano. Il risultato è il piano proiettivo, in cui due rette qualsiasi si incontrano in esattamente un punto. Lo costruiamo in due modi: con le coordinate, dove un punto è una retta per l'origine di $F^3$ per un campo $F$, e con gli assiomi, come nel Capitolo 1 per il piano affine. Gli assiomi hanno modelli finiti, e il più piccolo è il piano di Fano, con sette punti.

Gli assiomi trattano punti e rette allo stesso modo, così ogni teorema ha un teorema duale, con i ruoli di punti e rette scambiati. Due teoremi su configurazioni di punti e rette, quelli di Desargues e di Pappo, distinguono poi i piani sui campi dagli altri piani. Il teorema di Pappo vale esattamente quando la moltiplicazione delle coordinate è commutativa.

## Obiettivi

Dopo questo capitolo saprai:

- spiegare i punti all'infinito con il disegno in prospettiva, e descrivere il piano proiettivo reale come l'insieme delle rette per $0$ in $\mathbb{R}^3$;
- calcolare la retta per due punti e il punto comune di due rette in coordinate omogenee, con il prodotto vettoriale;
- enunciare gli assiomi di un piano proiettivo, e contare i punti e le rette di un piano proiettivo finito;
- passare da un piano affine a un piano proiettivo e viceversa;
- enunciare il duale di un teorema, e usare il principio di dualità;
- dimostrare i teoremi di Desargues e di Pappo in $\mathbf{P}^2(F)$, e spiegare perché quello di Pappo non vale sui quaternioni;
- descrivere $\mathbb{RP}^2$ come un disco con punti opposti del bordo incollati, e trovarci dentro un nastro di Möbius;
- elencare i punti e le rette di $\mathbf{P}^2(\mathbb{F}_p)$ con un programma e verificare su di essi i teoremi.

## Prerequisiti

Da A1 ti servono il prodotto vettoriale e le sue regole (@def:cross-product), e le coordinate omogenee (@def:homogeneous-coordinates). Da A2 ti servono gli spazi vettoriali su un campo, i loro sottospazi e la loro dimensione, e il [[prime-field|campo primo]] $\mathbb{F}_p$. Dal Capitolo 1 ti servono le geometrie di incidenza, il piano di Fano della @fig:hax-fano e i piani affini finiti della @sec:hax-finite-models.
