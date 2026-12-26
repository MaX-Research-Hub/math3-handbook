---
title: Prodotti tensoriali
source: content/A2-advanced-linear-algebra/11-tensor-products/index.md
source_hash: "f998dcf4"
translator: agent
reviewed_by: ""
---

Il prodotto scalare, il prodotto di due matrici e il prodotto di due polinomi sono lineari in ciascun fattore quando l'altro fattore è fissato. Un'applicazione di questo tipo è bilineare, ma non è un'applicazione lineare sulle coppie: se raddoppi entrambi i fattori, il prodotto cresce di un fattore quattro.

Il prodotto tensoriale rimedia a questa situazione. Per due spazi $V$ e $W$ fornisce un nuovo spazio $V \otimes W$ e un'applicazione bilineare $(v, w) \mapsto v \otimes w$ tale che ogni applicazione bilineare su $V \times W$ diventa un'applicazione lineare su $V \otimes W$. Se $V$ ha una base $e_1, \dots, e_m$ e $W$ ha una base $f_1, \dots, f_n$, allora gli $mn$ tensori $e_i \otimes f_j$ formano una base di $V \otimes W$, e un elemento di $V \otimes W$ è una tabella di $mn$ numeri. La @fig:tp-opening mostra i nove tensori di base per $m = n = 3$, e la tabella di un tensore $v \otimes w$.

::: figure fig:tp-opening {fig=a2-tp-opening width=0.95}
(a) I nove tensori di base $e_i \otimes f_j$ di $F^3 \otimes F^3$: la riga $i$ appartiene a $e_i$ e la colonna $j$ a $f_j$. (b) I coefficienti di $v \otimes w$ per $v = (1, 2, -1)$ e $w = (2, 0, 3)$: la cella $(i, j)$ contiene $v_i w_j$. Ogni riga è un multiplo di $w$ e ogni colonna è un multiplo di $v$, quindi la tabella è una matrice di rango 1. Le celle più scure contengono numeri più grandi.
:::

Il primo tema del capitolo è il rango di un tensore, il minor numero di termini della forma $v \otimes w$ di cui è somma. Per tabelle con due indici è il rango di una matrice. Per tabelle con tre indici è un numero più difficile, e misura il costo di un'applicazione bilineare. Il prodotto di due matrici $2 \times 2$ ha un tensore di rango 7, non 8, ed è così che Strassen moltiplicò matrici $n \times n$ con circa $n^{2.81}$ operazioni nel 1969.

Il secondo tema è che il prodotto tensoriale riunisce varie costruzioni di questo libro. Un'applicazione lineare da $V$ a $W$ è un tensore in $V^{*} \otimes W$, e il prodotto di Kronecker di due matrici è la matrice di un prodotto tensoriale di applicazioni. Un prodotto tensoriale con $\mathbb{C}$ trasforma uno spazio reale in uno complesso.

## Obiettivi

Dopo questo capitolo saprai:

- enunciare la proprietà universale del prodotto tensoriale, costruire $V \otimes W$ come quoziente di uno spazio libero e dimostrare che è unico a meno di un isomorfismo;
- calcolare con la base $e_i \otimes f_j$, leggere un tensore in $V \otimes W$ come una matrice e determinarne il rango;
- formare il prodotto di Kronecker di due matrici e calcolare il suo determinante, la traccia, l'inversa e gli autovalori a partire da quelli dei fattori;
- riscrivere $AXB = C$ oppure $AX + XB = C$ come un sistema lineare con una matrice di Kronecker;
- identificare $V^{*} \otimes W$ con $\operatorname{Hom}(V, W)$ e calcolare la traccia come contrazione;
- formare la complessificazione di uno spazio reale e di un operatore reale, e trovare i piani reali invarianti che i suoi autovalori complessi determinano;
- scrivere il prodotto di due matrici $2 \times 2$ con sette moltiplicazioni e spiegare come il rango di un tensore limiti l'esponente $\omega$.

## Prerequisiti

Dal Capitolo 1 servono gli [[vector-space|spazi vettoriali]] su un [[field|campo]], le [[basis|basi]] e la [[dimension|dimensione]]. Serve anche lo spazio $\operatorname{Hom}(V, W)$ delle [[linear-map|applicazioni lineari]] con la sua dimensione (@prop:fld-dim-hom), e il fatto che un'applicazione lineare può assumere valori qualsiasi su una base (@thm:fld-free-on-basis). La @sec:tp-construction costruisce il prodotto tensoriale come spazio quoziente, con la proprietà universale del quoziente del Capitolo 2 (@def:quo-quotient-space, @thm:quo-universal). La @sec:tp-bases e la @sec:tp-hom usano lo spazio duale e la base duale del Capitolo 3 (@def:dual-space, @thm:dual-basis). Dal Capitolo 4 servono la forma triangolare di una matrice complessa (@thm:inv-triangularization) e i piani invarianti di un operatore reale (@prop:inv-real-invariant).

Da A1 servono il [[matrix-product|prodotto di matrici]] e il prodotto a blocchi (@prop:block-product), il [[rank-of-matrix|rango]] di una matrice, i [[determinant|determinanti]] con la regola del prodotto (@thm:det-product), la [[trace|traccia]], le [[permutation-matrix|matrici di permutazione]] e gli autovalori complessi di una matrice reale (@prop:eig-conjugate). La @sec:tp-rank conta operazioni con la notazione grande O di D1 e risolve una ricorrenza del tipo che nasce dal metodo divide et impera.
