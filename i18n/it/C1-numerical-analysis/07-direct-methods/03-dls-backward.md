---
title: L'errore all'indietro dell'eliminazione
source: content/C1-numerical-analysis/07-direct-methods/03-dls-backward.md
source_hash: "fdb89670"
translator: agent
reviewed_by: ""
---

Risolvi $H_8 x = b$, dove $H_8$ è la matrice di Hilbert di ordine 8 con elementi $1/(i + j - 1)$ arrotondati in doppia precisione e $b$ è il vettore con tutte le componenti uguali a 1. L'eliminazione LU con pivoting parziale restituisce $\hat{x}$ con un errore relativo di circa $10^{-8}$: metà delle cifre è sbagliata. Eppure il residuo è piccolissimo. L'errore all'indietro $\lVert b - H_8 \hat{x} \rVert_\infty / (\lVert H_8 \rVert_\infty \lVert \hat{x} \rVert_\infty + \lVert b \rVert_\infty)$ è circa $4 \cdot 10^{-18}$, inferiore a $u$. Quindi $\hat{x}$ è la soluzione esatta di un sistema che differisce da quello memorizzato nell'ultimo bit, e le cifre perse derivano dal numero di condizionamento $\kappa_\infty(H_8) \approx 3.4 \cdot 10^{10}$, non dall'algoritmo. Questa sezione dimostra che questo è il comportamento generale dell'eliminazione, con il fattore di crescita come unico elemento che può rovinarlo.

## Il teorema di Wilkinson

Usiamo l'[[backward-error|errore all'indietro]] del Capitolo 1 nella forma componente per componente del @thm:dls-triangular-backward. Scrivi $\lvert M \rvert$ per la matrice dei valori assoluti degli elementi di $M$, e interpretiamo le disuguaglianze tra matrici elemento per elemento.

::: theorem thm:dls-wilkinson (Errore all'indietro dell'eliminazione di Gauss) {lean="none: the proof is long: an induction on the steps of elimination in the standard model of this library"}
Sia $A$ una matrice $n \times n$ con $3nu < 1$, e supponi che l'eliminazione in virgola mobile con gli scambi di riga $P$ arrivi alla fine con fattori calcolati $\hat{L}$ e $\hat{U}$. Allora
$$ \hat{L} \hat{U} = PA + \Delta A_1 , \qquad \lvert \Delta A_1 \rvert \le \gamma_n \lvert \hat{L} \rvert \lvert \hat{U} \rvert . $$
Se $\hat{x}$ è calcolato da $\hat{L}$ e $\hat{U}$ mediante sostituzione in avanti e all'indietro, allora
$$ (A + \Delta A) \hat{x} = b , \qquad \lvert \Delta A \rvert \le \gamma_{3n} P^{\mathsf T} \lvert \hat{L} \rvert \lvert \hat{U} \rvert . $$ {#eq:dls-wilkinson}
:::

::: proof
Gli scambi di riga sono esatti, quindi possiamo supporre che le righe di $A$ siano state scambiate prima e dimostrare il risultato per $PA$, che chiamiamo di nuovo $A$. Fissa $(i, j)$ con $i \le j$. L'eliminazione modifica l'elemento $a_{ij}$ nei passi $k = 1, \dots, i - 1$ secondo $s_k = \operatorname{fl}(s_{k - 1} - \operatorname{fl}(\hat{l}_{ik} \hat{u}_{kj}))$ con $s_0 = a_{ij}$, e poi $\hat{u}_{ij} = s_{i - 1}$. Questo è il calcolo di una riga della sostituzione in avanti senza la divisione finale. I passi della dimostrazione del @thm:dls-triangular-backward danno
$$ a_{ij} = \sum_{k < i} \hat{l}_{ik} \hat{u}_{kj} (1 + \theta_{k}) + \hat{u}_{ij} (1 + \theta_{i}) , $$
dove ogni $1 + \theta_k$ è un prodotto di al più $n$ fattori $1 + \delta$ con $\lvert \delta \rvert \le u$, quindi $\lvert \theta_k \rvert \le \gamma_n$ per il @lem:nla-gamma. Per $i > j$ l'elemento viene modificato nei passi $k < j$ e poi diviso: $\hat{l}_{ij} = \operatorname{fl}(s_{j - 1} / \hat{u}_{jj})$. Questa è una riga completa di sostituzione in avanti, e lo stesso ragionamento dà $a_{ij} = \sum_{k \le j} \hat{l}_{ik} \hat{u}_{kj} (1 + \theta_k)$ con $\lvert \theta_k \rvert \le \gamma_n$. In entrambi i casi $(\hat{L} \hat{U})_{ij} - a_{ij} = -\sum_k \hat{l}_{ik} \hat{u}_{kj} \theta_k$, che in modulo è al più $\gamma_n (\lvert \hat{L} \rvert \lvert \hat{U} \rvert)_{ij}$. Questo dimostra il primo enunciato.

Per la risoluzione, il @thm:dls-triangular-backward dà $(\hat{L} + \Delta L) \hat{y} = Pb$ e $(\hat{U} + \Delta U) \hat{x} = \hat{y}$ con $\lvert \Delta L \rvert \le \gamma_n \lvert \hat{L} \rvert$ e $\lvert \Delta U \rvert \le \gamma_n \lvert \hat{U} \rvert$. Quindi
$$ (\hat{L} + \Delta L)(\hat{U} + \Delta U) \hat{x} = (PA + \Delta A_1 + \hat{L} \Delta U + \Delta L \hat{U} + \Delta L \Delta U) \hat{x} = Pb . $$
I quattro termini di errore sono limitati da $(3 \gamma_n + \gamma_n^{2}) \lvert \hat{L} \rvert \lvert \hat{U} \rvert$. Con $t = nu$,
$$ 3 \gamma_n + \gamma_n^{2} = \frac{3t - 2t^{2}}{(1 - t)^{2}} \le \frac{3t}{1 - 3t} = \gamma_{3n} , $$
poiché il prodotto tra gli estremi dà $3t - 11t^{2} + 6t^{3} \le 3t - 6t^{2} + 3t^{3}$, cioè $3t^{3} \le 5t^{2}$, che vale per $t < 1$. Moltiplica per $P^{\mathsf T}$ per ottenere l'@eq:dls-wilkinson.
:::

La stima è espressa in termini dei fattori calcolati, quindi è un enunciato sulla grandezza dei loro elementi. Se $\lvert \hat{L} \rvert \lvert \hat{U} \rvert$ è della stessa dimensione di $\lvert A \rvert$, l'eliminazione è stabile all'indietro nel senso più forte. Se gli elementi sono cresciuti, la stima cresce con essi. Questo è il fattore di crescita della @sec:dls-pivoting.

::: corollary cor:dls-normwise (Errore all'indietro in norma) {lean="none: the proof needs the backward error of Gaussian elimination, which this library has not stated yet"}
Con il pivoting parziale, la soluzione del @thm:dls-wilkinson soddisfa $(A + \Delta A) \hat{x} = b$ con
$$ \lVert \Delta A \rVert_\infty \le \gamma_{3n} \, n^{2} \rho_n \lVert A \rVert_\infty , $$
dove $\rho_n$ è il fattore di crescita dell'eliminazione calcolata.
:::

::: proof
Il pivoting parziale dà $\lvert \hat{l}_{ij} \rvert \le 1$, quindi ogni somma di riga di $\lvert \hat{L} \rvert$ è al più $n$. Ogni elemento di $\hat{U}$ è un elemento di una delle matrici dell'eliminazione, quindi $\lvert \hat{u}_{ij} \rvert \le \rho_n \max \lvert a_{ij} \rvert \le \rho_n \lVert A \rVert_\infty$, e ogni somma di riga di $\lvert \hat{U} \rvert$ è al più $n \rho_n \lVert A \rVert_\infty$. La norma $\infty$ è la massima somma di riga, è la stessa per $M$ e $\lvert M \rvert$, non cambia sotto una permutazione delle righe ed è submoltiplicativa. Quindi $\lVert \Delta A \rVert_\infty \le \gamma_{3n} \cdot n \cdot n \rho_n \lVert A \rVert_\infty$.
:::

Il fattore $n^{2}$ corrisponde al caso peggiore; gli errori di arrotondamento di un calcolo lungo tendono a cancellarsi, e in pratica $\lVert \Delta A \rVert / \lVert A \rVert$ è un multiplo modesto di $u$ quando $\rho_n$ è piccolo. La vera difficoltà è $\rho_n$, e la @prop:dls-growth-bound dice che può essere $2^{n - 1}$.

## Dall'errore all'indietro all'errore in avanti

La stima dell'errore all'indietro si trasforma in una limitazione dell'errore in avanti mediante il teorema di perturbazione di A2. Poni $E = \Delta A$ e $e = 0$ nel @thm:man-perturbation:
$$ \frac{\lVert \hat{x} - x \rVert_\infty}{\lVert x \rVert_\infty} \le \frac{\kappa_\infty(A) \, \epsilon}{1 - \kappa_\infty(A) \, \epsilon} , \qquad \epsilon = \gamma_{3n} \, n^{2} \rho_n . $$
A parole: errore in avanti $\lesssim$ [[condition-number|numero di condizionamento]] $\times$ errore all'indietro. L'algoritmo controlla il secondo fattore; il primo appartiene al problema, e nessun algoritmo nella stessa precisione può eliminarlo.

La @fig:dls-backward mostra entrambi gli errori per matrici con un numero di condizionamento prefissato. L'errore all'indietro non dipende affatto da $\kappa$; l'errore in avanti cresce in proporzione a $\kappa$. La stima $\kappa u$ è realistica: per $\kappa \ge 10^{4}$ gli errori osservati si collocano sotto questo valore al più di tre potenze di dieci, e quasi sempre al più di una.

::: figure fig:dls-backward {fig=c1-dls-backward width=0.9}
Errore all'indietro (punti) e errore in avanti (cerchi vuoti) dell'eliminazione LU con pivoting parziale per matrici casuali $20 \times 20$ con $\kappa_2(A) = 1, 10, \dots, 10^{13}$, cinque matrici per ogni valore, in scala logaritmica sui due assi. L'errore all'indietro resta inferiore a $u \approx 1.1 \cdot 10^{-16}$ per ogni matrice. L'errore in avanti segue la linea tratteggiata $\kappa u$: resta inferiore a $20 \kappa u$, e per $\kappa \ge 10^{4}$ superiore a $\kappa u / 10^{3}$.
:::

Esempio: per la matrice $H_8$ dell'inizio, $\kappa_\infty u \approx 3.4 \cdot 10^{10} \cdot 1.1 \cdot 10^{-16} \approx 3.8 \cdot 10^{-6}$, e l'errore osservato $10^{-8}$ è minore.

Un caso contrario: un residuo piccolo non è prova di un errore piccolo. Per $H_8$ il residuo è al livello dell'arrotondamento, e l'errore è $10^{-8}$. Per una matrice mal condizionata il residuo misura solo l'errore all'indietro. Per conoscere l'errore in avanti serve una stima di $\kappa$, che LAPACK calcola dai fattori in $O(n^{2})$ flop [@higham2002, Capitolo 15].

::: pitfall pit:dls-residual
Un programma che controlla la propria risposta calcolando $b - A\hat{x}$ e trovandola piccola ha controllato l'algoritmo, non la risposta. Riporta il numero di condizionamento, o una sua stima, accanto alla soluzione.
:::

::: check chk:dls-backward
1. Perché la stima del @thm:dls-wilkinson è espressa con $\lvert \hat{L} \rvert \lvert \hat{U} \rvert$ e non con $\lvert A \rvert$?
2. Un sistema ha $\kappa_\infty(A) = 10^{6}$ e $\rho_n = 4$. Quante cifre corrette dà all'incirca l'eliminazione LU con pivoting parziale in doppia precisione?
3. Quale dei due errori nella @fig:dls-backward cambierebbe se usassimo il pivoting completo?
:::
