---
title: Applicazioni espandenti della circonferenza
source: content/N10-dynamical-systems/04-structural-stability/04-sst-expanding.md
source_hash: "691bdc78"
translator: agent
reviewed_by: ""
---

L'applicazione di raddoppio $E_2(x) = 2x \bmod 1$ del Capitolo 1 dilata ogni arco della circonferenza di un fattore $2$. Le sue orbite sono descritte da cifre binarie (@eq:orb-doubling-binary). Una piccola modifica di $E_2$ è pur sempre un'applicazione che dilata ogni arco. Questa sezione mostra che un'applicazione di questo tipo è coniugata a $E_2$ e calcola la coniugazione a partire dalle cifre binarie.

## Applicazioni espandenti

Poni $E_d(x) = dx \bmod 1$ per un intero $d$ con $|d| \ge 2$. Per un'applicazione $f$ di classe $C^1$ della circonferenza con un sollevamento $F$, la derivata $f'(x) = F'(\tilde x)$ non dipende dal sollevamento $\tilde x$ di $x$ né dalla scelta di $F$.

::: definition def:sst-expanding (Applicazione espandente)
Un'applicazione $f$ di classe $C^1$ della circonferenza è un'**applicazione espandente** se $|f'(x)| > 1$ per ogni $x$.
:::

La circonferenza è compatta, quindi un'applicazione espandente soddisfa $|f'| \ge \mu$ per un $\mu > 1$. La derivata non si annulla, quindi ha segno costante. Se $F' \ge \mu$, allora $d = F(x + 1) - F(x) \ge \mu > 1$, quindi il grado di $f$ è almeno $2$; se $F' \le -\mu$, il grado è al più $-2$. L'applicazione $E_d$ è espandente con $f' = d$. Il sollevamento $F(x) = 2x + 0.12 \sin 2\pi x$ della @fig:orb-lift ha $F' \ge 2 - 0.24\pi > 1.24$, quindi è espandente di grado $2$.

Un'applicazione espandente non è iniettiva: ogni punto ha $|d|$ controimmagini.

## La coniugazione

::: theorem thm:sst-expanding (Le applicazioni espandenti sono coniugate a $E_d$)
Sia $f$ un'applicazione espandente della circonferenza di grado $d \ge 2$, con $f' > 1$. Allora $f$ è coniugata a $E_d$: esiste un omeomorfismo $h$ della circonferenza tale che $h \circ f = E_d \circ h$. Il suo sollevamento è $H = I + u$ con $u$ continua e periodica, e
$$ H(x) = \lim_{n \to \infty} \frac{F^n(x)}{d^n} . $$ {#eq:sst-expanding-limit}
In particolare ogni applicazione espandente con $f' > 1$ è strutturalmente stabile, e l'@exr:sst-expanding-reversing mostra la stessa cosa per $f' < -1$.
:::

::: proof
Sia $F$ un sollevamento di $f$, quindi $F(x + 1) = F(x) + d$ e $F' \ge \mu > 1$. Cerchiamo $H = I + u$ con $u$ periodica e
$$ H(F(x)) = d \, H(x) . $$ {#eq:sst-expanding-equation}
Una $H$ di questo tipo soddisfa $H(x + 1) = H(x) + 1$, quindi induce un'applicazione $h$ della circonferenza con $h \circ f = E_d \circ h$. Scritta per esteso, l'@eq:sst-expanding-equation dice $F(x) + u(F(x)) = dx + d\,u(x)$, cioè $u = S(u)$ con
$$ S(u)(x) = \frac{F(x) - dx + u(F(x))}{d} . $$
Sia $P$ lo spazio di Banach delle funzioni continue di periodo $1$ con la norma del sup. Se $u \in P$, allora $S(u) \in P$, poiché $F(x) - dx$ ha periodo $1$ e $u(F(x + 1)) = u(F(x) + d) = u(F(x))$. Per $u, v \in P$, $\lVert S(u) - S(v) \rVert_\infty \le \lVert u - v \rVert_\infty / d$. Quindi $S$ è una contrazione e, per il @thm:cmap-banach, ha uno e un solo punto fisso $u \in P$.

Le iterate $u_n = S^n(0)$ convergono a $u$. Sia $H_n = I + u_n$. Allora $H_0 = I$ e
$$ H_{n+1}(x) = x + \frac{F(x) - dx + u_n(F(x))}{d} = \frac{H_n(F(x))}{d} , $$
quindi $H_n = F^n / d^n$, e questo dimostra l'@eq:sst-expanding-limit. Ogni $H_n$ è crescente, quindi il limite $H$ è non decrescente.

Supponi che $H(x) = H(y)$ per un $x < y$. Allora $H$ è costante su $[x, y]$. Per l'@eq:sst-expanding-equation, $H(F^n(z)) = d^n H(z)$ per ogni $z$, quindi $H$ è costante sull'intervallo $[F^n(x), F^n(y)]$, la cui lunghezza è almeno $\mu^n (y - x)$. Per $n$ grande la lunghezza supera $1$, e questo contraddice $H(z + 1) = H(z) + 1$. Quindi $H$ è strettamente crescente. È continua con $H(z + 1) = H(z) + 1$, quindi è un omeomorfismo di $\mathbb{R}$, e $h$ è un omeomorfismo della circonferenza.

Per l'ultima affermazione, sia $\mu > 1$ il minimo di $f'$ e sia $g$ un'applicazione di classe $C^1$ con $d_1(f, g) < \mu - 1$. Allora $g' > 1$, e $g$ ha lo stesso grado di $f$ perché $d_1(f, g)$ è finita. Per la prima parte, sia $f$ sia $g$ sono coniugate a $E_d$, quindi sono coniugate tra loro.
:::

Per un'applicazione con $f' < -1$, e quindi di grado $d \le -2$, la stessa dimostrazione funziona con $H_n = F^n/d^n$, che è di nuovo crescente (@exr:sst-expanding-reversing).

## Calcolo della coniugazione con cifre binarie

Sia $d = 2$ e supponi $F(0) = 0$; un punto fisso esiste sempre, poiché $F(x) - x$ assume ogni valore reale, e una rotazione lo porta in $0$. Allora $u(0) = u(0)/2$, quindi $H(0) = 0$. Esiste uno e un solo $c \in (0, 1)$ con $F(c) = 1$, e $H(c) = H(F(c))/2 = H(1)/2 = \frac12$. Quindi $h$ manda $[0, c)$ su $[0, \frac12)$ e $[c, 1)$ su $[\frac12, 1)$. La prima cifra binaria di $h(x)$ è $1$ se e solo se $x \in [c, 1)$. Poiché $h(f(x)) = 2h(x) \bmod 1$ sposta le cifre binarie, la cifra in posizione $k$ di $h(x)$ è $1$ se e solo se $f^k(x) \in [c, 1)$. Quindi
$$ h(x) = \sum_{k \ge 0} b_k 2^{-k-1} , \qquad b_k = \begin{cases} 1 & f^k(x) \in [c, 1) , \\ 0 & f^k(x) \in [0, c) . \end{cases} $$ {#eq:sst-coding}
Le cifre $b_k$ dicono quale dei due archi $[0, c)$ e $[c, 1)$ l'orbita visita a ogni passo. I punti con prime $n$ cifre date formano un unico arco di lunghezza al più $\mu^{-n}$, perché $f^n$ lo manda sulla circonferenza e lo dilata almeno di un fattore $\mu^n$.

::: algorithm alg:sst-circle-conjugacy (La coniugazione con l'applicazione di raddoppio)
1. In ingresso: un sollevamento crescente $F$ di un'applicazione espandente di grado $2$ con $F(0) = 0$, un punto $x \in [0, 1)$, un numero $n$ di cifre.
2. Trova $c$ con $F(c) = 1$ per bisezione su $[0, 1]$.
3. Poni $y = x$, $h = 0$, $w = \frac12$. Ripeti $n$ volte: se $y \ge c$ aggiungi $w$ a $h$; sostituisci $y$ con $F(y) \bmod 1$ e $w$ con $w/2$.
4. In uscita: $h$, che dista da $h(x)$ al più $2^{-n}$.
:::

```go file=examples/N10/torus/torus.go region=conjugacy
lo, hi := 0.0, 1.0
for k := 0; k < 100; k++ {
    m := (lo + hi) / 2
    if F(m) < 1 {
        lo = m
    } else {
        hi = m
    }
}
c := (lo + hi) / 2
y, h, w := x-math.Floor(x), 0.0, 0.5
for k := 0; k < n; k++ {
    if y >= c {
        h += w
    }
    y = F(y)
    y -= math.Floor(y)
    w /= 2
}
```

Per $F(x) = 2x + 0.12 \sin 2\pi x$ vale $F(\frac12) = 1$, quindi $c = \frac12$. La @fig:sst-expanding mostra la coniugazione calcolata con l'@alg:sst-circle-conjugacy, che coincide con il limite dell'@eq:sst-expanding-limit fino a $10^{-12}$. Poiché $F(1 - x) = 2 - F(x)$, la coniugazione soddisfa $h(1 - x) = 1 - h(x)$. Dista dall'identità al più $0.0635$, ma la differenza $h(x) - x$ è una funzione irregolare: una piccola variazione di $x$ cambia le cifre lontane $b_k$, e ogni variazione sposta $h$ di una potenza di $\frac12$.

::: figure fig:sst-expanding {fig=n10-sst-expanding panels=2 width=1.0}
La coniugazione $h$ dall'applicazione espandente con sollevamento $F(x) = 2x + 0.12 \sin 2\pi x$ all'applicazione di raddoppio, calcolata con l'@alg:sst-circle-conjugacy con $50$ cifre. (a) Il grafico di $h$ (in colore) è vicino alla diagonale (in grigio). (b) La differenza $h(x) - x$, di modulo al più $0.0635$, quasi ovunque positiva su $(0, \frac12)$ e negativa su $(\frac12, 1)$, e irregolare a ogni scala.
:::

::: check chk:sst-expanding
1. L'applicazione $f(x) = 3x + 0.1 \sin 2\pi x \bmod 1$ è espandente? Di quale grado?
2. Per $F(x) = 2x + 0.12 \sin 2\pi x$, calcola le prime tre cifre $b_0, b_1, b_2$ di $h(0.3)$.
3. Perché deve valere $H(0) = 0$ quando $F(0) = 0$, e perché $H$ deve mandare il punto fisso $0$ di $f$ in un punto fisso di $E_2$?
:::
