---
title: "Gruppi semisemplici non compatti: le decomposizioni di Cartan e di Iwasawa"
source: content/G12-lie-groups/11-noncompact-groups/index.md
source_hash: "8a053fd8"
translator: agent
reviewed_by: ""
---

La matrice $\begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}$ trasforma la circonferenza unitaria in un'ellisse. Una dilatazione lungo gli assi dell'ellisse lo fa. Possiamo anche tagliare, dilatare lungo gli assi coordinati e ruotare (@fig:ncss-opening). Quali gruppi di matrici ammono decomposizioni come queste, e che cosa ci dicono i fattori sul gruppo?

::: figure fig:ncss-opening {fig=g12-ncss-opening width=1.0}
L'immagine della circonferenza unitaria mediante $g = \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}$, in tre modi. In alto: una dilatazione lungo gli assi dell'ellisse. Al centro: rotazione, dilatazione lungo gli assi coordinati, rotazione inversa. In basso: taglio, dilatazione, rotazione. I punti mostrano dove vanno due punti della circonferenza.
:::

Un gruppo compatto e connesso ha un toro massimale, e tutti i suoi elementi vi sono coniugati. In un gruppo come $SL(n, \mathbb{R})$ questo non vale. La nuova idea è confrontare il gruppo con un sottogruppo $K$, che è il più grande sottogruppo compatto se il centro è finito. Dimostriamo che $G$ è il prodotto di $K$ per uno spazio euclideo. Un gruppo abeliano $A$ di dilatazioni e le sue immagini mediante $K$ ricoprono questo spazio. Le radici del Capitolo 8 riappaiono come autovalori di queste dilatazioni.

La Sezione 11.1 fattorizza una matrice. Le Sezioni 11.2 e 11.3 costruiscono $K$, e la Sezione 11.4 tratta le radici ristrette. La Sezione 11.5 dimostra la decomposizione di Iwasawa, e la Sezione 11.6 calcola la misura di Haar nei fattori. La Sezione 11.7 scompone $SL(n)$ in celle. La Sezione 11.8 elenca i gruppi classici, e la Sezione 11.9 contiene gli algoritmi. La Sezione 11.10 offre una prospettiva sugli spazi simmetrici.

## Obiettivi

Dopo questo capitolo potrai:

- trovare un'involution di Cartan di un'algebra di Lie reale semisemplice e i suoi due autospazi;
- decidere se il gruppo $K$ di un gruppo semisemplice connesso è compatto, e coniugare un sottogruppo compatto in $K$;
- calcolare le radici ristrette di un gruppo classico con le loro multiplicità;
- fattorizzare una matrice come $kan$ e come $k_1ak_2$, e dire quali fattori sono unici;
- integrare su un gruppo semisemplice in queste coordinate;
- trovare la cella $BwB$ di una matrice e le dimensioni delle celle di una varietà di flag.

## Prerequisiti

Dal Capitolo 3: sottogruppi chiusi, decomposizione polare e quozienti. Dal Capitolo 4: gruppi di rivestimento. Dal Capitolo 5: misura di Haar e medie sui gruppi compatti. Dal Capitolo 8: tori massimali. Dal Capitolo 10: ogni algebra di Lie complessa semisemplice ha una forma reale compatta. Dall'A9: la forma di Killing e i sistemi di radici. Dall'A2: il teorema spettrale. Il Capitolo 12 fattorizza $SL(n, \mathbb{R})$ mediante il processo di Gram-Schmidt, e questo capitolo ne nomina solo il nome per confronto.
