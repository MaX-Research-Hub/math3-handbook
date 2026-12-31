---
title: L'integrazione di Weyl e le formule dei caratteri
source: content/G12-lie-groups/09-weyl-formulas/index.md
source_hash: "31609804"
translator: agent
reviewed_by: ""
---

Prendi in modo casuale una matrice unitaria con due righe e segna la sua traccia come punto nel piano. Ripeti l'operazione $500$ volte, poi fai lo stesso con matrici a tre righe. La @fig:wint-opening mostra le due nuvole. La traccia è una somma di $n$ autovalori di valore assoluto $1$, quindi la prima nuvola sta nel disco di raggio $2$ e la seconda nel disco di raggio $3$.

::: figure fig:wint-opening {fig=g12-wint-opening width=1.0}
Le tracce di $500$ matrici casuali di $U(2)$, a sinistra, e di $U(3)$, a destra. I cerchi grandi hanno raggi $2$ e $3$, quello piccolo ha raggio $1$. La media di $|\operatorname{tr} g|^2$ è $1$ per tutti e due i gruppi.
:::

Quanto è grande in media la traccia? La media di $|\operatorname{tr} g|^2$ è $1$ per tutti e due i gruppi. La media di $|\operatorname{tr} g|^{10}$ è $42$ per $U(2)$ e $103$ per $U(3)$. Perché queste medie sono numeri interi, e cosa contano?

Contano pezzi di rappresentazioni. Per trovarli ci servono tutte le rappresentazioni irriducibili di $U(n)$ e i loro caratteri. Questo capitolo le dà per ogni gruppo compatto connesso $G$. Lo strumento è un integrale. Per il Capitolo 8 i coniugati di un toro massimale $T$ riempiono $G$. Quindi l'integrale di una funzione di classe su $G$ è un integrale su $T$ con una funzione di peso (Sezione 9.2). Per $U(n)$ questa funzione dice come gli autovalori di una matrice casuale si tengono lontani tra loro.

La Sezione 9.4 dimostra la formula di Weyl: ogni carattere irriducibile è un quoziente di due somme alterne sul gruppo di Weyl. La Sezione 9.5 elenca le rappresentazioni irriducibili con i loro pesi massimi, e la Sezione 9.6 calcola le loro dimensioni. Per $U(n)$ i caratteri sono polinomi di Schur, e possiamo leggere una rappresentazione riga per riga da un triangolo di numeri interi. La Sezione 9.8 trova gli autovalori dell'operatore di Laplace su $G$ e costruisce le rappresentazioni come spazi di funzioni su $G$. Nella Sezione 9.9 un computer scompone i prodotti tensoriali.

L'A9 contiene le formule per caratteri e dimensioni con una dimostrazione algebrica. Qui esse vengono dal gruppo. La Sezione 9.6 confronta le due dimostrazioni.

## Obiettivi

Dopo questo capitolo potrai:

- scrivere l'integrale di una funzione di classe come integrale su un toro massimale;
- trovare la densità degli autovalori di una matrice casuale in un gruppo classico;
- elencare le rappresentazioni irriducibili di un gruppo compatto connesso con i loro pesi massimi;
- calcolare caratteri, dimensioni e pesi con le loro multiplicity;
- restringere una rappresentazione di $U(n)$ a $U(n-1)$ e contare con gli schemi;
- trovare gli autovalori dell'operatore di Casimir;
- scomporre un prodotto tensoriale in rappresentazioni irriducibili a mano e con un computer.

## Prerequisiti

Capitoli 5–8: la misura di Haar, le rappresentazioni di $SU(2)$, il teorema di Peter-Weyl e i tori massimali. Dall'A9, capitoli 7, 8 e 12: sistemi di radici, gruppi di Weyl e identità del denominatore.
