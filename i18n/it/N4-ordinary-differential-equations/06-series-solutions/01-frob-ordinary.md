---
title: Soluzioni con serie di potenze
source: content/N4-ordinary-differential-equations/06-series-solutions/01-frob-ordinary.md
source_hash: "61ebe7cc"
translator: agent
reviewed_by: ""
---

Il Capitolo 5 ha dimostrato che un'equazione lineare a coefficienti continui ha soluzioni su tutto l'intervallo, ma non ha dato una formula. Quando i coefficienti sono serie di potenze, le soluzioni sono anch'esse serie di potenze e i loro coefficienti si ottengono con una relazione di ricorrenza.

## La relazione di ricorrenza

Prendiamo l'equazione di Airy $y'' = t y$ dell'@ex:foe-airy e cerchiamo una [[power-series|serie di potenze]] $y = \sum_{k \ge 0} a_k t^k$. All'interno dell'intervallo di convergenza la serie si può derivare termine a termine, quindi
$$ y'' = \sum_{k \ge 0} (k + 2)(k + 1) a_{k+2} t^k , \qquad t y = \sum_{k \ge 1} a_{k-1} t^k . $$
Le due serie sono uguali esattamente quando lo sono i loro coefficienti: $2 a_2 = 0$ e $(k + 2)(k + 1) a_{k+2} = a_{k-1}$ per $k \ge 1$. I valori $a_0 = y(0)$ e $a_1 = y'(0)$ sono liberi, e la relazione di ricorrenza determina da questi tutti gli altri coefficienti. Con $a_0 = 1$, $a_1 = 0$ e con $a_0 = 0$, $a_1 = 1$ si ottengono due soluzioni,
$$ y_1(t) = 1 + \frac{t^3}{6} + \frac{t^6}{180} + \frac{t^9}{12960} + \cdots , \qquad y_2(t) = t + \frac{t^4}{12} + \frac{t^7}{504} + \frac{t^{10}}{45360} + \cdots . $$ {#eq:frob-airy-series}
Ogni coefficiente è quello tre posizioni prima diviso per un prodotto di due numeri vicini a $k$. Quindi $|a_{k+3}| \le |a_k| / (k + 2)^2$, le serie convergono per ogni $t$ e le funzioni sono soluzioni su $\mathbb{R}$. Formano un sistema fondamentale, poiché il loro wronskiano in $0$ è $1$.

Lo stesso calcolo funziona per ogni equazione
$$ y'' + p(t) y' + q(t) y = 0 $$ {#eq:frob-second-order}
dove i coefficienti sono serie di potenze $p(t) = \sum_{m} p_m t^m$ e $q(t) = \sum_m q_m t^m$. Il prodotto di due serie di potenze è il prodotto di Cauchy, quindi $p y'$ ha coefficiente $\sum_{j \le k} (j + 1) a_{j+1} p_{k-j}$ in $t^k$, e l'equazione diventa
$$ (k + 2)(k + 1) \, a_{k+2} = -\sum_{j=0}^{k} \big( (j + 1) a_{j+1} p_{k-j} + a_j q_{k-j} \big) , \qquad k \ge 0 . $$ {#eq:frob-recurrence}
Il membro di destra contiene solo $a_0, \dots, a_{k+1}$, quindi anche qui $a_0$ e $a_1$ determinano tutti i coefficienti. La domanda è se la serie converge.

::: definition def:frob-ordinary-point (Punto ordinario)
Un punto $t_0$ è un **punto ordinario** dell'@eq:frob-second-order se $p$ e $q$ sono analitiche in $t_0$, cioè sono date da serie di potenze in $t - t_0$ con raggio di convergenza positivo. Un punto che non è ordinario è un punto singolare.
:::

::: lean def:frob-ordinary-point
:::

Per un'equazione $P(t) y'' + Q(t) y' + R(t) y = 0$ a coefficienti polinomiali dividiamo per $P$. Un punto con $P(t_0) \ne 0$ è ordinario, poiché $Q/P$ e $R/P$ sono allora [[analytic-function|funzioni analitiche]] in $t_0$. Uno zero di $P$ è in generale un punto singolare. Per l'equazione di Legendre $(1 - t^2) y'' - 2t y' + 2y = 0$ dell'@ex:lvar-legendre i punti $\pm 1$ sono singolari e tutti gli altri punti sono ordinari.

## Convergenza con le maggioranti

La dimostrazione funziona per i sistemi $\mathbf{x}' = A(t) \mathbf{x}$, che contengono l'@eq:frob-second-order come sistema associato con $\mathbf{x} = (y, y')$ e
$$ A(t) = \begin{pmatrix} 0 & 1 \\ -q(t) & -p(t) \end{pmatrix} . $$
Una funzione a valori matrici $A(t) = \sum_m A_m t^m$ con matrici $A_m$ è una serie di potenze in ogni elemento. Una serie $\mathbf{x}(t) = \sum_k \mathbf{x}_k t^k$ risolve il sistema esattamente quando
$$ (k + 1) \, \mathbf{x}_{k+1} = \sum_{j=0}^{k} A_{k-j} \mathbf{x}_j , \qquad k \ge 0 , $$ {#eq:frob-system-recurrence}
per lo stesso confronto tra coefficienti.

::: theorem thm:frob-analytic (Soluzioni in un punto ordinario)
Supponiamo che $A(t) = \sum_{m \ge 0} A_m t^m$ converga per $|t| < R$. Per ogni $\mathbf{x}_0 \in \mathbb{R}^n$ i vettori $\mathbf{x}_k$ dell'@eq:frob-system-recurrence definiscono una serie $\mathbf{x}(t) = \sum_k \mathbf{x}_k t^k$ che converge per $|t| < R$, e $\mathbf{x}$ è la soluzione di $\mathbf{x}' = A(t) \mathbf{x}$, $\mathbf{x}(0) = \mathbf{x}_0$, su $(-R, R)$. In particolare, sia $0$ un punto ordinario dell'@eq:frob-second-order e siano le serie di $p$ e $q$ convergenti per $|t| < R$. Allora ogni soluzione dell'@eq:frob-second-order è la somma della sua serie di Taylor su $(-R, R)$, con i coefficienti dell'@eq:frob-recurrence.
:::

::: proof
Fissiamo $r$ con $0 < r < R$. La serie $\sum_m A_m r^m$ converge, quindi i suoi termini sono limitati: $\lVert A_m \rVert \le M r^{-m}$ per ogni $m$ e per un opportuno $M$. Definiamo i numeri $c_k$ ponendo $c_0 = \lVert \mathbf{x}_0 \rVert$ e
$$ (k + 1) \, c_{k+1} = M \sum_{j=0}^{k} r^{-(k-j)} c_j . $$
Per induzione su $k$, $\lVert \mathbf{x}_k \rVert \le c_k$: il passo segue dall'@eq:frob-system-recurrence e dalla disuguaglianza triangolare. Sia ora $C(t) = c_0 (1 - t/r)^{-Mr}$. La sua derivata logaritmica è $C'/C = M/(1 - t/r) = M \sum_{m} r^{-m} t^m$, quindi $C' = M \big( \sum_m r^{-m} t^m \big) C$. Confrontando i coefficienti si vede che i coefficienti di Taylor di $C$ soddisfano la relazione di ricorrenza dei $c_k$, con lo stesso $c_0$. Quindi i $c_k$ sono i coefficienti della [[binomial-series|serie binomiale]] di $c_0 (1 - t/r)^{-Mr}$, che converge per $|t| < r$. Allora $\sum_k \mathbf{x}_k t^k$ converge assolutamente per $|t| < r$, per confronto.

All'interno del suo [[radius-of-convergence|raggio di convergenza]] la serie si può derivare termine a termine, e $A(t) \mathbf{x}(t)$ è il prodotto di Cauchy di due serie assolutamente convergenti. Quindi l'@eq:frob-system-recurrence dice che $\mathbf{x}' = A \mathbf{x}$ per $|t| < r$. Poiché $r < R$ era arbitrario, la serie converge e risolve il sistema su $(-R, R)$. Per l'unicità del @thm:exu-picard-lindelof è la soluzione con $\mathbf{x}(0) = \mathbf{x}_0$. Per il sistema associato, il primo elemento di $\mathbf{x}$ è $y$, i cui coefficienti soddisfano l'@eq:frob-recurrence.
:::

I numeri $c_k$ formano una maggiorante degli $\mathbf{x}_k$. Il metodo delle maggioranti sostituisce il problema con uno a coefficienti maggiori che si può risolvere in forma chiusa. La dimostrazione dà più della convergenza: maggiora $\lVert \mathbf{x}(t) \rVert$ con $C(|t|)$, che esplode solo per $|t| = r$.

::: example ex:frob-radius (Il raggio può essere minore dell'intervallo)
L'equazione $y'' + \frac{1}{1 + t^2} \, y = 0$ ha un coefficiente continuo su $\mathbb{R}$, quindi tutte le soluzioni esistono su $\mathbb{R}$ per il @thm:lvar-global. La serie $\frac{1}{1 + t^2} = \sum_m (-1)^m t^{2m}$ ha raggio $1$, e il @thm:frob-analytic garantisce la convergenza delle soluzioni solo per $|t| < 1$. Ogni punto $t_0 \in \mathbb{R}$ è ordinario, quindi le soluzioni sono analitiche su $\mathbb{R}$, ma la serie di Taylor in $0$ può non convergere oltre $1$. L'ostacolo sta negli zeri $\pm i$ di $1 + t^2$, fuori dalla retta reale. N5 spiega questo fenomeno con funzioni di variabile complessa.
:::

## Calcolo dei coefficienti

La relazione di ricorrenza @eq:frob-recurrence è un programma. Richiede circa $k$ operazioni per il coefficiente $a_{k+2}$, quindi $n$ coefficienti costano circa $n^2$ operazioni.

::: algorithm alg:frob-recurrence (Coefficienti di una soluzione in serie)
1. ingressi: i coefficienti $p_0, p_1, \dots$ e $q_0, q_1, \dots$, i valori $a_0 = y(0)$ e $a_1 = y'(0)$, il numero $n$ di coefficienti
2. per $k = 0, 1, \dots, n - 3$: poni $s = \sum_{j=0}^{k} \big( (j + 1) a_{j+1} p_{k-j} + a_j q_{k-j} \big)$ e $a_{k+2} = -s / \big( (k + 2)(k + 1) \big)$
3. restituisci $a_0, \dots, a_{n-1}$
:::

La funzione `Recurrence` del pacchetto `series`, in `examples/N4/series/series.go`, implementa il ciclo:

```go file=examples/N4/series/series.go region=recurrence
for k := 0; k+2 < n; k++ {
    s := 0.0
    for j := 0; j <= k; j++ {
        s += float64(j+1)*a[j+1]*coef(p, k-j) + a[j]*coef(q, k-j)
    }
    a[k+2] = -s / float64((k+2)*(k+1))
}
```

Per l'equazione di Airy $p = 0$ e $q = -t$. Con $60$ coefficienti e i valori iniziali di $\mathrm{Ai}$ dell'@ex:foe-airy, i test del pacchetto trovano $\mathrm{Ai}(1) = 0.135292416312881$ e $\mathrm{Ai}(-2) = 0.227407428201686$, con tutte le cifre corrette. La @fig:frob-partial-sums mostra le somme parziali confrontate con la soluzione ottenuta con il metodo di Runge-Kutta.

::: figure fig:frob-partial-sums {fig=n4-frob-partial-sums width=0.9}
Le somme parziali della serie di $\mathrm{Ai}$ fino ai gradi $6$, $12$ e $24$ (sottile, punteggiata, tratteggiata), confrontate con $\mathrm{Ai}$ ottenuta con il metodo di Runge-Kutta (continua), per $-8 \le t \le 3$. Ogni somma parziale è vicina a $\mathrm{Ai}$ vicino a $0$ e se ne allontana a una distanza che cresce con il grado. Le somme parziali di grado $6$, $12$ e $24$ restano entro $0.02$ da $\mathrm{Ai}$ fino a circa $t = -1.7$, $-2.8$ e $-4.5$.
:::

Per $|t|$ grande i termini della serie prima crescono e poi decrescono, con segni alternati per $t < 0$, e una somma di termini grandi con un risultato piccolo perde cifre in virgola mobile. Quindi la serie è buona vicino a $0$, e per valori lontani subentrano altri metodi: l'integrazione dell'equazione, oppure le forme asintotiche della @sec:frob-hermite-airy.

::: check chk:frob-ordinary
1. Trova i punti singolari di $t(1 - t) y'' + (1 - 2t) y' + y = 0$.
2. Usa l'@eq:frob-recurrence per trovare $a_2$, $a_3$ e $a_4$ per $y'' + t y' + y = 0$, e confronta con $e^{-t^2/2}$.
3. Quale raggio garantisce il @thm:frob-analytic per le soluzioni di $(4 - t^2) y'' + y = 0$ in $0$?
:::
