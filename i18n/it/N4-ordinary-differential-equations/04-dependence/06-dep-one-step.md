---
title: L'errore di un metodo a un passo
source: content/N4-ordinary-differential-equations/04-dependence/06-dep-one-step.md
source_hash: "ec82854f"
translator: agent
reviewed_by: ""
---

Un metodo numerico sostituisce l'equazione con una regola che passa da un punto di una griglia al successivo. A ogni passo commette un piccolo errore, l'errore locale. L'equazione trasporta questo errore fino alla fine dell'intervallo, dove può essere cresciuto o diminuito. Una forma discreta della disuguaglianza di Grönwall limita l'errore globale alla fine. Questa sezione dimostra la maggiorazione e la verifica con un programma.

## Metodi a un passo

Sia $\mathbf{f}$ continua su $[t_0, T] \times \mathbb{R}^n$, sia $N$ il numero di passi, $h = (T - t_0)/N$ e $t_k = t_0 + kh$. Il metodo di Eulero, il metodo di Heun e il metodo di Runge-Kutta classico dell'@alg:foe-rk4 hanno tutti la forma
$$ \mathbf{y}_{k+1} = \mathbf{y}_k + h \, \boldsymbol{\Phi}(t_k, \mathbf{y}_k, h) , \qquad k = 0, 1, \dots, N - 1 , $$ {#eq:dep-one-step}
con una funzione $\boldsymbol{\Phi}$ che il metodo calcola dai valori di $\mathbf{f}$. Per il metodo di Eulero $\boldsymbol{\Phi}(t, \mathbf{y}, h) = \mathbf{f}(t, \mathbf{y})$. Per il metodo di Heun
$$ \boldsymbol{\Phi}(t, \mathbf{y}, h) = \tfrac12 \big( \mathbf{f}(t, \mathbf{y}) + \mathbf{f}\big(t + h, \mathbf{y} + h \mathbf{f}(t, \mathbf{y})\big) \big) . $$
Per il metodo di Runge-Kutta classico $\boldsymbol{\Phi} = \tfrac16(\mathbf{s}_1 + 2\mathbf{s}_2 + 2\mathbf{s}_3 + \mathbf{s}_4)$ con le quattro pendenze dell'@alg:foe-rk4. Il nuovo valore dipende solo dall'ultimo, ed è per questo che questi metodi si dicono metodi a un passo.

::: definition def:dep-increment (Funzione incremento)
Una funzione $\boldsymbol{\Phi}$ come nell'@eq:dep-one-step è la funzione incremento del metodo. Soddisfa una condizione di Lipschitz con costante $\Lambda$ se
$$ \lVert \boldsymbol{\Phi}(t, \mathbf{u}, h) - \boldsymbol{\Phi}(t, \mathbf{v}, h) \rVert \le \Lambda \lVert \mathbf{u} - \mathbf{v} \rVert $$
per ogni $t \in [t_0, T]$, ogni $\mathbf{u}, \mathbf{v} \in \mathbb{R}^n$ e ogni $h \in (0, h_0]$.
:::

::: lean def:dep-increment
:::

Quando $\mathbf{f}$ soddisfa una condizione di Lipschitz con costante $L$, la funzione incremento di ciascuno dei tre metodi ne soddisfa una anch'essa. Per il metodo di Eulero $\Lambda = L$. Per il metodo di Heun la disuguaglianza triangolare dà
$$ \lVert \boldsymbol{\Phi}(t, \mathbf{u}, h) - \boldsymbol{\Phi}(t, \mathbf{v}, h) \rVert \le \tfrac12 L \lVert \mathbf{u} - \mathbf{v} \rVert + \tfrac12 L \big( \lVert \mathbf{u} - \mathbf{v} \rVert + hL \lVert \mathbf{u} - \mathbf{v} \rVert \big) , $$
quindi $\Lambda = L(1 + \tfrac12 hL)$. Lo stesso calcolo per le quattro pendenze del metodo di Runge-Kutta dà $\Lambda = L\big(1 + \tfrac12 hL + \tfrac16 h^2L^2 + \tfrac1{24} h^3L^3\big)$ (@exr:dep-rk4-lipschitz). Per $hL \le 1$ entrambi sono minori di $2L$.

## L'errore locale e l'ordine

Sia $\mathbf{x}$ la soluzione esatta su $[t_0, T]$. L'errore locale misura quanto bene un passo del metodo segue la soluzione esatta, quando parte da un suo punto.

::: definition def:dep-order (Errore locale e ordine)
L'errore locale del metodo al tempo $t$ con passo $h$ è
$$ \boldsymbol{\tau}(t, h) = \mathbf{x}(t + h) - \mathbf{x}(t) - h \, \boldsymbol{\Phi}\big(t, \mathbf{x}(t), h\big) . $$ {#eq:dep-local-error}
Il metodo ha ordine $p$ se per ogni $\mathbf{f}$ di classe $C^p$ esistono numeri $C$ e $h_0 > 0$ tali che $\lVert \boldsymbol{\tau}(t, h) \rVert \le C h^{p+1}$ per ogni $t \in [t_0, T - h]$ e ogni $h \in (0, h_0]$.
:::

::: lean def:dep-order
:::

L'esponente è $p + 1$ e non $p$. Un metodo compie $N = (T - t_0)/h$ passi, e $N$ errori locali di grandezza $h^{p+1}$ danno come somma una grandezza $h^p$. Il teorema seguente rende preciso questo calcolo.

L'ordine deriva dal teorema di Taylor. Per il metodo di Eulero,
$$ \boldsymbol{\tau}(t, h) = \mathbf{x}(t + h) - \mathbf{x}(t) - h \mathbf{x}'(t) , $$
e il polinomio di Taylor di grado $1$ di ciascuna coordinata dà $\lVert \boldsymbol{\tau}(t, h) \rVert_\infty \le \tfrac12 h^2 \max \lVert \mathbf{x}'' \rVert_\infty$. Quindi il metodo di Eulero ha ordine $1$. Per il metodo di Heun servono due derivate della soluzione. Con $\mathbf{f}$ di classe $C^2$ la regola della catena dà
$$ \mathbf{x}'' = \partial_t \mathbf{f}(t, \mathbf{x}) + D_{\mathbf{x}} \mathbf{f}(t, \mathbf{x}) \, \mathbf{f}(t, \mathbf{x}) , $$
e dunque $\mathbf{x}(t + h) = \mathbf{x} + h \mathbf{f} + \tfrac12 h^2 (\partial_t \mathbf{f} + D_{\mathbf{x}} \mathbf{f} \, \mathbf{f}) + O(h^3)$, con tutti i termini valutati in $(t, \mathbf{x}(t))$. La seconda pendenza del metodo di Heun è
$$ \mathbf{f}\big(t + h, \mathbf{x} + h\mathbf{f}\big) = \mathbf{f} + h \, \partial_t \mathbf{f} + h \, D_{\mathbf{x}} \mathbf{f} \, \mathbf{f} + O(h^2) , $$
quindi $h \boldsymbol{\Phi} = h \mathbf{f} + \tfrac12 h^2 (\partial_t \mathbf{f} + D_{\mathbf{x}} \mathbf{f} \, \mathbf{f}) + O(h^3)$. I termini fino a $h^2$ si annullano nell'@eq:dep-local-error, e il metodo di Heun ha ordine $2$.

Per l'ordine $4$ lo sviluppo ha molti più termini. Un metodo con $s$ pendenze
$$ \mathbf{s}_i = \mathbf{f}\Big( t + c_i h, \; \mathbf{y} + h \sum_{j < i} a_{ij} \mathbf{s}_j \Big) , \qquad \boldsymbol{\Phi} = \sum_{i = 1}^{s} b_i \mathbf{s}_i $$
è descritto dai numeri $a_{ij}$, $b_i$ e $c_i$, con $c_i = \sum_j a_{ij}$. Butcher ha trovato un modo di elencare le condizioni su questi numeri per ogni ordine, con una condizione per ogni albero con radice. Per l'ordine $4$ ci sono otto alberi e otto condizioni [@hairer1993, Sezione II.2].

::: proposition prop:dep-rk4-order (Il metodo classico ha ordine 4)
Un metodo con $c_i = \sum_j a_{ij}$ ha ordine $4$ quando
$$ \begin{aligned} & \textstyle\sum_i b_i = 1 , && \textstyle\sum_i b_i c_i = \frac12 , && \textstyle\sum_i b_i c_i^2 = \frac13 , && \textstyle\sum_{i,j} b_i a_{ij} c_j = \frac16 , \\ & \textstyle\sum_i b_i c_i^3 = \frac14 , && \textstyle\sum_{i,j} b_i c_i a_{ij} c_j = \frac18 , && \textstyle\sum_{i,j} b_i a_{ij} c_j^2 = \frac1{12} , && \textstyle\sum_{i,j,k} b_i a_{ij} a_{jk} c_k = \frac1{24} . \end{aligned} $$
Il metodo di Runge-Kutta classico soddisfa queste condizioni, quindi ha ordine $4$.
:::

::: proof
Che le otto condizioni diano ordine $4$ è il teorema di Butcher in [@hairer1993, Sezione II.2], e non lo dimostriamo qui. Per il metodo classico $b = (\tfrac16, \tfrac13, \tfrac13, \tfrac16)$, $c = (0, \tfrac12, \tfrac12, 1)$, e le uniche $a_{ij}$ non nulle sono $a_{21} = a_{32} = \tfrac12$ e $a_{43} = 1$. Allora $\sum b_i c_i = \tfrac16 + \tfrac16 + \tfrac16 = \tfrac12$, $\sum b_i a_{ij} c_j = b_3 a_{32} c_2 + b_4 a_{43} c_3 = \tfrac16$, e l'ultima somma ha l'unico termine $b_4 a_{43} a_{32} c_2 = \tfrac1{24}$. Le altre cinque somme si verificano nello stesso modo.
:::

Le prime quattro condizioni sono quelle per l'ordine $3$, e le prime due quelle per l'ordine $2$. Per l'equazione scalare $y' = \lambda y$ il metodo dà $y_{k+1} = R(h\lambda) y_k$ con $R(z) = 1 + z + \tfrac12 z^2 + \tfrac16 z^3 + \tfrac1{24} z^4$, il polinomio di Taylor di $e^z$ di grado $4$. Questo è coerente con l'ordine, ma non lo dimostra, poiché un'equazione lineare non vede tutte le condizioni.

## Una disuguaglianza discreta di Grönwall

L'errore di un metodo soddisfa una disuguaglianza da un passo all'altro. È la forma discreta dell'ipotesi del @cor:dep-gronwall-affine.

::: proposition prop:dep-discrete-gronwall (Disuguaglianza di Grönwall per successioni)
Siano $e_0, e_1, \dots$ numeri con $e_{k+1} \le (1 + a) e_k + b$ per ogni $k$, dove $a > 0$ e $b \ge 0$. Allora
$$ e_k \le e^{ka} e_0 + \frac{b}{a} \big( e^{ka} - 1 \big) \qquad \text{quando } e_0 \ge 0 . $$ {#eq:dep-discrete-gronwall}
:::

::: proof
Per induzione su $k$,
$$ e_k \le (1 + a)^k e_0 + b \big( 1 + (1 + a) + \dots + (1 + a)^{k-1} \big) = (1 + a)^k e_0 + \frac{b}{a} \big( (1 + a)^k - 1 \big) . $$
Infatti il passo da $k$ a $k + 1$ moltiplica questa maggiorazione per $1 + a$ e aggiunge $b$, il che dà la maggiorazione per $k + 1$. Poiché $1 + a \le e^a$, si ha $(1 + a)^k \le e^{ka}$, e il membro di destra cresce quando cresce $(1 + a)^k$.
:::

::: lean prop:dep-discrete-gronwall
:::

## L'errore globale

::: theorem thm:dep-global-error (L'errore globale di un metodo a un passo)
Supponiamo che il metodo @eq:dep-one-step abbia una funzione incremento con costante di Lipschitz $\Lambda$ e un errore locale con $\lVert \boldsymbol{\tau}(t, h) \rVert \le C h^{p+1}$ lungo la soluzione $\mathbf{x}$. Allora per $h \le h_0$ e ogni $k \le N$
$$ \lVert \mathbf{y}_k - \mathbf{x}(t_k) \rVert \le e^{\Lambda(t_k - t_0)} \lVert \mathbf{y}_0 - \mathbf{x}(t_0) \rVert + \frac{C h^p}{\Lambda} \big( e^{\Lambda (t_k - t_0)} - 1 \big) . $$ {#eq:dep-global-error}
:::

::: proof
Sia $e_k = \lVert \mathbf{y}_k - \mathbf{x}(t_k) \rVert$. Per l'@eq:dep-local-error, $\mathbf{x}(t_{k+1}) = \mathbf{x}(t_k) + h \boldsymbol{\Phi}(t_k, \mathbf{x}(t_k), h) + \boldsymbol{\tau}(t_k, h)$. Sottraiamo questa uguaglianza dall'@eq:dep-one-step:
$$ \mathbf{y}_{k+1} - \mathbf{x}(t_{k+1}) = \mathbf{y}_k - \mathbf{x}(t_k) + h \big( \boldsymbol{\Phi}(t_k, \mathbf{y}_k, h) - \boldsymbol{\Phi}(t_k, \mathbf{x}(t_k), h) \big) - \boldsymbol{\tau}(t_k, h) . $$
Quindi $e_{k+1} \le (1 + h\Lambda) e_k + C h^{p+1}$. La @prop:dep-discrete-gronwall con $a = h\Lambda$ e $b = Ch^{p+1}$ dà l'@eq:dep-global-error, poiché $b/a = Ch^p/\Lambda$ e $ka = \Lambda(t_k - t_0)$.
:::

::: lean thm:dep-global-error
:::

Con una condizione iniziale esatta, un metodo di ordine $p$ ha su un intervallo fissato un errore globale pari al massimo a una costante per $h^p$. Dimezzando il passo si divide l'errore per circa $2^p$. La costante contiene il fattore $e^{\Lambda (T - t_0)}$, come nel @thm:dep-continuous, e su un intervallo lungo può essere enorme.

La condizione di Lipschitz globale è troppo forte per la maggior parte delle equazioni, ma la dimostrazione del @lem:dep-near la elimina. Prendiamo un tubo compatto di raggio $r$ attorno al grafico di $\mathbf{x}$ e una costante $\Lambda$ per $\boldsymbol{\Phi}$ su di esso. Finché i punti $\mathbf{y}_k$ restano nel tubo, la dimostrazione dà l'@eq:dep-global-error, e per $h$ piccolo questa maggiorazione è minore di $r$, quindi per induzione tutti i punti restano nel tubo.

La @fig:dep-local-global mostra la dimostrazione per il metodo di Eulero su $y' = y$, con un passo abbastanza grande da rendere visibili gli errori. Per ogni punto $(t_k, y_k)$ passa una soluzione esatta. L'errore locale del passo successivo è la distanza tra questa soluzione e $y_{k+1}$. L'equazione trasporta ogni distanza fino alla fine, lungo le soluzioni esatte, e la moltiplica per $e^{T - t_{k+1}}$. Alla fine le distanze trasportate sono una accanto all'altra, e si sommano dando l'errore globale. Hairer, Nørsett e Wanner chiamano questa figura il ventaglio di Lady Windermere [@hairer1993].

::: figure fig:dep-local-global {fig=n4-dep-local-global width=0.55}
Il metodo di Eulero con $h = 0.5$ per $y' = y$, $y(0) = 1$ su $[0, 2]$ dà $y_k = 1.5^k$ (punti). Le curve tratteggiate sono le soluzioni esatte per i punti $(t_k, y_k)$. Ciascun breve segmento colorato è l'errore locale di un passo. L'equazione lo trasporta fino a $t = 2$, dove diventa la distanza tra due curve tratteggiate vicine. Le quattro distanze si sommano dando l'errore globale $e^2 - 1.5^4 \approx 2.33$.
:::

## Misurare l'ordine

Un programma può misurare l'ordine senza conoscere la soluzione esatta. Sia $\mathbf{y}^{(n)}$ il valore in $T$ dopo $n$ passi. Se l'errore si comporta come $\mathbf{C} h^p$ per un vettore costante $\mathbf{C}$, allora $\mathbf{y}^{(n)} - \mathbf{y}^{(2n)} \approx \mathbf{C} h^p (1 - 2^{-p})$ e $\mathbf{y}^{(2n)} - \mathbf{y}^{(4n)} \approx \mathbf{C} (h/2)^p (1 - 2^{-p})$. Il rapporto tra le due differenze è circa $2^p$.

::: algorithm alg:dep-order (Misurare l'ordine)
1. ingressi: un metodo a un passo, il campo $\mathbf{f}$, l'intervallo $[t_0, T]$, il valore $\mathbf{y}_0$ e un numero $n$
2. per $m = n, 2n, 4n$: esegui il metodo con $m$ passi e conserva il valore finale $\mathbf{y}^{(m)}$
3. poni $d_1 = \lVert \mathbf{y}^{(n)} - \mathbf{y}^{(2n)} \rVert_\infty$ e $d_2 = \lVert \mathbf{y}^{(2n)} - \mathbf{y}^{(4n)} \rVert_\infty$
4. restituisci $\log_2 (d_1 / d_2)$
:::

La funzione `Order` del pacchetto `rk` è questo algoritmo. Usa `Solve` del Capitolo 1 per il passo 2.

```go file=examples/N4/rk/adaptive.go region=order
end := func(k int) []float64 {
    _, ys := Solve(m, f, t0, t1, y0, k)
    return ys[k]
}
y1, y2, y4 := end(n), end(2*n), end(4*n)
d1, d2 := 0.0, 0.0
for i := range y1 {
    d1 = math.Max(d1, math.Abs(y1[i]-y2[i]))
    d2 = math.Max(d2, math.Abs(y2[i]-y4[i]))
}
return math.Log2(d1 / d2)
```

Per la molla $x' = v$, $v' = -x$ su $[0, 2]$ con $(x, v)(0) = (1, 0)$ il programma dà questi numeri. Il quarto metodo è il metodo di ordine $5$ nel risolutore della @sec:dep-step-control.

| $n$ | Eulero | Heun | Runge-Kutta | ordine 5 |
| --- | --- | --- | --- | --- |
| 10 | 1.134 | 2.039 | 4.038 | 5.058 |
| 20 | 1.078 | 2.024 | 4.024 | 5.043 |
| 40 | 1.041 | 2.013 | 4.013 | 5.025 |
| 80 | 1.021 | 2.007 | 4.007 | 5.019 |

Gli ordini misurati tendono a $1$, $2$, $4$ e $5$ al crescere di $n$. Per $n$ piccolo il termine successivo dell'errore, di grandezza $h^{p+1}$, conta ancora.

La @fig:dep-order confronta i tre metodi del Capitolo 1 in base al costo. Il lavoro di un metodo è il numero di valutazioni di $\mathbf{f}$: una per passo per il metodo di Eulero, due per il metodo di Heun e quattro per il metodo di Runge-Kutta. Su scale logaritmiche l'errore in funzione del lavoro è una retta di pendenza $-p$. Per il pendolo su $[0, 10]$, il metodo di Runge-Kutta con $1600$ valutazioni è più accurato del metodo di Eulero con $6400$ valutazioni, di un fattore superiore a $10^5$. Un metodo di ordine elevato costa di più per passo ma meno per una data accuratezza, purché la soluzione sia liscia.

::: figure fig:dep-order {fig=n4-dep-order width=0.8}
L'errore in $t = 10$ per il pendolo $x' = v$, $v' = -\sin x$, $(x, v)(0) = (1, 0)$, in funzione del numero di valutazioni del campo, entrambi su scale logaritmiche. Le esecuzioni usano $n = 100, 200, \dots, 6400$ passi. Le rette dei metodi di Eulero, di Heun e di Runge-Kutta hanno pendenze $-1$, $-2$ e $-4$.
:::

::: check chk:dep-one-step
1. Un metodo ha errore locale $Ch^3$. Qual è il suo ordine, e come cambia il suo errore globale quando $h$ viene diviso per $10$?
2. Per il metodo di Eulero su $y' = -2y$, $y(0) = 1$, su $[0, 1]$ si può prendere $\Lambda = 2$, e $|y''| \le 4$ dà $C = 2$. Maggiora l'errore globale in $t = 1$.
3. Perché un programma può misurare l'ordine di un metodo senza conoscere la soluzione esatta?
:::
