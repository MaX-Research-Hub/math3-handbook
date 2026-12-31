---
title: Come appare un'applicazione generica
source: content/G9-differential-topology/02-transversality/08-trnv-generic.md
source_hash: "b05f4234"
translator: agent
reviewed_by: ""
---

Quali singolarità può avere un'applicazione dopo una piccola perturbazione? Con il teorema dei getti la risposta è un conto di dimensioni, e comincia dalle matrici.

## Matrici di dato rango

Le matrici simmetriche $2 \times 2$ con righe $(a, b)$ e $(b, d)$ formano uno spazio di dimensione $3$. Quelle di rango al più $1$ soddisfano $ad = b^2$. Questo è un cono, come mostra la @fig:trnv-rank. Una curva in posizione generale incontra il cono in punti isolati e non passa per la matrice nulla.

::: figure fig:trnv-rank {fig=g9-trnv-rank width=0.8}
Il cono $ad = b^2$ nello spazio delle matrici simmetriche $2 \times 2$. I suoi punti diversi dal vertice sono le matrici di rango $1$, una superficie. Il vertice è la matrice nulla. La curva piena che passa per il vertice si può spostare: la curva tratteggiata è quella spostata, e passa accanto al vertice. L'altra curva attraversa il cono in un punto, e continua a incontrare il cono dopo una piccola perturbazione.
:::

La figura mostra solo matrici simmetriche. Tutte le matrici $2 \times 2$ formano uno spazio di dimensione $4$. Lì le matrici di rango $1$ hanno dimensione $3$, e la matrice nulla ha codimensione $4$.

::: proposition prop:trnv-rank (Matrici di rango i) {lean="none: Mathlib has no statement that the matrices of a given rank form a manifold"}
Sia $0 \leq i \leq \min(m, n)$. Le matrici $n \times m$ di rango $i$ formano una sottovarietà di $\mathbb{R}^{nm}$ di codimensione $(m - i)(n - i)$. I 1-getti $(x, y, L)$ con $\operatorname{rank} L = i$ formano una sottovarietà $L_i(M, N)$ di $J^1(M, N)$ con la stessa codimensione.
:::

::: proof
Sia $A_0$ di rango $i$. Dopo una permutazione di righe e colonne, il suo blocco in alto a sinistra $i \times i$ è invertibile. Per $A$ vicino ad $A_0$ scriviamo $A$ a blocchi, con $P$ di dimensione $i \times i$. La prima matrice qui sotto è invertibile, quindi $A$ ha lo stesso rango del prodotto
$$ \begin{pmatrix} I & 0 \\ -RP^{-1} & I \end{pmatrix} \begin{pmatrix} P & Q \\ R & S \end{pmatrix} = \begin{pmatrix} P & Q \\ 0 & S - RP^{-1}Q \end{pmatrix} . $$ {#eq:trnv-block}
Poiché $P$ è invertibile, il rango è $i$ esattamente quando $S - RP^{-1}Q = 0$. L'applicazione $A \mapsto S - RP^{-1}Q$ verso le matrici di dimensione $(n - i) \times (m - i)$ è una submersione, poiché possiamo cambiare $S$ liberamente. Quindi la tesi segue dal @thm:sie-regular-level-set. Nelle carte la condizione su $(x, y, L)$ riguarda solo la matrice di $L$, e un cambio di carte moltiplica questa matrice per matrici invertibili.
:::

## Immersioni e punti critici

::: corollary cor:trnv-generic (Immersioni e funzioni in posizione generale) {lean="none: Mathlib has no topology on the smooth maps between manifolds that sees derivatives"}
Sia $M$ una varietà compatta di dimensione $m$ senza bordo.

1. Se $n \geq 2m$, allora le immersioni $M \to N$ sono aperte nella topologia $C^1$, e vicino a ogni applicazione liscia ci sono immersioni per ogni distanza $d_q$.
2. Le funzioni $f \colon M \to \mathbb{R}$ la cui [[hessian-matrix|hessiana]] è invertibile in ogni punto critico sono aperte nella topologia $C^2$, e vicino a ogni funzione liscia ci sono funzioni di questo tipo per ogni distanza $d_q$. Una funzione così ha un numero finito di punti critici.
:::

::: proof
1. L'insieme è aperto per il @thm:trnv-stability. Per $i = m - k$ con $k \geq 1$ la codimensione di $L_i(M, N)$ è $k(n - m + k) \geq k(m + k) \geq m + 1$. Questo è più di $\dim M$. Quindi un'applicazione $g$ con $j^1 g \pitchfork L_i(M, N)$ per ogni $i < m$ non ha punti di rango minore di $m$. Per il @thm:trnv-jet queste applicazioni sono vicine a ogni applicazione.

2. Per $N = \mathbb{R}$ l'insieme $L_0(M, \mathbb{R})$ è chiuso e ha codimensione $m$. In una carta, $j^1 f(x) \in L_0(M, \mathbb{R})$ significa $\nabla f(x) = \mathbf{0}$, e $j^1 f$ lì è trasversale a $L_0(M, \mathbb{R})$ esattamente quando la derivata di $x \mapsto \nabla f(x)$ è suriettiva. Questa derivata è l'hessiana. Quindi tutte e due le affermazioni sono casi del @thm:trnv-jet. Per il @thm:trnv-preimage-boundary i punti critici formano una sottovarietà compatta di dimensione $0$, cioè un insieme finito.
:::

La funzione $f = xy$ della @sec:trnv-opening ha hessiana con righe $(0, 1)$ e $(1, 0)$. Quindi $j^1 f \pitchfork L_0$, ed è per questo che il suo punto critico resiste.

La condizione $n \geq 2m$ non si può migliorare per $m = 2$. L'applicazione $w(x, y) = (x, xy, y^2)$ ha $m = 2$ e $n = 3$. La sua derivata ha colonne $(1, y, 0)$ e $(0, x, 2y)$, quindi il suo rango è $1$ solo in $\mathbf{0}$. Nell'@eq:trnv-block abbiamo $S - RP^{-1}Q = (x, 2y)$, che ha derivata invertibile. Quindi $j^1 w \pitchfork L_1$ in $\mathbf{0}$, e ogni applicazione vicina a $w$ ha un punto di questo tipo vicino a $\mathbf{0}$.

## Superfici: pieghe e cuspidi

Siano $M$ e $N$ superfici. La codimensione di $L_0(M, N)$ è $4$, quindi un'applicazione in posizione generale non ha punti di rango $0$. La codimensione di $L_1(M, N)$ è $1$. Quindi i punti di rango $1$ formano una curva $S(f)$ in $M$. In ogni punto $p$ di essa, $\ker df_p$ è una retta. Può essere tangente a $S(f)$ oppure no. La @fig:trnv-fold-cusp mostra tutti e due i casi.

::: definition def:trnv-fold-cusp (Pieghe e cuspidi) {lean="none: a definition of this chapter; Mathlib has no singularity theory of smooth maps"}
Sia $f \colon M \to N$ un'applicazione liscia tra superfici, e sia $p \in M$ con $\operatorname{rank} df_p = 1$ e $j^1 f \pitchfork L_1(M, N)$ in $p$. Vicino a $p$ l'insieme $S(f)$ dei punti di rango $1$ è una curva.

- Se $\ker df_p$ non è tangente a $S(f)$, allora $p$ è un **punto di piega**.
- Se $\ker df_p$ è tangente a $S(f)$, allora la restrizione $f|_{S(f)}$ ha velocità $\mathbf{0}$ in $p$. Se la sua derivata seconda in $p$ non è $\mathbf{0}$, allora $p$ è un **punto di cuspide**. Poiché la velocità è $\mathbf{0}$, questa condizione non dipende dal parametro di $S(f)$ né dalla carta di $N$.
:::

Una componente di $f$ con derivata non nulla in $p$ può fare da coordinata $x$, quindi esistono carte con $p = \mathbf{0}$ e $f(x, y) = (x, g(x, y))$, $g(\mathbf{0}) = 0$. In esse la definizione è una condizione su $g$ in $\mathbf{0}$. L'insieme $S(f)$ è $\{ g_y = 0 \}$, il nucleo è la direzione $y$, e la trasversalità significa che $g_{xy}$ e $g_{yy}$ non sono tutti e due nulli. Un punto di piega ha $g_{yy} \neq 0$. Se $g_{yy} = 0$, allora $S(f)$ è una curva $x = x(y)$ con $x'(0) = 0$ e $x''(0) = -g_{yyy}/g_{xy}$. La derivata seconda di $f|_{S(f)}$ è $x''(0) \cdot (1, g_x)$. Quindi $p$ è un punto di cuspide esattamente quando $g_y = g_{yy} = 0$, $g_{xy} \neq 0$ e $g_{yyy} \neq 0$.

::: figure fig:trnv-fold-cusp {fig=g9-trnv-fold-cusp width=1.0}
I due tipi di singolarità delle applicazioni tra superfici in posizione generale. (a) Una piega: la superficie $Y = y^2$ e la sua proiezione lungo la direzione $y$. Un punto sopra la retta immagine ha due controimmagini, e uno sotto di essa non ne ha nessuna. (b) La curva $S(f)$ dell'applicazione $f(x, y) = (x, y^3 - xy)$. (c) L'immagine di $S(f)$, con il numero di controimmagini su ogni lato.
:::

::: example ex:trnv-cusp (La cuspide)
Sia $f(x, y) = (x, y^3 - xy)$, mostrata nella @fig:trnv-fold-cusp (b) e (c). Allora $g_y = 3y^2 - x$, quindi $S(f)$ è la parabola $x = 3y^2$. Vale $g_{yy} = 6y$, $g_{xy} = -1$ e $g_{yyy} = 6$. Poiché $g_{xy} \neq 0$, il getto $j^1 f$ è trasversale all'insieme dei getti di rango $1$ in ogni punto di $S(f)$. Quindi $\mathbf{0}$ è un punto di cuspide, e tutti gli altri punti di $S(f)$ sono punti di piega. Su $S(f)$ l'applicazione è $y \mapsto (3y^2, -2y^3)$, la cui immagine è la curva $4X^3 = 27Y^2$ con una cuspide. Le controimmagini di $(X, Y)$ sono le radici di $y^3 - Xy - Y$. Ce ne sono tre quando $4X^3 > 27Y^2$ e una quando $4X^3 < 27Y^2$.
:::

Pieghe e cuspidi bastano? Chiamiamo *stabile* un'applicazione liscia $f$ se ogni applicazione vicina a $f$ nella topologia $C^\infty$ ha la forma $\psi \circ f \circ \varphi$ con diffeomorfismi $\varphi$ di $M$ e $\psi$ di $N$.

::: theorem thm:trnv-whitney-surfaces (Teorema di Whitney sulle applicazioni tra superfici) {lean="none: Mathlib has no singularity theory of smooth maps"}
Siano $M$ e $N$ superfici senza bordo, con $M$ compatta.

1. Le applicazioni $M \to N$ i cui punti di rango minore di $2$ sono tutti punti di piega o di cuspide formano un insieme aperto e denso nella topologia $C^\infty$.
2. Vicino a un punto di piega esistono coordinate in cui l'applicazione è $(x, y^2)$. Vicino a un punto di cuspide esistono coordinate in cui è $(x, y^3 - xy)$.
3. Ogni applicazione stabile $M \to N$ ha come punti di rango minore di $2$ solo pieghe e cuspidi.
:::

L'*enunciato 1* è qui solo citato. Whitney lo dimostrò per le applicazioni del piano [@whitney1955], e [@golubitsky1973, Capitolo VI] tratta il caso delle superfici.

*La forma della piega nell'enunciato 2* ha una dimostrazione breve. Prendi $f(x, y) = (x, g(x, y))$ come sopra, con $g_y = 0$ e $g_{yy} \neq 0$ in $\mathbf{0}$. Per il teorema della funzione implicita le soluzioni di $g_y = 0$ vicino a $\mathbf{0}$ sono i punti con $y = y_0(x)$, per una funzione liscia $y_0$. Sia $a(x) = g(x, y_0(x))$. La formula di Taylor in $y$ nel punto $y_0(x)$ dà
$$ g(x, y) = a(x) \pm (y - y_0(x))^2 \, k(x, y) $$
con $k > 0$ liscia e con il segno di $g_{yy}(\mathbf{0})$. Nel dominio prendi le coordinate $x' = x$ e $y' = (y - y_0(x)) \sqrt{k(x, y)}$, con $\partial y'/\partial y > 0$ in $\mathbf{0}$. Nel codominio prendi $X' = X$ e $Y' = \pm(Y - a(X))$ con lo stesso segno. Allora $f$ è l'applicazione $(x', y'^2)$.

*La forma della cuspide nell'enunciato 2* segue da un teorema di divisione che citiamo, con il calcolo dell'@exr:trnv-cusp-form.

*L'enunciato 3* segue dall'enunciato 1. Un'applicazione stabile $f$ è $\psi \circ g \circ \varphi$ con un'applicazione $g$ vicina ad essa che ha solo pieghe e cuspidi, e i diffeomorfismi conservano questi punti.

::: check chk:trnv-generic
1. Qual è la codimensione delle matrici $3 \times 3$ di rango $1$? Un'applicazione $M^3 \to N^3$ in posizione generale ha punti di rango $1$?
2. $\mathbf{0}$ è un punto di piega, un punto di cuspide o nessuno dei due per $(x, y^2 + xy)$, per $(x, y^4 + xy)$ e per $(x, y^3)$?
3. La proiezione della sfera unitaria sul piano $(x, y)$ ha rango $1$ sull'equatore. Di che tipo sono questi punti?
:::
