---
title: "Collegamento: varietà lisce su ℂ"
source: content/G7-algebraic-varieties/05-tangent-spaces-of-varieties/08-tspc-link-g4.md
source_hash: "ec327765"
translator: agent
reviewed_by: ""
---

Questa sezione è per chi conosce le varietà da G4. Nessun capitolo successivo ne dipende.

## Punti lisci e carte {#sec:tspc-link-g4-charts link=G4}

Sia $k = \mathbb{C}$ e sia $X \subseteq \mathbb{A}^N = \mathbb{C}^N$ una varietà affine con un punto liscio $p$ e $n = \dim_p X < N$. Oltre alla topologia di Zariski, $\mathbb{C}^N = \mathbb{R}^{2N}$ ha la topologia usuale. Gli insiemi aperti di Zariski sono aperti nella topologia usuale, poiché i polinomi sono continui. Vogliamo carte di $X$ vicino a $p$ nel senso di G4.

*Abbastanza equazioni.* Per l'@eq:tspc-smooth-rank esistono $f_1, \dots, f_{N - n} \in I(X)$ con parti lineari indipendenti in $p$. Sia $Y = V(f_1, \dots, f_{N - n})$. Allora $X \subseteq Y$, quindi $\dim_p Y \ge n$. Le parti lineari danno $\dim T_pY \le n$. Per l'@eq:tspc-dim-bound, $Y$ è liscia in $p$ di dimensione $n$. Quindi una sola componente di $Y$ contiene $p$, e contiene la componente di $X$ per $p$. Tutte e due sono irriducibili di dimensione $n$, quindi coincidono. Perciò $X$ e $Y$ coincidono in un intorno di $p$.

*Il teorema delle funzioni implicite.* Ordina le coordinate in modo che la matrice $B$ delle derivate di $f_1, \dots, f_{N - n}$ rispetto alle ultime $N - n$ coordinate sia invertibile in $p$. Come matrice reale di ordine $2(N - n)$ è invertibile anche lei. Per N2, @thm:implicit-function, l'insieme $Y$ vicino a $p$ è il grafico di un'applicazione $g$ da un aperto di $\mathbb{C}^n$ in $\mathbb{C}^{N - n}$. La derivata di $g$ è $-B^{-1}A$, dove $A$ e $B$ sono matrici complesse. È lineare su $\mathbb{C}$ e $g$ è olomorfa in ogni variabile.

Quindi vicino a $p$ le prime $n$ coordinate formano una carta di $X$. I passaggi tra due carte di questo tipo sono olomorfi, poiché sono composizioni di funzioni coordinate e dalle applicazioni $g$. In questo modo una varietà liscia di dimensione pura $n$ su $\mathbb{C}$ è una *varietà complessa* di dimensione $n$ e una varietà liscia reale di dimensione $2n$ nel senso di G4. Per le varietà quasi-proiettive si usano aperti affini.

*Lo spazio tangente.* Vicino a $p$ la varietà $X$ è un insieme di livello regolare di $F = (f_1, \dots, f_{N - n})$. Per G4, @thm:sie-regular-level-set, il suo spazio tangente è $\ker dF_p$. Questo è lo spazio $T_pX$ della @def:tspc-tangent, considerato come spazio vettoriale reale di dimensione $2n$. In G4 un vettore tangente è una derivazione dei germi di funzioni lisce, e il @thm:tspc-cotangent ha la stessa descrizione con le funzioni regolari.

In un punto singolare $X$ può comunque essere una varietà topologica. La cuspide $y^2 = x^3$ su $\mathbb{C}$ è l'immagine di $\mathbb{C}$ con $t \mapsto (t^2, t^3)$, che è un omeomorfismo sulla propria immagine.

::: check chk:tspc-link-g4
1. Quali parametri locali corrispondono alla carta di questa sezione?
2. Sia $X \subseteq \mathbb{C}^N$ una varietà liscia di dimensione pura $n$ e sia $I(X)$ generato da polinomi a coefficienti reali. Che cosa dice il ragionamento sull'insieme dei punti reali di $X$? Considera anche $x^2 + y^2 + 1 = 0$.
:::
