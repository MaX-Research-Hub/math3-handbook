---
title: Lo schema leapfrog
source: content/N9-partial-differential-equations/06-wave-equation/09-pwv-leapfrog.md
source_hash: "8c9d2c88"
translator: agent
reviewed_by: ""
---

## Lo schema

Calcoliamo la soluzione di $u_{tt} = c^2 u_{xx}$ su una griglia. La lettera $h$ è la velocità iniziale in questo capitolo, quindi sia $\delta > 0$ il passo nello spazio e $\tau > 0$ il passo nel tempo. $U_j^k$ è il valore calcolato in $x = j\delta$, $t = k\tau$. Sostituisci entrambe le derivate seconde con le differenze seconde:
$$ \frac{U_j^{k+1} - 2U_j^k + U_j^{k-1}}{\tau^2} = c^2 \, \frac{U_{j+1}^k - 2U_j^k + U_{j-1}^k}{\delta^2} . $$
Con il [[courant-number|numero di Courant]] $\lambda = \frac{c\tau}{\delta}$ questo è lo *schema leapfrog*, in italiano «salto della rana»:
$$ U_j^{k+1} = 2U_j^k - U_j^{k-1} + \lambda^2 \big( U_{j+1}^k - 2U_j^k + U_{j-1}^k \big) . $$ {#eq:pwv-leapfrog}
Lo schema ha bisogno di due righe per partire. La prima è $U_j^0 = g(j\delta)$. Per la seconda la formula di Taylor con $u_{tt} = c^2 u_{xx}$ in $t = 0$ dà
$$ U_j^1 = g(j\delta) + \tau h(j\delta) + \frac{\lambda^2}{2} \Big( g\big( (j+1)\delta \big) - 2g(j\delta) + g\big( (j-1)\delta \big) \Big) . $$ {#eq:pwv-leapfrog-start}
Per $\lambda = 1$ questa riga è esatta se $h = 0$, e altrimenti ha un errore dell'ordine di $\delta^3$ per $h \in C^2$.

::: algorithm alg:pwv-leapfrog (Schema leapfrog)
In ingresso: le righe $U^0$ e $U^1$ con gli indici $0, \dots, N$ e gli stessi valori agli estremi, il numero $\lambda$ e un numero $K \ge 1$. In uscita: la riga $U^K$.

1. Per $k = 1, \dots, K - 1$ calcola $U_j^{k+1}$ dall'@eq:pwv-leapfrog per $0 < j < N$, e conserva i due valori agli estremi.
2. Restituisci $U^K$.
:::

```go file=examples/N9/wave/wave.go region=leapfrog
// Leapfrog returns the row number steps >= 1 of the leapfrog scheme with
// the Courant number lambda, from the rows 0 and 1. These rows must have
// the same end values, which are kept.
func Leapfrog(u0, u1 []float64, lambda float64, steps int) []float64 {
    old := append([]float64(nil), u0...)
    now := append([]float64(nil), u1...)
    for ; steps > 1; steps-- {
        for j := 1; j < len(now)-1; j++ {
            old[j] = 2*now[j] - old[j]
        }
        for j := 1; j < len(now)-1; j++ {
            old[j] += lambda * lambda * (now[j+1] - 2*now[j] + now[j-1])
        }
        old, now = now, old
    }
    return now
}
```

## Esatto a uno, instabile sopra uno

Per una riga $V = (V_j)_{j \in \mathbb{Z}}$ sia $\lVert V \rVert = \big( \sum_j |V_j|^2 \big)^{1/2}$. Consideriamo righe di norma finita. Lo schema con numero di Courant $\lambda$ si chiama *stabile* se esiste una costante $C$ tale che
$$ \lVert U^k \rVert \le Ck \big( \lVert U^0 \rVert + \lVert U^1 \rVert \big) \qquad \text{per ogni } k \ge 1 \text{ e ogni coppia di righe } U^0, U^1 . $$ {#eq:pwv-stable}
Il fattore $k$ è inevitabile. Lo schema ha la soluzione $U_j^k = k$, come $u = t$, e le onde lunghe di norma finita gli si avvicinano.

::: proposition prop:pwv-leapfrog (Lo schema leapfrog su una retta)
Sia $\lambda > 0$. Poni $q = 1$ se $\lambda \le 1$, e $q = \big( \lambda + \sqrt{\lambda^2 - 1} \, \big)^2$ se $\lambda > 1$.

1. Sia $\lambda = 1$, siano $g$ e $h$ continue, e sia $u$ data dalla formula di d'Alembert. Se $U_j^0 = g(j\delta)$ e $U_j^1 = u(j\delta, \tau)$ per ogni $j$, allora $U_j^k = u(j\delta, k\tau)$ per ogni $j \in \mathbb{Z}$ e $k \ge 0$.
2. Per ogni $k \ge 1$ e per tutte le righe $U^0$ e $U^1$, $\lVert U^k \rVert \le kq^{k-1} \big( \lVert U^0 \rVert + \lVert U^1 \rVert \big)$. Quindi lo schema è stabile per $\lambda \le 1$.
3. Sia $\lambda > 1$. Lo schema ha la soluzione $U_j^k = (-1)^{j+k} q^k$. Per ogni $q' < q$ esistono righe $U^0 \ne 0$ e $U^1$ di norma finita con $\lVert U^k \rVert \ge (q')^k \lVert U^0 \rVert$ per ogni $k$. Quindi lo schema non è stabile, e $q$ è il suo tasso di crescita.
:::

::: proof
*Parte 1.* Per $\lambda = 1$ lo schema dice $U_j^{k+1} + U_j^{k-1} = U_{j+1}^k + U_{j-1}^k$. I quattro punti della griglia sono i vertici di un parallelogramma con $\alpha = \beta = \tau$, poiché $\delta = c\tau$. La funzione $u$ è una somma $F(x + ct) + G(x - ct)$ e soddisfa la regola del parallelogramma dell'@eq:pwv-parallelogram. Quindi $u(j\delta, k\tau)$ obbedisce allo schema e ha le stesse prime due righe. La tesi segue per induzione su $k$.

*Parte 2.* Per una riga $V$ sia $\hat V(\theta) = \sum_j V_j e^{-ij\theta}$, una funzione in $L^2(-\pi, \pi)$. Per l'identità di Parseval (@thm:ltwo-parseval-fejer), $\lVert V \rVert^2 = \frac{1}{2\pi} \int_{-\pi}^{\pi} |\hat V|^2 \, d\theta$. Uno spostamento della riga di una posizione moltiplica $\hat V$ per $e^{\pm i\theta}$, e $e^{i\theta} - 2 + e^{-i\theta} = -4 \sin^2 \frac\theta2$. Quindi lo schema diventa
$$ \hat U^{k+1} = 2p \, \hat U^k - \hat U^{k-1} , \qquad p(\theta) = 1 - 2\lambda^2 \sin^2 \tfrac\theta2 . $$
Siano $z_1, z_2$ le radici di $z^2 - 2pz + 1 = 0$, e sia $S_k = \sum_{m=0}^{k-1} z_1^m z_2^{k-1-m}$ con $S_0 = 0$. Allora $S_1 = 1$ e $S_{k+1} = 2pS_k - S_{k-1}$, poiché $z_1 + z_2 = 2p$ e $z_1 z_2 = 1$. Per induzione
$$ \hat U^k = S_k \hat U^1 - S_{k-1} \hat U^0 \qquad (k \ge 1) . $$ {#eq:pwv-leapfrog-solution}
Quanto sono grandi le radici? Se $|p| \le 1$, sono $p \pm i\sqrt{1 - p^2}$, di valore assoluto $1$. Se $|p| > 1$, allora $p < -1$. Il valore assoluto maggiore è $|p| + \sqrt{p^2 - 1}$. Cresce con $|p|$, quindi è massimo in $\theta = \pi$, dove $|p| = 2\lambda^2 - 1$ e
$$ 2\lambda^2 - 1 + \sqrt{(2\lambda^2 - 1)^2 - 1} = 2\lambda^2 - 1 + 2\lambda \sqrt{\lambda^2 - 1} = \big( \lambda + \sqrt{\lambda^2 - 1} \, \big)^2 . $$
Per $\lambda \le 1$ vale $-1 \le p \le 1$ per ogni $\theta$. Quindi $|z_1|, |z_2| \le q$ in ogni caso. Perciò $|S_k| \le kq^{k-1}$ e $|S_{k-1}| \le kq^{k-1}$, e la parte 2 segue dall'@eq:pwv-leapfrog-solution e dall'identità di Parseval.

*Parte 3.* In $\theta = \pi$ la radice di valore assoluto $q$ è negativa. Quindi $U_j^k = (-1)^j (-q)^k$ risolve lo schema, come si verifica direttamente. La sua norma non è finita. Per la seconda affermazione sia $1 < q' < q$, e sia $z(\theta)$ la radice di valore assoluto maggiore. È continua vicino a $\theta = \pi$. Quindi esiste $\varepsilon > 0$ tale che $|z(\theta)| \ge q'$ per $\pi - \varepsilon \le |\theta| \le \pi$. Sia $\hat U^0 = 1$ per questi $\theta$ e $0$ altrove, e $\hat U^1 = z\hat U^0$. I coefficienti di Fourier di queste funzioni sono righe di norma finita. Per la ricorrenza $\hat U^k = z^k \hat U^0$, e l'identità di Parseval dà la tesi.
:::

::: lean prop:pwv-leapfrog
:::

::: example ex:pwv-courant (Un numero di Courant troppo grande del cinque per cento)
Per $\lambda = 1.05$ vale $\lambda^2 - 1 = 0.1025$ e $q = (1.05 + 0.32016)^2 = 1.8773$. Gli errori di arrotondamento, dell'ordine di $10^{-16}$, contengono anche una parte con segni alterni $(-1)^j$. Dopo $59$ passi il fattore $q^k$ supera $10^{16}$. Nella @fig:pwv-leapfrog i dati hanno una componente più forte di questo tipo, e i segni alterni si vedono dopo $18$ passi.
:::

::: figure fig:pwv-leapfrog {fig=n9-pwv-leapfrog width=0.95}
Righe dello schema leapfrog dopo $18$ passi per $c = 1$, $\delta = 0.1$, $g(x) = \max(0, 1 - x^2)^3$, $h = 0$ e l'avvio dell'@eq:pwv-leapfrog-start. (a) Per $\lambda = 1$ i punti stanno sulla soluzione esatta. (b) Per $\lambda = 1.05$ i valori vanno da $-3.0$ a $3.0$, su una scala diversa. Le curve sottili sono la soluzione esatta ai tempi $1.8$ e $1.89$.
:::

C'è un motivo che non richiede nessun calcolo. Il valore $U_j^k$ usa i dati nei punti della griglia con $|x - j\delta| \le k\delta = \frac{ct}{\lambda}$, dove $t = k\tau$. Il dominio di dipendenza del valore esatto ha raggio $ct$. Per $\lambda > 1$ lo schema non lo vede tutto. Una variazione dei dati che non vede cambia la soluzione ma non il valore calcolato. Quindi i valori calcolati non possono convergere alla soluzione per tutti i dati per $\delta \to 0$. Courant, Friedrichs e Lewy trovarono questo ragionamento nel 1928 [@courant1928].

Per $\lambda \le 1$ e soluzioni regolari l'errore è dell'ordine di $\delta^2$. Gli errori delle due differenze seconde sono $\frac{\tau^2}{12} u_{tttt}$ e $\frac{c^2\delta^2}{12} u_{xxxx}$. Si cancellano per $\lambda = 1$, poiché $u_{tttt} = c^4 u_{xxxx}$. L'@exr:pwv-order misura entrambi i fatti. Su una griglia in $\mathbb{R}^n$ con lo stesso passo $\delta$ in tutte le direzioni la condizione diventa $\lambda \le \frac{1}{\sqrt n}$.

::: check chk:pwv-leapfrog
1. Sia $\lambda = 1$, $h = 0$, e sia $g$ uguale a $1$ in un punto della griglia e $0$ negli altri. Calcola le righe $U^1$, $U^2$ e $U^3$.
2. Calcola il tasso di crescita $q$ per $\lambda = 2$.
3. Per $\lambda \le 1$, che cosa dice l'@eq:pwv-stable sull'effetto di un errore di norma $10^{-16}$ in $U^1$ dopo $1000$ passi?
:::
