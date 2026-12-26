---
title: Le medie su palle
source: content/N6-measure/10-differentiation/01-ldiff-averages.md
source_hash: "4a192b46"
translator: agent
reviewed_by: ""
---

In $\mathbb{R}^n$ con la norma euclidea $|x|$, sia $B(x, r) = \{ y : |y - x| < r \}$ la palla aperta di raggio $r > 0$ centrata in $x$. Per la @prop:omeas-dilation, $m(B(x, r)) = r^n m(B(0, 1))$. Su $\mathbb{R}$ la palla è l'intervallo $(x - r, x + r)$ di lunghezza $2r$. Per definire la media di $f$ su ogni palla, $f$ deve essere integrabile sugli insiemi limitati, ma non per forza su tutto $\mathbb{R}^n$.

::: definition def:ldiff-locally-integrable (Funzione localmente integrabile)
Una funzione misurabile $f : \mathbb{R}^n \to \mathbb{R}$ è **localmente integrabile** se $\int_K |f| \, dm < \infty$ per ogni compatto $K \subseteq \mathbb{R}^n$. Queste funzioni formano lo spazio $L^1_{\mathrm{loc}}(\mathbb{R}^n)$.
:::

Le funzioni continue sono localmente integrabili, e così ogni $f \in L^p(\mathbb{R}^n)$ con $1 \le p \le \infty$, per la disuguaglianza di Hölder su $K$ (@thm:lsp-holder). La funzione $1 / |x|$ su $\mathbb{R}$ non lo è, poiché il suo integrale su $[-1, 1]$ è infinito. Per $f \in L^1_{\mathrm{loc}}(\mathbb{R}^n)$, $x \in \mathbb{R}^n$ e $r > 0$, la media di $f$ su $B(x, r)$ è
$$ A_r f(x) = \frac{1}{m(B(x, r))} \int_{B(x, r)} f \, dm . $$ {#eq:ldiff-average}
Su $\mathbb{R}$ coincide con la media sulla finestra $A_h f$ del Capitolo 1 con $h = r$, poiché gli estremi della finestra formano un insieme di misura nulla. La @fig:ldiff-averages la mostra come l'altezza di un rettangolo.

::: figure fig:ldiff-averages {fig=n6-ldiff-averages width=0.95}
A sinistra: la funzione continua $f(x) = 1 + \frac12 \sin 3x + \frac{x}{4}$ (in nero), e il rettangolo sulla finestra $(x_0 - r, x_0 + r)$ con $x_0 = 1$ e $r = 0.6$ che ha la stessa area della regione sotto $f$. La sua altezza è $A_r f(x_0) \approx 1.288$. A destra: $A_r f(x_0)$ in funzione di $r$ (a colori). Tende a $f(x_0) \approx 1.321$ e resta tra le curve tratteggiate $f(x_0) \pm \omega(r)$, dove $\omega(r)$ è il valore massimo di $|f(y) - f(x_0)|$ sulla finestra.
:::

::: proposition prop:ldiff-continuous-averages (Medie di funzioni continue)
Sia $f \in L^1_{\mathrm{loc}}(\mathbb{R}^n)$.

1. Per ogni $r > 0$ la funzione $x \mapsto A_r f(x)$ è continua su $\mathbb{R}^n$.
2. Se $f$ è continua in $x$, allora $A_r f(x) \to f(x)$ per $r \to 0$.
3. Se $f$ è uniformemente continua, allora $A_r f \to f$ uniformemente su $\mathbb{R}^n$ per $r \to 0$.
:::

::: proof
Poiché $\int_{B(x, r)} f(x) \, dy = f(x) \, m(B(x, r))$,
$$ |A_r f(x) - f(x)| \le \frac{1}{m(B(x, r))} \int_{B(x, r)} |f(y) - f(x)| \, dy \le \sup_{|y - x| < r} |f(y) - f(x)| . $$ {#eq:ldiff-average-error}
L'estremo superiore tende a $0$ quando $f$ è continua in $x$, e uniformemente rispetto a $x$ quando $f$ è uniformemente continua. Questo dimostra i punti 2 e 3.

Per il punto 1, sia $x_k \to x$. La sfera $\{ y : |y - x| = r \}$ è contenuta in $B(x, r + \delta) \setminus B(x, r - \delta)$ per ogni $\delta > 0$ abbastanza piccolo, un insieme di misura $((r + \delta)^n - (r - \delta)^n) \, m(B(0, 1))$. Quindi la sfera ha misura nulla, e per $y$ che non le appartiene $\mathbf{1}_{B(x_k, r)}(y) \to \mathbf{1}_{B(x, r)}(y)$. Quando $|x_k - x| < 1$, le funzioni $f \mathbf{1}_{B(x_k, r)}$ sono dominate da $|f| \mathbf{1}_{B(x, r + 1)}$, che è integrabile. La convergenza dominata (@thm:mct-dominated) dà $\int_{B(x_k, r)} f \to \int_{B(x, r)} f$, e $m(B(x_k, r)) = m(B(x, r))$.
:::

Per una funzione con un salto il limite può differire da $f(x)$: per $f = \mathbf{1}_{[0, 1]}$, $A_r f(0) = \frac12$ per $r \le 1$ (@fig:riem-milestone). Inoltre le medie non vedono gli insiemi di misura nulla. Per $f = \mathbf{1}_{\mathbb{Q}}$ ogni media è $0$, quindi il limite è $0 \ne f(x)$ in ogni $x$ razionale. Il meglio che possiamo sperare è un limite uguale a $f(x)$ per quasi ogni $x$.

::: check chk:ldiff-averages
1. Calcola $A_r f(x)$ per $f(x) = x^2$ su $\mathbb{R}$.
2. In $\mathbb{R}^2$, sia $f$ l'indicatrice del semipiano $\{ (y_1, y_2) : y_1 \ge 0 \}$. Calcola $A_r f(0)$.
3. La funzione $|x|^{-1/2}$ è localmente integrabile su $\mathbb{R}$?
:::
