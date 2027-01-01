---
title: L'errore di interpolazione
source: content/C1-numerical-analysis/03-interpolation/04-itp-error.md
source_hash: "42f077e5"
translator: agent
reviewed_by: ""
---

Interpola $e^{x}$ nei cinque punti $0, \frac{1}{4}, \frac{1}{2}, \frac{3}{4}, 1$. L'errore massimo su $[0, 1]$ è $5.3 \cdot 10^{-5}$. Da dove viene questo numero e 20 punti farebbero meglio? La formula dell'errore risponde a entrambe le domande. Ha la stessa forma del resto di Taylor (@thm:taylor-lagrange), con il polinomio nodale al posto di $(x - a)^{n + 1}$.

## La formula dell'errore

::: theorem thm:itp-error (Errore dell'interpolazione polinomiale) {lean="none: the proof needs Rolle's theorem n + 1 times for the function of the error, and it is long"}
Sia $f \in C^{n + 1}[a, b]$, siano $x_0, \dots, x_n$ punti distinti di $[a, b]$ e sia $p_n \in \mathcal{P}_n$ il polinomio che interpola $f$ in quei punti. Per ogni $x \in [a, b]$ esiste un $\xi$ nel più piccolo intervallo che contiene $x$ e i nodi, tale che
$$ f(x) - p_n(x) = \frac{f^{(n + 1)}(\xi)}{(n + 1)!} \, \ell(x) . $$ {#eq:itp-error}
:::

::: proof
In un nodo entrambi i membri valgono $0$. Altrimenti aggiungi $x$ come nodo $x_{n + 1}$. Per la forma di Newton (@prop:itp-newton) l'interpolante in $x_0, \dots, x_n, x$ è $p_n(t) + f[x_0, \dots, x_n, x] \, \ell(t)$, e in $t = x$ vale $f(x)$. Quindi $f(x) - p_n(x) = f[x_0, \dots, x_n, x] \, \ell(x)$, e il @thm:itp-divided-mean sostituisce la differenza divisa con $f^{(n + 1)}(\xi)/(n + 1)!$.
:::

Prendendo i valori massimi su $[a, b]$ si ottiene la stima
$$ \lVert f - p_n \rVert_\infty \le \frac{\lVert f^{(n + 1)} \rVert_\infty}{(n + 1)!} \, \lVert \ell \rVert_\infty . $$ {#eq:itp-error-bound}
Il primo fattore dipende solo da $f$; il secondo dipende solo dai nodi. Un caso contrario: per $f(x) = \lvert x \rvert$ su $[-1, 1]$ il teorema non dice niente, poiché $f'$ non esiste in $0$. La @sec:itp-runge mostra che l'errore tende comunque a $0$ con nodi buoni, ma solo come $1/n$.

## Nodi equispaziati

::: proposition prop:itp-ell-equispaced (Il polinomio nodale per nodi equispaziati) {lean="none: the proof is long: a count of the factors of the node polynomial on each subinterval"}
Per i nodi $x_j = a + jh$, $j = 0, \dots, n$, con $h = (b - a)/n$, e $x \in [a, b]$,
$$ \lvert \ell(x) \rvert \le \frac{n! \, h^{n + 1}}{4} . $$
:::

::: proof
Sia $x \in [x_i, x_{i + 1}]$. Allora $\lvert (x - x_i)(x - x_{i + 1}) \rvert \le h^2/4$. Per $k < i$ si ha $\lvert x - x_k \rvert \le (i + 1 - k) h$, e per $k > i + 1$ si ha $\lvert x - x_k \rvert \le (k - i) h$. Quindi $\lvert \ell(x) \rvert \le \frac{h^2}{4} h^{n - 1} (i + 1)! \, (n - i)!$. Infine $(i + 1)! \, (n - i)! = (n + 1)!/\binom{n + 1}{i + 1} \le n!$, poiché il coefficiente binomiale è almeno $n + 1$.
:::

Per $e^{x}$ su $[0, 1]$ con $n = 4$, l'@eq:itp-error-bound e la proposizione danno $e/(4 \cdot 5 \cdot 4^{5}) = 1.3 \cdot 10^{-4}$, contro il valore vero $5.3 \cdot 10^{-5}$. Con $n = 19$ la stima è inferiore a $10^{-27}$: ogni derivata di $e^{x}$ è al più $e$, e $(n + 1)!$ vince. Per la funzione di Runge le derivate crescono come $n! \, 5^{n}$, e la stima tende all'infinito.

## Dove l'errore è grande

La stima della @prop:itp-ell-equispaced dipende da quel che succede vicino agli estremi. Al centro, $\lvert \ell \rvert$ è molto più piccola, come mostra la @fig:itp-node-polynomial per 12 nodi.

::: figure fig:itp-node-polynomial {fig=c1-itp-node-polynomial width=0.9}
Il valore assoluto $\lvert \ell(x) \rvert$ del polinomio nodale su $[-1, 1]$, in scala logaritmica, per 12 nodi equispaziati (in nero) e 12 punti di Chebyshev (in colore). Gli archi dei nodi equispaziati salgono da $3 \cdot 10^{-5}$ al centro a $6 \cdot 10^{-3}$ vicino agli estremi. L'arco più alto di Chebyshev, al centro, raggiunge $2^{-10} \approx 10^{-3}$, e gli archi si abbassano verso gli estremi.
:::

La teoria del potenziale rende precisa questa osservazione [@trefethen2019, Capitolo 12]. Per $n + 1$ nodi equispaziati in $[-1, 1]$ e $x$ fra due nodi, $\lvert \ell(x) \rvert$ si comporta come $e^{n \phi(x)}$ con
$$ \phi(x) = \frac{1}{2} \int_{-1}^{1} \log \lvert x - t \rvert \, dt = \frac{(1 + x) \log(1 + x) + (1 - x) \log(1 - x)}{2} - 1 . $$
Quindi $\phi(0) = -1$ e $\phi(\pm 1) = \log 2 - 1$: vicino agli estremi $\lvert \ell \rvert$ supera il valore al centro di un fattore vicino a $2^{n}$. La stessa formula con $x$ complesso dà la regione in cui $f$ deve essere analitica. L'interpolazione su nodi equispaziati converge in $x$ quando $f$ è analitica all'interno della curva di livello di $\phi$ per $x$. La funzione di Runge ha poli in $\pm i/5$, con $\phi(i/5) = \phi(0.7267)$. Quindi i suoi interpolanti convergono per $\lvert x \rvert < 0.7267$ e divergono oltre. Per i punti di Chebyshev il potenziale corrispondente è costante su $[-1, 1]$. Quindi nessun arco supera un altro di un fattore che cresce esponenzialmente con $n$, e $\lvert \ell(x) \rvert \le 2^{1 - n}$ ovunque.

::: pitfall pit:itp-error-unknown
La stima dell'@eq:itp-error-bound richiede $\lVert f^{(n + 1)} \rVert_\infty$, che di rado è nota. Non leggere un $\lVert \ell \rVert_\infty$ piccolo come un errore piccolo: le derivate di ordine $n + 1$ possono crescere più velocemente di $(n + 1)!$, come per la funzione di Runge.
:::

::: check chk:itp-error
1. Stima l'errore dell'interpolazione lineare di $f$ fra $x_0$ e $x_1 = x_0 + h$ con $\lVert f'' \rVert_\infty$.
2. Usa l'@eq:itp-error per stimare l'errore dell'interpolante quadratico di $\sin$ in $0, \frac{\pi}{4}, \frac{\pi}{2}$, con la @prop:itp-ell-equispaced.
3. Perché la formula dell'errore è esatta, con $f^{(n + 1)}$ costante, per $f \in \mathcal{P}_{n + 1}$?
:::
