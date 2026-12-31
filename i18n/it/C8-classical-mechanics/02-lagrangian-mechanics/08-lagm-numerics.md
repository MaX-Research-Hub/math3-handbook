---
title: Calcolare un sistema lagrangiano
source: content/C8-classical-mechanics/02-lagrangian-mechanics/08-lagm-numerics.md
source_hash: "358f2585"
translator: agent
reviewed_by: ""
---

Il pendolo ha una formula per il suo moto. Per il pendolo doppio dobbiamo calcolare al computer, e l'energia ci dice quanto è buono il calcolo. Il pacchetto Go `examples/C8/lagrange` contiene tutti i programmi di questa sezione.

## Il pendolo doppio

Per usare un metodo di Runge-Kutta ci serve il campo vettoriale della @prop:lagm-second-order-field. Risolviamo quindi l'@eq:lagm-double-equations rispetto alle accelerazioni con l'inversa della matrice @eq:lagm-double-matrix.

::: algorithm alg:lagm-double-pendulum (Il pendolo doppio)
1. In ingresso: la condizione iniziale $y_0 = (\theta_1, \theta_2, v_1, v_2)$, il passo $h > 0$ e il numero di passi $N$
2. definisci il campo $Z(\theta_1, \theta_2, v_1, v_2)$ mediante i passi da 3 a 6:
3. $\quad$ poni $s = \sin(\theta_1 - \theta_2)$ e $c = \cos(\theta_1 - \theta_2)$
4. $\quad$ poni $r_1 = -sv_2^2 - 2\sin\theta_1$ e $r_2 = sv_1^2 - \sin\theta_2$
5. $\quad$ poni $D = 2 - c^2$, $a_1 = (r_1 - cr_2)/D$ e $a_2 = (2r_2 - cr_1)/D$
6. $\quad$ restituisci $(v_1, v_2, a_1, a_2)$
7. per $k = 0, \dots, N - 1$: calcola $y_{k+1}$ da $y_k$ con un passo dell'@alg:foe-rk4 per $y' = Z(y)$
8. restituisci $y_0, \dots, y_N$ e il più grande $\lvert E(y_k) - E(y_0)\rvert$
:::

Qui $E = v_1^2 + \frac12v_2^2 + v_1v_2\cos(\theta_1 - \theta_2) - 2\cos\theta_1 - \cos\theta_2$ è l'energia dell'@ex:lagm-natural-energy. I passi da 3 a 6 sono questo codice, dove `y` contiene i due angoli e poi le due velocità.

```go file=examples/C8/lagrange/lagrange.go region=double
s, c := math.Sincos(y[0] - y[1])
r1 := -s*y[3]*y[3] - 2*math.Sin(y[0])
r2 := s*y[2]*y[2] - math.Sin(y[1])
d := 2 - c*c
return State{y[2], y[3], (r1 - c*r2) / d, (2*r2 - c*r1) / d}
```

::: example ex:lagm-energy-error (L'energia controlla il passo)
Parti da fermo con $\theta_1 = 2.5$, $\theta_2 = 2$, come nella @fig:lagm-opening. Su $0 \le t \le 10$ l'errore più grande dell'energia è

| passo $h$ | $0.02$ | $0.01$ | $0.005$ |
| --- | --- | --- | --- |
| più grande $\lvert E(t) - E(0)\rvert$ | $1.66 \times 10^{-5}$ | $1.11 \times 10^{-6}$ | $7.22 \times 10^{-8}$ |

Quando il passo si dimezza, l'errore si divide per $14.9$ e per $15.4$, vicino a $2^4 = 16$. È proprio ciò che predice l'ordine $4$ del metodo (@prop:dep-rk4-order). Un segno sbagliato nel campo lascerebbe un errore che non si riduce. La @fig:lagm-energy-error mostra l'errore in funzione del tempo.
:::

::: figure fig:lagm-energy-error {fig=c8-lagm-energy-error width=0.95}
L'errore più grande dell'energia del pendolo doppio fino al tempo $t$, per tre passi del metodo di Runge-Kutta, in scala logaritmica. Ogni dimezzamento del passo sposta tutta la curva verso il basso di un fattore vicino a $16$.
:::

## Il residuo

L'energia è un solo numero, e una curva sbagliata può conservarla. Il secondo test inserisce la curva calcolata nelle equazioni di Lagrange. Gli serve solo la funzione $L$, senza equazioni scritte a mano, così individua anche gli errori nelle equazioni.

::: algorithm alg:lagm-residual (Il residuo delle equazioni di Lagrange)
1. In ingresso: una funzione $L(q, v)$, i punti $q_0, \dots, q_N$ di una curva a istanti con passo $h$, e un numero piccolo $\varepsilon > 0$
2. per $k = 0, \dots, N - 1$:
3. $\quad$ poni $\bar{q}_k = \frac12(q_k + q_{k+1})$ e $v_k = (q_{k+1} - q_k)/h$
4. $\quad$ calcola $P_k \approx \partial L/\partial v$ e $G_k \approx \partial L/\partial q$ in $(\bar{q}_k, v_k)$ con differenze centrali ed $\varepsilon$
5. $\quad$ se $k \ge 1$, poni $r_k = (P_k - P_{k-1})/h - \frac12(G_k + G_{k-1})$
6. restituisci la più grande componente $\lvert r_k^i\rvert$ di tutti i $r_k$
:::

```go file=examples/C8/lagrange/lagrange.go region=residual
m, v := make([]float64, n), make([]float64, n)
for i := range m {
    m[i] = (q[k][i] + q[k+1][i]) / 2
    v[i] = (q[k+1][i] - q[k][i]) / h
}
now := append(partials(l, m, v, m, eps), partials(l, m, v, v, eps)...)
for i := 0; k > 0 && i < n; i++ {
    r := (now[n+i]-before[n+i])/h - (now[i]+before[i])/2
    worst = math.Max(worst, math.Abs(r))
}
before = now
```

Tutte le differenze e tutte le medie sono centrali. Quindi, per una curva liscia, $r_k$ differisce dal primo membro meno il secondo membro dell'@eq:lagm-lagrange in $t_k$ di un $O(h^2)$, più l'errore delle differenze con $\varepsilon$. Per il moto esatto del pendolo con ampiezza $\pi/2$, con $h = 10^{-3}$ ed $\varepsilon = 10^{-4}$, il residuo è $1.3 \times 10^{-7}$. La curva $\frac{\pi}{2}\cos t$ non è un moto, e il suo residuo è $0.57$. Per il pendolo doppio calcolato il residuo è $0.0079$ con $h = 0.01$ e $0.0020$ con $h = 0.005$, quattro volte meno.

## Due moti che si separano

::: example ex:lagm-chaos (Una differenza di $10^{-8}$)
Fai partire da fermo un secondo pendolo doppio con $\theta_1 = 2.5 + 10^{-8}$, $\theta_2 = 2$. La @fig:lagm-chaos mostra tutti e due i moti. Per un lungo periodo non riesci a distinguerli, ma la loro distanza cresce di un fattore approssimativamente costante a ogni unità di tempo. A $t = 20.5$ supera $10^{-2}$, un milione di volte la distanza iniziale. Poco dopo, i due pendoli non hanno più niente in comune. I passi $0.01$, $0.005$ e $0.001$ danno lo stesso tempo a meno di $0.01$.
:::

::: figure fig:lagm-chaos {fig=c8-lagm-chaos width=1.0}
Due pendoli doppi le cui condizioni iniziali differiscono di $10^{-8}$ in $\theta_1$. (a) L'angolo $\theta_2$ di tutti e due in funzione del tempo. (b) La distanza delle due coppie di angoli, in scala logaritmica. La linea tratteggiata è $10^{-2}$.
:::

Questo è il comportamento che descrive la @def:dep-sensitive: vicino a ogni condizione iniziale ci sono condizioni iniziali i cui moti raggiungono una distanza fissata. La figura è un esperimento, non una dimostrazione. Limita anche ciò che possiamo calcolare. Un errore di arrotondamento, circa $10^{-16}$, cresce nello stesso modo, così dopo un certo tempo il moto calcolato non è il moto della condizione iniziale che hai digitato. Partendo da fermi con $\theta_1 = \theta_2 = 1$ i due moti restano insieme: la distanza è ancora sotto $10^{-2}$ a $t = 40$. Quindi un solo sistema ha moti regolari e irregolari affiancati. Gli ultimi capitoli di questo volume tornano su questo.

::: pitfall pit:lagm-energy-check (Un errore di energia piccolo non è un errore piccolo)
Nell'esecuzione dell'@ex:lagm-chaos l'errore di energia resta minimo, anche dopo che i due moti si sono separati. Tutti e due conservano l'energia, e al più uno è il moto che hai chiesto. L'energia controlla il passo del metodo. Non controlla la posizione sulla superficie di energia.
:::

::: check chk:lagm-numerics
1. Controlla il passo 5 dell'@alg:lagm-double-pendulum: dimostra che $(a_1, a_2)$ risolve l'@eq:lagm-double-equations.
2. Con $L = \frac12v^2$, che cosa calcola l'@alg:lagm-residual a partire da tre punti $q_0, q_1, q_2$?
3. Nell'@ex:lagm-chaos la distanza cresce da $10^{-8}$ a $10^{-2}$ in un tempo di $20.5$. A questo ritmo, quando un errore di $10^{-16}$ raggiungerebbe $10^{-2}$?
:::
