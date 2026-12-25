---
title: L'equazione di Legendre
source: content/N4-ordinary-differential-equations/06-series-solutions/02-frob-legendre.md
source_hash: "282cc133"
translator: agent
reviewed_by: ""
---

L'equazione
$$ (1 - t^2) y'' - 2t y' + \lambda y = 0 $$ {#eq:frob-legendre}
con un parametro reale $\lambda$ è l'**equazione di Legendre**. Nasce dall'equazione di Laplace in coordinate sferiche, dove $t = \cos \theta$ è il coseno dell'angolo con l'asse, e N9 la ricava da lì. In questa sezione la risolviamo con una serie nel punto ordinario $0$ (@def:frob-ordinary-point).

## La relazione di ricorrenza

Con $y = \sum_k a_k t^k$ i quattro termini dell'@eq:frob-legendre contribuiscono a $t^k$ con i coefficienti $(k + 2)(k + 1) a_{k+2}$, $-k(k - 1) a_k$, $-2k a_k$ e $\lambda a_k$. Quindi
$$ a_{k+2} = \frac{k(k + 1) - \lambda}{(k + 2)(k + 1)} \, a_k . $$ {#eq:frob-legendre-recurrence}
La relazione di ricorrenza lega $a_k$ solo ad $a_{k+2}$. La scelta $a_0 = 1$, $a_1 = 0$ dà una soluzione pari e $a_0 = 0$, $a_1 = 1$ una soluzione dispari. I coefficienti $p = -2t/(1 - t^2)$ e $q = \lambda/(1 - t^2)$ hanno serie di raggio $1$, quindi per il @thm:frob-analytic entrambe le serie convergono per $|t| < 1$.

Scriviamo $\lambda = n(n + 1)$. Ogni reale $\lambda \ge -\frac14$ ha questa forma con un reale $n \ge -\frac12$, e allora il numeratore dell'@eq:frob-legendre-recurrence si scompone come
$$ k(k + 1) - n(n + 1) = (k - n)(k + n + 1) . $$
Se $n$ è un intero non negativo, allora $a_{n+2} = 0$, e tutti i coefficienti successivi della stessa parità si annullano. Una delle due serie è un polinomio di grado $n$. Se $\lambda$ non ha questa forma, nessun coefficiente si annulla, il rapporto $a_{k+2}/a_k$ tende a $1$, ed entrambe le serie hanno esattamente raggio $1$.

::: example ex:frob-legendre-zero (Il caso $n = 0$)
Per $\lambda = 0$ la serie pari è la costante $1$. La serie dispari ha $a_{k+2} = \frac{k}{k + 2} a_k$, quindi $a_{2m+1} = \frac{1}{2m + 1}$ e
$$ y(t) = t + \frac{t^3}{3} + \frac{t^5}{5} + \cdots = \frac12 \ln \frac{1 + t}{1 - t} . $$
Questa seconda soluzione tende a infinito a entrambi gli estremi di $(-1, 1)$. È $Q_0$, la funzione compagna di $Q_1$ dell'@ex:lvar-legendre-q.
:::

In generale, se la serie non si interrompe, i suoi coefficienti si comportano per $k$ grande come una costante per $1/k$, e la soluzione ha una singolarità logaritmica in $1$ oppure in $-1$. Non dimostriamo questo qui. Nelle applicazioni $t = \cos \theta$ percorre tutto $[-1, 1]$, e solo le soluzioni polinomiali restano lì limitate. Il Capitolo 8 riprende questo argomento come problema agli autovalori: i valori $\lambda = n(n + 1)$ sono gli autovalori.

## I polinomi di Legendre

La soluzione polinomiale non ha uno zero in $t = 1$. Per vederlo, deriviamo l'@eq:frob-legendre $m$ volte con la regola di Leibniz. Si ottiene
$$ (1 - t^2) y^{(m+2)} - 2(m + 1) t \, y^{(m+1)} + (n - m)(n + m + 1) \, y^{(m)} = 0 , $$
e in $t = 1$ il primo termine si annulla. Quindi $y^{(m+1)}(1)$ è un multiplo di $y^{(m)}(1)$ per ogni $m$. Se $y(1) = 0$, allora tutte le derivate si annullano in $1$, e un polinomio con questa proprietà è $0$. Possiamo quindi fissare il fattore con il valore in $1$.

::: definition def:frob-legendre-poly (Polinomi di Legendre)
Per $n = 0, 1, 2, \dots$ i **polinomi di Legendre** $P_n$ sono le soluzioni polinomiali dell'@eq:frob-legendre con $\lambda = n(n + 1)$ e $P_n(1) = 1$.
:::

::: lean def:frob-legendre-poly
:::

I primi sei sono
$$ \begin{aligned} P_0 &= 1 , & P_1 &= t , & P_2 &= \tfrac12 (3t^2 - 1) , \\ P_3 &= \tfrac12 (5t^3 - 3t) , & P_4 &= \tfrac18 (35 t^4 - 30 t^2 + 3) , & P_5 &= \tfrac18 (63 t^5 - 70 t^3 + 15 t) . \end{aligned} $$
$P_n$ ha la parità di $n$ e grado $n$, e $|P_n| \le 1$ su $[-1, 1]$. La @fig:frob-legendre li mostra.

::: figure fig:frob-legendre {fig=n4-frob-legendre width=0.9}
I polinomi di Legendre da $P_0$ a $P_5$ su $[-1, 1]$. Tutti hanno valore $1$ in $t = 1$ e valore $(-1)^n$ in $t = -1$. $P_n$ ha $n$ zeri semplici in $(-1, 1)$ e gli zeri di $P_n$ e $P_{n+1}$ si alternano.
:::

I coefficienti sono numeri razionali, e un programma può calcolarli esattamente. La funzione `Legendre` del pacchetto `series` applica l'@eq:frob-legendre-recurrence in aritmetica razionale, partendo da $a_0 = 1$ oppure $a_1 = 1$, e poi divide per la somma dei coefficienti, che è il valore in $1$:

```go file=examples/N4/series/series.go region=legendre
a[n%2].SetInt64(1)
for k := n % 2; k+2 <= n; k += 2 {
    r := big.NewRat(int64((k-n)*(k+n+1)), int64((k+2)*(k+1)))
    a[k+2].Mul(a[k], r)
}
sum := new(big.Rat)
for _, c := range a {
    sum.Add(sum, c)
}
for _, c := range a {
    c.Quo(c, sum)
}
```

Il suo test verifica $P_5$ qui sopra e $P_4(0) = \frac38$.

## La formula di Rodrigues

::: proposition prop:frob-rodrigues (Formula di Rodrigues)
Per $n \ge 0$,
$$ P_n(t) = \frac{1}{2^n \, n!} \, \frac{d^n}{dt^n} (t^2 - 1)^n . $$ {#eq:frob-rodrigues}
:::

::: proof
Sia $u = (t^2 - 1)^n$. Allora $u' = 2n t (t^2 - 1)^{n-1}$, quindi
$$ (t^2 - 1) \, u' = 2n t \, u . $$
Deriviamo entrambi i membri $n + 1$ volte con la regola di Leibniz. Sopravvivono solo i primi tre termini a sinistra e i primi due a destra, poiché $(t^2 - 1)''' = 0$ e $t'' = 0$:
$$ (t^2 - 1) u^{(n+2)} + 2(n + 1) t \, u^{(n+1)} + n(n + 1) u^{(n)} = 2n t \, u^{(n+1)} + 2n(n + 1) u^{(n)} . $$
Con $v = u^{(n)}$ questa diventa $(t^2 - 1) v'' + 2t v' - n(n + 1) v = 0$, che è l'@eq:frob-legendre con $\lambda = n(n + 1)$ moltiplicata per $-1$. Quindi $v$ è una soluzione polinomiale di grado $n$. Lo spazio delle soluzioni polinomiali ha dimensione $1$, poiché una delle due serie dell'@eq:frob-legendre-recurrence non si interrompe, dunque $v$ è un multiplo di $P_n$. Per trovare il fattore, scriviamo $u = (t - 1)^n (t + 1)^n$. Nella derivata $n$-esima per la regola di Leibniz, ogni termine tranne uno conserva un fattore $t - 1$. Il termine rimanente è $n! \, (t + 1)^n$, quindi $v(1) = 2^n n!$.
:::

## Ortogonalità

Il termine $(1 - t^2) y'' - 2t y'$ è la derivata $\big( (1 - t^2) y' \big)'$, quindi l'equazione di Legendre si può scrivere
$$ \big( (1 - t^2) P_n' \big)' + n(n + 1) P_n = 0 . $$ {#eq:frob-legendre-selfadjoint}

::: theorem thm:frob-legendre-orthogonal (Ortogonalità dei polinomi di Legendre)
Per $m \ne n$,
$$ \int_{-1}^{1} P_m(t) P_n(t) \, dt = 0 . $$
:::

::: proof
Moltiplichiamo l'@eq:frob-legendre-selfadjoint per $P_m$, moltiplichiamo la stessa equazione per $P_m$ per $P_n$, e sottraiamo:
$$ \big( (1 - t^2) P_n' \big)' P_m - \big( (1 - t^2) P_m' \big)' P_n = \big( m(m + 1) - n(n + 1) \big) P_m P_n . $$
Il membro di sinistra è la derivata di $(1 - t^2)(P_n' P_m - P_m' P_n)$, per la regola del prodotto. Integriamo su $[-1, 1]$. Il fattore $1 - t^2$ si annulla a entrambi gli estremi, quindi il membro di sinistra dà $0$. Poiché $m(m + 1) \ne n(n + 1)$ per $m \ne n \ge 0$, l'integrale di $P_m P_n$ è $0$.
:::

::: lean thm:frob-legendre-orthogonal
:::

Con la formula di Rodrigues e l'integrazione per parti si trovano le norme,
$$ \int_{-1}^{1} P_n(t)^2 \, dt = \frac{2}{2n + 1} , $$ {#eq:frob-legendre-norm}
nell'@exr:frob-legendre-norm. Nel linguaggio di A2 i $P_n$ formano una base ortogonale dei polinomi rispetto al prodotto interno $\langle f, g \rangle = \int_{-1}^1 f g \, dt$. Un polinomio $f$ di grado $N$ è $\sum_{n \le N} c_n P_n$ con $c_n = \frac{2n + 1}{2} \int_{-1}^1 f P_n \, dt$.

::: check chk:frob-legendre
1. Usa l'@eq:frob-legendre-recurrence per trovare $P_3$ partendo da $a_1 = 1$, e normalizzalo.
2. Verifica direttamente che $\int_{-1}^1 P_1 P_3 \, dt = 0$.
3. Scrivi $t^2$ come combinazione di $P_0$ e $P_2$.
:::
