---
title: Il teorema di Cartan-Hadamard
source: content/G8-riemannian-geometry/08-cartan-hadamard-theorem/index.md
source_hash: "539d8cc8"
translator: agent
reviewed_by: ""
---

Parti dal centro di una sella e cammina dritto in avanti per la lunghezza $2$, in ognuna delle due direzioni. Gli estremi di questi cammini formano una curva chiusa di lunghezza $15.76$. Nel piano gli stessi cammini terminano su una circonferenza di lunghezza $4\pi \approx 12.57$. La @fig:chad-opening mostra tutti e due. Il tensore di curvatura ha il segno $R(X, Y)Z = \nabla_X \nabla_Y Z - \nabla_Y \nabla_X Z - \nabla_{[X, Y]} Z$, quindi le sfere hanno $K > 0$ e le selle hanno $K < 0$.

::: figure fig:chad-opening {fig=g8-chad-opening width=1.0}
(a) La superficie $z = \frac{1}{2}(x^2 - y^2)$ con $16$ geodetiche di lunghezza $2$ a partire dall'origine, e la curva chiusa formata da tutti questi estremi. (b) Le stesse direzioni nel piano. La curva in (a) è più lunga della circonferenza in (b), perché $K < 0$ allontana le geodetiche.
:::

Su una sfera le geodetiche che partono da un punto si incontrano di nuovo, e questo limita la dimensione e la forma della varietà. Se $K \le 0$ ovunque, le geodetiche che partono da un punto non si incontrano mai di nuovo per effetto della curvatura. Se due di esse si incontrano, la sola causa può essere la topologia. Il teorema di Cartan-Hadamard rende preciso questo fatto: l'applicazione esponenziale $\exp_p \colon T_pM \to M$ è un rivestimento. Quindi il rivestimento universale è $\mathbb{R}^n$ come varietà, e tutta la topologia è contenuta nel gruppo fondamentale.

Le Sezioni 8.1 e 8.2 dimostrano il teorema. Le Sezioni 8.3 e 8.4 trattano le varietà semplicemente connesse con $K \le 0$: la loro distanza è convessa e i loro triangoli sono più sottili dei triangoli nel piano. Questo porta ai punti fissi di gruppi compatti (8.5) e agli assi delle isometrie (8.6). La Sezione 8.7 trae una conclusione sul gruppo: se $M$ è compatta e $K < 0$, gli elementi di $\pi_1(M)$ commutano solo se stanno in un gruppo ciclico. La Sezione 8.8 aggiunge i punti all'infinito e la Sezione 8.9 calcola triangoli e centri.

## Obiettivi

Dopo questo capitolo potrai:

- dimostrare che $\exp_p$ è un rivestimento se $K \le 0$;
- dimostrare che una data varietà non ha una metrica con $K \le 0$, oppure nessuna con $K < 0$;
- dimostrare che la distanza tra due geodetiche è una funzione convessa del tempo;
- confrontare un triangolo con un triangolo nel piano e stabilire quando i due sono uguali;
- trovare un punto fisso di un gruppo compatto di isometrie;
- trovare l'asse di un'isometria e le strisce piatte tra due assi;
- descrivere i punti all'infinito di una varietà con semirette;
- risolvere triangoli in $\mathbb{H}^2$ e calcolare il centro di un insieme finito con una stima dell'errore.

## Prerequisiti

Il Capitolo 5 di questo libro: campi di Jacobi per $K \le 0$, la derivata di $\exp_p$ e la densità di volume. Capitolo 6: il teorema di Hopf-Rinow, isometrie locali come rivestimenti, [[geodesic-ray|semirette]] e geodetiche chiuse minime. Capitoli 2 e 4: la connessione e la curvatura di un prodotto. Capitolo 3: la variazione prima. Capitolo 1: i modelli di $\mathbb{H}^n$. Da G3: l'area di un triangolo iperbolico. Da G5: rivestimenti, trasformazioni di rivestimento e omologia delle sfere e delle varietà chiuse.
