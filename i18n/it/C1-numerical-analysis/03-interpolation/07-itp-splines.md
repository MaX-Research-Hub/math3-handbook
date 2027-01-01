---
title: Spline cubiche
source: content/C1-numerical-analysis/03-interpolation/07-itp-splines.md
source_hash: "fd706b83"
translator: agent
reviewed_by: ""
---

I dati della @fig:itp-spline formano uno scalino: $0, 0, 0, 1, 1, 1, \frac{1}{2}, \frac{1}{2}$ in $x = 0, 1, \dots, 7$. Il polinomio di grado 7 che li interpola sale fino a $0.96$ tra i primi due punti, dove i dati sono piatti. La poligonale che passa per i punti non ha queste oscillazioni, e il suo errore per una $f$ liscia è al più $h^2 \lVert f'' \rVert_\infty/8$ per l'@eq:itp-error. Ma ha degli angoli. Una spline cubica mantiene il grado basso su ogni pezzo ed elimina gli angoli.

::: figure fig:itp-spline {fig=c1-itp-spline width=0.9}
Otto punti in $x = 0, \dots, 7$. In nero: il polinomio interpolatore di grado 7, con oscillazioni fino a $0.96$, $-0.36$ e $-0.29$ dove i dati sono piatti. In colore: la spline cubica naturale passante per gli stessi punti, che resta tra $-0.2$ e $1.2$.
:::

## Definizione

::: definition def:itp-spline (Spline cubica)
Sia $a = x_0 < x_1 < \dots < x_n = b$ un insieme di nodi. Una **spline cubica** con questi nodi è una funzione $s \in C^2[a, b]$ che è un polinomio di grado al più 3 su ogni $[x_i, x_{i + 1}]$. Una **spline cubica naturale** soddisfa inoltre $s''(a) = s''(b) = 0$.
:::

::: lean def:itp-spline
:::

Il nome viene dal righello di legno sottile, la spline, che i disegnatori piegavano facendolo passare tra alcuni perni; Schoenberg diede la definizione matematica [@schoenberg1946]. Conta le condizioni per una spline interpolante: $n$ cubici hanno $4n$ coefficienti, e i valori nei nodi insieme alla continuità di $s'$ e $s''$ negli $n - 1$ nodi interni danno $2n + 2(n - 1) = 4n - 2$ condizioni. Restano due condizioni, una a ciascun estremo. La spline naturale sceglie $s'' = 0$ agli estremi.

Sia $h_i = x_{i + 1} - x_i$, sia $d_i = (y_{i + 1} - y_i)/h_i$ la pendenza della corda, e siano $M_i = s''(x_i)$ le derivate seconde incognite. Su $[x_i, x_{i + 1}]$ la funzione $s''$ è lineare, da $M_i$ a $M_{i + 1}$. Integrando due volte e imponendo i valori $y_i, y_{i + 1}$ si ottiene
$$ s(x) = M_i \frac{(x_{i + 1} - x)^3}{6 h_i} + M_{i + 1} \frac{(x - x_i)^3}{6 h_i} + \Bigl( \frac{y_i}{h_i} - \frac{M_i h_i}{6} \Bigr) (x_{i + 1} - x) + \Bigl( \frac{y_{i + 1}}{h_i} - \frac{M_{i + 1} h_i}{6} \Bigr) (x - x_i) . $$ {#eq:itp-spline-piece}
Questa $s$ è continua con una $s''$ continua per qualsiasi scelta degli $M_i$. La pendenza in $x_i$ da destra è $d_i - h_i (2 M_i + M_{i + 1})/6$ e da sinistra è $d_{i - 1} + h_{i - 1} (M_{i - 1} + 2 M_i)/6$. Le due pendenze coincidono quando
$$ h_{i - 1} M_{i - 1} + 2 (h_{i - 1} + h_i) M_i + h_i M_{i + 1} = 6 (d_i - d_{i - 1}), \qquad i = 1, \dots, n - 1 . $$ {#eq:itp-spline-system}

::: proposition prop:itp-spline-system (Il sistema delle spline) {lean="none: Mathlib has no splines, the piecewise cubic polynomials with two continuous derivatives"}
Per qualsiasi scelta di nodi e valori esiste esattamente una spline cubica naturale $s$ con $s(x_i) = y_i$. Le sue derivate seconde $M_1, \dots, M_{n - 1}$ risolvono l'@eq:itp-spline-system con $M_0 = M_n = 0$.
:::

::: proof
Per la derivazione sopra, $s$ è una spline interpolante naturale esattamente quando i suoi $M_i$ risolvono il sistema. La matrice del sistema è tridiagonale e in ogni riga l'elemento diagonale $2(h_{i - 1} + h_i)$ è maggiore della somma $h_{i - 1} + h_i$ degli altri elementi. Supponi $A M = 0$ e sia $\lvert M_i \rvert$ il più grande. La riga $i$ dà $2 (h_{i - 1} + h_i) \lvert M_i \rvert \le h_{i - 1} \lvert M_{i - 1} \rvert + h_i \lvert M_{i + 1} \rvert \le (h_{i - 1} + h_i) \lvert M_i \rvert$, quindi $M_i = 0$ e $M = 0$. Quindi $A$ è non singolare.
:::

Il Capitolo 7 mostra che l'eliminazione di Gauss non richiede scambi di righe per una matrice di questo tipo e resta stabile. Per una matrice tridiagonale costa $O(n)$ operazioni. Il programma costruisce le righe dell'@eq:itp-spline-system e le righe agli estremi $M_0 = M_n = 0$:

```go file=examples/C1/interp/spline.go region=spline-natural
for i := 1; i < n; i++ { // row i: the slopes of the two pieces agree at x_i
    sub[i], dia[i], sup[i] = h[i-1], 2*(h[i-1]+h[i]), h[i]
    r[i] = 6 * ((y[i+1]-y[i])/h[i] - (y[i]-y[i-1])/h[i-1])
}
dia[0], dia[n] = 1, 1 // natural ends: M_0 = M_n = 0
```

Per i nodi $0, 1, 2, 3, 4$ e i valori $0, 1, 0, 1, 0$ l'esempio stampa gli $M_i$ e $s(0.5)$:

```text
[0 -4.285714285714286 5.142857142857142 -4.285714285714286 0]
0.7679
```

Qui $d_i = \pm 1$, e le righe $4 M_1 + M_2 = -12$, $M_1 + 4 M_2 + M_3 = 12$, $M_2 + 4 M_3 = -12$ danno $M_1 = M_3 = -\frac{30}{7}$ e $M_2 = \frac{36}{7}$.

## Altre condizioni agli estremi

Se le pendenze $s'(a) = f'(a)$ e $s'(b) = f'(b)$ sono note, la spline vincolata le usa. Le formule delle pendenze viste prima danno le righe agli estremi
$$ 2 h_0 M_0 + h_0 M_1 = 6 (d_0 - f'(a)), \qquad h_{n - 1} M_{n - 1} + 2 h_{n - 1} M_n = 6 (f'(b) - d_{n - 1}) , $$
e il sistema resta dominato diagonalmente. La funzione `Spline` ha un parametro per questo caso. Senza pendenze, la condizione not-a-knot richiede che $s'''$ sia continua in $x_1$ e $x_{n - 1}$, così che i primi due e gli ultimi due pezzi formino ciascuno un unico cubico. Entrambe le condizioni riproducono ogni cubico, cosa che la condizione naturale non fa.

## Curvatura minima

La spline naturale ha una proprietà che giustifica il suo nome.

::: theorem thm:itp-holladay (Teorema di Holladay) {lean="none: Mathlib has no splines, the piecewise cubic polynomials with two continuous derivatives"}
Sia $s$ la spline cubica naturale con $s(x_i) = y_i$, $i = 0, \dots, n$, $n \ge 1$. Per ogni $g \in C^2[a, b]$ con $g(x_i) = y_i$,
$$ \int_a^b s''(x)^2 \, dx \le \int_a^b g''(x)^2 \, dx , $$
con uguaglianza solo per $g = s$ [@holladay1957].
:::

::: proof
Poni $e = g - s$. Allora $\int g''^2 = \int s''^2 + 2 \int s'' e'' + \int e''^2$, ed è sufficiente mostrare che $\int_a^b s'' e'' = 0$. Integra per parti: $\int_a^b s'' e'' = \bigl[ s'' e' \bigr]_a^b - \int_a^b s''' e'$. Il primo termine è $0$ poiché $s''(a) = s''(b) = 0$. Su $(x_i, x_{i + 1})$ la funzione $s'''$ è una costante $c_i$, quindi il secondo termine è $\sum_i c_i \bigl( e(x_{i + 1}) - e(x_i) \bigr) = 0$, poiché $e$ si annulla nei nodi. L'uguaglianza impone $\int e''^2 = 0$, quindi $e$ è lineare con $n + 1 \ge 2$ zeri, e $e = 0$.
:::

Per una sottile trave, $\int s''^2$ è vicino all'energia di flessione, quindi la spline naturale è la forma di energia minima passante per i perni. Ecco perché la curva della @fig:itp-spline oscilla così poco.

## Errore e un controesempio

Per $f \in C^4[a, b]$ la spline vincolata soddisfa
$$ \lVert f - s \rVert_\infty \le \frac{5}{384} h^4 \lVert f^{(4)} \rVert_\infty , \qquad h = \max_i h_i , $$
e lo stesso vale per la spline not-a-knot con un'altra costante [@deboor2001]. I test del pacchetto verificano il limite per $\sin$ su $[0, \pi]$. L'ordine $h^4$ è quello dell'interpolazione di Hermite cubica, ma la spline richiede solo i valori.

Un caso contrario: l'interpolazione di Hermite cubica a tratti dà una funzione di classe $C^1$ che non è sempre una spline. Prendi i valori $0, 1, 1$ e le pendenze $0, 0, 0$ in $0, 1, 2$. Su $[0, 1]$ il cubico è $3x^2 - 2x^3$, con derivata seconda $-6$ in $x = 1$; su $[1, 2]$ è la costante $1$, con derivata seconda $0$. La curvatura salta in $x = 1$.

::: pitfall pit:itp-natural-ends
Attenzione: la condizione naturale $s''(a) = s''(b) = 0$ è solo un'ipotesi. Se $f''(a) \ne 0$, la spline naturale ha un errore dell'ordine $h^2$ vicino agli estremi, e solo dell'ordine $h^4$ al centro. Usa la spline vincolata o quella not-a-knot quando $f$ è liscia e non piatta agli estremi.
:::

::: check chk:itp-splines
1. Trova la spline cubica naturale passante per $(0, 0)$, $(1, 1)$, $(2, 2)$.
2. La funzione uguale a $x^3$ su $[0, 1]$ e a $3x^2 - 3x + 1$ su $[1, 2]$ è una spline cubica? Verifica $s$, $s'$ e $s''$ in $x = 1$.
3. Perché la spline naturale di un cubico $f$ con $f''(a) \ne 0$ differisce da $f$?
:::
