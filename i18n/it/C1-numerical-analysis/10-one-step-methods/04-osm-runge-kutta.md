---
title: Metodi di Runge-Kutta
source: content/C1-numerical-analysis/10-one-step-methods/04-osm-runge-kutta.md
source_hash: "771bfa38"
translator: agent
reviewed_by: ""
---

Il metodo di Heun raggiunge l'ordine 2 con due valori di $f$ per passo e senza derivate di $f$. Un metodo di Runge-Kutta valuta $f$ in diversi punti interni al passo, gli stadi, e combina le pendenze in modo che il passo coincida con il polinomio di Taylor della soluzione fino a una potenza elevata di $h$.

## Stadi e tableau

::: definition def:osm-runge-kutta (Metodo di Runge-Kutta)
Sia $s \ge 1$, sia $A = (a_{ij})$ una matrice $s \times s$ e siano $b, c \in \mathbb{R}^{s}$. Il **metodo di Runge-Kutta** con $s$ stadi e questi coefficienti esegue il passo
$$ k_i = f\Big( t_n + c_i h, \; y_n + h \sum_{j = 1}^{s} a_{ij} k_j \Big) \quad (i = 1, \dots, s) , \qquad y_{n + 1} = y_n + h \sum_{i = 1}^{s} b_i k_i . $$ {#eq:osm-runge-kutta}
Il metodo è [esplicito]{.idx} se $a_{ij} = 0$ per $j \ge i$, e [implicito]{.idx} altrimenti. Il punto $Y_i = y_n + h \sum_j a_{ij} k_j$ è il [valore allo stadio]{.idx} $i$, e $k_i$ è la pendenza in quel punto.
:::

::: lean def:osm-runge-kutta
:::

In un metodo esplicito $k_1 = f(t_n, y_n)$, e ogni $k_i$ usa solo $k_1, \dots, k_{i - 1}$, quindi le pendenze vengono calcolate una dopo l'altra. Un metodo implicito richiede di risolvere un sistema nelle incognite $k_1, \dots, k_s$; la @sec:osm-implicit tratta i casi più semplici. Supponiamo sempre $c_i = \sum_j a_{ij}$: l'istante $t_n + c_i h$ di uno stadio corrisponde al passo da $y_n$ a $Y_i$.

I coefficienti si scrivono in un **tableau di Butcher**:
$$ \begin{array}{c|ccc} c_1 & a_{11} & \cdots & a_{1s} \\ \vdots & \vdots & & \vdots \\ c_s & a_{s1} & \cdots & a_{ss} \\ \hline & b_1 & \cdots & b_s \end{array} \qquad\qquad \begin{array}{c|cccc} 0 & & & & \\ \frac{1}{2} & \frac{1}{2} & & & \\ \frac{1}{2} & 0 & \frac{1}{2} & & \\ 1 & 0 & 0 & 1 & \\ \hline & \frac{1}{6} & \frac{1}{3} & \frac{1}{3} & \frac{1}{6} \end{array} $$ {#eq:osm-tableau}
Per i metodi espliciti gli zeri sulla diagonale e sopra si omettono. Il metodo di Eulero è il tableau con $s = 1$, $c_1 = 0$, $a_{11} = 0$, $b_1 = 1$. Il metodo di Heun ha $c = (0, 1)$, $a_{21} = 1$ e $b = (\frac{1}{2}, \frac{1}{2})$. Il [metodo del punto medio]{.idx} ha $c = (0, \frac{1}{2})$, $a_{21} = \frac{1}{2}$ e $b = (0, 1)$: esegue mezzo passo di Eulero e poi un passo intero con la pendenza nel punto medio.

Il tableau a destra dell'@eq:osm-tableau è il **metodo di Runge-Kutta classico**, o RK4, di Kutta [@kutta1901]:
$$ \begin{aligned} k_1 &= f(t_n, y_n), & k_2 &= f(t_n + \tfrac{1}{2} h, y_n + \tfrac{1}{2} h k_1), \\ k_3 &= f(t_n + \tfrac{1}{2} h, y_n + \tfrac{1}{2} h k_2), & k_4 &= f(t_n + h, y_n + h k_3), \end{aligned} \qquad y_{n + 1} = y_n + \frac{h}{6} (k_1 + 2 k_2 + 2 k_3 + k_4) . $$ {#eq:osm-rk4}

```go file=examples/C1/ode/ode.go region=rk4
k1 := f(t, y)
k2 := f(t+h/2, axpy(y, h/2, k1))
k3 := f(t+h/2, axpy(y, h/2, k2))
k4 := f(t+h, axpy(y, h, k3))
z := make([]float64, len(y))
for i := range y {
    z[i] = y[i] + h/6*(k1[i]+2*k2[i]+2*k3[i]+k4[i])
}
return z
```

Se $f$ non dipende da $y$, il passo è $y_n + \frac{h}{6} (g(t_n) + 4 g(t_n + \frac{1}{2} h) + g(t_n + h))$, la regola di Simpson per $\int g$. Esempio: la @fig:osm-stages mostra un passo con $h = 1$ per $y' = t - y^{2}$, $y(0) = 1$. Le pendenze sono $k_1 = -1$; $k_2 = f(\frac{1}{2}, 0.5) = 0.25$; $k_3 = f(\frac{1}{2}, 1.125) = -0.765625$; $k_4 = f(1, 0.234375) = 0.9450684$. La loro media pesata è $-0.1810303$, quindi $y_1 = 0.8189697$, contro $y(1) = 0.8333834$. Anche con questo passo grande l'errore è $0.014$.

::: figure fig:osm-stages {fig=c1-osm-stages width=0.8}
Un passo del metodo di Runge-Kutta classico con $h = 1$ per $y' = t - y^{2}$ da $y(0) = 1$, sul campo delle direzioni. I quattro punti di stadio con le loro pendenze $k_1, \dots, k_4$ (segmenti brevi), e il passo da $y_0 = 1$ lungo la media pesata $(k_1 + 2 k_2 + 2 k_3 + k_4)/6$ fino a $y_1 = 0.819$. La soluzione (in colore) raggiunge $0.833$.
:::

Un programma per un generico tableau esplicito calcola i valori agli stadi riga per riga.

```go file=examples/C1/ode/ode.go region=explicit-rk
s := len(T.B)
k := make([][]float64, s)
for i := 0; i < s; i++ {
    yi := append([]float64(nil), y...) // the stage value Y_i
    for j := 0; j < i; j++ {
        for m := range yi {
            yi[m] += h * T.A[i][j] * k[j][m]
        }
    }
    k[i] = f(t+T.C[i]*h, yi) // the slope k_i = f(t + c_i h, Y_i)
}
z := append([]float64(nil), y...)
for i := 0; i < s; i++ {
    for m := range z {
        z[m] += h * T.B[i] * k[i][m]
    }
}
return z
```

Se $f$ è lipschitziana con costante $L$, le pendenze di un metodo esplicito sono funzioni lipschitziane di $y_n$, per induzione su $i$. Quindi la funzione incremento $\Phi = \sum_i b_i k_i$ è lipschitziana, con una costante che tende a $L \sum_i \lvert b_i \rvert$ per $h \to 0$, e si applica il @thm:osm-convergence.

## Le condizioni d'ordine

::: theorem thm:osm-order-conditions (Condizioni d'ordine) {lean="none: the proof compares Taylor expansions in h of the method and of the solution up to order 4, and it is long"}
Sia dato un metodo di Runge-Kutta esplicito che soddisfa $c_i = \sum_j a_{ij}$ per ogni $i$. Ha ordine almeno 1, 2 o 3 per ogni $f$ con abbastanza derivate continue se e solo se valgono le condizioni della prima, delle prime due o delle prime quattro righe:
$$ \begin{aligned} &\textstyle \sum_i b_i = 1 , \\ &\textstyle \sum_i b_i c_i = \frac{1}{2} , \\ &\textstyle \sum_i b_i c_i^{2} = \frac{1}{3} , \qquad \sum_{i, j} b_i a_{ij} c_j = \frac{1}{6} , \\ &\textstyle \sum_i b_i c_i^{3} = \frac{1}{4} , \quad \sum_{i, j} b_i c_i a_{ij} c_j = \frac{1}{8} , \quad \sum_{i, j} b_i a_{ij} c_j^{2} = \frac{1}{12} , \quad \sum_{i, j, k} b_i a_{ij} a_{jk} c_k = \frac{1}{24} . \end{aligned} $$ {#eq:osm-order-conditions}
Ha ordine almeno 4 se e solo se valgono tutte e otto le condizioni.
:::

::: proof
Dimostriamo gli enunciati fino all'ordine 3; il caso dell'ordine 4 è lo stesso calcolo portato un passo oltre [@hairer1993, Sezione II.2]. Con la componente aggiuntiva $t$ della @sec:osm-ivp, e con $c_i = \sum_j a_{ij}$, il metodo dà per il sistema autonomo gli stessi valori che per quello originale. Quindi sia $y' = f(y)$. Scrivi $f$, $f' = \partial f / \partial y$ e $f''$ (un'applicazione bilineare) in $y = y(t_n)$, e fai partire il passo da $y_n = y(t_n)$.

*La soluzione.* Da $y' = f(y)$ ottieni $y'' = f' f$ e $y''' = f''(f, f) + f' f' f$, quindi
$$ y(t_n + h) = y + h f + \tfrac{1}{2} h^{2} f' f + \tfrac{1}{6} h^{3} \big( f''(f, f) + f' f' f \big) + O(h^{4}) . $$
*Il metodo.* Ogni pendenza è $k_j = f + O(h)$, quindi $Y_i - y = h c_i f + O(h^{2})$, e poi $k_j = f + h c_j f' f + O(h^{2})$. Sostituisci questa espressione in $Y_i - y = h \sum_j a_{ij} k_j$:
$$ Y_i - y = h c_i f + h^{2} \Big( \sum_j a_{ij} c_j \Big) f' f + O(h^{3}) . $$
Il teorema di Taylor per $f$ in $y$ dà $k_i = f + f'(Y_i - y) + \frac{1}{2} f''(Y_i - y, Y_i - y) + O(h^{3})$, cioè
$$ k_i = f + h c_i f' f + h^{2} \Big( \sum_j a_{ij} c_j \Big) f' f' f + \tfrac{1}{2} h^{2} c_i^{2} f''(f, f) + O(h^{3}) . $$
Quindi $y_{n + 1} = y + h \sum_i b_i k_i$ è uguale a
$$ y + h \Big( \sum_i b_i \Big) f + h^{2} \Big( \sum_i b_i c_i \Big) f' f + h^{3} \Big( \sum_{i, j} b_i a_{ij} c_j \Big) f' f' f + \tfrac{1}{2} h^{3} \Big( \sum_i b_i c_i^{2} \Big) f''(f, f) + O(h^{4}) . $$
Se valgono le condizioni delle prime righe, i termini coincidono con quelli di $y(t_n + h)$ fino alla potenza $h^{p}$, e $\tau_{n + 1} = O(h^{p + 1})$.

*Necessità.* Per $y' = k t^{k - 1}$ il passo da $y(t_n)$, con $t_n = 0$, aggiunge $h \sum_i b_i k (c_i h)^{k - 1}$, mentre la soluzione aggiunge $h^{k}$. Quindi $\tau_{n + 1} = h^{k} (1 - k \sum_i b_i c_i^{k - 1})$, e l'ordine $p \ge k$ impone $\sum_i b_i c_i^{k - 1} = 1/k$. Per $y' = y$ il vettore delle pendenze $k_1, \dots, k_s$ è $(I - hA)^{-1} \mathbf{1} \, y_n$, dove $\mathbf{1}$ è il vettore con tutte le componenti uguali a 1, quindi
$$ y_{n + 1} = \big( 1 + h b^{\mathsf T} \mathbf{1} + h^{2} b^{\mathsf T} A \mathbf{1} + h^{3} b^{\mathsf T} A^{2} \mathbf{1} + \dots \big) y_n , $$
mentre la soluzione dà $e^{h} y_n$. Con $A \mathbf{1} = c$, l'ordine 3 impone $b^{\mathsf T} A c = \sum_{i, j} b_i a_{ij} c_j = \frac{1}{6}$.
:::

Le quattro condizioni dell'ordine 4 provengono dai quattro nuovi termini di $y''''$: $f'''(f, f, f)$, $f''(f' f, f)$, $f' f''(f, f)$ e $f' f' f' f$. Ciascun termine di questo tipo è un [differenziale elementare]{.idx} e corrisponde a un [albero con radice]{.idx}. Butcher trovò la regola generale: il metodo ha ordine $p$ se e solo se vale una condizione per ogni albero con radice con al più $p$ vertici [@butcher1963]. Il numero di condizioni per gli ordini da 1 a 8 è $1, 2, 4, 8, 17, 37, 85, 200$. L'@exr:osm-rooted-trees sviluppa questa regola.

Esempio: il metodo di Heun d'ordine 3 ha $c = (0, \frac{1}{3}, \frac{2}{3})$, $a_{21} = \frac{1}{3}$, $a_{32} = \frac{2}{3}$ e $b = (\frac{1}{4}, 0, \frac{3}{4})$. Le condizioni valgono: $\frac{1}{4} + \frac{3}{4} = 1$, $\frac{3}{4} \cdot \frac{2}{3} = \frac{1}{2}$, $\frac{3}{4} \cdot \frac{4}{9} = \frac{1}{3}$ e $b_3 a_{32} c_2 = \frac{3}{4} \cdot \frac{2}{3} \cdot \frac{1}{3} = \frac{1}{6}$.

::: theorem thm:osm-rk4-order (Il metodo classico ha ordine 4) {lean="none: the proof compares Taylor expansions in h of the method and of the solution up to order 4, and it is long"}
Il metodo di Runge-Kutta classico @eq:osm-rk4 ha ordine 4.
:::

::: proof
Qui $c = (0, \frac{1}{2}, \frac{1}{2}, 1)$ e $b = (\frac{1}{6}, \frac{1}{3}, \frac{1}{3}, \frac{1}{6})$. Il vettore $A c$ ha componenti $(A c)_i = \sum_j a_{ij} c_j$, cioè $(0, 0, \frac{1}{4}, \frac{1}{2})$. Allo stesso modo $A c^{2} = (0, 0, \frac{1}{8}, \frac{1}{4})$ e $A A c = (0, 0, 0, \frac{1}{4})$. Ora verifica l'@eq:osm-order-conditions:
$$ \begin{gathered} \textstyle \sum b_i = 1, \quad \sum b_i c_i = \frac{1}{6} + \frac{1}{6} + \frac{1}{6} = \frac{1}{2}, \quad \sum b_i c_i^{2} = \frac{1}{12} + \frac{1}{12} + \frac{1}{6} = \frac{1}{3}, \\ \textstyle b^{\mathsf T} A c = \frac{1}{12} + \frac{1}{12} = \frac{1}{6}, \quad \sum b_i c_i^{3} = \frac{1}{24} + \frac{1}{24} + \frac{1}{6} = \frac{1}{4}, \quad \sum b_i c_i (A c)_i = \frac{1}{24} + \frac{1}{12} = \frac{1}{8}, \\ \textstyle b^{\mathsf T} A c^{2} = \frac{1}{24} + \frac{1}{24} = \frac{1}{12}, \quad b^{\mathsf T} A A c = \frac{1}{24} . \end{gathered} $$
Valgono tutte e otto le condizioni, quindi per il @thm:osm-order-conditions l'ordine è almeno 4. Su $y' = y$ il passo moltiplica per $1 + h + \frac{1}{2} h^{2} + \frac{1}{6} h^{3} + \frac{1}{24} h^{4}$, che differisce da $e^{h}$ nel termine $h^{5}$, quindi l'ordine è esattamente 4.
:::

## Quanti stadi

::: proposition prop:osm-butcher-barrier (Barriere di Butcher) {lean="none: the proof needs Butcher's theory of rooted trees for the order conditions, which Mathlib does not have"}
Un metodo di Runge-Kutta esplicito con $s$ stadi ha ordine al più $s$. Per $p \ge 5$, un metodo esplicito di ordine $p$ richiede almeno $p + 1$ stadi [@butcher1964].
:::

La dimostrazione del primo enunciato è l'@exr:osm-stage-barrier: su $y' = y$ il passo moltiplica $y_n$ per un polinomio in $h$ di grado al più $s$. Fino all'ordine 4 l'ordine può essere uguale al numero di stadi, e questo rende conveniente RK4. L'ordine 5 richiede 6 stadi, e gli ordini 7 e 8 ne richiedono 9 e 11 [@butcher2016].

Per verificare l'ordine di un programma, calcola gli errori $e(h)$ in un istante fissato per una successione di passi $h, h/2, h/4, \dots$. Se $e(h) \approx C h^{p}$, allora $\log_2 (e(h) / e(h/2)) \approx p$. La @fig:osm-order-check lo fa per sei metodi su $y' = y \cos t$.

::: figure fig:osm-order-check {fig=c1-osm-order-check width=0.8}
L'errore in $t = 2$ per $y' = y \cos t$, $y(0) = 1$, in funzione del numero di passi $n = 10, 20, \dots, 320$, in scala logaritmica sui due assi. I metodi sono il metodo di Eulero e il metodo di Eulero implicito (ordine 1), il metodo di Heun e il metodo dei trapezi (ordine 2), il metodo di Heun d'ordine 3 e il metodo di Runge-Kutta classico. Gli ordini misurati dagli ultimi due passi sono $1.00$, $1.00$, $2.00$, $2.00$, $2.96$ e $4.00$.
:::

::: pitfall pit:osm-order-smooth
L'ordine vale per $f$ liscia e $h$ piccolo. Se $f$ o una delle sue prime derivate presenta un salto all'interno dell'intervallo, per esempio quando nel modello scatta un interruttore, l'ordine misurato cala, spesso a 1 o 2. Un programma dovrebbe in tal caso fermarsi e ripartire dal punto di salto.
:::

::: check chk:osm-runge-kutta
1. Scrivi il tableau di Butcher del metodo del punto medio e verifica le condizioni d'ordine 2.
2. Il tableau con $c = (0, 1)$, $a_{21} = 1$, $b = (1, 0)$ ha ordine 2?
3. Si misurano gli errori $4.1 \cdot 10^{-6}$ e $2.6 \cdot 10^{-7}$ con $h$ e $h/2$. Quale ordine suggeriscono?
:::
