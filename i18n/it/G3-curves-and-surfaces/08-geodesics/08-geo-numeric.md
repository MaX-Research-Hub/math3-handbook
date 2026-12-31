---
title: Le geodetiche al computer
source: content/G3-curves-and-surfaces/08-geodesics/08-geo-numeric.md
source_hash: "2f36c01f"
translator: agent
reviewed_by: ""
---

Salvo sulle superfici più semplici, le equazioni delle geodetiche non hanno soluzione in forma chiusa. Un computer le risolve passo per passo, e lo stesso metodo trasporta i vettori parallelamente. Il problema più difficile è trovare una geodetica tra due punti dati. Lo risolviamo con il metodo di tiro: cambiamo la velocità iniziale finché la geodetica colpisce il bersaglio.

## Integrazione delle equazioni

Con lo stato $\mathbf{y} = (u, v, u', v') \in \mathbb{R}^4$, il sistema dell'@eq:geo-equations è $\mathbf{y}' = \mathbf{f}(\mathbf{y})$, dove
$$ \mathbf{f}(u, v, u', v') = \Big( u', \ v', \ -\sum_{i, j} \Gamma^1_{ij}\,(x^i)'(x^j)', \ -\sum_{i, j} \Gamma^2_{ij}\,(x^i)'(x^j)' \Big) . $$ {#eq:geo-first-order}
Le somme sono su $i, j = 1, 2$, quindi il simbolo misto compare due volte, come $2\Gamma^k_{12}$ nell'@eq:geo-equations. Il programma ha bisogno dei simboli di Christoffel come funzione di $(u, v)$. Per una superficie di rotazione si ricavano dall'@eq:geo-revolution-symbols. Per una carta generale si ottengono dalla metrica con le differenze dell'@alg:egr-christoffel nel Capitolo 7.

```go file=examples/G3/geodesic/geodesic.go region=equations
// Rate is the right side of the geodesic equations written as a system of order one: the second derivative of
// the k-th coordinate is -Gamma^k_ij d^i d^j, summed over i and j, where d = (u', v') is the velocity.
func Rate(g Symbols, y State) State {
    gam := g(y[0], y[1])
    d := [2]float64{y[2], y[3]}
    var acc [2]float64
    for k := 0; k < 2; k++ {
        for i := 0; i < 2; i++ {
            for j := 0; j < 2; j++ {
                acc[k] -= gam[k][i][j] * d[i] * d[j]
            }
        }
    }
    return State{y[2], y[3], acc[0], acc[1]}
}
```

Risolviamo $\mathbf{y}' = \mathbf{f}(\mathbf{y})$ con il metodo classico di Runge-Kutta, come nella @sec:scv-numeric. Ha un errore dell'ordine di $h^4$ con passo $h$. Nel programma, `Integrate` esegue i passi dell'@alg:geo-integrate per un generico $\mathbf{f}$, e `Geodesic` lo applica a `Rate`.

::: algorithm alg:geo-integrate (Una geodetica con il metodo di Runge-Kutta)
Input: i simboli, uno stato iniziale $\mathbf{y}_0 = (u_0, v_0, u_0', v_0')$, un istante $T$ e un numero $n$ di passi.

1. Poni $h = T/n$.
2. Per $i = 0, 1, \dots, n - 1$, calcola $\mathbf{k}_1 = \mathbf{f}(\mathbf{y}_i)$, $\mathbf{k}_2 = \mathbf{f}(\mathbf{y}_i + h\mathbf{k}_1/2)$, $\mathbf{k}_3 = \mathbf{f}(\mathbf{y}_i + h\mathbf{k}_2/2)$ e $\mathbf{k}_4 = \mathbf{f}(\mathbf{y}_i + h\mathbf{k}_3)$, e poni $\mathbf{y}_{i+1} = \mathbf{y}_i + h(\mathbf{k}_1 + 2\mathbf{k}_2 + 2\mathbf{k}_3 + \mathbf{k}_4)/6$.
3. Restituisci $\mathbf{y}_0, \dots, \mathbf{y}_n$.
:::

::: lean alg:geo-integrate
:::

I test confrontano il programma con risultati che conosciamo. Sulla sfera unitaria, la geodetica da $(u, v) = (0, 0)$ con velocità unitaria $(\cos 0.7, \sin 0.7)$ è una circonferenza massima per la @prop:geo-sphere. Su $0 \le t \le 2.5$ con $2500$ passi l'errore massimo nello spazio è $2.9 \times 10^{-14}$. Sul toro con $A = 2$ e $R = 0.8$, le costanti di Clairaut di tre geodetiche restano costanti entro circa $10^{-14}$ fino al tempo $40$, come dice il @thm:geo-clairaut. Con i simboli ottenuti dalle differenze della metrica, una geodetica dopo il tempo $5$ arriva a distanza $9.3 \times 10^{-7}$ da quella con i simboli esatti.

## Il metodo di tiro

Per trovare una geodetica da $\mathbf{p} = \mathbf{x}(p_1, p_2)$ a $\mathbf{q} = \mathbf{x}(q_1, q_2)$, sia $\mathbf{e}(\mathbf{w})$ il punto, nella carta, al tempo $1$ della geodetica da $\mathbf{p}$ con velocità iniziale $\mathbf{w} = (u_0', v_0')$. Risolviamo le due equazioni $\mathbf{F}(\mathbf{w}) = \mathbf{e}(\mathbf{w}) - (q_1, q_2) = \mathbf{0}$ nelle due incognite con il [[newton-method|metodo di Newton]]. Quando $\mathbf{q}$ è vicino a $\mathbf{p}$, l'ipotesi iniziale $\mathbf{w} = (q_1 - p_1, q_2 - p_2)$ è buona, poiché $\exp_{\mathbf{p}}$ è vicina all'identità intorno a $\mathbf{0}$ per il @thm:geo-exp-diffeo.

::: algorithm alg:geo-shooting (Una geodetica tra due punti con il metodo di tiro)
Input: i simboli, i punti $(p_1, p_2)$ e $(q_1, q_2)$ nella carta, un'ipotesi iniziale $\mathbf{w}$, il numero $n$ di passi, un passo $\delta$ per le differenze, una tolleranza e un numero massimo di iterazioni.

1. Calcola $\mathbf{F}(\mathbf{w})$ con l'@alg:geo-integrate, dallo stato $(p_1, p_2, w_1, w_2)$ al tempo $1$.
2. Se $\lVert \mathbf{F}(\mathbf{w}) \rVert$ è minore della tolleranza, oppure le iterazioni sono finite, restituisci $\mathbf{w}$ e $\lVert \mathbf{F}(\mathbf{w}) \rVert$.
3. Per $j = 1, 2$, forma la $j$-esima colonna della matrice $J$ di $\mathbf{F}'(\mathbf{w})$ come $(\mathbf{F}(\mathbf{w} + \delta\mathbf{e}_j) - \mathbf{F}(\mathbf{w} - \delta\mathbf{e}_j))/(2\delta)$.
4. Sostituisci $\mathbf{w}$ con $\mathbf{w} - J^{-1}\mathbf{F}(\mathbf{w})$ e torna al passo 1.
:::

::: lean alg:geo-shooting
:::

La funzione `Shoot` del programma esegue questi passi. Il test tira sul toro con $A = 2$ e $R = 0.8$ da $\mathbf{p} = \mathbf{x}(0, 0.3)$ a $\mathbf{q} = \mathbf{x}(1.5, 2.0)$, con $400$ passi e $\delta = 10^{-6}$. L'ipotesi iniziale $\mathbf{w} = (1.5, 1.7)$ non è buona, e il primo passo di Newton va troppo lontano, fino a $(0.0147, 14.32)$, ma dopo sette passi si ferma a $\mathbf{w} = (0.687829470, 3.442596155)$, e la geodetica manca $\mathbf{q}$ di $6.7 \times 10^{-15}$ nella carta. La sua lunghezza è la velocità $\sqrt{E u_0'^2 + G v_0'^2} = 3.346648$. La @fig:geo-shooting mostra i tentativi e l'errore. Negli ultimi passi il numero di cifre esatte raddoppia circa a ogni passo, come ci aspettiamo dal metodo di Newton vicino a una radice semplice.

::: figure fig:geo-shooting {fig=g3-geo-shooting width=1.0}
Il metodo di tiro sul toro con $A = 2$ e $R = 0.8$ da $\mathbf{p} = \mathbf{x}(0, 0.3)$ a $\mathbf{q} = \mathbf{x}(1.5, 2.0)$. (a) Le geodetiche su $[0, 1]$ con le velocità iniziali provate dal metodo di Newton, a partire dall'ipotesi $\mathbf{w} = \mathbf{q} - \mathbf{p}$ nella carta. L'ultima colpisce $\mathbf{q}$. (b) L'errore nella carta su una scala di potenze di $10$, in funzione del passo del metodo di Newton. Il computer ha verificato che il metodo termina al valore del programma Go entro $10^{-8}$, con un errore inferiore a $10^{-12}$.
:::

Il tiro trova una geodetica, non la più breve. I punti del toro sono uniti da infinite geodetiche, che avvolgono il tubo o l'asse in modi diversi, e l'ipotesi iniziale decide quale trova il metodo di Newton. Se l'ipotesi è lontana, il metodo può anche non convergere (@exr:geo-shooting-compute).

## Il trasporto parallelo

Il sistema dell'@eq:geo-transport-system per un campo parallelo lungo una curva assegnata $(u(t), v(t))$ è lineare in $(a, b)$, e lo stesso metodo di Runge-Kutta lo risolve. Mettiamo il tempo nello stato, così `Integrate` si applica senza modifiche. La funzione `Transport` del programma fa questo.

::: algorithm alg:geo-transport (Trasporto parallelo lungo una curva)
Input: i simboli, una curva $c(t) = (u(t), v(t))$ con la sua derivata, le componenti $(a_0, b_0)$ di un vettore tangente nella base $\mathbf{x}_u$, $\mathbf{x}_v$ in $c(0)$, un istante $T$ e un numero $n$ di passi.

1. Poni $\mathbf{f}(t, 0, a, b) = (1, 0, r_1, r_2)$, dove $r_k = -\sum_{i, j} \Gamma^k_{ij}(c(t))\,c_i'(t)\,w_j$ con $w = (a, b)$.
2. Risolvi $\mathbf{y}' = \mathbf{f}(\mathbf{y})$ da $(0, 0, a_0, b_0)$ con l'@alg:geo-integrate sul tempo $T$ con $n$ passi.
3. Restituisci le ultime due componenti di $\mathbf{y}_n$.
:::

::: lean alg:geo-transport
:::

Il test trasporta il versore $\mathbf{x}_u/\lVert \mathbf{x}_u \rVert$ lungo i paralleli della sfera unitaria, con $4000$ passi, e confronta il risultato con l'@eq:geo-latitude-rotation. Per $v_0 = 0.3$, $\pi/6$ e $1.2$ l'errore è al massimo $2.2 \times 10^{-13}$. Per $v_0 = \pi/6$ alla fine il vettore diventa il suo opposto.

Il programma del Capitolo 9 trasporta vettori nello spazio, con $\mathbf{w}' = -\langle \mathbf{w}, \mathbf{N}' \rangle\,\mathbf{N}$, senza simboli di Christoffel. Un test confronta i due programmi. Tutti e due trasportano $\mathbf{x}_u/\lVert \mathbf{x}_u \rVert$ una volta lungo la circonferenza di raggio $0.5$ e centro $(0.4, 0.7)$ nella carta del toro. Ruotano il vettore dello stesso angolo $0.582128125$, con una differenza di $3.8 \times 10^{-12}$. Il teorema di Gauss-Bonnet locale del Capitolo 9 spiega questo angolo: è l'integrale di $K$ sulla regione racchiusa dalla curva.

::: check chk:geo-numeric
1. Quante valutazioni dei simboli richiede un passo dell'@alg:geo-integrate? Quante richiede un'iterazione dell'@alg:geo-shooting, con $n$ passi per geodetica?
2. Perché la velocità $\sqrt{E u'^2 + 2F u'v' + G v'^2}$ di una geodetica calcolata è un buon test del programma?
3. Usiamo il metodo di tiro da $\mathbf{p}$ a $\mathbf{q} = \mathbf{p}$ con l'ipotesi iniziale $\mathbf{w} = \mathbf{0}$: che cosa restituisce il metodo di Newton, e che geodetica è?
:::
