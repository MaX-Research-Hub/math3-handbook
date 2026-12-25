---
title: Metodi numerici
source: content/N4-ordinary-differential-equations/07-boundary-value/07-bvp-numerics.md
source_hash: "b4d52222"
translator: agent
reviewed_by: ""
---

Pochi problemi al contorno hanno soluzioni in forma chiusa. Il metodo di tiro riduce il problema a problemi di Cauchy e a una radice di una funzione di una variabile. Le differenze finite sostituiscono le derivate con differenze e risolvono un sistema lineare.

## Il metodo di tiro

Sia $y'' = f(t, y, y')$ su $[a, b]$ con $y(a) = \alpha$ e $y(b) = \beta$. Per un numero $m$ sia $y(t; m)$ la soluzione del problema di Cauchy con $y(a) = \alpha$ e $y'(a) = m$, e sia
$$ F(m) = y(b; m) - \beta . $$ {#eq:bvp-miss}
Le soluzioni del problema al contorno sono le funzioni $y(\cdot\,; m)$ con $F(m) = 0$. Il **metodo di tiro** calcola $F$ con un risolutore per problemi di Cauchy e trova le sue radici con un metodo per equazioni in una variabile, come il [[bisection-method|metodo di bisezione]] o il metodo della secante.

::: proposition prop:bvp-shooting (L'errore come funzione della pendenza)
Sia $f$ di classe $C^1$, e supponiamo che $y(\cdot\,; m)$ esista su $[a, b]$ per le pendenze $m$ in un intervallo aperto $I$.

1. $F$ è derivabile su $I$, e $F'(m) = z(b)$, dove $z$ risolve l'equazione variazionale
$$ z'' = f_y(t, y, y') \, z + f_{y'}(t, y, y') \, z' , \qquad z(a) = 0 , \quad z'(a) = 1 , $$ {#eq:bvp-variational}
lungo $y = y(\cdot\,; m)$.
2. Se l'equazione è lineare, $y'' + p y' + q y = g$, allora $F(m) = F(0) + m \, z(b)$, dove $z$ risolve $z'' + p z' + q z = 0$ con $z(a) = 0$, $z'(a) = 1$. Il problema al contorno ha una e una sola soluzione esattamente quando $z(b) \ne 0$, e un passo del metodo della secante da due pendenze qualsiasi $m_0 \ne m_1$ la dà.
:::

::: proof
Scriviamo l'equazione come sistema $x_1' = x_2$, $x_2' = f(t, x_1, x_2)$ con condizione iniziale $(\alpha, m)$. Per il @thm:dep-differentiable la soluzione è di classe $C^1$ rispetto alla condizione iniziale, e la sua derivata nella direzione $(0, 1)$ risolve il sistema variazionale $z_1' = z_2$, $z_2' = f_y z_1 + f_{y'} z_2$ con $z(a) = (0, 1)$. Questa è l'@eq:bvp-variational per $z = z_1$, e $F'(m) = z_1(b)$.

Per un'equazione lineare, $y(t; m) - y(t; 0)$ risolve l'equazione omogenea con condizioni iniziali $0$ e $m$, quindi è $m z(t)$, e $F(m) = F(0) + m z(b)$. Se $z(b) \ne 0$, $F$ ha esattamente una radice. Se $z(b) = 0$, allora $z$ è una soluzione non nulla del problema omogeneo con $y(a) = y(b) = 0$, e il @thm:bvp-alternative esclude l'esistenza di una soluzione unica. La secante per due punti del grafico di una funzione affine con $F(m_0) \ne F(m_1)$ è il grafico stesso, quindi la sua radice è la radice di $F$.
:::

::: algorithm alg:bvp-shooting (Metodo di tiro con la secante)
1. ingressi: la funzione $f$, gli estremi $a < b$, i valori $\alpha$, $\beta$, due pendenze $m_0 \ne m_1$, il numero $n$ di passi di Runge-Kutta, una tolleranza $\varepsilon$ e un numero massimo $K$ di iterazioni
2. calcola $F(m_0)$ e $F(m_1)$ dall'@eq:bvp-miss, con l'@alg:foe-rk4 a $n$ passi sul sistema $y' = v$, $v' = f(t, y, v)$
3. per $k = 1, \dots, K$:
4. $\quad$ se $|F(m_1)| < \varepsilon$, restituisci $m_1$
5. $\quad$ se $F(m_1) = F(m_0)$, fermati con un fallimento
6. $\quad$ poni $m_2 = m_1 - F(m_1) \frac{m_1 - m_0}{F(m_1) - F(m_0)}$, poi $m_0 = m_1$, $m_1 = m_2$, e calcola $F(m_1)$
7. fermati con un fallimento
:::

Il pacchetto Go `bvp` di questo volume contiene il metodo come funzione `Shoot`, che chiama `Miss` per l'@eq:bvp-miss con il risolutore di Runge-Kutta del Capitolo 1. I passi da 2 a 6 corrispondono a queste righe.

```go file=examples/N4/bvp/bvp.go region=shooting
f0 := Miss(f, a, b, alpha, beta, m0, n)
f1 := Miss(f, a, b, alpha, beta, m1, n)
for k := 0; k < maxit; k++ {
    if math.Abs(f1) < tol {
        return m1, nil
    }
    if f1 == f0 {
        break
    }
    m0, m1 = m1, m1-f1*(m1-m0)/(f1-f0)
    f0, f1 = f1, Miss(f, a, b, alpha, beta, m1, n)
}
```

Per $y'' = \frac32 y^2$ con $y(0) = 4$ e $y(1) = 1$, la funzione $y = \frac{4}{(1 + t)^2}$ ha $y'' = \frac{24}{(1 + t)^4} = \frac32 y^2$ e i valori agli estremi giusti, quindi la pendenza $-8$ è una radice di $F$. Il metodo della secante da $m_0 = -7$, $m_1 = -9$ la trova in $6$ passi. Da $m_0 = -30$, $m_1 = -40$ trova la seconda radice $-35.8585$ in $5$ passi. Quale radice il metodo trova dipende dal punto di partenza, e una scansione di $F$ su un intervallo di pendenze, come nella @fig:bvp-opening, mostra quante radici ci sono.

::: pitfall pit:bvp-shooting-unstable (Il tiro attraverso una soluzione crescente)
Il metodo di tiro richiede che $y(b; m)$ dipenda da $m$ in modo ragionevole. Per $y'' = k^2 y$ su $[0, 1]$ con $y(0) = y(1) = 1$, la funzione $z$ della @prop:bvp-shooting è $\sinh(kt)/k$, quindi $F'(m) = \sinh(k) / k$. Per $k = 50$ questo vale $5.2 \cdot 10^{19}$. La radice è vicina a $m = -50$, e il suo errore di arrotondamento in doppia precisione è circa $50 \cdot 1.1 \cdot 10^{-16}$, che modifica $y(1)$ di circa $3 \cdot 10^{5}$. Nessuna pendenza in virgola mobile colpisce il bersaglio. Il rimedio è il tiro multiplo, che avvia nuovi problemi di Cauchy in più punti di $[a, b]$ e li accoppia [@ascherbook1995, Capitolo 4], oppure un metodo che tratta tutti i punti contemporaneamente, come quello successivo.
:::

## Differenze finite

Prendiamo $n$ passi uguali $h = \frac{b - a}{n}$ e la griglia $t_i = a + i h$ per $0 \le i \le n$. Per il teorema di Taylor, una funzione di classe $C^4$ soddisfa
$$ \frac{y(t_{i-1}) - 2 y(t_i) + y(t_{i+1})}{h^2} = y''(t_i) + \frac{h^2}{12} \, y''''(\xi_i) $$ {#eq:bvp-central-difference}
con un opportuno $\xi_i \in (t_{i-1}, t_{i+1})$. Il **metodo delle differenze finite** per $-y'' + q y = g$ con $y(a) = \alpha$, $y(b) = \beta$ sostituisce $y''(t_i)$ con il rapporto incrementale e cerca numeri $y_0, \dots, y_n$ con $y_0 = \alpha$, $y_n = \beta$ e
$$ -y_{i-1} + \big( 2 + h^2 q(t_i) \big) y_i - y_{i+1} = h^2 g(t_i) , \qquad 1 \le i \le n - 1 . $$ {#eq:bvp-scheme}
Queste sono $n - 1$ equazioni lineari per $y_1, \dots, y_{n-1}$, e ciascuna coinvolge solo tre vicini, quindi la matrice è tridiagonale. L'[[gaussian-elimination|eliminazione di Gauss]] su una matrice tridiagonale tocca solo le tre diagonali, e il numero di operazioni cresce come $n$, non come $n^3$. In questa forma si chiama algoritmo di Thomas.

::: algorithm alg:bvp-tridiagonal (Differenze finite con l'algoritmo di Thomas)
1. ingressi: le funzioni $q$, $g$, gli estremi $a < b$, i valori $\alpha$, $\beta$ e il numero $n \ge 2$ di passi
2. poni $h = (b - a)/n$; per $1 \le i \le n - 1$ poni $l_i = -1$, $d_i = 2 + h^2 q(t_i)$, $u_i = -1$ e $r_i = h^2 g(t_i)$; aggiungi $\alpha$ a $r_1$ e $\beta$ a $r_{n-1}$
3. poni $m_1 = d_1$ e $x_1 = r_1 / m_1$
4. per $i = 2, \dots, n - 1$: poni $c_{i-1} = u_{i-1} / m_{i-1}$, $m_i = d_i - l_i c_{i-1}$ e $x_i = (r_i - l_i x_{i-1}) / m_i$
5. poni $y_{n-1} = x_{n-1}$, e per $i = n - 2, \dots, 1$ poni $y_i = x_i - c_i y_{i+1}$
6. restituisci $y_0 = \alpha$, $y_1, \dots, y_{n-1}$ e $y_n = \beta$
:::

Nel pacchetto, la funzione `FiniteDifference` costruisce le righe del passo 2,

```go file=examples/N4/bvp/bvp.go region=fd
for i := 0; i < k; i++ {
    t := ts[i+1]
    l[i], d[i], u[i] = -1, 2+h*h*q(t), -1
    r[i] = h * h * g(t)
}
r[0] += alpha
r[k-1] += beta
```

e la funzione `Thomas` esegue i passi da 3 a 5, con indici spostati per partire da $0$ e i valori $y_i$ memorizzati al posto degli $x_i$.

```go file=examples/N4/bvp/bvp.go region=thomas
m := d[0]
x[0] = r[0] / m
for i := 1; i < n; i++ {
    c[i-1] = u[i-1] / m
    m = d[i] - l[i]*c[i-1]
    x[i] = (r[i] - l[i]*x[i-1]) / m
}
for i := n - 2; i >= 0; i-- {
    x[i] -= c[i] * x[i+1]
}
```

L'algoritmo divide per i pivot $m_i$ senza cercare un pivot più grande. Per $q \ge 0$ questo è sicuro. Si ha $m_1 = d_1 \ge 2$, e se $m_{i-1} \ge 1$, allora $c_{i-1} = -1/m_{i-1}$ e $m_i = d_i - 1/m_{i-1} \ge 2 - 1 = 1$. Quindi tutti i pivot sono almeno $1$. Per $q = 0$ sono $m_i = \frac{i + 1}{i}$.

## L'errore delle differenze finite

I valori $y_i$ approssimano $y(t_i)$ con un errore dell'ordine di $h^2$. La dimostrazione è il principio di massimo della @sec:bvp-maximum sulla griglia.

::: theorem thm:bvp-finite-difference (L'errore delle differenze finite)
Siano $q \ge 0$ e $g$ continue su $[a, b]$, e supponiamo che la soluzione $y$ di $-y'' + q y = g$, $y(a) = \alpha$, $y(b) = \beta$ sia di classe $C^4$ con $|y''''| \le M_4$. Allora il sistema @eq:bvp-scheme con $y_0 = \alpha$, $y_n = \beta$ ha esattamente una soluzione, e
$$ |y_i - y(t_i)| \le \frac{h^2 M_4}{24} (t_i - a)(b - t_i) \le \frac{h^2 (b - a)^2 M_4}{96} , \qquad 0 \le i \le n . $$ {#eq:bvp-fd-error}
:::

::: proof
Scriviamo $(A w)_i = -w_{i-1} + (2 + h^2 q_i) w_i - w_{i+1}$ per $1 \le i \le n - 1$, con $q_i = q(t_i)$. Dimostriamo dapprima un principio di massimo discreto: se $(A w)_i \le 0$ per $1 \le i \le n - 1$, $w_0 \le 0$ e $w_n \le 0$, allora $w_i \le 0$ per ogni $i$. Supponiamo che $M = \max_i w_i > 0$ e sia $i$ l'indice più piccolo con $w_i = M$. Allora $0 < i < n$ e
$$ (A w)_i = (w_i - w_{i-1}) + (w_i - w_{i+1}) + h^2 q_i w_i \le 0 . $$
Tutti e tre i termini sono almeno $0$ e il primo è positivo poiché $w_{i-1} < M$ per la scelta di $i$. Questa è una contraddizione.

Se $w$ risolve il sistema omogeneo, $A w = 0$ con $w_0 = w_n = 0$, il principio applicato a $w$ e a $-w$ dà $w = 0$. Quindi il sistema quadrato @eq:bvp-scheme ha esattamente una soluzione.

Sia $Y_i = y(t_i)$ e $e_i = Y_i - y_i$. Per l'@eq:bvp-central-difference e $-y'' + q y = g$,
$$ (A Y)_i = h^2 \big( -y''(t_i) + q_i Y_i \big) - \frac{h^4}{12} y''''(\xi_i) = h^2 g(t_i) - \frac{h^4}{12} y''''(\xi_i) , $$
e sottraendo l'@eq:bvp-scheme si ottiene $|(A e)_i| \le \frac{h^4 M_4}{12}$ con $e_0 = e_n = 0$. Sia $W_i = \frac{h^2 M_4}{24} (t_i - a)(b - t_i)$. La differenza centrale è esatta per polinomi di grado $2$, quindi $-W_{i-1} + 2 W_i - W_{i+1} = -h^2 \cdot \frac{h^2 M_4}{24} \cdot (-2) = \frac{h^4 M_4}{12}$, e con $h^2 q_i W_i \ge 0$ si ottiene $(A W)_i \ge \frac{h^4 M_4}{12}$. Quindi $A(e - W) \le 0$ e $A(-e - W) \le 0$, con valori nulli a entrambi gli estremi. Il principio di massimo discreto dà $\pm e_i \le W_i$, che è l'@eq:bvp-fd-error, poiché $(t - a)(b - t) \le \frac14 (b - a)^2$.
:::

La maggiorazione è una forma discreta dell'@eq:bvp-max-bound, con l'errore del rapporto incrementale al posto di $g$. La @fig:bvp-fd-error la verifica su $-y'' + (1 + t) y = g$ su $[0, 1]$, con $g$ scelta in modo che $y = \sin \pi t + t$, per cui $M_4 = \pi^4$. Gli errori per $h = \frac14, \frac18, \frac1{16}, \frac1{32}$ sono $4.57 \cdot 10^{-2}$, $1.12 \cdot 10^{-2}$, $2.79 \cdot 10^{-3}$ e $6.98 \cdot 10^{-4}$. Ogni dimezzamento di $h$ divide l'errore per circa $4$, e ogni errore è inferiore alla maggiorazione $\frac{h^2 \pi^4}{96}$.

::: figure fig:bvp-fd-error {fig=n4-bvp-fd-error width=1.0}
L'errore massimo del metodo delle differenze finite per $-y'' + (1 + t) y = g$ su $[0, 1]$ con soluzione esatta $y = \sin \pi t + t$, per $h = 2^{-2}, \dots, 2^{-10}$, su scale logaritmiche (punti). La linea tratteggiata è la maggiorazione $\frac{h^2 \pi^4}{96}$ del @thm:bvp-finite-difference. Entrambe hanno pendenza $2$.
:::

Per il problema di Bratu @eq:bvp-bratu lo schema è $y_{i-1} - 2 y_i + y_{i+1} + h^2 \lambda e^{y_i} = 0$, e il [[newton-method|metodo di Newton]] per questo sistema risolve un sistema tridiagonale a ogni passo. Con $\lambda = 1$ e $400$ passi, la funzione `Bratu` del pacchetto trova la soluzione inferiore partendo da $y = 0$ e quella superiore partendo da $4 \sin \pi t$, come nella tabella della @sec:bvp-nonlinear.

::: check chk:bvp-numerics
1. Tiro per il problema lineare $y'' = y$ su $[0, 1]$ con $y(0) = 0$, $y(1) = 1$: trova $F(m)$, e la pendenza che dà il primo passo della secante da $m_0 = 0$, $m_1 = 1$.
2. Scrivi il sistema @eq:bvp-scheme per $-y'' = 1$ su $[0, 1]$ con valori agli estremi nulli e $h = \frac14$, e risolvilo. Confronta con $\frac12 t (1 - t)$.
3. Come cambia la maggiorazione @eq:bvp-fd-error quando $h$ viene diviso per $10$?
:::
