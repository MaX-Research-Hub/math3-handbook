---
title: L'equazione di Fredholm
source: content/N7-functional-analysis/09-compact-fredholm/01-fred-examples.md
source_hash: "35628ce2"
translator: agent
reviewed_by: ""
---

Questa sezione risolve l'equazione iniziale per ogni $\lambda$, e poi ogni equazione il cui nucleo è una somma finita di prodotti. Le risposte mostrano già lo schema dell'intero capitolo. La Sezione 8.3 di N3 ha risolto l'equazione solo per $|\lambda|$ piccolo, e ha promesso la teoria di Fredholm per gli altri valori. La Sezione 9.5 mantiene la promessa per ogni nucleo continuo.

## Il nucleo xy

Sia $A$ l'operatore con nucleo $x y$, su $C[0, 1]$ o su $L^2[0, 1]$:
$$ (A f)(x) = x \int_0^1 y \, f(y) \, dy . $$
La sua immagine è la retta dei multipli di $x$. Risolviamo $f - \lambda A f = g$ per un dato $g$. Poniamo $c = \int_0^1 y f(y) \, dy$. Allora ogni soluzione ha la forma $f = g + \lambda c x$. Moltiplica per $y$ e integra. Poiché $\int_0^1 y^2 \, dy = \frac13$,
$$ c = \int_0^1 y \, g(y) \, dy + \frac{\lambda c}{3} , \qquad \text{quindi} \qquad \Big( 1 - \frac{\lambda}{3} \Big) c = \int_0^1 y \, g(y) \, dy . $$
Viceversa, ogni $c$ che risolve questa equazione scalare dà la soluzione $f = g + \lambda c x$. Si presentano due casi.

1. Se $\lambda \ne 3$, allora $c$ è unico e l'equazione ha una e una sola soluzione per ogni $g$. Per $g = 1$ si ha $\int_0^1 y \, dy = \frac12$, quindi $c = \frac{3}{2 (3 - \lambda)}$, la soluzione dell'@ex:cmap-fredholm.
2. Se $\lambda = 3$, l'equazione scalare diventa $0 = \int_0^1 y \, g(y) \, dy$. Se non è vera, non c'è soluzione. Per $g = 1$ non è vera, poiché $\int_0^1 y \, dy = \frac12$. Se è vera, allora ogni $c$ va bene e le soluzioni $g + 3 c x$ formano una retta. L'equazione omogenea $f = 3 A f$ ha le soluzioni non nulle $c x$.

Nel caso 2 la condizione è che $g$ sia ortogonale in $L^2[0, 1]$ a $x$, soluzione dell'equazione omogenea. Il nucleo $x y$ è simmetrico. Per un nucleo $k(x, y)$ non simmetrico, la Sezione 9.5 mostra che la condizione usa il nucleo trasposto $k(y, x)$.

## Nuclei di rango finito

Lo stesso metodo vale per ogni nucleo
$$ k(x, y) = \sum_{i=1}^m a_i(x) \, b_i(y) $$
con funzioni continue $a_i$ e $b_i$ su $[0, 1]$. Un nucleo di questo tipo si dice degenere. Sia $T$ il suo operatore integrale. Per una soluzione $f$ di $f - \lambda T f = g$, poniamo $c_i = \int_0^1 b_i(y) f(y) \, dy$. Allora $f = g + \lambda \sum_j c_j a_j$. Moltiplica per $b_i$ e integra. Ottieni il sistema lineare
$$ c_i - \lambda \sum_{j=1}^m \Big( \int_0^1 b_i a_j \Big) c_j = \int_0^1 b_i \, g \qquad (i = 1, \dots, m) . $$
Con la matrice $B_{ij} = \int_0^1 b_i a_j$ il sistema è $(I - \lambda B) c = r$, dove $r_i = \int_0^1 b_i g$. Se $\det(I - \lambda B) \ne 0$, esiste una e una sola soluzione per ogni $g$. Gli zeri di $\det(I - \lambda B)$ sono al più $m$ valori di $\lambda$. Per il nucleo $x y$, $m = 1$ e $\det(I - \lambda B) = 1 - \frac{\lambda}{3}$.

::: algorithm alg:fred-degenerate (Equazioni con nucleo degenere)
1. in ingresso $\lambda$, le funzioni $a_1, \dots, a_m$, $b_1, \dots, b_m$ e $g$ su $[0, 1]$, e una formula di quadratura con nodi $t_q$ e pesi $w_q$
2. per $i, j = 1, \dots, m$, poni $B_{ij} = \sum_q w_q \, b_i(t_q) \, a_j(t_q)$ e $r_i = \sum_q w_q \, b_i(t_q) \, g(t_q)$
3. risolvi $(I - \lambda B) c = r$; se la matrice è singolare, segnala l'errore
4. restituisci $f = g + \lambda \sum_j c_j a_j$
:::

```go file=examples/N7/fredholm/fredholm.go region=degenerate
m := len(a)
r := Gauss(q)
mat := make([][]float64, m)
rhs := make([]float64, m)
for i := range m {
    mat[i] = make([]float64, m)
    for j := range m {
        s := 0.0
        for t, x := range r.X {
            s += r.W[t] * b[i](x) * a[j](x)
        }
        mat[i][j] = -lambda * s
    }
    mat[i][i] += 1
    for t, x := range r.X {
        rhs[i] += r.W[t] * b[i](x) * g(x)
    }
}
c, err := solve(mat, rhs)
if err != nil {
    return nil, err
}
f := func(x float64) float64 {
    s := g(x)
    for i := range m {
        s += lambda * c[i] * a[i](x)
    }
    return s
}
```

Il codice Go usa la formula di Gauss con $q$ nodi, che è esatta per polinomi di grado fino a $2q - 1$. Per $a_1(x) = b_1(x) = x$, $g = 1$ e $\lambda = 2$ dà $B_{11} = \frac13$, $r_1 = \frac12$ e $c_1 = \frac32$, quindi $f(x) = 1 + 3 x$. Per $\lambda = 3$ segnala una matrice singolare.

## Lo schema del capitolo

L'operatore di un nucleo degenere ha immagine di dimensione finita, e l'algebra lineare risolve tutto. I nuclei di $K$ e $V$ non sono degeneri. La Sezione 9.2 mostra che i loro operatori sono limiti di operatori con immagine di dimensione finita. Questi limiti sono compatti, e le Sezioni da 9.3 a 9.6 dimostrano che i due casi visti qui sono gli unici per ogni operatore compatto. Le Sezioni 9.7 e 9.8 vanno oltre le equazioni lineari con operatori compatti.

::: check chk:fred-examples
1. Risolvi $f - \lambda A f = x$ per $\lambda \ne 3$.
2. Per $\lambda = 3$, l'equazione $f - 3 A f = x^2 - \frac12$ ha soluzione? Se sì, trova tutte le soluzioni.
3. Trova la matrice $B$ per il nucleo $k(x, y) = 1 + x y$ con $a_1 = b_1 = 1$ e $a_2(x) = b_2(x) = x$.
:::
