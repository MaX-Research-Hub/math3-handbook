---
title: Calcolo della soluzione
source: content/N9-partial-differential-equations/05-heat-equation/09-pht-schemes.md
source_hash: "3bd64644"
translator: agent
reviewed_by: ""
---

## Uno schema esplicito

Per una barra con estremità fredde non esiste una semplice formula integrale, quindi si calcola su una griglia. Il problema è
$$ u_t = u_{xx} \ \text{ su } (0, 1) \times (0, T] , \qquad u(0, t) = u(1, t) = 0 , \qquad u(x, 0) = g(x) . $$ {#eq:pht-rod}
Sia $h = \frac1N$ con $N \ge 2$ il passo nello spazio e $\tau > 0$ il passo nel tempo. Come nel Capitolo 2, $U_j^k$ è il valore calcolato nel punto $x = jh$ al tempo $t_k = k\tau$. Qui $0 \le j \le N$, $U_j^0 = g(jh)$ e $U_0^k = U_N^k = 0$. Sostituisci $u_t$ con un rapporto incrementale in avanti e $u_{xx}$ con la seconda differenza centrale al tempo $t_k$:
$$ \frac{U_j^{k+1} - U_j^k}{\tau} = \frac{U_{j-1}^k - 2U_j^k + U_{j+1}^k}{h^2} . $$
Con il numero $\lambda = \frac{\tau}{h^2}$ questa è la *formula esplicita*
$$ U_j^{k+1} = \lambda U_{j-1}^k + (1 - 2\lambda) U_j^k + \lambda U_{j+1}^k , \qquad 0 < j < N . $$ {#eq:pht-explicit}
Se $\lambda \le \frac12$, il nuovo valore è una media di tre valori vecchi, con pesi $\ge 0$ e somma $1$. Quindi sta tra il più piccolo e il più grande di questi valori. Questo è un principio del massimo per la formula. Se $\lambda > \frac12$, il peso $1 - 2\lambda$ è negativo.

::: proposition prop:pht-explicit (Lo schema esplicito)
1. Se $\lambda \le \frac12$, allora tutti i valori soddisfano $\min(0, \min_j U_j^0) \le U_j^k \le \max(0, \max_j U_j^0)$.
2. Sia $u$ soluzione dell'@eq:pht-rod e siano $u_t$, $u_{tt}$ e le derivate di $u$ rispetto a $x$ fino all'ordine $4$ continue su $[0, 1] \times [0, T]$, con $|u_{tt}| \le M$ e $|u_{xxxx}| \le M$. Se $\lambda \le \frac12$, allora
$$ \max_j \big| U_j^k - u(jh, t_k) \big| \le t_k M \Big( \frac\tau2 + \frac{h^2}{12} \Big) , \qquad t_k \le T . $$ {#eq:pht-scheme-error}
3. Sull'intera retta, con $j \in \mathbb{Z}$, lo schema con i dati $U_j^0 = (-1)^j$ dà $U_j^k = (1 - 4\lambda)^k (-1)^j$. Per $\lambda > \frac12$ questi valori sono illimitati per $k \to \infty$.
:::

::: lean prop:pht-explicit
:::

La dimostrazione è l'oggetto dell'@exr:pht-explicit. La soluzione esatta soddisfa lo schema a meno di un piccolo errore a ogni passo, e per il principio del massimo questi errori al più si sommano.

Poiché $u_{tt} = u_{xxxx}$, la stessa maggiorante $M$ vale per entrambe. Con $\tau = \lambda h^2$ l'errore è dell'ordine di $h^2$, per soluzioni regolari fin dall'istante iniziale.

La condizione
$$ \tau \le \frac{h^2}{2} $$ {#eq:pht-parabolic-condition}
riguarda una dimensione dello spazio. Per lo stesso schema su una griglia di $\mathbb{R}^n$ il peso del punto centrale è $1 - 2n\lambda$, quindi la condizione è $\tau \le \frac{h^2}{2n}$. Se si divide $h$ per $10$, allora $\tau$ va diviso per $100$. Per l'equazione di trasporto bastava $b\tau \le h$. Se $\tau$ fosse proporzionale a $h$, lo schema avrebbe una velocità finita per ogni $h$, mentre quella dell'equazione è infinita.

::: example ex:pht-schemes (Un passo quasi giusto)
Prendi $N = 20$ e il dato iniziale $1$ per $0.3 \le jh \le 0.7$ e $0$ altrove. Dopo $20$ passi con $\lambda = 0.45$ i valori stanno tra $0$ e $0.709$. Con $\lambda = 0.55$ stanno tra $-1.48$ e $2.73$, e dopo $40$ passi tra $-68.8$ e $70.5$. La @fig:pht-schemes mostra entrambi i casi.

Il modo che cresce più in fretta su questa griglia è $\sin \frac{(N-1)j\pi}{N}$, che cambia segno a ogni passo in $j$. Lo schema lo moltiplica per $1 - 4\lambda \cos^2 \frac{\pi}{2N} = -1.1865$ a ogni passo, e $1.1865^{20} = 30.6$.
:::

::: figure fig:pht-schemes {fig=n9-pht-schemes width=0.95}
Lo schema esplicito dell'@eq:pht-explicit con $N = 20$ dopo $20$ passi, con dato iniziale $1$ su $0.3 \le x \le 0.7$ e $0$ altrove (linea sottile). (a) $\lambda = 0.45$. (b) $\lambda = 0.55$. Le due immagini hanno scale verticali diverse.
:::

## Uno schema implicito

Sul passo di tempo non c'è più nessuna condizione se la seconda differenza si prende al nuovo tempo $t_{k+1}$:
$$ -\lambda U_{j-1}^{k+1} + (1 + 2\lambda) U_j^{k+1} - \lambda U_{j+1}^{k+1} = U_j^k , \qquad 0 < j < N , $$ {#eq:pht-implicit}
con $U_0^{k+1} = U_N^{k+1} = 0$. Questo è lo *schema implicito*. Ora ogni passo richiede la risoluzione di $N - 1$ equazioni lineari.

::: proposition prop:pht-implicit (Lo schema implicito) {lean="none: needs the invertibility of the tridiagonal matrix of the implicit scheme and the error bound of the scheme, a long computation not done here"}
Per ogni $\lambda > 0$ le equazioni dell'@eq:pht-implicit hanno una e una sola soluzione, e valgono per lo schema implicito le parti 1 e 2 della @prop:pht-explicit, con la stessa maggiorante dell'@eq:pht-scheme-error.
:::

::: proof
Siano $W_0, \dots, W_N$ numeri con $W_0 = W_N = 0$ e
$$ -\lambda W_{j-1} + (1 + 2\lambda) W_j - \lambda W_{j+1} = r_j \qquad (0 < j < N) . $$
Sia $W_i$ il più grande dei numeri $W_j$. Se $0 < i < N$, allora $(1 + 2\lambda) W_i = r_i + \lambda W_{i-1} + \lambda W_{i+1} \le r_i + 2\lambda W_i$, quindi $W_i \le r_i$. Quindi
$$ \max_j W_j \le \max(0, \max_j r_j) , \qquad \max_j |W_j| \le \max_j |r_j| , $$ {#eq:pht-implicit-maximum}
dove la seconda maggiorazione viene dalla prima applicata a $W$ e a $-W$. Se tutti gli $r_j = 0$, allora $W = 0$. Quindi il sistema lineare quadrato con secondo membro $0$ ha come unica soluzione $0$, e perciò ha una e una sola soluzione per ogni secondo membro. La prima maggiorazione con $W = U^{k+1}$, $r = U^k$, e la stessa con $-W$, dà la parte 1 per induzione su $k$.

Per l'errore poni $u_j^k = u(jh, t_k)$. Per la formula di Taylor esistono numeri $|\varrho_j| \le M \big( \frac\tau2 + \frac{h^2}{12} \big)$ con
$$ \frac{u_j^{k+1} - u_j^k}{\tau} = \frac{u_{j-1}^{k+1} - 2u_j^{k+1} + u_{j+1}^{k+1}}{h^2} + \varrho_j . $$
Infatti il primo membro differisce da $u_t(jh, t_{k+1})$ per al più $\frac\tau2 M$. Il rapporto al secondo membro differisce da $u_{xx}(jh, t_{k+1})$ per al più $\frac{h^2}{12} M$ (la @prop:hder-five-point ha la stessa stima). L'errore $E_j^k = U_j^k - u_j^k$ soddisfa allora l'@eq:pht-implicit con $E_j^k - \tau\varrho_j$ al secondo membro, e per l'@eq:pht-implicit-maximum
$$ \max_j |E_j^{k+1}| \le \max_j |E_j^k| + \tau M \Big( \frac\tau2 + \frac{h^2}{12} \Big) . $$
Poiché $E^0 = 0$, l'induzione dà $\max_j |E_j^k| \le k\tau M\big( \frac\tau2 + \frac{h^2}{12} \big)$, e $k\tau = t_k$.
:::

Ogni equazione ha al più tre incognite. Vai da sinistra a destra e scrivi $U_j^{k+1}$ come $d_j + c_j U_{j+1}^{k+1}$. Poi torna indietro da destra, dove $U_N^{k+1} = 0$. Il costo di un passo è proporzionale a $N$, come per lo schema esplicito.

::: algorithm alg:pht-schemes (Due schemi per l'equazione del calore)
In ingresso: i valori iniziali $U_0, \dots, U_N$, $\lambda = \frac{\tau}{h^2}$ e il numero di passi. In uscita: i valori dopo questi passi. I valori agli estremi non cambiano. A ogni passo esegui uno dei due punti seguenti.

1. Esplicito: sostituisci tutti i $U_j$ con $0 < j < N$ contemporaneamente con $\lambda U_{j-1} + (1 - 2\lambda) U_j + \lambda U_{j+1}$.
2. Implicito: poni $c_0 = 0$ e $d_0 = U_0$. Per $j = 1, \dots, N - 1$ poni $p = 1 + 2\lambda - \lambda c_{j-1}$, $c_j = \frac{\lambda}{p}$ e $d_j = \frac{U_j + \lambda d_{j-1}}{p}$. Poi per $j = N - 1, \dots, 1$ sostituisci $U_j$ con $d_j + c_j U_{j+1}$.
:::

```go file=examples/N9/heat/heat.go region=explicit
// Explicit does the given number of steps of the explicit scheme with
// lambda = tau/h^2, and keeps the two end values.
func Explicit(u []float64, lambda float64, steps int) []float64 {
    u = append([]float64(nil), u...)
    next := append([]float64(nil), u...)
    for ; steps > 0; steps-- {
        for j := 1; j < len(u)-1; j++ {
            next[j] = lambda*u[j-1] + (1-2*lambda)*u[j] + lambda*u[j+1]
        }
        u, next = next, u
    }
    return u
}
```

```go file=examples/N9/heat/heat.go region=implicit
// Implicit does the same with the implicit scheme. Each step solves the
// linear system by elimination from the left and substitution from the right.
func Implicit(u []float64, lambda float64, steps int) []float64 {
    u = append([]float64(nil), u...)
    n := len(u) - 1
    c := make([]float64, n)
    for ; steps > 0; steps-- {
        for j := 1; j < n; j++ {
            d := 1 + 2*lambda - lambda*c[j-1]
            c[j] = lambda / d
            u[j] = (u[j] + lambda*u[j-1]) / d
        }
        for j := n - 1; j > 0; j-- {
            u[j] += c[j] * u[j+1]
        }
    }
    return u
}
```

## Ordini

Verifica entrambi gli schemi con $g(x) = \sin \pi x$ e la soluzione $u = e^{-\pi^2 t} \sin \pi x$ per $t = 0.2$. Qui $M = \pi^4$. I numeri sono gli errori massimi sui punti della griglia.

| $N$ | esplicito, $\tau = 0.4 h^2$ | implicito, $\tau = 0.4 h^2$ | implicito, $\tau = h$ |
|---|---|---|---|
| $10$ | $3.18 \cdot 10^{-3}$ | $7.64 \cdot 10^{-3}$ | $1.17 \cdot 10^{-1}$ |
| $20$ | $7.91 \cdot 10^{-4}$ | $1.92 \cdot 10^{-3}$ | $6.26 \cdot 10^{-2}$ |
| $40$ | $1.97 \cdot 10^{-4}$ | $4.79 \cdot 10^{-4}$ | $3.25 \cdot 10^{-2}$ |
| $80$ | $4.93 \cdot 10^{-5}$ | $1.20 \cdot 10^{-4}$ | $1.66 \cdot 10^{-2}$ |

Con $\tau = 0.4 h^2$ gli errori si dividono per $4$ quando $h$ si dimezza: l'ordine è $2$ in $h$. Con $\tau = h$ lo schema implicito richiede solo $16$ passi per $N = 80$, invece di $3200$. Resta stabile, ma l'errore è dell'ordine di $\tau$ e si divide solo per un numero vicino a $2$.

::: example ex:pht-sixth (Un passo fortunato)
Per lo schema esplicito le due parti dell'errore hanno segni opposti. Per la formula di Taylor l'errore di un passo, diviso per $\tau$, è $\frac\tau2 u_{tt} - \frac{h^2}{12} u_{xxxx}$ più termini di ordine inferiore, e $u_{tt} = u_{xxxx}$. I due termini si cancellano se $\tau = \frac{h^2}{6}$. Con $\lambda = \frac16$ il programma trova l'errore $4.99 \cdot 10^{-6}$ per $N = 10$ e $3.10 \cdot 10^{-7}$ per $N = 20$. Il fattore è ora $16$, quindi l'ordine è $4$ in $h$.
:::

::: check chk:pht-schemes
1. Per quali passi $\tau$ lo schema esplicito con $h = 0.01$ soddisfa l'ipotesi della @prop:pht-explicit? Quanti passi servono per arrivare a $t = 1$?
2. Esegui a mano un passo esplicito con $N = 4$, $\lambda = \frac12$ e dato iniziale $0, 0, 1, 0, 0$. Poi eseguine uno con $\lambda = 1$.
3. Nella dimostrazione della @prop:pht-implicit, dove si usa che gli estremi valgono $0$?
:::
