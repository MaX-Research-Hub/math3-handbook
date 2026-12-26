---
title: Inversi e serie di Neumann
source: content/N7-functional-analysis/03-bounded-operators/03-bop-inverse.md
source_hash: "6e26033a"
translator: agent
reviewed_by: ""
---

Un operatore $T \in B(X, Y)$ è un **operatore invertibile** se esiste $R \in B(Y, X)$ tale che $R T = I$ su $X$ e $T R = I$ su $Y$. Allora $R$ è unico e scriviamo $R = T^{-1}$. L'equazione $T x = y$ ha allora una e una sola soluzione $x = T^{-1} y$ per ogni $y$, e $\lVert x \rVert \le \lVert T^{-1} \rVert \, \lVert y \rVert$. Quindi una piccola variazione di $y$ produce una piccola variazione di $x$.

Per una matrice quadrata, un'applicazione lineare iniettiva è anche suriettiva. Per gli operatori non vale nessuno dei due versi.

- Lo shift a destra $S$ è iniettivo, ma $e_1$ non appartiene alla sua immagine. Lo shift a sinistra $S^*$ è suriettivo, ma $S^* e_1 = 0$.
- L'operatore $M$ è iniettivo, poiché $x f(x) = 0$ quasi ovunque implica $f = 0$ quasi ovunque. Ma $1$ non appartiene alla sua immagine, poiché $1/x$ non appartiene a $L^2[0, 1]$.
- $M_g$ è invertibile esattamente quando $|g| \ge c$ quasi ovunque per qualche $c > 0$, e allora $M_g^{-1} = M_{1/g}$ (@exr:bop-mult-range).

Una biiezione lineare tra spazi di Banach ha sempre un inverso limitato. È il teorema dell'inverso limitato del Capitolo 5. Qui costruiamo gli inversi a mano.

## La serie di Neumann

N3 ha dimostrato che $I - T$ è invertibile su uno spazio di Banach $X$ quando $\sum_k \lVert T^k \rVert < \infty$, con inverso $\sum_k T^k$. Se $\lVert T \rVert < 1$, allora $\lVert (I - T)^{-1} \rVert \le 1/(1 - \lVert T \rVert)$ (@prop:cmap-neumann). Di conseguenza, un operatore vicino a un operatore invertibile è invertibile (@cor:cmap-invertible-open). Gli operatori invertibili formano quindi un insieme aperto in $B(X)$.

Per $V$, la condizione $\lVert T \rVert < 1$ dà l'inverso di $I - \lambda V$ solo per $|\lambda| < \pi/2$. Con le potenze di $V$ si ottiene molto di più. N3 ha mostrato che $\lVert V^n \rVert \le 1/n!$ su $C[0, 1]$ (@exr:nsp-volterra, @thm:cmap-volterra). Lo stesso vale su $L^2[0, 1]$.

::: proposition prop:bop-volterra-powers (Le potenze di $V$)
Per $n \ge 1$, $V^n$ è l'operatore integrale con nucleo
$$ k_n(x, y) = \frac{(x - y)^{n-1}}{(n - 1)!} \ \text{ per } y < x , \qquad k_n(x, y) = 0 \ \text{ per } y \ge x . $$
La sua norma soddisfa $\lVert V^n \rVert \le 1/\big( (n - 1)! \sqrt{2n (2n - 1)} \big) \le 1/n!$.
:::

::: proof
Il caso $n = 1$ è la definizione di $V$. Supponiamo che la formula valga per $n$. Allora
$$ V^{n+1} f(x) = \int_0^x \int_0^t \frac{(t - y)^{n-1}}{(n - 1)!} f(y) \, dy \, dt = \int_0^x f(y) \int_y^x \frac{(t - y)^{n-1}}{(n - 1)!} \, dt \, dy = \int_0^x \frac{(x - y)^n}{n!} f(y) \, dy . $$
Il teorema di Fubini consente lo scambio dell'ordine di integrazione, poiché il nucleo è limitato e $f$ è integrabile su $[0, 1]$. Per la norma, la @prop:bop-kernel-bound dà
$$ \lVert V^n \rVert^2 \le \int_0^1 \!\! \int_0^x \frac{(x - y)^{2n-2}}{\big( (n - 1)! \big)^2} \, dy \, dx = \int_0^1 \frac{x^{2n-1}}{(2n - 1) \big( (n - 1)! \big)^2} \, dx = \frac{1}{2n (2n - 1) \big( (n - 1)! \big)^2} . $$
Poiché $n^2 \le 2n (2n - 1)$ per $n \ge 1$, ciò è al più $1/n!^2$.
:::

::: lean prop:bop-volterra-powers
:::

Quindi $\lVert V^n \rVert^{1/n} \le (1/n!)^{1/n} \to 0$, benché $\lVert V \rVert = 2/\pi$. Il Capitolo 8 chiama il limite di $\lVert T^n \rVert^{1/n}$ il raggio spettrale di $T$, e mostra che lo spettro di $V$ è $\{0\}$. La @fig:bop-volterra-powers mostra le funzioni $V^n 1 = x^n/n!$.

::: figure fig:bop-volterra-powers {fig=n7-bop-volterra-powers width=0.7}
Le funzioni $V^n 1 = x^n/n!$ su $[0, 1]$ per $n = 0, 1, \dots, 5$. In $x = 1$ i loro valori sono $1/n!$, e decrescono più rapidamente di qualsiasi successione geometrica.
:::

::: theorem thm:bop-volterra-inverse (L'inverso di $I - \lambda V$)
Per ogni $\lambda$ reale l'operatore $I - \lambda V$ è invertibile in $B(L^2[0, 1])$, con $\lVert (I - \lambda V)^{-1} \rVert \le e^{|\lambda|}$. Il suo inverso è $I + R_\lambda$, dove $R_\lambda$ è l'operatore integrale con nucleo
$$ r_\lambda(x, y) = \lambda \, e^{\lambda (x - y)} \ \text{ per } y < x , \qquad r_\lambda(x, y) = 0 \ \text{ per } y \ge x . $$
:::

::: proof
Per la @prop:bop-volterra-powers, $\sum_n \lVert \lambda^n V^n \rVert \le \sum_n |\lambda|^n/n! = e^{|\lambda|}$. Quindi per la @prop:cmap-neumann $I - \lambda V$ è invertibile, con inverso $\sum_{n \ge 0} \lambda^n V^n$ di norma al più $e^{|\lambda|}$. La somma parziale $\sum_{n = 1}^N \lambda^n V^n$ è l'operatore integrale con nucleo
$$ \rho_N(x, y) = \sum_{n = 1}^N \lambda^n \frac{(x - y)^{n-1}}{(n - 1)!} \qquad (y < x) , $$
e $\rho_N = 0$ per $y \ge x$. Questi nuclei convergono a $r_\lambda$ uniformemente sul quadrato, quindi anche in $L^2([0, 1]^2)$. Per la @prop:bop-kernel-bound applicata a $\rho_N - r_\lambda$, le somme parziali convergono in $B(L^2[0, 1])$ a $R_\lambda$. Quindi $\sum_{n \ge 1} \lambda^n V^n = R_\lambda$.
:::

::: lean thm:bop-volterra-inverse
:::

Il teorema risolve l'equazione di Volterra $f - \lambda V f = g$ per ogni $g \in L^2[0, 1]$:
$$ f(x) = g(x) + \lambda \int_0^x e^{\lambda (x - y)} g(y) \, dy . $$
Per $g$ continua c'è un secondo modo di vederlo. La funzione $F = V f$ soddisfa $F(0) = 0$ e $F' = f = g + \lambda F$, un'equazione differenziale lineare del primo ordine. La sua soluzione è $F(x) = \int_0^x e^{\lambda (x - y)} g(y) \, dy$, e $f = g + \lambda F$.

::: example ex:bop-volterra-solve (Due equazioni di Volterra)
Sia $\lambda = 1$. Per $g = 1$, $f(x) = 1 + \int_0^x e^{x - y} \, dy = e^x$. Infatti $e^x - \int_0^x e^y \, dy = 1$. Per $g = x$, $f(x) = x + \int_0^x e^{x - y} y \, dy = x + (e^x - 1 - x) = e^x - 1$. Le somme parziali della serie di Neumann per $g = 1$ sono $\sum_{k \le N} V^k 1 = \sum_{k \le N} x^k/k!$, i polinomi di Taylor di $e^x$. La @fig:bop-neumann li mostra.
:::

::: figure fig:bop-neumann {fig=n7-bop-neumann width=0.7}
Le somme parziali $\sum_{k \le N} V^k 1 = 1 + x + \dots + x^N/N!$ per $N = 0, 1, 2, 3$, e il loro limite $(I - V)^{-1} 1 = e^x$ su $[0, 1]$. Lo scarto in $x = 1$ è minore di $2/(N + 1)!$.
:::

## Calcolo dell'inverso

Su un calcolatore sostituiamo $V$ con la matrice $A$ dell'@alg:bop-discretize e sommiamo la serie di Neumann per $A$.

::: algorithm alg:bop-neumann (La serie di Neumann per $(I - A)^{-1} g$)
1. data una matrice quadrata $A$, un vettore $g$ e una tolleranza $\tau$
2. sia $f = g$ e $t = g$
3. ripeti: sia $t = A t$ e $f = f + t$
4. se $\max_i |t_i| < \tau$, restituisci $f$
:::

```go file=examples/N7/opnorm/opnorm.go region=neumann
f := append([]float64(nil), g...)
term := append([]float64(nil), g...)
for m := 1; m <= maxTerms; m++ {
    term = MatVec(a, term)
    big := 0.0
    for i, t := range term {
        f[i] += t
        big = math.Max(big, math.Abs(t))
    }
    if big < tol {
        return f, m
    }
}
return f, maxTerms
```

Per la matrice di $V$ con $\frac{h}{2}$ sulla diagonale e $g = 1$, i termini $A^m g$ sono vicini a $x^m/m!$, quindi servono $18$ termini per raggiungere $\tau = 10^{-15}$ con $n = 100$ e $n = 1000$, e $19$ termini per $n = 10$. Lo scarto massimo tra $f$ e $e^{x_i}$ è $5.3 \cdot 10^{-3}$ per $n = 10$, $5.6 \cdot 10^{-5}$ per $n = 100$ e $5.7 \cdot 10^{-7}$ per $n = 1000$. Diventa $100$ volte più piccolo quando $n$ diventa $10$ volte più grande, quindi l'errore è dell'ordine di $h^2$.

::: check chk:bop-inverse
1. Risolvi $f - V f = e^x$.
2. $M + 2 I$ è invertibile? Se sì, trova il suo inverso e la sua norma.
3. Perché la @prop:cmap-neumann con $\lVert \lambda V \rVert < 1$ dà l'inverso di $I - \lambda V$ solo per $|\lambda| < \pi/2$?
:::
