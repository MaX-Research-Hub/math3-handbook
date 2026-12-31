---
title: Superfici compatte
source: content/G3-curves-and-surfaces/06-gauss-curvature/05-gcv-compact.md
source_hash: "c6048e08"
translator: agent
reviewed_by: ""
---

Il toro ha punti dove $K > 0$ e punti dove $K < 0$, e la sfera ha $K > 0$ ovunque. Un cilindro ha $K = 0$, e una sella ha $K < 0$ vicino al centro, ma nessuno dei due è compatto. Questa sezione mostra che una superficie compatta in $\mathbb{R}^3$ ha sempre un punto in cui $K > 0$.

## Il punto più lontano

::: theorem thm:gcv-compact-elliptic (Una superficie compatta ha un punto ellittico)
Sia $S$ una superficie regolare compatta e sia $\mathbf{p}_0$ un punto di $S$ più lontano dall'origine, alla distanza $r > 0$. Allora $K(\mathbf{p}_0) \ge 1/r^2$. In particolare, $S$ ha un punto in cui $K > 0$.
:::

::: proof
La funzione $f(\mathbf{q}) = \lVert \mathbf{q} \rVert^2$ è continua sull'[[compact-set|insieme compatto]] $S$, quindi ha un valore massimo $r^2$ in un punto $\mathbf{p}_0$ (@thm:extreme-value-rn). Una superficie ha punti diversi da $\mathbf{0}$, quindi $r > 0$.

Sia $\boldsymbol{\alpha}$ una curva su $S$ di velocità unitaria con $\boldsymbol{\alpha}(0) = \mathbf{p}_0$, e sia $g(t) = \lVert \boldsymbol{\alpha}(t) \rVert^2$. Allora $g$ ha un massimo locale in $0$. Quindi $g'(0) = 2\langle \boldsymbol{\alpha}'(0), \mathbf{p}_0 \rangle = 0$, e $\mathbf{p}_0$ è ortogonale a ogni vettore tangente in $\mathbf{p}_0$. Scegliamo la normale unitaria vicino a $\mathbf{p}_0$ tale che $\mathbf{N}(\mathbf{p}_0) = \mathbf{p}_0/r$. Inoltre
$$ g''(0) = 2\big( \lVert \boldsymbol{\alpha}'(0) \rVert^2 + \langle \boldsymbol{\alpha}''(0), \mathbf{p}_0 \rangle \big) = 2\big( 1 + r\,k_n \big) \le 0 , $$
dove $k_n = \langle \boldsymbol{\alpha}''(0), \mathbf{N}(\mathbf{p}_0) \rangle$ è la curvatura normale di $\boldsymbol{\alpha}$ (@def:gmap-normal-curvature). Quindi $k_n \le -1/r$. Ogni versore tangente in $\mathbf{p}_0$ è il versore tangente di una curva di questo tipo, quindi $k_1 \le -1/r$ e $k_2 \le -1/r$. Allora $K(\mathbf{p}_0) = k_1k_2 \ge 1/r^2$.
:::

La sfera di raggio $r$ centrata nell'origine contiene $S$ e la tocca in $\mathbf{p}_0$. Vicino a $\mathbf{p}_0$ la superficie sta dentro questa sfera, quindi si piega almeno quanto la sfera in ogni direzione. La @fig:gcv-compact mostra una superficie con una gobba, il suo punto più lontano e la sfera.

::: figure fig:gcv-compact {fig=g3-gcv-compact width=1.0}
A sinistra: una superficie chiusa, una sfera unitaria con una gobba liscia, e la sfera di raggio $r = 1.4$ centrata nell'origine che la contiene, disegnata con due delle sue circonferenze. Si toccano nel punto più lontano $\mathbf{p}_0$. A destra: la sezione con il piano per l'origine, $\mathbf{p}_0$ e l'asse verticale. Vicino a $\mathbf{p}_0$ la sezione sta dentro la circonferenza di raggio $r$.
:::

La dimostrazione usa solo le derivate seconde delle curve su $S$. Quindi il teorema vale per ogni superficie compatta di classe $C^2$, dove l'operatore di forma e $K$ sono definiti come per le superfici lisce.

## Due conseguenze

::: corollary cor:gcv-no-compact-nonpositive (Nessuna superficie compatta ha K ≤ 0)
Non esiste una superficie regolare compatta in $\mathbb{R}^3$ con $K \le 0$ in tutti i punti. In particolare, nessuna superficie compatta ha $K = 0$ in tutti i punti.
:::

Quindi un toro piatto, con $K = 0$ in tutti i punti, non può essere una superficie liscia in $\mathbb{R}^3$. Il Capitolo 7 mostra che il quadrato con i lati opposti incollati ha una prima forma fondamentale con $K = 0$, e il Capitolo 12 torna sulla domanda se si possa immergere nello spazio.

::: corollary cor:gcv-no-compact-minimal (Nessuna superficie compatta ha H = 0)
Non esiste una superficie regolare compatta in $\mathbb{R}^3$ con $H = 0$ in tutti i punti.
:::

::: proof
Nella dimostrazione del @thm:gcv-compact-elliptic, $k_1 \le -1/r$ e $k_2 \le -1/r$ in $\mathbf{p}_0$. Quindi $H(\mathbf{p}_0) \le -1/r$, e con l'altra normale $H(\mathbf{p}_0) \ge 1/r$. In tutti e due i casi $H(\mathbf{p}_0) \ne 0$.
:::

Le superfici con $H = 0$ in tutti i punti sono le superfici minime del Capitolo 11. Una lamina di sapone tesa su un filo di metallo è un modello di una di queste. Il corollario dice che una lamina di sapone ha bisogno del suo filo: non può chiudersi in una superficie compatta senza bordo.

::: check chk:gcv-compact
1. Sia $a > b > c > 0$. Trova il punto più lontano dall'origine dell'ellissoide $x^2/a^2 + y^2/b^2 + z^2/c^2 = 1$ e la stima per $K$ in quel punto data dal @thm:gcv-compact-elliptic. Confronta con la formula $K = a^2/(b^2c^2)$ in questo punto.
2. Trova i punti più lontani del toro dell'@eq:gmap-torus, e verifica la stima del @thm:gcv-compact-elliptic con l'@eq:gcv-torus.
:::
