---
title: Esercizi
source: content/N10-dynamical-systems/12-area-preserving/exercises.md
source_hash: "f1e593b7"
translator: agent
reviewed_by: ""
---

::: exercise exr:apm-symplectic-test {level=1}
Quali delle matrici
$$ \begin{pmatrix} 2 & 3 \\ 1 & 2 \end{pmatrix}, \quad \begin{pmatrix} 1 & 2 \\ 0 & 1 \end{pmatrix}, \quad \begin{pmatrix} 1 & 1 \\ -1 & 0 \end{pmatrix}, \quad \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix} $$
sono simplettiche? Trova il tipo di quelle simplettiche con la @prop:apm-trace.
:::

::: exercise exr:apm-pi-type {level=1}
Trova il tipo del punto fisso $(\pi, 0)$ dell'applicazione standard $T_K$ per ogni $K > 0$. Che cosa succede agli autovalori quando $K$ passa per $4$?
:::

::: exercise exr:apm-circle-two {level=1}
Trova tutte le orbite di periodo $2$ del biliardo nella circonferenza di raggio $1$. Calcola la derivata di $B^2$ in una di queste nelle coordinate $(s, \alpha)$ e trovane il tipo.
:::

::: exercise exr:apm-inverse {level=2}
Trova l'inversa dell'applicazione standard $T_K$, verifica che il suo determinante jacobiano sia $1$ e dimostra che soddisfa $\partial\theta'/\partial r < 0$, quindi la torsione è nel verso opposto.
:::

::: exercise exr:apm-origin {level=2}
Trova gli autovalori di $DT_K$ nel punto fisso $(0, 0)$ e il tipo del punto per $K > 0$ e per $-4 < K < 0$.
:::

::: exercise exr:apm-pendulum {level=2}
Sia $\varphi_t$ il flusso del pendolo $\theta' = v$, $v' = -\sin\theta$.

1. Dimostra che $\varphi_t$ conserva l'area per ogni $t$.
2. Trova $D\varphi_t$ nei punti fissi $(0, 0)$ e $(\pi, 0)$ e i loro tipi.
3. Dimostra che $\varphi_t$ non ha punti fissi attrattivi.
:::

::: exercise exr:apm-flip {level=2}
Sia $K > 0$. Dimostra che il sollevamento di $T_K$ ha un'orbita di tipo $0/2$ con gli angoli $\theta_k = \pi + (-1)^k u$, $u \in (0, \pi)$, se e solo se $K > 4$, e che allora vale $4u = K\sin u$. Confronta con l'@exr:apm-pi-type.
:::

::: exercise exr:apm-joachimsthal {level=2}
Sia $A = \operatorname{diag}(1/a^2, 1/b^2)$, sia $x$ un punto dell'ellisse $\langle Ax, x \rangle = 1$ e sia $v$ un vettore unitario con $\langle Ax, v \rangle < 0$.

1. Dimostra che la corda che parte da $x$ nella direzione $v$ finisce in $x' = x + \tau v$ con $\tau = -2\langle Ax, v \rangle / \langle Av, v \rangle$, e che $\langle Ax', v \rangle = -\langle Ax, v \rangle$.
2. La normale dell'ellisse in $x'$ è $Ax'$. Dimostra che la velocità riflessa $v'$ soddisfa $\langle Ax', v' \rangle = -\langle Ax', v \rangle$ e concludi che $J$ è costante lungo ogni orbita.
:::

::: exercise exr:apm-ellipse-two {level=2}
1. Dimostra che i due assi dell'ellisse $x_1^2/a^2 + x_2^2/b^2 = 1$, $a > b$, sono orbite di periodo $2$, e che non ce ne sono altre.
2. Qual è il diametro e qual è la corda più stretta del @thm:apm-billiard-two-periodic? Quale è ellittica, secondo la @fig:apm-billiard-phase?
:::

::: exercise exr:apm-ellipse-compute {level=2 compute=true}
Scrivi l'applicazione del biliardo dell'ellisse $x_1^2/4 + x_2^2 = 1$ come nell'@alg:apm-billiard. Segui le orbite della @fig:apm-ellipse per $1000$ rimbalzi, verifica che $J$ cambia meno di $10^{-12}$ e confronta ogni corda con la caustica della @prop:apm-ellipse-caustic. Il pacchetto `symplectic` dà $J = -0.439989324241$ e $-0.681119179680$. Ripeti con due orbite distanti $10^{-10}$, nell'ellisse e nello stadio.
:::

::: exercise exr:apm-lean {level=2 lean=true}
Dimostra in Lean che la matrice jacobiana `!![1 + K * Real.cos θ, 1; K * Real.cos θ, 1]` dell'applicazione standard ha determinante $1$, usando `Matrix.det_fin_two_of` e `ring`.
:::

::: exercise exr:apm-eigenvalues-proof {level=3}
Dimostra le parti 1 e 2 del @thm:apm-eigenvalues per ogni $m$. Per la parte 2, confronta i polinomi caratteristici di $M$ e di $M^{-1} = J^{-1} M^{\mathsf T} J$.
:::

::: exercise exr:apm-recurrence-flow {level=3}
Sia $f$ un diffeomorfismo di $\mathbb{R}^n$ con $\det Df = 1$ che manda in se stesso un insieme $D$ limitato e misurabile secondo Jordan.

1. Dimostra il @thm:apm-recurrence per $f$, con il volume al posto dell'area.
2. Sia $X$ un campo vettoriale di classe $C^1$ su $\mathbb{R}^n$ con $\operatorname{div} X = 0$, il cui flusso manda $D$ in se stesso. Usa il @thm:dep-liouville per dimostrare che quasi ogni punto di $D$, nel senso del contenuto di Jordan, ritorna vicino a se stesso.
:::

::: exercise exr:apm-generating-converse {level=3}
Sia $F(x, y) = (x', y')$ di classe $C^2$ con $\partial x'/\partial y > 0$, in modo che $y$ e $y'$ siano funzioni di $(x, x')$ vicino a ogni punto.

1. Dimostra che esiste una funzione $h$ vicino a ogni punto con $y = -\partial_1 h$ e $y' = \partial_2 h$ se e solo se $-\partial y/\partial x' = \partial y'/\partial x$.
2. Dimostra che questo vale se e solo se $\det DF = 1$. Questo è il viceversa del @thm:apm-generating-function.
:::

::: exercise exr:apm-period-three {level=3}
Sia $\Gamma$ un tavolo della @def:apm-billiard.

1. Dimostra che un triangolo inscritto in $\Gamma$ con il perimetro massimo è un'orbita di periodo $3$ che fa un giro del tavolo.
2. Trova questi triangoli per la circonferenza, e l'angolo $\alpha$ dei loro rimbalzi.
:::

::: exercise exr:apm-greene-compute {level=3 compute=true}
Calcola le orbite di tipo $F_{n-1}/F_n$ di $T_K$ che passano per $\theta = \pi$, con $F_n$ i numeri di Fibonacci fino a $377$, con il metodo di Newton sull'@eq:apm-lagrange, e i loro residui (@eq:apm-residue). Controlla la tabella della @sec:apm-kam e trova per bisezione il valore di $K$ per cui il residuo dell'orbita di tipo $144/233$ è $0.25$.
:::

::: exercise exr:apm-last-geometric {level=4 source=birkhoff1913a}
Leggi la dimostrazione di Birkhoff dell'ultimo teorema geometrico di Poincaré.

1. In quale punto della dimostrazione si usa che $F$ conserva l'area?
2. Trova un omeomorfismo dell'annulo $\mathbb{S} \times [0, 1]$ che ruota le due circonferenze del bordo in versi opposti, come nell'@rem:apm-poincare-birkhoff, e che non ha punti fissi.
:::

::: exercise exr:apm-chirikov {level=4 source=chirikov1979}
In un intorno di $r = 0$ l'applicazione standard è vicina all'applicazione al tempo uno del pendolo $H = \frac12 r^2 + K\cos\theta$.

1. Dimostra che la separatrice di questo pendolo arriva a $|r| = 2\sqrt K$.
2. Lo stesso vale vicino a $r = 2\pi$. Dimostra che le due regioni racchiuse dalle separatrici si sovrappongono quando $K > \pi^2/4$, e confronta con il valore $0.9716$ di Greene. Leggi come Chirikov migliora la stima.
:::
