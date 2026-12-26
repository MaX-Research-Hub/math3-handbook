---
title: Gruppi abeliani finitamente generati
source: content/A3-groups/08-abelian-groups/index.md
source_hash: "b06bb01c"
translator: agent
reviewed_by: ""
---

Segna nel piano i punti a coordinate intere e assegna a ogni punto $(x, y)$ il numero $x + 2y$ modulo 5, come nella @fig:fab-opening. I punti etichettati $0$ formano una griglia più piccola $L$, generata da $(3, 1)$ e $(1, 2)$, e ogni altra etichetta si ripete lungo $L$. Il parallelogramma tratteggiato generato da $(3, 1)$ e $(1, 2)$ contiene esattamente un punto per ogni etichetta. Le etichette formano il gruppo $\mathbb{Z}/5$, il quoziente $\mathbb{Z}^2 / L$, e il suo ordine $5$ è l'area del parallelogramma, il determinante $3 \cdot 2 - 1 \cdot 1$.

::: figure fig:fab-opening {fig=a3-fab-opening width=0.8}
Il punto $(x, y)$ di $\mathbb{Z}^2$ è etichettato $x + 2y \bmod 5$. I punti grandi, etichettati $0$, formano il sottoreticolo $L$ generato da $(3, 1)$ e $(1, 2)$, disegnati come frecce. Il parallelogramma tratteggiato contiene un punto per ogni etichetta e la sua area è $\det = 5$.
:::

Ogni gruppo abeliano finitamente generato si ottiene così, come griglia $\mathbb{Z}^n$ modulo una griglia più piccola di relazioni. In questo capitolo li troviamo tutti. Le operazioni per riga e per colonna con interi, che sono l'algoritmo di Euclide in forma matriciale, portano le relazioni a una forma diagonale, la forma di Smith. Da essa ricaviamo il gruppo come prodotto di gruppi ciclici $\mathbb{Z}^s \times \mathbb{Z}/d_1 \times \dots \times \mathbb{Z}/d_t$ con ogni $d_i$ che divide il successivo. Il teorema cinese dei resti scompone ulteriormente i fattori in gruppi ciclici di ordine potenza di un primo. Contare gli elementi mostra che entrambi gli elenchi sono determinati dal gruppo. Come applicazione determiniamo la struttura dei gruppi $U(n)$ degli elementi invertibili modulo $n$ e stabiliamo per quali $n$ sono ciclici.

## Obiettivi

Dopo questo capitolo saprai:

- scrivere un gruppo abeliano in notazione additiva e descriverne uno finitamente generato mediante generatori e relazioni;
- determinare il sottogruppo di torsione di un gruppo abeliano;
- stabilire se un elenco di vettori è una base di $\mathbb{Z}^n$ e spiegare perché il rango è ben definito;
- calcolare la forma di Smith di una matrice a coefficienti interi, con le matrici di trasformazione, e verificarla con i minori;
- ricavare un gruppo abeliano finitamente generato da una matrice di relazioni e determinare l'indice di un sottoreticolo;
- passare dai fattori invarianti ai divisori elementari ed elencare i gruppi abeliani di un dato ordine;
- determinare la struttura di $U(n)$ e il suo esponente, e stabilire se è ciclico.

## Prerequisiti

Da F1 servono la divisione con resto (@thm:division-algorithm), il [[greatest-common-divisor|massimo comun divisore]] e l'identità di Bézout (@thm:bezout), la scomposizione unica (@thm:fundamental-theorem-arithmetic) e la funzione di Eulero (@def:euler-phi). Da A1 servono le [[elementary-matrix|matrici elementari]] (@def:elementary-matrix), i [[determinant|determinanti]] (@def:determinant) e l'aggiunta (@prop:adjugate). Dai Capitoli 1-7 servono i [[cyclic-group|gruppi ciclici]], i [[quotient-group|gruppi quoziente]] e il primo teorema di isomorfismo, e il teorema cinese dei resti nella forma $\mathbb{Z}/mn \cong \mathbb{Z}/m \times \mathbb{Z}/n$ (@thm:sdp-crt).
