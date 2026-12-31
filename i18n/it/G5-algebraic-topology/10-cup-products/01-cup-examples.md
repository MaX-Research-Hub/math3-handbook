---
title: Un anello più fine dei gruppi
source: content/G5-algebraic-topology/10-cup-products/01-cup-examples.md
source_hash: "7c966894"
translator: agent
reviewed_by: ""
---

Le cocatene sono funzioni, e le funzioni si possono moltiplicare. Questa sezione presenta due spazi con gli stessi gruppi, che il prodotto distingue.

## Due spazi con gli stessi gruppi

Sia $T^2 = S^1 \times S^1$ il toro e sia $W = S^1 \vee S^1 \vee S^2$ la somma wedge di due circonferenze e una sfera (@fig:cup-opening). Tutti e due sono complessi CW con una $0$-cella, due $1$-celle e una $2$-cella. Il toro è il quadrato con la parola $a b a^{-1} b^{-1}$, e la sua $2$-cella percorre $a$ e $b$ una volta in ognuno dei due versi. In $W$ la $2$-cella è attaccata con l'applicazione costante nel punto base.

In tutti e due i complessi ogni applicazione di bordo cellulare è $0$. Per il toro, la @prop:cell-surfaces dà $d_2 = 0$, poiché ogni lettera compare una volta con ogni segno. Per $W$ l'applicazione di attaccamento della $2$-cella è costante, quindi il suo grado su ogni circonferenza è $0$. Le $1$-celle sono lacci, quindi $d_1 = 0$ in tutti e due i casi. Quindi
$$ H_0 \cong \mathbb{Z} , \qquad H_1 \cong \mathbb{Z}^2 , \qquad H_2 \cong \mathbb{Z} $$
per tutti e due gli spazi, e $H_n = 0$ per $n \ge 3$. Questi gruppi sono liberi, quindi la @prop:coh-free-case dà gli stessi gruppi di coomologia $\mathbb{Z}$, $\mathbb{Z}^2$, $\mathbb{Z}$ per tutti e due.

Il gruppo fondamentale li distingue. Il gruppo $\pi_1(T^2) \cong \mathbb{Z}^2$ è abeliano (@cor:fgrp-torus). Il gruppo $\pi_1(W)$ è libero su due generatori, per la @prop:svk-wedge e la semplice connessità di $S^2$. Un gruppo libero di rango $2$ non è abeliano, quindi i due spazi non sono omotopicamente equivalenti.

## Le funzioni si moltiplicano

Una $0$-cocatena su $X$ a valori in un anello $R$ è una funzione dai punti di $X$ a $R$, e due funzioni di questo tipo hanno un prodotto puntuale. Una $1$-cocatena è una funzione sui cammini, gli $1$-simplessi singolari. Il prodotto di due deve essere una $2$-cocatena, una funzione sui $2$-simplessi singolari. Un $2$-simplesso $\sigma$ ha vertici $v_0$, $v_1$, $v_2$ in ordine. Il lato $[v_0, v_1]$ viene per primo e il lato $[v_1, v_2]$ per secondo. La regola della Sezione 10.2 moltiplica il valore di $\varphi$ sul primo lato per il valore di $\psi$ sul secondo.

Sul toro questo prodotto ha una rappresentazione grafica. Siano $A'$ e $B'$ la curva chiusa verticale e quella orizzontale della @fig:cup-torus-delta. Il cociclo $\alpha$ conta le intersezioni orientate di un cammino con $A'$, e $\beta$ conta quelle con $B'$. La Sezione 10.3 mostra che $\alpha \smile \beta$ ha valore $\pm 1$ sul toro, il numero di punti dove $A'$ incontra $B'$.

In $W$ ogni prodotto di due classi di grado $1$ è $0$, come dimostra la Sezione 10.3. Quindi i prodotti distinguono i due spazi.

::: check chk:cup-examples
1. Scrivi i complessi di catene cellulari di $T^2$ e $W$, e verifica i gruppi sopra.
2. Dimostra che la superficie $M_2$ di genere $2$ e la somma wedge di quattro circonferenze e una sfera hanno gli stessi gruppi di omologia.
3. Siano $\varphi$ e $\psi$ delle $0$-cocatene, funzioni sui punti. Dimostra che la regola di questa sezione, con $p = q = 0$, dà il prodotto puntuale.
:::
