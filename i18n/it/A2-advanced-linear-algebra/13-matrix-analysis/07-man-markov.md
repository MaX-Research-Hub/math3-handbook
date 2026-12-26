---
title: La velocità con cui una catena di Markov si mescola
source: content/A2-advanced-linear-algebra/13-matrix-analysis/07-man-markov.md
source_hash: "0e6868ef"
translator: agent
reviewed_by: ""
---

A1 ha dimostrato che $P^k x \to q$ per una catena regolare quando $P$ è diagonalizzabile. Ora il raggio spettrale dà la velocità per ogni catena regolare, senza condizioni su $P$. Come in A1, $P$ è stocastica, le sue colonne sono vettori di probabilità, e $q$ è lo stato stazionario. Scriviamo $\mathbf{1} = (1, \dots, 1)$, così che $\mathbf{1}^{\mathsf T} P = \mathbf{1}^{\mathsf T}$ e $\mathbf{1}^{\mathsf T} q = 1$.

::: theorem thm:man-markov-rate (La velocità di una catena di Markov) {lean="none: the proof needs the Perron-Frobenius theorem for primitive matrices and Gelfand's formula for the matrix Q, and it is long"}
Sia $P$ una matrice stocastica primitiva con stato stazionario $q$, e sia $\gamma$ il valore massimo in modulo di un autovalore di $P$ diverso dall'autovalore $1$, con $\gamma = 0$ per $n = 1$. Allora $\gamma < 1$, e posto $Q = P - q \mathbf{1}^{\mathsf T}$,
$$ P^k x - q = Q^k x, \qquad \lim_{k \to \infty} \lVert Q^k \rVert^{1/k} = \gamma , $$
per ogni vettore di probabilità $x$, ogni $k \ge 1$ e ogni norma operatore. Quindi $\lVert P^k x - q \rVert \le C_\varepsilon (\gamma + \varepsilon)^k$ per ogni $\varepsilon > 0$, con una costante $C_\varepsilon$.
:::

::: proof
Si ha $P q \mathbf{1}^{\mathsf T} = q \mathbf{1}^{\mathsf T}$ e $q \mathbf{1}^{\mathsf T} P = q \mathbf{1}^{\mathsf T}$, e $(q \mathbf{1}^{\mathsf T})^2 = q \mathbf{1}^{\mathsf T}$. Quindi $Q q \mathbf{1}^{\mathsf T} = 0$ e $q \mathbf{1}^{\mathsf T} Q = 0$. Nello sviluppo di $P^k = (Q + q \mathbf{1}^{\mathsf T})^k$ ogni prodotto misto è nullo, quindi $P^k = Q^k + q \mathbf{1}^{\mathsf T}$, e $P^k x = Q^k x + q$. Sia poi $W$ il sottospazio dei $v$ con $\mathbf{1}^{\mathsf T} v = 0$. Allora $\mathbb{C}^n$ è la somma diretta di $W$ e della retta generata da $q$. Sia $P$ che $Q$ mandano $W$ in $W$, e coincidono su $W$, mentre $Pq = q$ e $Qq = 0$. Quindi gli autovalori di $Q$ sono $0$ e quelli di $P$ ristretta a $W$, che sono gli autovalori di $P$ con una copia di $1$ rimossa. Per il @thm:man-perron-frobenius, $\rho(P) = 1$ è un autovalore semplice e ogni altro autovalore ha modulo minore di 1. Quindi $\rho(Q) = \gamma < 1$, e il @thm:man-gelfand dà il limite.
:::

Il numero $1 - \gamma$ è il divario spettrale della catena. Poiché $\gamma^k = e^{k \ln \gamma}$ e $-\ln \gamma \ge 1 - \gamma$, la distanza da $q$ si riduce di un fattore $e$ in circa $1 / (1 - \gamma)$ passi, quando i passi sono molti. Un divario piccolo significa mescolamento lento.

Come esempio, consideriamo la passeggiata pigra su un ciclo di $n$ stati. A ogni passo resta con probabilità $1/2$ e si sposta su ciascuno dei due vicini con probabilità $1/4$. Quindi $P = \frac12 I + \frac14 (C + C^{\mathsf T})$, dove $C$ è la permutazione ciclica di ordine $n$. Gli autovalori di $C$ sono le radici $n$-esime dell'unità $\omega^j$, quindi gli autovalori di $P$ sono
$$ \frac{1 + \cos(2\pi j / n)}{2}, \qquad j = 0, 1, \dots, n - 1 . $$
Qui $\gamma = (1 + \cos(2\pi/n))/2$, e il divario è $\sin^2(\pi / n) \approx \pi^2 / n^2$. Un ciclo lungo il doppio richiede circa quattro volte i passi, come mostra la @fig:man-mixing.

::: figure fig:man-mixing {fig=a2-man-mixing width=0.95}
La distanza $\lVert P^k e_1 - q \rVert_1$ per la passeggiata pigra su cicli di 8 e 16 stati, partendo dallo stato 1 e disegnata ogni cinque passi su scala logaritmica. Le linee tratteggiate sono $1.2 \gamma^k$, con $\gamma = 0.854$ per 8 stati e $0.962$ per 16. La passeggiata su 16 stati richiede circa quattro volte più passi per la stessa distanza.
:::

Senza pigrizia la passeggiata su un ciclo pari non si mescola mai. La passeggiata semplice ha l'autovalore $\cos \pi = -1$ quando $n$ è pari, la sua matrice è irriducibile ma non primitiva, e $P^k e_1$ si alterna tra gli stati pari e quelli dispari. Frobenius determinò la forma di tutte queste matrici: gli autovalori di modulo $r$ sono $r$ volte le radici dell'unità di un ordine $h$, il periodo del grafo [@frobenius1912; @seneta2006, Capitolo 1]. L'@exr:man-periodic dimostra una parte di questo. Una catena irriducibile ha comunque un solo stato stazionario, per l'@exr:man-steady-exists, ma $P^k x$ non converge necessariamente a esso. P1 tratta le catene di Markov dal punto di vista della probabilità, e il libro di D. Levin e Y. Peres [@levin2017] studia in profondità i tempi di mescolamento.

::: check chk:man-markov
1. La catena $P = \begin{bmatrix} 0.9 & 0.2 \\ 0.1 & 0.8 \end{bmatrix}$ parte da $x$. Dopo quanti passi si ha $\lVert P^k x - q \rVert$ al massimo $10^{-6}$ volte $\lVert x - q \rVert$?
2. Trova $\gamma$ per la passeggiata pigra su un ciclo di 4 stati.
3. Perché la passeggiata semplice su un ciclo di 4 stati non converge?
:::
