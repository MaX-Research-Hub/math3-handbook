---
title: "La formula di Kirchhoff"
source: content/N9-partial-differential-equations/06-wave-equation/05-pwv-kirchhoff.md
source_hash: "cdd42300"
translator: agent
reviewed_by: ""
---

## La formula

Sia $n = 3$ e $c = 1$. Per il @cor:pwv-string la funzione $v = rM_u$ si muove come una corda con i dati $rM_g$ e $rM_h$. La formula di d'Alembert dà $v$, e $v_r(0, t)$ è $u(x, t)$. Questo ci dice quale deve essere $u$. Il teorema dice che il risultato è una soluzione. N8 contiene la formula (@eq:fpde-kirchhoff) e la dimostra solo per le funzioni di Schwartz, in un esercizio.

::: theorem thm:pwv-kirchhoff (Formula di Kirchhoff) {lean="none: Mathlib has no spherical means and no surface integrals on spheres in R^3 with derivatives in the radius"}
Sia $g \in C^3(\mathbb{R}^3)$ e $h \in C^2(\mathbb{R}^3)$. Per $x \in \mathbb{R}^3$ e $t \ge 0$ poni
$$ u(x, t) = \frac{\partial}{\partial t} \big( t \, M_g(x, t) \big) + t \, M_h(x, t) . $$ {#eq:pwv-kirchhoff}

1. La funzione $u$ è di classe $C^2$ su $\mathbb{R}^3 \times [0, \infty)$ e risolve $u_{tt} = \Delta u$ con $u(x, 0) = g(x)$ e $u_t(x, 0) = h(x)$.
2. Sia $T > 0$. Su $\mathbb{R}^3 \times [0, T]$ non esiste un'altra soluzione di classe $C^2$ con questi dati.
3. Per $t > 0$
$$ u(x, t) = \frac{1}{4\pi t^2} \int_{\partial B(x, t)} \Big( g(y) + \nabla g(y) \cdot (y - x) + t \, h(y) \Big) \, dS(y) . $$ {#eq:pwv-kirchhoff-surface}
:::

La formula nelle sue due forme è la **formula di Kirchhoff**.

::: proof
Il piano: mostriamo che $tM_h$ risolve l'equazione, poi che $\partial_t(tM_g)$ la risolve, infine verifichiamo i due valori iniziali. L'unicità viene dalla formula di d'Alembert per la funzione $rM$.

*Passo 1: la funzione $tM_w$.* Sia $w \in C^k(\mathbb{R}^3)$ con $k \ge 2$ e $N_w(x, t) = tM_w(x, t)$. Per la @prop:pwv-epd è di classe $C^k$ su $\mathbb{R}^3 \times \mathbb{R}$. Con $M = M_w$ e l'@eq:pwv-darboux per $n = 3$,
$$ \partial_t^2 N_w = 2M_t + tM_{tt} = t \Big( M_{tt} + \frac2t M_t \Big) = t \, \Delta_x M = \Delta_x N_w \qquad (t \ne 0) . $$
Entrambi i membri sono continui in $t$, quindi l'equazione vale anche per $t = 0$, dove entrambi i membri sono $0$. Quindi $N_h$ è di classe $C^2$ e risolve l'equazione.

*Passo 2: la funzione $\partial_t N_g$.* Poiché $g \in C^3$, $N_g$ è di classe $C^3$ e $\partial_t N_g$ è di classe $C^2$. Possiamo scambiare le derivate fino all'ordine $3$, quindi $\partial_t^2 (\partial_t N_g) = \partial_t \Delta N_g = \Delta (\partial_t N_g)$. Perciò $u = \partial_t N_g + N_h$ è di classe $C^2$ e risolve l'equazione.

*Passo 3: i valori iniziali.* Per $w = g$ e $w = h$ vale $\partial_t N_w = M_w + t \, \partial_t M_w$, che vale $w(x)$ per $t = 0$. Inoltre $N_w(x, 0) = 0$, e $\partial_t^2 N_w(x, 0) = 0$ per il Passo 1. Quindi
$$ \begin{aligned} u(x, 0) &= \partial_t N_g(x, 0) + N_h(x, 0) = g(x) + 0 , \\ u_t(x, 0) &= \partial_t^2 N_g(x, 0) + \partial_t N_h(x, 0) = 0 + h(x) . \end{aligned} $$

*Passo 4: unicità.* Sia $w$ la differenza di due soluzioni e fissa $x$. Per il @cor:pwv-string la funzione $v(r, t) = rM_w(x, r, t)$ è di classe $C^2$ su $\mathbb{R} \times [0, T]$ e risolve $v_{tt} = v_{rr}$ con dati nulli. Per la parte 2 del @thm:pwv-dalembert, $v = 0$. Quindi $w(x, t) = v_r(0, t) = 0$.

*Passo 5: l'integrale di superficie.* Vale $M_g(x, t) = \frac{1}{4\pi} \int_{S^2} g(x + tz) \, d\sigma(z)$, e possiamo derivare sotto il segno di integrale. Quindi $\partial_t (tM_g)$ è la media su $S^2$ di $g(x + tz) + t \nabla g(x + tz) \cdot z$. Poni $y = x + tz$. Allora $tz = y - x$ e $dS(y) = t^2 \, d\sigma(z)$.
:::

Anche qui non è servita nessuna condizione sulla crescita di $u$. Il motivo sta nel Passo 4. Il valore $v(r, t)$ per $r$ piccolo usa solo i dati $v(s, 0)$ per $|s| \le r + t$, quindi il valore $w(x, t)$ usa solo i dati nella palla $\bar B(x, t)$. Quello che $w$ fa lontano non ha il tempo di arrivare a $x$. Per l'equazione del calore, con la sua velocità infinita, questa condizione era necessaria nel Capitolo 5.

Per la velocità $c$ l'@eq:pwv-scale dà
$$ u(x, t) = \frac{\partial}{\partial t} \big( t \, M_g(x, ct) \big) + t \, M_h(x, ct) . $$ {#eq:pwv-kirchhoff-speed}

Qui i dati devono avere una derivata in più rispetto al teorema di d'Alembert, poiché la formula contiene $\nabla g$. La @sec:pwv-focus mostra che l'ipotesi sulle derivate terze di $g$ non si può togliere. Con l'@eq:pwv-kirchhoff-surface vediamo anche come $u$ dipende dai dati:
$$ |u(x, t)| \le \sup |g| + t \sup |\nabla g| + t \sup |h| . $$ {#eq:pwv-kirchhoff-bound}

::: example ex:pwv-plane-wave (Onde piane)
Sia $e \in \mathbb{R}^3$ un versore e $F \in C^3(\mathbb{R})$. La funzione $u = F(x \cdot e - t)$ è costante sui piani ortogonali a $e$ e si propaga nella direzione $e$. Vale $u_{tt} = F''$ e $\Delta u = |e|^2 F'' = F''$, quindi è la soluzione per $g(x) = F(x \cdot e)$ e $h(x) = -F'(x \cdot e)$. Per l'unicità la formula deve restituirla. Per $F = \cos$ e $x = 0$ dice che la media di $\cos(tz_1) - tz_1 \sin(tz_1) + t \sin(tz_1)$ sulla sfera è $\cos t$. L'ultimo termine è dispari in $z_1$ e ha media $0$. Gli altri hanno media $\frac{d}{dt} \big( t \cdot \frac{\sin t}{t} \big) = \cos t$.
:::

## Un suono da una sfera

::: example ex:pwv-sound (Un suono dalla palla unitaria)
Sia $g = 0$, e sia $h = 1$ sulla palla unitaria $B(0, 1)$ e $h = 0$ altrove. Questa non è una funzione di classe $C^2$, quindi diciamo prima che cosa significa la formula. Per $t > 0$ poni $u(x, t) = tM_h(x, t)$. Prendi $h_k \in C^2(\mathbb{R}^3)$ con $0 \le h_k \le 1$ e $h_k(y) \to h(y)$ per $|y| \ne 1$. Se $\partial B(x, t)$ non è la sfera unitaria stessa, le due sfere si incontrano al più in una circonferenza, che ha area $0$. Per la convergenza dominata $tM_{h_k}(x, t) \to tM_h(x, t)$. Quindi $u$ è il limite delle soluzioni per $h_k$ in ogni punto tranne $x = 0$, $t = 1$.

Ora $u(x, t)$ è $t$ volte la parte della sfera $\partial B(x, t)$ che si trova nella palla unitaria. Sia $d = |x| > 0$ e sia $\theta$ l'angolo in $x$ tra $y - x$ e $-x$ (@fig:pwv-kirchhoff). Allora $|y|^2 = d^2 + t^2 - 2dt \cos\theta$ e $|y| < 1$ significa $\cos \theta > \frac{d^2 + t^2 - 1}{2dt}$. La parte di una sfera con $\cos \theta > \kappa$ è la frazione $\frac{1 - \kappa}{2}$ dell'area, per $|\kappa| \le 1$. Quindi
$$ u(x, t) = \frac t2 \Big( 1 - \frac{d^2 + t^2 - 1}{2dt} \Big) = \frac{1 - (d - t)^2}{4d} \qquad \text{se } |d - t| \le 1 \le d + t . $$ {#eq:pwv-sound}
Per $d > 1$ il valore è $0$ a tutti gli altri istanti. Alla distanza $d = 5$ il suono comincia per $t = 4$ e termina per $t = 6$. Per $t = 5$ ha il suo valore massimo $u = \frac{1}{20} = 0.05$.
:::

::: figure fig:pwv-kirchhoff {fig=n9-pwv-kirchhoff width=0.8}
Un taglio attraverso il punto $x$ alla distanza $5$ dal centro della palla unitaria. La parte della sfera $\partial B(x, 5)$ dentro la palla ha frazione $\frac{1 - 0.98}{2} = 0.01$ dell'area. Quindi $u(x, 5) = 5 \cdot 0.01 = 0.05$.
:::

## La formula di Kirchhoff al computer

Per dati generali calcoliamo la media sulla sfera con una regola prodotto: punti di Gauss nell'altezza $z_3$, e passi uniformi nell'angolo attorno al terzo asse.

::: algorithm alg:pwv-kirchhoff (Formula di Kirchhoff al computer)
In ingresso: $g$, $\nabla g$, $h$, un punto $x$, un istante $t > 0$ e un numero $m$. In uscita: un'approssimazione di $u(x, t)$ per $c = 1$.

1. Prendi i nodi $a_1, \dots, a_m$ e i pesi $w_1, \dots, w_m$ della regola di Gauss-Legendre su $[-1, 1]$, con $\sum_i w_i = 2$.
2. Per $1 \le i \le m$ e $0 \le j < 2m$ poni $z = \big( \sqrt{1 - a_i^2} \cos \frac{j\pi}{m}, \, \sqrt{1 - a_i^2} \sin \frac{j\pi}{m}, \, a_i \big)$ e $y = x + tz$.
3. Restituisci la somma di $\frac{w_i}{4m} \big( g(y) + t \nabla g(y) \cdot z + t \, h(y) \big)$ su tutti gli $i$ e $j$.
:::

Nel programma la funzione `laplace.Mean` del Capitolo 3 esegue i primi due passi.

```go file=examples/N9/wave/wave.go region=kirchhoff
// Kirchhoff returns u(x, t) in R^3 for the data g and h, with the gradient
// of g, by a rule with m heights and 2m angles.
func Kirchhoff(g func(Point) float64, grad func(Point) Point,
    h func(Point) float64, x Point, t float64, m int) float64 {
    return laplace.Mean(func(y Point) float64 {
        d := grad(y)
        s := g(y) + t*h(y)
        for i := range y {
            s += d[i] * (y[i] - x[i])
        }
        return s
    }, x, t, m)
}
```

Per l'onda piana $\cos(x \cdot e - t)$ con $e = \frac13 (1, 2, 2)$ in $x = (0.3, -0.2, 0.5)$ e $t = 2$, la regola con $m = 12$ ha un errore inferiore a $10^{-9}$. Per il suono dell'@ex:pwv-sound la funzione integranda è discontinuo, e la regola è lenta. In $x = (0, 0, 5)$ e $t = 5$ la regola con $m = 400$ dà $0.0489$ invece di $0.05$.

::: check chk:pwv-kirchhoff
1. Usa l'@eq:pwv-kirchhoff per $g = 0$ e $h(x) = |x|^2$. Verifica l'equazione e i dati.
2. Nel Passo 3 della dimostrazione, perché $\partial_t^2 N_g = 0$ per $t = 0$?
3. Nell'@ex:pwv-sound trova $u(0, t)$ per $t \ne 1$. Dove $u$ non è continua?
:::
