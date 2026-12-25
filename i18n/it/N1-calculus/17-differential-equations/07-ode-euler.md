---
title: Il metodo di Eulero
source: content/N1-calculus/17-differential-equations/07-ode-euler.md
source_hash: "0eb18e95"
translator: agent
reviewed_by: ""
---

Anche quando un'equazione non ha una formula risolutiva possiamo calcolare la soluzione. Il campo di direzioni indica la strada: dal punto iniziale segui il segmento del campo per un passo breve, poi segui il segmento nel nuovo punto, e così via.

::: definition def:euler-method (Metodo di Eulero)
Sia $f : D \to \mathbb{R}$, $(x_0, y_0) \in D$ e $h > 0$. Il **metodo di Eulero** con passo $h$ calcola i punti $x_k = x_0 + kh$ e i valori
$$ y_{k+1} = y_k + h\, f(x_k, y_k), \qquad k = 0, 1, 2, \dots , $$ {#eq:ode-euler-step}
purché $(x_k, y_k) \in D$. Il valore $y_k$ è l'approssimazione di $y(x_k)$, e la spezzata per i punti $(x_k, y_k)$ è la **poligonale di Eulero**.
:::

::: algorithm alg:euler-method (Metodo di Eulero)
1. dati: la funzione $f$, il punto iniziale $(x_0, y_0)$, il passo $h > 0$ e il numero di passi $n$
2. per $k = 0, 1, \dots, n - 1$: poni $x_k = x_0 + kh$ e $y_{k+1} = y_k + h f(x_k, y_k)$
3. restituisci $y_0, y_1, \dots, y_n$
:::

Il programma Go di questo capitolo fa esattamente questo.

```go file=examples/N1/euler/euler.go region=euler
for k := 0; k < n; k++ {
    x := x0 + float64(k)*h
    ys[k+1] = ys[k] + h*f(x, ys[k])
}
```

Per $y' = y$, $y(0) = 1$, un passo dà $y_{k+1} = (1 + h) y_k$, quindi $y_k = (1 + h)^k$. Con $h = 1/n$ il valore in $x = 1$ è $y_n = (1 + 1/n)^n$, che tende a $e$ per la @def:euler-number. Sono gli interessi dell'@ex:ode-interest, capitalizzati $n$ volte l'anno. La @fig:ode-euler-method mostra le poligonali di Eulero con tre passi diversi.

::: figure fig:ode-euler-method {fig=n1-euler-method width=0.8}
Poligonali di Eulero per $y' = y$, $y(0) = 1$ su $[0, 2]$ con i passi $h = 0.5$, $0.25$ e $0.1$, e la soluzione $e^x$ (a colori). In $x = 2$ danno $1.5^4 = 5.06$, $1.25^8 = 5.96$ e $1.1^{20} = 6.73$, contro $e^2 = 7.39$. Ogni poligonale sta sotto $e^x$, perché $1 + h < e^h$ e quindi $(1 + h)^k < e^{kh}$.
:::

## L'errore del metodo di Eulero

L'errore in $x_k$ ha due fonti. A ogni passo il metodo segue una retta, mentre la soluzione è curva: questo è l'errore locale. Inoltre, dal secondo passo in poi, il metodo usa la pendenza in $(x_k, y_k)$ al posto della pendenza in $(x_k, y(x_k))$, così gli errori dei passi precedenti si propagano. La condizione di Lipschitz controlla la seconda fonte.

::: proposition prop:euler-method-error (L'errore del metodo di Eulero)
Sia $f$ lipschitziana rispetto a $y$ con costante $L > 0$ su $[x_0, x_0 + T] \times \mathbb{R}$. Sia $y$ una soluzione dell'@eq:ode-ivp su $[x_0, x_0 + T]$ due volte derivabile, con $|y''| \le K$. Sia $h > 0$ e $nh \le T$. Allora i valori di Eulero soddisfano, per $k = 0, 1, \dots, n$,
$$ |y(x_k) - y_k| \le \frac{Kh}{2L} \left( e^{L(x_k - x_0)} - 1 \right) . $$ {#eq:ode-euler-bound}
:::

::: proof
Per il teorema di Taylor con il resto di Lagrange (@thm:taylor-lagrange), per ogni $k < n$ esiste un $\xi_k$ compreso tra $x_k$ e $x_{k+1}$ tale che
$$ y(x_{k+1}) = y(x_k) + h\, y'(x_k) + \tfrac12 h^2 y''(\xi_k) = y(x_k) + h f(x_k, y(x_k)) + \tau_k, \qquad |\tau_k| \le \tfrac12 K h^2 . $$
Sottraiamo l'@eq:ode-euler-step e poniamo $e_k = y(x_k) - y_k$. Allora $e_{k+1} = e_k + h\big( f(x_k, y(x_k)) - f(x_k, y_k) \big) + \tau_k$, e la condizione di Lipschitz dà
$$ |e_{k+1}| \le (1 + hL)\, |e_k| + \tfrac12 K h^2 . $$
Poiché $e_0 = 0$, per induzione su $k$ si ottiene
$$ |e_k| \le \tfrac12 K h^2 \sum_{j=0}^{k-1} (1 + hL)^j = \tfrac12 K h^2\, \frac{(1 + hL)^k - 1}{hL} = \frac{Kh}{2L} \big( (1 + hL)^k - 1 \big) . $$
Infine $1 + hL \le e^{hL}$, quindi $(1 + hL)^k \le e^{Lkh} = e^{L(x_k - x_0)}$.
:::

::: lean prop:euler-method-error
:::

Quindi in un punto fisso $x$ l'errore è al massimo una costante per $h$: se si dimezza il passo, la stima si dimezza. Un metodo con questa proprietà ha ordine 1. Per $y' = y$ su $[0, 1]$ si ha $L = 1$ e $|y''| = e^x \le e$, quindi la stima in $x = 1$ è $\tfrac12 e (e - 1)\, h = 2.34\, h$. L'errore effettivo è vicino a $\tfrac12 e\, h = 1.36\, h$.

## Il metodo di Heun

Il metodo di Eulero usa solo la pendenza all'estremo sinistro di ogni passo. Il metodo di Heun fa prima un passo di Eulero per stimare l'estremo destro, poi avanza con la media delle pendenze ai due estremi. È la regola dei trapezi del Capitolo 13 per l'integrale dell'@eq:ode-integral-equation.

::: algorithm alg:heun-method (Metodo di Heun)
1. dati: la funzione $f$, il punto iniziale $(x_0, y_0)$, il passo $h > 0$ e il numero di passi $n$
2. per $k = 0, 1, \dots, n - 1$:
3. $\quad$ poni $s_1 = f(x_k, y_k)$ e $s_2 = f(x_k + h, y_k + h s_1)$
4. $\quad$ poni $y_{k+1} = y_k + \tfrac12 h (s_1 + s_2)$
5. restituisci $y_0, y_1, \dots, y_n$
:::

```go file=examples/N1/euler/euler.go region=heun
for k := 0; k < n; k++ {
    x := x0 + float64(k)*h
    s1 := f(x, ys[k])             // the slope at the left end
    s2 := f(x+h, ys[k]+h*s1)      // the slope at the Euler guess for the right end
    ys[k+1] = ys[k] + h*(s1+s2)/2 // step with the mean slope
}
```

L'errore del metodo di Heun in un punto fisso $x$ è al massimo una costante per $h^2$, se $f$ è abbastanza regolare. La dimostrazione segue quella della @prop:euler-method-error, con un errore locale dell'ordine di $h^3$. I test dell'esempio calcolano entrambi i metodi per $y' = y$, $y(0) = 1$, e stampano l'errore in $x = 1$ per $h = 1/n$. L'esecuzione è su un server Linux con Go 1.26:

| $n$ | $h$ | Errore di Eulero | rapporto | Errore di Heun | rapporto |
| --- | --- | --- | --- | --- | --- |
| 10 | 0.1 | $1.2454 \times 10^{-1}$ | | $4.2010 \times 10^{-3}$ | |
| 20 | 0.05 | $6.4984 \times 10^{-2}$ | 1.916 | $1.0908 \times 10^{-3}$ | 3.851 |
| 40 | 0.025 | $3.3218 \times 10^{-2}$ | 1.956 | $2.7788 \times 10^{-4}$ | 3.925 |
| 640 | 0.0015625 | $2.1206 \times 10^{-3}$ | 1.997 | $1.1048 \times 10^{-6}$ | 3.995 |
| 1280 | 0.00078125 | $1.0611 \times 10^{-3}$ | 1.999 | $2.7636 \times 10^{-7}$ | 3.998 |

La tabella omette le righe relative a $n = 80, 160, 320$. Il rapporto è l'errore con passo $2h$ diviso per l'errore con passo $h$. Tende a 2 per il metodo di Eulero e a 4 per quello di Heun. Per $n = 1280$ il programma stampa $n \cdot \text{errore} = 1.3582$ per Eulero, contro $e/2 = 1.3591$, e $n^2 \cdot \text{errore} = 0.4528$ per Heun, contro $e/6 = 0.4530$. La @fig:ode-euler-error mostra gli stessi errori su scale logaritmiche, dove stanno su rette con pendenze 1 e 2.

::: figure fig:ode-euler-error {fig=n1-euler-error width=0.8}
L'errore in $x = 1$ per $y' = y$, $y(0) = 1$, in funzione del passo $h$, su scale logaritmiche: metodo di Eulero (punti pieni) e metodo di Heun (punti vuoti, a colori), per $h = 0.1 \cdot 2^{-j}$, $j = 0, \dots, 7$. Le rette tratteggiate hanno pendenze 1 e 2. Per guadagnare una cifra decimale esatta, Eulero richiede 10 volte più passi, Heun circa 3.2 volte più passi.
:::

L'equazione logistica $y' = y(1 - y)$, $y(0) = 0.1$ dà lo stesso quadro. Il valore esatto è $y(4) = 0.858486$. Con $h = 0.1$ la stessa esecuzione ha stampato gli errori $1.96 \times 10^{-3}$ per Eulero e $3.46 \times 10^{-4}$ per Heun, e con $h = 0.01$ gli errori $1.84 \times 10^{-4}$ e $3.49 \times 10^{-6}$.

Ogni passo aggiunge inoltre un errore di arrotondamento di circa $10^{-16}$ in `float64`. Per $y' = y$ anche $n = 10^9$ passi danno l'errore $1.359 \times 10^{-9}$ in $x = 1$, pari a $\tfrac12 e h$ con quattro cifre significative, quindi qui l'arrotondamento non conta ancora.

::: pitfall pit:ode-euler-unstable (Un passo piccolo non basta)
Per $y' = -20y$, $y(0) = 1$, la soluzione $e^{-20x}$ decade rapidamente. Il metodo di Eulero dà $y_k = (1 - 20h)^k$. Con $h = 0.125$ si ha $(-1.5)^k$, che oscilla e cresce: $y_{8} = 25.6$ in $x = 1$, dove la soluzione è $2 \times 10^{-9}$. I valori decrescono solo per $h < 0.1$. La stima dell'errore @eq:ode-euler-bound resta valida, ma con $L = 20$ il suo fattore $e^{20}$ la rende inutile. Equazioni di questo tipo si dicono **rigide** e richiedono altri metodi (@exr:ode-euler-stability).
:::

::: check chk:ode-euler
1. Esegui due passi di Eulero con $h = 0.5$ per $y' = x + y$, $y(0) = 1$, e confronta con la soluzione $y = 2e^x - x - 1$ in $x = 1$.
2. Dimostra che un passo del metodo di Heun per $y' = y$ dà $y_1 = 1 + h + h^2/2$, e confronta con $e^h$.
3. Di quale fattore devi ridurre $h$ per guadagnare una cifra esatta con il metodo di Eulero? E con il metodo di Heun?
:::
