---
title: Il metodo di Newton
source: content/N1-calculus/13-numerical/04-num-newton.md
source_hash: "943d99be"
translator: agent
reviewed_by: ""
---

Il metodo di Newton usa la derivata. Vicino a un punto $x_n$ il grafico di una funzione derivabile $f$ è vicino alla sua retta tangente (@def:tangent-line)
$$ y = f(x_n) + f'(x_n)(x - x_n) , $$
e la retta tangente incontra l'asse in un punto quando $f'(x_n) \ne 0$. Quel punto è l'approssimazione successiva, come mostra la @fig:num-newton-tangents.

::: definition def:newton-iteration (Il metodo di Newton)
Sia $f$ derivabile su un intervallo. **Il metodo di Newton** per $f(x) = 0$ parte da un punto $x_0$ e pone
$$ x_{n+1} = x_n - \frac{f(x_n)}{f'(x_n)} , \qquad n = 0, 1, 2, \ldots $$ {#eq:num-newton}
purché $f'(x_n) \ne 0$. È l'iterazione di punto fisso di $N(x) = x - f(x)/f'(x)$.
:::

::: figure fig:num-newton-tangents {fig=n1-newton-tangents width=1.0}
Il metodo di Newton per $f(x) = x^3 - x - 1$ partendo da $x_0 = 2$. In ogni pannello la retta tangente in $(x_n, f(x_n))$ incontra l'asse in $x_{n+1}$: $x_1 = 1.5455$, $x_2 = 1.3596$, $x_3 = 1.3258$. Ogni pannello è un ingrandimento del precedente.
:::

Partendo da $x_0 = 1.5$ il programma di questa sezione stampa $n$, $x_n$ e $\lvert x_n - p \rvert$:

```text
0  1.5000000000000000  1.8e-01
1  1.3478260869565217  2.3e-02
2  1.3252003989509069  4.8e-04
3  1.3247181739990537  2.2e-07
4  1.3247179572447898  4.4e-14
5  1.3247179572447461  0.0e+00
```

Il numero di cifre esatte raddoppia a ogni passo: è la convergenza quadratica (@def:order-of-convergence). Il metodo di bisezione ha bisogno di 52 passi per ottenere il risultato del passo 5.

::: example ex:num-heron-newton (L'iterazione di Erone è il metodo di Newton)
Per $f(x) = x^2 - c$ con $c > 0$, l'@eq:num-newton diventa
$$ x_{n+1} = x_n - \frac{x_n^2 - c}{2 x_n} = \frac12 \Bigl( x_n + \frac{c}{x_n} \Bigr) , $$
che è l'iterazione di Erone del Capitolo 3 (@alg:cpl-heron).
:::

Il teorema di Taylor spiega il raddoppio: in $p$ la retta tangente in $x_n$ si discosta dal grafico di una quantità dell'ordine di $(x_n - p)^2$.

::: theorem thm:newton-quadratic (Convergenza quadratica del metodo di Newton)
Sia $f$ due volte derivabile su $I = [p - r, p + r]$ con $f(p) = 0$, e siano $m > 0$ e $M_2$ costanti tali che
$$ \lvert f'(x) \rvert \ge m \quad\text{e}\quad \lvert f''(x) \rvert \le M_2 \qquad \text{per ogni } x \in I . $$
Poni $K = M_2/(2m)$. Se $x_0 \in I$ e $K \lvert x_0 - p \rvert < 1$, allora tutte le iterate di Newton appartengono a $I$, convergono a $p$ e i loro errori $e_n = x_n - p$ soddisfano
$$ \lvert e_{n+1} \rvert \le K e_n^2 \qquad\text{e}\qquad K \lvert e_n \rvert \le (K \lvert e_0 \rvert)^{2^n} . $$ {#eq:num-newton-quadratic}
:::

::: proof
Supponiamo che $x_n \in I$ e $K \lvert e_n \rvert < 1$. Il teorema di Taylor con il resto di Lagrange (@thm:taylor-lagrange), di ordine 1 in $x_n$, dà un $\xi$ compreso tra $x_n$ e $p$ tale che
$$ 0 = f(p) = f(x_n) + f'(x_n)(p - x_n) + \frac{f''(\xi)}{2} (p - x_n)^2 . $$
Dividiamo per $f'(x_n)$, che non è zero, e usiamo l'@eq:num-newton:
$$ x_{n+1} - p = x_n - \frac{f(x_n)}{f'(x_n)} - p = \frac{f''(\xi)}{2 f'(x_n)} (x_n - p)^2 . $$ {#eq:num-newton-error}
Poiché $\xi$ e $x_n$ appartengono a $I$, si ha $\lvert e_{n+1} \rvert \le K e_n^2$. Inoltre $\lvert e_{n+1} \rvert \le (K \lvert e_n \rvert) \lvert e_n \rvert < \lvert e_n \rvert \le r$, quindi $x_{n+1} \in I$, e $K \lvert e_{n+1} \rvert \le (K \lvert e_n \rvert)^2 < 1$. Per induzione tutte le iterate appartengono a $I$, e $K \lvert e_n \rvert \le (K \lvert e_0 \rvert)^{2^n}$. Poiché $K \lvert e_0 \rvert < 1$, il membro di destra tende a 0, quindi $x_n \to p$.
:::

::: lean thm:newton-quadratic
:::

Per $f(x) = x^3 - x - 1$ prendi $r = 0.12$, quindi $I \subseteq [1.2, 1.45]$. Su questo intervallo $f'(x) = 3x^2 - 1 \ge 3.32 = m$ e $f''(x) = 6x \le 8.7 = M_2$, quindi $K = 8.7/6.64 \approx 1.31$. Partendo da $x_0 = 1.4$ si ha $\lvert e_0 \rvert = 0.0753$ e $K \lvert e_0 \rvert = 0.0986 < 1$. Il teorema promette $\lvert e_2 \rvert \le 7.2 \cdot 10^{-5}$ e $\lvert e_3 \rvert \le 6.8 \cdot 10^{-9}$; gli errori calcolati sono $2.1 \cdot 10^{-5}$ e $4.2 \cdot 10^{-10}$. Per l'@eq:num-newton-error, $e_{n+1}/e_n^2 \to f''(p)/(2 f'(p)) \approx 0.932$.

Il teorema è locale: non dice come trovare un punto iniziale abbastanza vicino a $p$. Per una funzione convessa e crescente va bene qualsiasi punto iniziale a destra della radice.

::: proposition prop:num-newton-convex (Il metodo di Newton per una funzione convessa e crescente)
Sia $f$ due volte derivabile su $[a, b]$ con $f' > 0$ e $f'' \ge 0$, e sia $p \in [a, b]$ con $f(p) = 0$. Allora per ogni $x_0 \in [p, b]$ le iterate di Newton decrescono e convergono a $p$.
:::

::: proof
Sia $x_n \in [p, b]$. Allora $f(x_n) \ge f(p) = 0$ e $f'(x_n) > 0$, quindi $x_{n+1} \le x_n$. Per il @thm:taylor-lagrange esiste un $\xi$ compreso tra $p$ e $x_n$ tale che $0 = f(p) = f(x_n) + f'(x_n)(p - x_n) + f''(\xi)(p - x_n)^2/2 \ge f(x_n) + f'(x_n)(p - x_n)$. Dividiamo per $f'(x_n)$ e otteniamo $p - x_n + f(x_n)/f'(x_n) \le 0$, cioè $x_{n+1} \ge p$. Quindi le iterate decrescono e restano in $[p, b]$. Per il @thm:monotone-convergence hanno un limite $q \in [p, b]$. Poiché $f$ e $f'$ sono continue, il @cor:cont-sequential applicato a $x_{n+1} = x_n - f(x_n)/f'(x_n)$ dà $q = q - f(q)/f'(q)$, cioè $f(q) = 0$. Poiché $f$ è strettamente crescente, $q = p$.
:::

Per $x^3 - x - 1$ su $[1, 2]$ si ha $f'(x) \ge 2$ e $f''(x) = 6x > 0$, quindi va bene ogni punto iniziale in $[p, 2]$. La proposizione seguente dà la regola di arresto del programma.

::: proposition prop:num-newton-stop (L'ultimo passo limita l'errore)
Nelle ipotesi del @thm:newton-quadratic, se $K \lvert e_n \rvert \le \tfrac12$ allora
$$ \lvert x_n - p \rvert \le 2 \lvert x_{n+1} - x_n \rvert \qquad\text{e}\qquad \lvert x_{n+1} - p \rvert \le 4 K \lvert x_{n+1} - x_n \rvert^2 . $$
:::

::: proof
Per la disuguaglianza triangolare e l'@eq:num-newton-quadratic, $\lvert e_n \rvert \le \lvert x_{n+1} - x_n \rvert + \lvert e_{n+1} \rvert \le \lvert x_{n+1} - x_n \rvert + (K \lvert e_n \rvert) \lvert e_n \rvert \le \lvert x_{n+1} - x_n \rvert + \lvert e_n \rvert/2$. Questo dà la prima stima. La seconda segue da $\lvert e_{n+1} \rvert \le K e_n^2$.
:::

::: algorithm alg:newton (Il metodo di Newton)
1. dati $f$ e $f'$, un punto iniziale $x$, una tolleranza $\tau > 0$ e un limite di passi $N$
2. per $n = 1, 2, \ldots, N$
3. | se $f'(x) = 0$ segnala una tangente piatta e fermati
4. | poni $y = x - f(x)/f'(x)$ e $s = \lvert y - x \rvert$
5. | poni $x = y$
6. | se $s \le \tau$ restituisci $x$
7. segnala che è stato raggiunto il limite $N$
:::

La versione Go si ferma anche quando un passo produce un valore che non è un numero finito.

```go file=examples/N1/newton/newton.go region=newton
x = x0
for n = 1; n <= maxSteps; n++ {
    d := df(x)
    if d == 0 {
        return x, n, ErrFlat
    }
    next := x - f(x)/d
    if math.IsNaN(next) || math.IsInf(next, 0) {
        return x, n, ErrNoConvergence
    }
    step := math.Abs(next - x)
    x = next
    if step <= tol {
        return x, n, nil
    }
}
```

Lontano dalla radice il metodo di Newton può fallire, come mostra la @fig:num-newton-failures. In (a) l'iterazione ripete all'infinito 0 e 1, lontano dalla radice $-1.769$. In (c) la radice cubica dà $N(x) = -2x$, quindi ogni passo raddoppia la distanza dalla radice 0, dove $f'$ non è definita.

::: figure fig:num-newton-failures {fig=n1-newton-failures width=0.9}
Tre fallimenti del metodo di Newton. (a) Un ciclo: per $x^3 - 2x + 2$ i passi vanno da 0 a 1 e poi di nuovo a 0. (b) Una tangente quasi piatta: per $x^3 - x - 1$ il passo da $0.5$ porta a $-5$. (c) Una fuga: per la radice cubica le iterate $1, -2, 4$ si allontanano dalla radice 0.
:::

Una radice multipla rallenta il metodo. Per $f(x) = (x - 1)^2$ si ha $f'(1) = 0$, e $N(x) = x - (x - 1)/2 = (x + 1)/2$. Partendo da $x_0 = 2$ le iterate sono $2, 1.5, 1.25, 1.125$: l'errore si dimezza a ogni passo, cioè la convergenza è lineare con velocità $\tfrac12$, non meglio della bisezione.

::: pitfall pit:num-newton-local (Il metodo di Newton è locale)
Il @thm:newton-quadratic promette convergenza quadratica solo partendo da un punto vicino a una radice semplice. Partendo da un punto arbitrario può entrare in un ciclo, saltare lontano o trovare una radice diversa. Un piano sicuro è usare la bisezione finché non valgono le ipotesi, poi il metodo di Newton per le ultime cifre.
:::

::: check chk:num-newton
1. Scrivi il metodo di Newton per $f(x) = x^2 - 5$ e calcola $x_1$ e $x_2$ partendo da $x_0 = 2$ come frazioni.
2. Un'iterazione di Newton ha $K = 2$ e $\lvert e_0 \rvert = 0.1$. Stima $\lvert e_3 \rvert$.
3. Che cosa fa il metodo di Newton per $f(x) = x^2 + 1$ partendo da $x_0 = 1$?
:::
