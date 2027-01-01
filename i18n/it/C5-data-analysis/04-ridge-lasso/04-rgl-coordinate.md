---
title: Discesa per coordinate
source: content/C5-data-analysis/04-ridge-lasso/04-rgl-coordinate.md
source_hash: "86027d1b"
translator: agent
reviewed_by: ""
---

Il Capitolo 4 ha risolto il lasso con il metodo del gradiente prossimale (@alg:prox-ista) e ha minimizzato le forme quadratiche una coordinata alla volta (@alg:gdes-coordinate). Per il lasso, il minimo lungo una coordinata ha una forma chiusa, la soglia morbida. Ciclare sulle coordinate è il metodo standard per adattare il lasso [@friedman2010].

## Una coordinata

::: proposition prop:rgl-coordinate-update (L'aggiornamento per coordinate)
Fissa tutti i coefficienti tranne $b_j$ e poni $r_j = y - \sum_{k \ne j} x_k b_k$ il residuo senza il termine di $b_j$. Come funzione di $b_j$, la funzione obiettivo @eq:rgl-lasso ha l'unico punto di minimo
$$ b_j = \frac{S_\lambda\big( x_j^{\mathsf T} r_j / n \big)}{\lVert x_j \rVert^2 / n} . $$ {#eq:rgl-cd-update}
Per colonne standardizzate il denominatore è 1.
:::

::: proof
Sia $a = \lVert x_j \rVert^2 / n > 0$ e $c = x_j^{\mathsf T} r_j / n$. Poiché $y - Xb = r_j - x_j b_j$, la funzione obiettivo come funzione di $s = b_j$ è
$$ \frac{1}{2n} \lVert r_j - x_j s \rVert^2 + \lambda \lvert s \rvert + C = a \Big( \frac12 \big( s - \tfrac{c}{a} \big)^2 + \frac{\lambda}{a} \lvert s \rvert \Big) + C' , $$
dove $C$ e $C'$ non dipendono da $s$. Per la @prop:prox-soft-thresholding la parentesi ha come unico punto di minimo $S_{\lambda/a}(c/a)$. Dall'@eq:prox-soft, $S_{\lambda/a}(c/a) = S_\lambda(c)/a$ per $a > 0$.
:::

::: lean prop:rgl-coordinate-update
:::

L'aggiornamento richiede $x_j^{\mathsf T} r_j$. Tieni aggiornato il residuo completo $r = y - Xb$. Allora $x_j^{\mathsf T} r_j = x_j^{\mathsf T} r + \lVert x_j \rVert^2 b_j$, e una variazione di $b_j$ di $\delta$ modifica $r$ di $-\delta x_j$. Ogni aggiornamento costa $O(n)$ operazioni e una passata su tutte le coordinate costa $O(np)$, come un passo di gradiente.

::: algorithm alg:rgl-lasso-cd (Discesa per coordinate per il lasso)
Input: la matrice $X$, $n \times p$, la risposta $y$, il peso $\lambda > 0$, un punto iniziale $b$ e una tolleranza $\varepsilon$.
1. $r \leftarrow y - Xb$ e $a_j \leftarrow \lVert x_j \rVert^2 / n$ per ogni $j$
2. ripeti finché una passata termina con $m \le \varepsilon$:
3. | $m \leftarrow 0$
4. | per $j = 1, \dots, p$:
5. | | $z \leftarrow x_j^{\mathsf T} r / n + a_j b_j$ e $\delta \leftarrow S_\lambda(z)/a_j - b_j$
6. | | $r \leftarrow r - \delta x_j$, $b_j \leftarrow b_j + \delta$ e $m \leftarrow \max(m, \lvert \delta \rvert)$
7. restituisci $b$
:::

Il metodo `CD` di `examples/C5/shrink/cd.go` esegue l'algoritmo. Il suo passo interno è questo:

```go file=examples/C5/shrink/cd.go region=lasso-cd
old := b[j]
z := dot(x, r)/n + q.Sq[j]*old // x_j^T r_j / n, with r_j the residual without the term of b_j
b[j] = Soft(z, lam) / q.Sq[j]  // the minimum of the objective along the coordinate j
if d := b[j] - old; d != 0 {
    for i := range r {
        r[i] -= x[i] * d // keep r = y - X b
    }
}
```

Ogni aggiornamento può solo diminuire $F$. Il metodo converge perché la parte non liscia $\lambda \lVert b \rVert_1$ è una somma di funzioni di una sola coordinata ciascuna. P. Tseng ha dimostrato che per una funzione convessa della forma parte liscia più una somma di questo tipo, ogni punto limite della discesa ciclica per coordinate è un punto di minimo [@tseng2001]. Se $X$ ha rango $p$, il punto di minimo è unico e le iterazioni convergono a esso. Per una penalità che accoppia le coordinate, come $\lvert b_1 - b_2 \rvert$, la discesa per coordinate può fermarsi in un punto che non è un punto di minimo.

## Velocità sui vini

La @fig:rgl-coordinate confronta i metodi sui vini. Il gap è $F(b_k) - F^*$ dopo $k$ passate, a partire da $b_0 = 0$. Il metodo del gradiente prossimale usa il passo $1/L$, dove $L = 3.09$ è il più grande autovalore di $X^{\mathsf T} X / n$. Il più piccolo autovalore è 0.060.

::: figure fig:rgl-coordinate {fig=c5-rgl-coordinate width=0.85}
Il gap $F(b_k) - F^*$ del lasso sui vini di addestramento dopo $k$ passate da $b_0 = 0$, su scala logaritmica. Discesa per coordinate con $\lambda = 0.03$ (linea continua) e $\lambda = 0.003$ (linea tratteggiata), e il metodo del gradiente prossimale con $\lambda = 0.003$ e passo $1/L$ (linea punteggiata).
:::

Con $\lambda = 0.03$ la discesa per coordinate raggiunge un divario inferiore a $10^{-11}$ dopo 14 passate. Con $\lambda = 0.003$ è più lenta: più coefficienti sono non nulli, tra loro la coppia correlata di acidità fissa e densità, e un passo esatto su una di queste annulla in parte il passo sull'altra. Il divario è $1.2 \cdot 10^{-9}$ dopo 30 passate e scende sotto $10^{-11}$ dopo 37. Il metodo del gradiente prossimale a parità di costo per passo ha ancora un divario superiore a $10^{-4}$ dopo 40 passi.

## Partenze a caldo

Raramente ci si accontenta di un solo peso. Il percorso è una lista di pesi da $\lambda_{\max}$, il peso più piccolo con soluzione 0 (@sec:rgl-path), fino a $\lambda_{\max}/1000$, con 100 pesi equidistanti su scala logaritmica. Ogni calcolo parte dalla soluzione del peso precedente, come nell'@alg:prox-lasso-path. Pesi vicini hanno soluzioni vicine, quindi ogni calcolo richiede poche passate. Il metodo `Path` di `cd.go` fa questo con la tolleranza $10^{-12}$ e per ciascuno dei 100 pesi il risultato soddisfa l'@eq:rgl-kkt entro $10^{-8}$.

::: check chk:rgl-coordinate
1. Con colonne standardizzate, $b = 0$ e $\lambda = 0.1$, qual è il primo aggiornamento di una colonna con $x_j^{\mathsf T} y / n = 0.3$?
2. Perché l'aggiornamento aggiunge $a_j b_j$ a $x_j^{\mathsf T} r / n$?
3. Perché una partenza a caldo è più utile per una griglia fitta di pesi che per una griglia grossolana?
:::
