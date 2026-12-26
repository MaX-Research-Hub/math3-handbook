---
title: Equazioni integrali
source: content/N3-real-analysis/08-contractions/03-cmap-integral-equations.md
source_hash: "0d774eed"
translator: agent
reviewed_by: ""
---

In un'equazione integrale l'incognita è una funzione che compare sotto un segno di integrale. Nelle due forme standard, l'integrale è esteso a un intervallo fisso oppure il suo estremo superiore è la variabile.

::: definition def:cmap-integral-equation (Equazioni integrali del secondo tipo)
Sia $g \in C[a, b]$ e $\lambda \in \mathbb{R}$. Sia $k$ una funzione continua sul quadrato $[a, b]^2$. L'**equazione integrale** di Fredholm per l'incognita $f \in C[a, b]$ è
$$ f(x) = g(x) + \lambda \int_a^b k(x, y) f(y) \, dy \qquad (a \le x \le b) . $$ {#eq:cmap-fredholm}
Sia $k$ una funzione continua sul triangolo $\Delta = \{ (t, s) : a \le s \le t \le b \}$. L'equazione integrale di Volterra è
$$ f(t) = g(t) + \lambda \int_a^t k(t, s) f(s) \, ds \qquad (a \le t \le b) . $$ {#eq:cmap-volterra}
La funzione $k$ è il [nucleo]{.idx} dell'equazione.
:::

L'espressione «del secondo tipo» significa che l'incognita compare anche fuori dall'integrale. Le equazioni del primo tipo, come $\int_a^b k(x, y) f(y) \, dy = g(x)$, si comportano molto peggio.

## Equazioni di Fredholm con un nucleo piccolo

Sia $K$ l'operatore integrale $Kf(x) = \int_a^b k(x, y) f(y) \, dy$ su $C[a, b]$, con la norma del sup. La @sec:nsp-operators ha mostrato che $K$ è un operatore lineare limitato con
$$ \lVert K \rVert \le \max_{x} \int_a^b |k(x, y)| \, dy \le M (b - a) , \qquad M = \max |k| . $$
L'@eq:cmap-fredholm è $f - \lambda K f = g$, cioè l'@eq:cmap-linear con $T = \lambda K$. Perciò per la @prop:cmap-neumann ammette esattamente una soluzione quando $|\lambda| \, \lVert K \rVert < 1$, e la soluzione è
$$ f = \sum_{n = 0}^\infty \lambda^n K^n g = g + \lambda K g + \lambda^2 K^2 g + \cdots . $$
Le iterate $f_{n+1} = g + \lambda K f_n$ calcolano le somme parziali.

::: example ex:cmap-fredholm (Un nucleo di rango uno)
Prendiamo $k(x, y) = xy$ su $[0, 1]^2$ e $g = 1$, così l'equazione è $f(x) = 1 + \lambda \int_0^1 x y f(y) \, dy$. Qui $\lVert K \rVert = \tfrac12$, quindi il principio delle contrazioni dà una soluzione per $|\lambda| < 2$. L'equazione dice che $f(x) = 1 + \lambda c x$, con il numero $c = \int_0^1 y f(y) \, dy$. Sostituiamo questa forma nella definizione di $c$:
$$ c = \int_0^1 y (1 + \lambda c y) \, dy = \tfrac12 + \tfrac{\lambda c}{3} , \qquad c = \frac{3}{2(3 - \lambda)} . $$
Perciò per ogni $\lambda \ne 3$ esiste esattamente una soluzione, $f(x) = 1 + 3 \lambda x / \big( 2 (3 - \lambda) \big)$. I termini della serie sono $K^n 1 = x/(2 \cdot 3^{n-1})$ per $n \ge 1$, quindi la serie di Neumann converge per $|\lambda| < 3$, oltre l'intervallo $|\lambda| < 2$ del principio delle contrazioni.
:::

Perciò la condizione $|\lambda| \, \lVert K \rVert < 1$ è sufficiente ma non necessaria, e per $|\lambda| > 3$ esiste una soluzione mentre la serie diverge. Fredholm trovò la soluzione per tutti i $\lambda$ tranne un insieme discreto con altri metodi, e N7 tratta la sua teoria.

## Equazioni di Volterra

Per un'equazione di Volterra il metodo funziona per ogni $\lambda$. Sia $V$ l'operatore di Volterra con nucleo $k$:
$$ Vf(t) = \int_a^t k(t, s) f(s) \, ds . $$
La norma di $\lambda V$ può essere grande, ma le sue potenze sono piccole.

::: theorem thm:cmap-volterra (Equazioni di Volterra)
Sia $k$ continua sul triangolo $\Delta$, con $M = \max_\Delta |k|$. Allora $V$ è un operatore lineare limitato di $C[a, b]$, e
$$ |V^n f(t)| \le \frac{M^n (t - a)^n}{n!} \, \lVert f \rVert_\infty \qquad (a \le t \le b, \ n \ge 0) . $$ {#eq:cmap-volterra-bound}
Per ogni $g \in C[a, b]$ e ogni $\lambda \in \mathbb{R}$ l'@eq:cmap-volterra ammette esattamente una soluzione $f \in C[a, b]$. Per ogni $f_0 \in C[a, b]$ le iterate $f_{n+1} = g + \lambda V f_n$ convergono a essa uniformemente su $[a, b]$.
:::

::: proof
Mostriamo per prima cosa che $Vf$ è continua. Il triangolo $\Delta$ è compatto, quindi $k$ è uniformemente continua su di esso per il @thm:mcont-heine-cantor. Sia $\varepsilon > 0$ e prendiamo $\delta > 0$ tale che $|k(t', s) - k(t, s)| < \varepsilon$ quando $|t' - t| < \delta$ ed entrambi i punti appartengono a $\Delta$. Per $a \le t < t' \le b$ con $t' - t < \delta$,
$$ |Vf(t') - Vf(t)| \le \int_a^t |k(t', s) - k(t, s)| \, |f(s)| \, ds + \int_t^{t'} |k(t', s)| \, |f(s)| \, ds \le \big( (b - a) \varepsilon + M \delta \big) \lVert f \rVert_\infty . $$
Il secondo membro è piccolo quando $\varepsilon$ e $\delta$ sono piccoli. L'operatore $V$ è lineare, e $|Vf(t)| \le M (t - a) \lVert f \rVert_\infty$, quindi $V$ è limitato.

L'@eq:cmap-volterra-bound vale per $n = 0$. Se vale per un $n$, allora
$$ |V^{n+1} f(t)| \le \int_a^t M \, \frac{M^n (s - a)^n}{n!} \, \lVert f \rVert_\infty \, ds = \frac{M^{n+1} (t - a)^{n+1}}{(n + 1)!} \, \lVert f \rVert_\infty . $$
Perciò $\lVert (\lambda V)^n \rVert \le c_n$ con $c_n = (|\lambda| M (b - a))^n / n!$. La serie $\sum c_n$ converge, a $e^{|\lambda| M (b - a)}$. Per la @prop:cmap-neumann, $I - \lambda V$ è una biiezione di $C[a, b]$, il che dà esattamente una soluzione $f$.

Quanto alle iterate, per induzione si ha $f_n = \sum_{k < n} (\lambda V)^k g + (\lambda V)^n f_0$. Il primo termine converge a $f$, e il secondo ha norma al più $c_n \lVert f_0 \rVert_\infty \to 0$.
:::

L'operatore $F(h) = g + \lambda V h$ non è sempre una contrazione rispetto alla norma del sup. Le sue potenze lo sono: $F^n(h) - F^n(h') = (\lambda V)^n (h - h')$, quindi $F^n$ è una contrazione appena $c_n < 1$. L'@exr:cmap-power-contraction mostra che un'applicazione con una potenza contraente ha un solo punto fisso. La @sec:cmap-picard trova una norma per cui la stessa $F$ è una contrazione.

::: example ex:cmap-volterra-cosh (Iterate di un'equazione di Volterra)
Prendiamo $f(t) = 1 + \int_0^t (t - s) f(s) \, ds$ su $[0, b]$, quindi $\lambda = 1$ e $k(t, s) = t - s$. Da $f_0 = 1$,
$$ f_1(t) = 1 + \int_0^t (t - s) \, ds = 1 + \frac{t^2}{2} , \qquad f_2(t) = 1 + \frac{t^2}{2} + \frac{t^4}{24} , $$
e per induzione $f_n(t) = \sum_{k \le n} t^{2k}/(2k)!$. Il limite è $\cosh t$. Scriviamo l'integrale come $t \int_0^t f(s) \, ds - \int_0^t s f(s) \, ds$. Per il @thm:ftc-first, una soluzione dell'equazione soddisfa $f'(t) = \int_0^t f(s) \, ds$ e $f'' = f$, con $f(0) = 1$ e $f'(0) = 0$. Perciò l'equazione di Volterra è un problema di Cauchy in forma integrale.
:::

::: check chk:cmap-integral-equations
1. Dimostra che $f(x) = \tfrac12 \int_0^1 \sin(x + y) f(y) \, dy + x$ ammette esattamente una soluzione continua su $[0, 1]$.
2. Trova le prime due iterate di $f(t) = 1 + \int_0^t f(s) \, ds$ partendo da $f_0 = 1$, e la soluzione.
3. Per l'operatore di Volterra con $k = 1$ su $[0, 1]$, trova $V^n 1$ e $\lVert V^n \rVert$.
:::
