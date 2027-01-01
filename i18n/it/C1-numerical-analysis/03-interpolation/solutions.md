---
title: Soluzioni
source: content/C1-numerical-analysis/03-interpolation/solutions.md
source_hash: "b51f7e51"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:itp-problem
1. $\det V = (1 - 0)(3 - 0)(3 - 1) = 6$.
2. $\ell_1(x) = \frac{(x - 0)(x - 3)}{(1 - 0)(1 - 3)} = -\frac{1}{2} x (x - 3)$, che vale $0$ in $0$ e $3$ e $1$ in $1$.
3. Il polinomio $q$ stesso appartiene a $\mathcal{P}_n$ e assume i valori dati, e l'interpolante è unico.
:::

::: answer chk:itp-barycentric
1. $\ell(x) = x^2 - 1$, $w_0 = -\frac{1}{2}$, $w_1 = \frac{1}{2}$. Il denominatore della seconda forma è $1/(x^2 - 1)$ e il numeratore è $\bigl( f_1 (x + 1) - f_0 (x - 1) \bigr)/(2(x^2 - 1))$, quindi $p(x) = \frac{1}{2} \bigl( f_0 (1 - x) + f_1 (1 + x) \bigr)$, la retta.
2. Circa $5n$ operazioni: $n + 1$ differenze, $n + 1$ divisioni e due somme. Un nuovo nodo $x_{n + 1}$ divide ogni $w_j$ vecchio per $x_j - x_{n + 1}$ e richiede un peso nuovo, $O(n)$ operazioni.
3. I pesi compaiono sia nel numeratore sia nel denominatore, quindi un fattore comune si semplifica.
:::

::: answer chk:itp-newton
1. $f[1, 2] = -\frac{1}{2}$, $f[2, 4] = -\frac{1}{8}$, quindi $f[1, 2, 4] = (-\frac{1}{8} + \frac{1}{2})/3 = \frac{1}{8}$.
2. $f[0, 1] = 1$, $f[1, 2] = 3$, $f[0, 1, 2] = 1$, quindi $p(x) = 1 + x + x(x - 1) = 1 + x^2$.
3. È $0$: l'interpolante è $f$ stessa, il cui coefficiente di $x^{n}$ è $0$.
:::

::: answer chk:itp-error
1. Qui $\lvert \ell(x) \rvert = \lvert (x - x_0)(x - x_1) \rvert \le h^2/4$, quindi l'errore è al più $\lVert f'' \rVert_\infty h^2/8$.
2. Con $n = 2$, $h = \pi/4$ e $\lVert \sin''' \rVert_\infty = 1$, la stima è $\frac{1}{3!} \cdot \frac{2! \, h^3}{4} = \frac{h^3}{12} \approx 0.040$.
3. Per $f \in \mathcal{P}_{n + 1}$ con coefficiente direttivo $c$, $f - p_n$ sta in $\mathcal{P}_{n + 1}$, si annulla nei nodi e ha coefficiente direttivo $c$, quindi è uguale a $c \, \ell$. Poiché $f^{(n + 1)} = (n + 1)! \, c$, qualsiasi $\xi$ va bene.
:::

::: answer chk:itp-runge
1. $\lambda_n(x) = \sum_j \lvert \ell_j(x) \rvert \ge \bigl\lvert \sum_j \ell_j(x) \bigr\rvert = 1$.
2. I punti sono $1, 0, -1$ e i pesi sono proporzionali a $\frac{1}{2}, -1, \frac{1}{2}$. Quindi $p(x) = \Bigl( \frac{f_0}{2(x - 1)} - \frac{f_1}{x} + \frac{f_2}{2(x + 1)} \Bigr) \Big/ \Bigl( \frac{1}{2(x - 1)} - \frac{1}{x} + \frac{1}{2(x + 1)} \Bigr)$.
3. Secondo l'esempio Go, $\Lambda_{40} \approx 3.31$, quindi il fattore $1 + \Lambda_{40}$ è al più circa $4.3$.
:::

::: answer chk:itp-hermite
1. Per l'@eq:itp-hermite-error con $f^{(4)} = 24$, $x^4 - p(x) = x^2 (x - 1)^2$, quindi $p(x) = 2x^3 - x^2$.
2. L'errore in $\frac{1}{2}$ è $\frac{1}{16}$. La formula dà $\frac{24}{4!} \ell(\frac{1}{2})^2 = \frac{1}{16}$, lo stesso valore, poiché $f^{(4)}$ è costante.
3. Ci sono $3(n + 1)$ condizioni, e $p \in \mathcal{P}_{3n + 2}$.
:::

::: answer chk:itp-splines
1. La retta $s(x) = x$. I secondi membri $6(d_i - d_{i - 1})$ sono $0$, quindi tutti gli $M_i$ sono nulli.
2. Sì. In $x = 1$ entrambi i pezzi hanno valore $1$, pendenza $3$ e derivata seconda $6$.
3. La spline naturale ha $s''(a) = 0 \ne f''(a)$, quindi $s \ne f$.
:::

## Esercizi

::: hint exr:itp-three-forms
I pesi dei nodi $0, 1, 2, 3$ sono $-\frac{1}{6}, \frac{1}{2}, -\frac{1}{2}, \frac{1}{6}$.
:::

::: solution exr:itp-three-forms
1. $a_0 = 1$, e le altre righe danno $a_1 + a_2 + a_3 = -1$, $2a_1 + 4a_2 + 8a_3 = 2$, $3a_1 + 9a_2 + 27a_3 = 3$. Quindi $p(x) = 1 - 5x + 5x^2 - x^3$.
2. Lagrange: $p(x) = -\frac{1}{6}(x - 1)(x - 2)(x - 3) - \frac{3}{2} x (x - 1)(x - 3) + \frac{2}{3} x (x - 1)(x - 2)$, poiché $f_1 = 0$. Newton: la tabella ha le prime differenze $-1, 3, 1$, poi $2, -1$, poi $-1$, quindi $p(x) = 1 - x + 2x(x - 1) - x(x - 1)(x - 2)$.
3. Tutte e tre danno $p(1.5) = 1.375$: per esempio $1 - 1.5 + 1.5 + 0.375$ nella forma di Newton.
:::

::: hint exr:itp-weights-three
$w_j = 1/\prod_{k \ne j} (x_j - x_k)$.
:::

::: solution exr:itp-weights-three
1. $w_0 = 1/((-1)(-3)) = \frac{1}{3}$, $w_1 = 1/((1)(-2)) = -\frac{1}{2}$, $w_2 = 1/((3)(2)) = \frac{1}{6}$.
2. In $x = 1$ i termini $w_j/(1 - x_j)$ sono $\frac{1}{6}, -\frac{1}{2}, -\frac{1}{6}$. Il numeratore è $\frac{3}{6} - \frac{1}{2} - \frac{3}{6} = -\frac{1}{2}$ e il denominatore è $-\frac{1}{2}$, quindi $p(1) = 1$.
3. $p(x) = 1 + bx + cx^2$ con $-b + c = 2$ e $2b + 4c = 2$ dà $p(x) = x^2 - x + 1$, e $p(1) = 1$.
:::

::: hint exr:itp-table-power
Per la parte 3, dimostra che $f[j, \dots, j + k] = 2^{j}/k!$ per induzione su $k$.
:::

::: solution exr:itp-table-power
1. Le colonne sono $1, 2, 4, 8$; poi $1, 2, 4$; poi $\frac{1}{2}, 1$; poi $\frac{1}{6}$.
2. $p(1.5) = 1 + 1.5 + \frac{1}{2} \cdot 1.5 \cdot 0.5 + \frac{1}{6} \cdot 1.5 \cdot 0.5 \cdot (-0.5) = 2.8125$, contro $\sqrt{8} = 2.8284$.
3. Per $k = 0$ è $2^{j}$. Per l'@eq:itp-divided-rec, $f[j, \dots, j + k] = \bigl( 2^{j + 1} - 2^{j} \bigr)/((k - 1)! \, k) = 2^{j}/k!$. Prendi $j = 0$.
:::

::: hint exr:itp-lebesgue-small
Per tre punti, $\lambda_2$ è pari, quindi considera $[0, 1]$, dove solo $\ell_0$ cambia segno.
:::

::: solution exr:itp-lebesgue-small
1. $\ell_0 = (b - x)/(b - a)$ e $\ell_1 = (x - a)/(b - a)$ sono non negative su $[a, b]$ con somma $1$.
2. $\ell_0 = \frac{1}{2} x (x - 1)$, $\ell_1 = 1 - x^2$, $\ell_2 = \frac{1}{2} x (x + 1)$. Su $[0, 1]$, $\lambda_2(x) = \frac{1}{2} x(1 - x) + 1 - x^2 + \frac{1}{2} x (x + 1) = 1 + x - x^2$. Per simmetria $\lambda_2(x) = 1 + \lvert x \rvert - x^2$, con valore massimo $\frac{5}{4}$ in $x = \pm \frac{1}{2}$.
:::

::: hint exr:itp-vandermonde-columns
Dopo le operazioni, la colonna $j \ge 1$ della riga $i$ contiene $x_i^{j - 1}(x_i - x_0)$.
:::

::: solution exr:itp-vandermonde-columns
Procedendo da destra a sinistra, la colonna $j - 1$ è ancora invariata quando la colonna $j$ la utilizza, e le operazioni non cambiano il determinante. La riga $0$ diventa $(1, 0, \dots, 0)$, quindi il determinante è uguale a quello delle righe $i = 1, \dots, n$ con elementi $x_i^{j - 1}(x_i - x_0)$, $j = 1, \dots, n$. Estrai il fattore $x_i - x_0$ da ogni riga. Ciò che resta è il determinante di Vandermonde di $x_1, \dots, x_n$, quindi $\det V = \prod_{i \ge 1} (x_i - x_0) \det V(x_1, \dots, x_n)$, e l'induzione dà la formula del prodotto.
:::

::: hint exr:itp-sin-five
$\lvert \sin^{(5)} \rvert = \lvert \cos \rvert \le 1$. Confronta $n! / 4 = 6$ con il valore massimo di $\lvert t (t - 1)(t - 2)(t - 3)(t - 4) \rvert$ su $[0, 4]$.
:::

::: solution exr:itp-sin-five
1. Con $n = 4$ e $h = \pi/8$, la stima è $\frac{1}{5!} \cdot \frac{4! \, h^5}{4} = \frac{h^5}{20} \approx 4.7 \cdot 10^{-4}$.
2. Il valore massimo di $\lvert t (t - 1) \cdots (t - 4) \rvert$ su $[0, 4]$ è circa $3.63$, non $6$, quindi il vero valore di $\lvert \ell \rvert$ dà $3.63 h^5/120 \approx 2.8 \cdot 10^{-4}$. Il resto della differenza deriva da $\lvert \cos \xi \rvert < 1$.
:::

::: hint exr:itp-powers
L'interpolante di un polinomio di grado al più $n$ è il polinomio stesso.
:::

::: solution exr:itp-powers
1. L'interpolante di $x^{m}$, $m \le n$, è $x^{m}$, e il suo coefficiente di $x^{n}$ è $1$ per $m = n$ e $0$ per $m < n$.
2. Poiché $\ell(x) = x^{n + 1} - (x_0 + \dots + x_n) x^{n} + \dots$, il polinomio $q = x^{n + 1} - \ell$ sta in $\mathcal{P}_n$ con $q(x_i) = x_i^{n + 1}$. Quindi $q$ è l'interpolante, e il suo coefficiente di $x^{n}$ è $x_0 + \dots + x_n$.
:::

::: hint exr:itp-cheb-first
$T_{n + 1}$ ha coefficiente direttivo $2^{n}$, e $T_{n + 1}'(\cos \theta) = (n + 1) \sin((n + 1)\theta)/\sin \theta$.
:::

::: solution exr:itp-cheb-first
1. $T_{n + 1}(\cos \theta) = \cos (n + 1) \theta$ si annulla negli $n + 1$ punti distinti $x_j$, e il suo coefficiente direttivo è $2^{n}$, quindi $\ell = 2^{-n} T_{n + 1}$, e $\lvert T_{n + 1} \rvert \le 1$ su $[-1, 1]$.
2. $\ell'(x_j) = 2^{-n} (n + 1) \sin((n + 1)\theta_j)/\sin \theta_j$ e $\sin((2j + 1)\pi/2) = (-1)^{j}$. Quindi $w_j = 1/\ell'(x_j) = \frac{2^{n}}{n + 1} (-1)^{j} \sin \theta_j$.
:::

::: hint exr:itp-spline-three
Per simmetria $s(x) = s(2 - x)$; l'incognita è una sola, $M_1$.
:::

::: solution exr:itp-spline-three
1. Qui $h = 1$, $d_0 = 1$, $d_1 = -1$, e l'@eq:itp-spline-system diventa $4 M_1 = -12$, quindi $M_1 = -3$. Per l'@eq:itp-spline-piece, $s(x) = \frac{1}{2}(3x - x^3)$ su $[0, 1]$ e $s(x) = s(2 - x)$ su $[1, 2]$.
2. $s'' = -3x$ su $[0, 1]$, quindi $\int_0^2 s''^2 = 2 \int_0^1 9 x^2 \, dx = 6$. Il polinomio quadratico è $2x - x^2$ con derivata seconda $-2$, e $\int_0^2 4 \, dx = 8 > 6$.
:::

::: hint exr:itp-hermite-recip
La tabella su $0, 0, 1, 1$ inizia con $f[0, 0] = -1$, $f[0, 1] = -\frac{1}{2}$, $f[1, 1] = -\frac{1}{4}$.
:::

::: solution exr:itp-hermite-recip
1. La colonna successiva è $\frac{1}{2}, \frac{1}{4}$ e l'ultimo elemento è $-\frac{1}{4}$, quindi $p(x) = 1 - x + \frac{1}{2} x^2 - \frac{1}{4} x^2 (x - 1)$.
2. $p(\frac{1}{2}) = \frac{21}{32}$ e $f(\frac{1}{2}) = \frac{2}{3}$, quindi l'errore è $\frac{1}{96}$. Con $f^{(4)}(x) = 24 (1 + x)^{-5}$ e $\ell(\frac{1}{2})^2 = \frac{1}{16}$, @eq:itp-hermite-error dà $(1 + \xi)^{-5}/16$, che è compreso tra $\frac{1}{512}$ e $\frac{1}{16}$.
3. $(1 + \xi)^{-5} = \frac{1}{6}$, quindi $\xi = 6^{1/5} - 1 \approx 0.431$.
:::

::: hint exr:itp-abs-rate
Per $n$ pari il punto $0$ è un nodo, quindi prendi molti punti nei due intervalli accanto a $0$. Adatta una retta all'errore in $\log$ rispetto a $\log n$.
:::

::: solution exr:itp-abs-rate
1. I prodotti $n \lVert f - p_n \rVert_\infty$ sono $0.59688$, $0.59692$, $0.59693$ per $n = 100, 200, 500$ e $0.59693$ per $n = 1000$. Quindi $\alpha = 1$ e $C \approx 0.597$.
2. L'errore è massimo negli intervalli accanto a $0$, a circa $0.4$ della loro lunghezza. Lontano da $0$ la funzione è analitica, e l'errore lì è molto più piccolo. Lo spigolo in $0$ limita il tasso a $1/n$.
:::

::: hint exr:itp-holladay-clamped
Segui la dimostrazione del @thm:itp-holladay. Quale fattore del termine al bordo si annulla ora?
:::

::: solution exr:itp-holladay-clamped
Poni $e = g - s$. Come nella dimostrazione del @thm:itp-holladay, basta che $\int_a^b s'' e'' = 0$. L'integrazione per parti dà $\bigl[ s'' e' \bigr]_a^b - \sum_i c_i \bigl( e(x_{i + 1}) - e(x_i) \bigr)$. Ora $e'(a) = e'(b) = 0$ perché $g$ e $s$ hanno le stesse pendenze agli estremi, e $e(x_i) = 0$. L'uguaglianza impone $e'' = 0$, quindi $e$ è lineare e si annulla nei nodi; quindi $e = 0$.
:::

::: hint exr:itp-lebesgue-lower
Prendi $h = 1$. Allora $\lvert \ell'(x_j) \rvert = j! \, (n - j)!$, e $\lvert \ell(\frac{1}{2}) \rvert = (2n)!/(2 \cdot 4^{n} \, n!)$.
:::

::: solution exr:itp-lebesgue-lower
La costante $\Lambda_n$ non cambia con la sostituzione $x \mapsto a + hx$, quindi prendi $h = 1$. Intanto $\lvert \ell(\frac{1}{2}) \rvert = \frac{1}{2} \prod_{k = 1}^{n} \frac{2k - 1}{2} = (2n)!/(2 \cdot 4^{n} \, n!)$. Per l'@eq:itp-lj-from-ell, $\lvert \ell_j(\frac{1}{2}) \rvert = \lvert \ell(\frac{1}{2}) \rvert / (\lvert \frac{1}{2} - j \rvert \, j! \, (n - j)!)$, e $\lvert \frac{1}{2} - j \rvert \le n$. Sommando con $\sum_j \frac{1}{j! (n - j)!} = \frac{2^{n}}{n!}$ si ottiene
$$ \Lambda_n \ge \lambda_n(\tfrac{1}{2}) \ge \binom{2n}{n} \frac{2^{n}}{2n \cdot 4^{n}} \ge \frac{2^{n}}{2n (2n + 1)} \ge \frac{2^{n}}{8 n^2} . $$
:::

::: hint exr:itp-derivative-node
Scrivi $f(x) - p_n(x) = f[x_0, \dots, x_n, x] \, \ell(x)$ per $x$ diverso dai nodi, dividi per $x - x_k$ e fai tendere $x \to x_k$.
:::

::: solution exr:itp-derivative-node
Poiché $f(x_k) = p_n(x_k)$, $f'(x_k) - p_n'(x_k) = \lim_{x \to x_k} (f(x) - p_n(x))/(x - x_k)$. Per la dimostrazione del @thm:itp-error, $f(x) - p_n(x) = g(x) \, \ell(x)$ con $g(x) = f^{(n + 1)}(\xi_x)/(n + 1)!$ per un opportuno $\xi_x \in [a, b]$. Inoltre $\ell(x)/(x - x_k) \to \ell'(x_k) \ne 0$. Quindi $g(x)$ ha un limite $L$, e $L$ è compreso tra il valore minimo e il valore massimo di $f^{(n + 1)}/(n + 1)!$ su $[a, b]$. Per il teorema dei valori intermedi $L = f^{(n + 1)}(\xi)/(n + 1)!$ per un opportuno $\xi \in [a, b]$.
:::

::: hint exr:itp-clamped-system
Le righe agli estremi hanno $2h_0 > h_0$ e $2h_{n - 1} > h_{n - 1}$. Per la parte 2, usa l'unicità.
:::

::: solution exr:itp-clamped-system
1. Nella prima riga l'elemento diagonale $2h_0$ supera $h_0$, nell'ultima riga $2h_{n - 1}$ supera $h_{n - 1}$, e le righe interne sono quelle della @prop:itp-spline-system. L'argomento con il $\lvert M_i \rvert$ massimo di quella dimostrazione mostra che la matrice è non singolare, quindi gli $M_i$ e la spline esistono e sono unici.
2. Un cubico $f$ appartiene a $C^2$, è un cubico su ogni pezzo, assume i valori $y_i$ e ha le pendenze agli estremi $\alpha, \beta$. Quindi è una spline vincolata per quei dati, e per la parte 1 coincide con $s$.
:::
