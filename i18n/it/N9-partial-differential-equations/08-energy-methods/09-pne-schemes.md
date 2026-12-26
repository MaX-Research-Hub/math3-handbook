---
title: Schemi che conservano un'energia
source: content/N9-partial-differential-equations/08-energy-methods/09-pne-schemes.md
source_hash: "892d22a1"
translator: agent
reviewed_by: ""
---

Uno schema alle differenze con una propria energia non può far crescere gli errori senza controllo. Consideriamo uno schema per il calore e uno per le onde, entrambi su $(0, 1)$ con valore $0$ agli estremi. Sia $\delta = \frac1N$ il passo nello spazio, $\tau$ il passo nel tempo e $U_j^k$ il valore calcolato in $x = j\delta$, $t = k\tau$, con $U_0^k = U_N^k = 0$. Per le righe $V$ e $W$ con $V_0 = V_N = W_0 = W_N = 0$ poni
$$ \langle V, W \rangle = \delta \sum_{j=1}^{N-1} V_j W_j , \qquad (AV)_j = V_{j+1} - 2V_j + V_{j-1} , \qquad (DV)_j = V_{j+1} - V_j . $$
Sia $\lVert V \rVert = \langle V, V \rangle^{1/2}$. La sommazione per parti dà, con $\lVert DV \rVert^2 = \delta \sum_{j=0}^{N-1} (DV)_j^2$ e la somma analoga per il prodotto,
$$ \langle AV, W \rangle = -\langle DV, DW \rangle . $$ {#eq:pne-sum-parts}

## Lo schema di Crank-Nicolson

Sia $\mu = \frac{\tau}{\delta^2}$. Lo schema esplicito prende la differenza seconda al tempo vecchio, e quello implicito al tempo nuovo (@alg:pht-schemes). Lo **schema di Crank-Nicolson** prende la media delle due [@cranknicolson1947]:
$$ U^{k+1} - U^k = \frac\mu2 \big( A U^{k+1} + A U^k \big) . $$ {#eq:pne-crank}

::: proposition prop:pne-crank (La norma diminuisce a ogni passo) {lean="none: needs the invertibility of the Crank-Nicolson matrix and Taylor bounds for the scheme, a long computation not done here"}
1. Per ogni $\mu > 0$ e ogni riga $U^k$, l'@eq:pne-crank ha una e una sola soluzione $U^{k+1}$. La soluzione soddisfa
$$ \lVert U^{k+1} \rVert^2 = \lVert U^k \rVert^2 - \frac\mu2 \, \lVert D (U^{k+1} + U^k) \rVert^2 , $$ {#eq:pne-crank-energy}
e $\lVert U^{k+1} \rVert < \lVert U^k \rVert$ se $U^k \ne 0$.
2. Sia $u$ soluzione di $u_t = u_{xx}$ con $u = 0$ in $x = 0$ e $x = 1$. Siano le derivate di $u$ in $t$ fino all'ordine $3$ e in $x$ fino all'ordine $4$ continue su $[0, 1] \times [0, T]$, con $|u_{ttt}|, |u_{xxxx}| \le M$. Se $U_j^0 = u(j\delta, 0)$ e $u^k$ è la riga dei valori $u(j\delta, k\tau)$, allora $\lVert U^k - u^k \rVert \le \frac{M}{12} \, k\tau \, (\tau^2 + \delta^2)$ per $k\tau \le T$.
:::

::: proof
*Parte 1.* Se $V = \frac\mu2 AV$, allora $\lVert V \rVert^2 = -\frac\mu2 \lVert DV \rVert^2 \le 0$, quindi $V = 0$. Quindi il sistema lineare quadrato in $U^{k+1}$ ha una e una sola soluzione. Moltiplicando l'@eq:pne-crank per $W = U^{k+1} + U^k$ ottieni l'@eq:pne-crank-energy. Se $DW = 0$, allora $W = 0$. Quindi $U^{k+1} = -U^k$, e l'@eq:pne-crank dà $-2U^k = 0$.

*Parte 2.* L'errore della formula dei trapezi è $\frac{u^{k+1} - u^k}{\tau} = \frac12 (u_t^{k+1} + u_t^k) + \varrho$ con $|\varrho| \le \frac{\tau^2}{12} M$, e $u_t = u_{xx}$ differisce dalla sua differenza seconda al più di $\frac{\delta^2}{12} M$. Quindi $e^k = U^k - u^k$ soddisfa l'@eq:pne-crank a meno di un termine $\tau r$ con $|r_j| \le \frac{M}{12} (\tau^2 + \delta^2)$. Moltiplicando per $e^{k+1} + e^k$ ottieni
$$ \lVert e^{k+1} \rVert^2 - \lVert e^k \rVert^2 \le \tau \langle r, e^{k+1} + e^k \rangle \le \tau \lVert r \rVert \big( \lVert e^{k+1} \rVert + \lVert e^k \rVert \big) , $$
quindi $\lVert e^{k+1} \rVert \le \lVert e^k \rVert + \tau \lVert r \rVert$. Poiché $e^0 = 0$, segue la tesi.
:::

L'@eq:pne-crank dice $U^{k+1} - \frac\mu2 A U^{k+1} = U^k + \frac\mu2 A U^k$. Quindi un passo consiste in un passo esplicito seguito da un passo implicito, entrambi con $\frac\mu2$.

::: algorithm alg:pne-crank (Schema di Crank-Nicolson)
In ingresso: la riga $U^0$, il numero $\mu$ e il numero di passi. In uscita: la riga dopo questi passi. In ogni passo esegui un passo esplicito e poi uno implicito dell'@alg:pht-schemes, entrambi con $\lambda = \frac\mu2$.
:::

```go file=examples/N9/energy/energy.go region=crank
// CrankNicolson does the given number of steps of the Crank-Nicolson scheme
// with mu = tau/delta^2, and keeps the two end values.
func CrankNicolson(u []float64, mu float64, steps int) []float64 {
    for ; steps > 0; steps-- {
        u = heat.Implicit(heat.Explicit(u, mu/2, 1), mu/2, 1)
    }
    return u
}
```

Il vantaggio è l'ordine $\tau^2$. Per il dato iniziale $\sin \pi x$, con $\tau = \delta$ e per $t = 0.2$, l'errore massimo è $2.14 \cdot 10^{-2}$, $5.08 \cdot 10^{-3}$, $1.25 \cdot 10^{-3}$, $3.13 \cdot 10^{-4}$ per $N = 10, 20, 40, 80$. Ogni raddoppio di $N$ lo divide per circa $4$. Per lo schema implicito il fattore è solo circa $2$.

La norma non è tutto. Per $\mu \le 1$ entrambi i mezzi passi soddisfano il principio del massimo (@prop:pht-explicit, @prop:pht-implicit), quindi lo soddisfa anche lo schema di Crank-Nicolson. Per $\mu$ grande non è così, come mostra la @fig:pne-crank. Il motivo sta nei modi: la riga $\sin(m\pi j\delta)$ viene moltiplicata per il fattore $\frac{1 - 2\mu s}{1 + 2\mu s}$ con $s = \sin^2 \frac{m\pi\delta}{2}$. Per $s$ vicino a $1$ e $\mu$ grande questo fattore è vicino a $-1$. Una componente irregolare del dato iniziale cambia segno a ogni passo e muore lentamente.

::: figure fig:pne-crank {fig=n9-pne-crank width=0.95}
Due passi con $N = 20$ e $\mu = 10$, per il dato iniziale $1$ nei tre punti della griglia $0.45$, $0.5$, $0.55$ e $0$ altrove. (a) Lo schema esplicito dà valori da $-280$ a $281$. (b) Lo schema di Crank-Nicolson dà valori da $-0.12$ a $0.42$. La sua norma scende da $0.387$ a $0.180$, ma compaiono valori negativi. La linea sottile è la soluzione esatta per $t = 0.05$ per il dato iniziale $1$ su $0.425 < x < 0.575$ e $0$ altrove.
:::

## L'energia del leapfrog

Per $u_{tt} = c^2 u_{xx}$ lo schema leapfrog (@eq:pwv-leapfrog) si scrive $U^{k+1} - 2U^k + U^{k-1} = \lambda^2 A U^k$ con il numero di Courant $\lambda = \frac{c\tau}{\delta}$. La sua energia coinvolge due righe alla volta:
$$ E^{k+1/2} = \frac12 \Big\lVert \frac{U^{k+1} - U^k}{\tau} \Big\rVert^2 + \frac{c^2}{2\delta^2} \, \langle D U^{k+1} , D U^k \rangle . $$ {#eq:pne-leapfrog-energy}

::: proposition prop:pne-leapfrog (Il leapfrog conserva un'energia) {lean="none: needs the summation by parts for the leapfrog scheme with the boundary values, a long computation not done here"}
1. Per ogni $\lambda > 0$ l'energia $E^{k+1/2}$ di una soluzione dello schema leapfrog non dipende da $k$.
2. Con la media $M^k = \frac12 (U^{k+1} + U^k)$
$$ E^{k+1/2} \ge \frac{1 - \lambda^2}{2} \Big\lVert \frac{U^{k+1} - U^k}{\tau} \Big\rVert^2 + \frac{c^2}{2\delta^2} \lVert D M^k \rVert^2 . $$ {#eq:pne-leapfrog-positive}
Quindi per $\lambda < 1$ l'energia è positiva, a meno che $U^k = U^{k+1} = 0$, e $\max_j |M_j^k| \le \frac{\sqrt{2E}}{c}$ per ogni $k$, con il valore costante $E$ dell'energia.
:::

::: proof
*Parte 1.* Moltiplica lo schema per $U^{k+1} - U^{k-1} = (U^{k+1} - U^k) + (U^k - U^{k-1})$ e dividi per $2\tau^2$. Per l'@eq:pne-sum-parts e $\frac{\lambda^2}{\tau^2} = \frac{c^2}{\delta^2}$ ottieni
$$ \frac{\lVert U^{k+1} - U^k \rVert^2 - \lVert U^k - U^{k-1} \rVert^2}{2\tau^2} = -\frac{c^2}{2\delta^2} \, \langle DU^k, DU^{k+1} - DU^{k-1} \rangle , $$
cioè $E^{k+1/2} = E^{k-1/2}$.

*Parte 2.* Sia $V = U^{k+1} - U^k$. Allora $DU^{k+1}$ e $DU^k$ sono $DM^k \pm \frac12 DV$, quindi il loro prodotto è $\lVert DM^k \rVert^2 - \frac14 \lVert DV \rVert^2$. Da $(V_{j+1} - V_j)^2 \le 2V_{j+1}^2 + 2V_j^2$ segue $\lVert DV \rVert^2 \le 4 \lVert V \rVert^2$. Questo dà l'@eq:pne-leapfrog-positive. Se il secondo membro è $0$, allora $V = 0$ e $M^k = 0$. Infine, per la disuguaglianza di Cauchy-Schwarz $|M_j^k| \le \sum_i |(DM^k)_i| \le \frac1\delta \lVert DM^k \rVert \le \frac{\sqrt{2E}}{c}$.
:::

Questo è più forte di quanto afferma la @prop:pwv-leapfrog. Lì la maggiorazione dell'@eq:pwv-stable cresce come $k$. Qui, con estremi fissi e $\lambda < 1$, le medie di due righe restano limitate per ogni tempo.

::: algorithm alg:pne-energy (Energia del leapfrog)
In ingresso: le righe $U^k$ e $U^{k+1}$ e i numeri $c$, $\delta$, $\tau$. In uscita: l'energia $E^{k+1/2}$. Somma $\big( \frac{U_j^{k+1} - U_j^k}{\tau} \big)^2 + \frac{c^2}{\delta^2} (DU^{k+1})_j (DU^k)_j$ per $j = 0, \dots, N - 1$, e moltiplica la somma per $\frac\delta2$.
:::

```go file=examples/N9/energy/energy.go region=energy
// Energy returns the discrete energy of two rows of the leapfrog scheme.
func Energy(old, now []float64, c, delta, tau float64) float64 {
    sum := 0.0
    for j := 0; j < len(now)-1; j++ {
        v := (now[j] - old[j]) / tau
        sum += v*v + c*c/(delta*delta)*(now[j+1]-now[j])*(old[j+1]-old[j])
    }
    return delta / 2 * sum
}
```

Per la corda pizzicata con $N = 100$, $\lambda = 0.9$ e l'inizio dell'@eq:pwv-leapfrog-start l'energia è $2.637867$ dopo $10^5$ passi, e varia meno di $10^{-12}$. La corda stessa ha energia $\frac83 = 2.667$. Se questo numero varia nel tuo programma, c'è un errore nel codice.

::: check chk:pne-schemes
1. Dimostra che anche $\lVert D U^k \rVert$ non cresce nello schema di Crank-Nicolson. Moltiplica l'@eq:pne-crank per $U^{k+1} - U^k$.
2. Per $\mu = 10$ e $N = 20$ calcola il fattore del modo $m = 19$.
3. Per $N = 2$ lo schema leapfrog ha un'incognita $U_1^k$. Per quali $\lambda$ la sua energia è positiva per tutte le righe non nulle?
:::
