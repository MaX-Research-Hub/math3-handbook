---
title: Tabelle dei caratteri
source: content/A8-representations-of-finite-groups/04-character-tables/index.md
source_hash: "3d500715"
translator: agent
reviewed_by: ""
---

Le $24$ rotazioni di un cubo permutano le sue quattro diagonali principali, e in questo modo formano il gruppo $S_4$. La @fig:ctab-opening mostra il cubo accanto a una matrice quadrata di $25$ numeri. Le righe sono i cinque caratteri irriducibili di $S_4$, e le colonne sono le sue cinque classi di coniugio. L'ultima riga contiene le tracce delle rotazioni come matrici $3 \times 3$. Quante informazioni su un gruppo contiene una tabella come questa?

::: figure fig:ctab-opening {fig=a8-ctab-opening width=0.95}
A sinistra: un cubo con le sue quattro diagonali principali, numerate da $1$ a $4$. Le sue rotazioni permutano le diagonali, e questo dà tutto $S_4$. A destra: la tabella dei caratteri di $S_4$. La riga delle dimensioni delle classi $1, 6, 3, 8, 6$ sta sotto le classi. Gli elementi positivi sono evidenziati con un colore e quelli negativi con un altro. La riga $\chi_3'$ contiene le tracce delle rotazioni su $\mathbb{R}^3$.
:::

In questo capitolo mostriamo quanto contiene la tabella. Le righe sono ortonormali per il Capitolo 3, e anche le colonne sono ortogonali, e i quadrati delle loro norme sono gli ordini dei centralizzatori. I nuclei delle righe danno ogni sottogruppo normale, quindi la tabella dice se il gruppo è semplice o risolubile. Con le dimensioni delle classi fornisce anche le costanti dell'algebra delle classi, e quindi il numero di modi di scrivere un elemento come prodotto di due classi. Costruiamo le tabelle dei gruppi ciclici e diedrali, di $A_4$ e di $A_5$, dove appare il numero aureo. Un algoritmo di Burnside e Dixon calcola la tabella dalla moltiplicazione del gruppo, e un pacchetto Go lo esegue per gruppi di ordine fino a $120$. La tabella non contiene tutto. I gruppi $D_4$ e $Q_8$ non sono isomorfi, e hanno la stessa tabella.

## Obiettivi

Dopo questo capitolo saprai:

- costruire la tabella dei caratteri di un gruppo piccolo riga per riga, a partire dai caratteri lineari, dai caratteri di permutazione e dalle relazioni di ortogonalità;
- leggere gli ordini dei centralizzatori dalle colonne, e completare una tabella con una riga mancante;
- leggere i sottogruppi normali, il centro e il sottogruppo derivato dalla tabella, e decidere se il gruppo è semplice;
- scrivere le tabelle dei gruppi ciclici, diedrali e dei prodotti diretti, di $A_4$ e di $A_5$ con il numero aureo;
- calcolare le costanti dell'algebra delle classi e contare le coppie che commutano dalla tabella;
- calcolare una tabella con l'algoritmo di Burnside e Dixon, a mano per $S_3$ e con un programma per gruppi più grandi;
- dire cosa la tabella non può dire, con $D_4$ e $Q_8$ come esempio.

## Prerequisiti

Dal Capitolo 3 servono i caratteri (@def:chor-character), il prodotto scalare (@def:chor-inner-product), le relazioni di ortogonalità (@thm:chor-orthogonality), il teorema della base (@thm:chor-basis), la somma dei quadrati (@cor:chor-sum-squares) e i caratteri centrali (@def:chor-central-character). Dal Capitolo 1 servono i caratteri lineari (@def:rgal-linear-character) e il loro legame con l'abelianizzazione (@prop:rgal-linear-abelianization). Da A3 servono i [[normal-subgroup|sottogruppi normali]] e i [[quotient-group|gruppi quoziente]] (Capitolo 3), le [[conjugacy-class|classi di coniugio]] e i [[centralizer|centralizzatori]] (Capitolo 4), le classi di $S_n$ e $A_n$ (Capitolo 6) e i [[solvable-group|gruppi risolubili]] (Capitolo 10). La Sezione 4.7 usa anche i campi finiti $\mathbb{F}_p$ e i polinomi ciclotomici irriducibili di A5, Capitoli 5 e 7. Un lettore che non li conosce può accettare questi due fatti e andare avanti.
