---
title: Contare i punti fissi
source: content/G5-algebraic-topology/12-lefschetz/01-lef-examples.md
source_hash: "0f0ba898"
translator: agent
reviewed_by: ""
---

Un punto $x$ è un punto fisso di un'applicazione $f \colon X \to X$ se $f(x) = x$. Il teorema di Brouwer (@cor:exc-brouwer) dice che ogni applicazione del disco $D^n$ ne ha uno. Questa sezione conta i punti fissi di alcune applicazioni di circonferenze, sfere e tori, e confronta i risultati con le tracce sull'omologia.

## Potenze della circonferenza

Sia $f_d \colon S^1 \to S^1$ data da $f_d(z) = z^d$ per un intero $d$. Un punto fisso è una radice di $z^d = z$, cioè $z = 0$ oppure $z^{d-1} = 1$ per $z \neq 0$. Sulla circonferenza c'è solo il secondo caso. Per $d \neq 1$ l'equazione $z^{d-1} = 1$ ha le $|d - 1|$ radici dell'unità il cui ordine divide $|d - 1|$. Quindi
$$ \# \{ z \in S^1 : z^d = z \} = |d - 1| \qquad (d \neq 1) . $$
Per $d = 1$ ogni punto è fisso.

La @fig:lef-opening mostra il caso $d = 3$ in termini di angoli. Il grafico di $t \mapsto 3 t$ modulo $1$ ha tre rami di pendenza $3$, e la diagonale attraversa il primo e il secondo. In ogni intersezione il grafico passa da sotto la diagonale a sopra la diagonale. Ora guarda l'omologia. L'applicazione $f_d$ agisce su $H_0(S^1) \cong \mathbb{Z}$ come la moltiplicazione per $1$ e su $H_1(S^1) \cong \mathbb{Z}$ come la moltiplicazione per $d$ (@def:cell-degree). La somma alternata di questi due numeri è $1 - d$, e il suo valore assoluto è il numero dei punti fissi. Per $d = 0$ l'applicazione è costante, con l'unico punto fisso $1$, e $1 - 0 = 1$. Per $d = -1$ l'applicazione è $z \mapsto \bar{z}$, con i punti fissi $\pm 1$, e $1 - (-1) = 2$.

## Rotazioni e riflessioni della sfera

Sia $\rho \colon S^2 \to S^2$ la rotazione di un angolo $\theta$ attorno al terzo asse, con $0 < \theta < 2 \pi$. Un punto $x$ è fisso quando sta sull'asse, quindi $\rho$ ha i due punti fissi $(0, 0, \pm 1)$, i poli (@fig:lef-rotation). La rotazione è omotopa all'identità, con le rotazioni di angolo $s \theta$ per $0 \le s \le 1$. Quindi agisce come la moltiplicazione per $1$ su $H_0$ e su $H_2$, e la somma alternata è $1 + 1 = 2$.

::: figure fig:lef-rotation {fig=g5-lef-rotation width=0.8}
(a) Una rotazione $\rho$ della sfera attorno all'asse verticale. I paralleli vanno in se stessi, e solo i poli $N$ e $S$ restano fissi. (b) L'applicazione antipodale $a$ manda ogni punto nel suo opposto e non ha punti fissi.
:::

L'applicazione antipodale $a(x) = -x$ non ha affatto punti fissi. Su $H_2(S^2)$ agisce con $\deg a = -1$ (@prop:cell-antipodal), quindi la somma alternata è $1 - 1 = 0$. La riflessione $r(x_1, x_2, x_3) = (x_1, x_2, -x_3)$ fissa l'equatore, un'intera circonferenza, e ha anche lei grado $-1$. Quindi una somma uguale a $0$ non significa che non ci siano punti fissi. Una somma diversa da $0$, invece, obbliga ad averne.

## Traslazioni del toro

Sia $T^2 = \mathbb{R}^2 / \mathbb{Z}^2$, e sia $\tau(x) = x + c$ per un vettore $c \notin \mathbb{Z}^2$. Allora $\tau(x) = x$ vorrebbe dire $c \in \mathbb{Z}^2$, quindi $\tau$ non ha punti fissi. È omotopa all'identità con le traslazioni di vettore $s c$, quindi agisce come l'identità su $H_0 \cong \mathbb{Z}$, $H_1 \cong \mathbb{Z}^2$ e $H_2 \cong \mathbb{Z}$. La somma alternata delle tracce è $1 - 2 + 1 = 0$, la caratteristica di Eulero del toro.

## Tracce

Gli esempi usano la traccia $\operatorname{tr} A$ di una matrice quadrata, cioè la somma degli elementi sulla diagonale (@def:trace). Matrici simili hanno la stessa traccia (@prop:similar-trace), quindi la traccia di un'applicazione lineare $\varphi \colon V \to V$ di uno spazio vettoriale di dimensione finita è ben definita. Usa anche altre tre regole.

1. $\operatorname{tr}(A B) = \operatorname{tr}(B A)$ per una matrice $A$ di tipo $m \times n$ e una matrice $B$ di tipo $n \times m$ (@exr:trace-ab).
2. Se $W \subseteq V$ è un sottospazio con $\varphi(W) \subseteq W$, e $\bar{\varphi}$ è l'applicazione indotta su $V / W$, allora $\operatorname{tr} \varphi = \operatorname{tr} \varphi|_W + \operatorname{tr} \bar{\varphi}$.
3. La traccia di una matrice a coefficienti interi è un intero.

La regola 2 segue da una base di $W$ estesa a una base di $V$. In questa base la matrice di $\varphi$ è triangolare superiore a blocchi, con i blocchi di $\varphi|_W$ e $\bar{\varphi}$ sulla diagonale.

::: check chk:lef-examples
1. Trova i punti fissi di $z \mapsto z^{-2}$ su $S^1$, e confronta il loro numero con $1 - d$.
2. Trova un'applicazione $S^2 \to S^2$ omotopa all'identità con esattamente un punto fisso.
3. Sia $\varphi$ l'applicazione lineare di $\mathbb{Q}^3$ che manda $e_1 \mapsto e_1 + e_2$, $e_2 \mapsto 2 e_2$, $e_3 \mapsto e_1 + e_3$. Calcola $\operatorname{tr} \varphi$ con la regola 2 per $W$ generato da $e_1$ ed $e_2$.
:::
