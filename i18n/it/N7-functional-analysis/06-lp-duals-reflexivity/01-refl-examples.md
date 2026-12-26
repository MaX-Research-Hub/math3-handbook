---
title: Funzionali dati da funzioni
source: content/N7-functional-analysis/06-lp-duals-reflexivity/01-refl-examples.md
source_hash: "c38dbeb9"
translator: agent
reviewed_by: ""
---

La disuguaglianza di Hölder trasforma ogni funzione di $L^q$ in un funzionale limitato su $L^p$. Questa sezione calcola la norma di questo funzionale e trova il vettore unitario in cui è raggiunta.

Sia $1 \le p \le \infty$ e $g \in L^q(\mu)$. Per $f \in L^p(\mu)$ poniamo
$$ \varphi_g(f) = \int f g \, d\mu . $$
Per il @thm:lsp-holder il prodotto $f g$ è integrabile e $|\varphi_g(f)| \le \lVert g \rVert_q \lVert f \rVert_p$. Quindi $\varphi_g$ è un funzionale limitato su $L^p(\mu)$ con $\lVert \varphi_g \rVert \le \lVert g \rVert_q$, e l'applicazione $g \mapsto \varphi_g$ da $L^q$ a $(L^p)^*$ è lineare. Per la misura di conteggio su $\mathbb{N}$ è l'applicazione $b \mapsto \varphi_b$ del Capitolo 3.

## La funzione normante

::: definition def:refl-norming (Funzione normante)
Sia $1 < p < \infty$ e sia $f \in L^p(\mu)$ con $f \ne 0$. La funzione normante di $f$ è
$$ u_f = \frac{|f|^{p - 1} \operatorname{sgn} f}{\lVert f \rVert_p^{p - 1}} , $$
dove $\operatorname{sgn} f$ vale $1$, $0$ oppure $-1$ nei punti in cui $f$ è positiva, nulla o negativa.
:::

::: lean def:refl-norming
:::

Poiché $(p - 1) q = p$, si ha $|u_f|^q = |f|^p / \lVert f \rVert_p^p$ e $f u_f = |f|^p / \lVert f \rVert_p^{p - 1}$. Integra e ottieni
$$ \lVert u_f \rVert_q = 1 , \qquad \varphi_{u_f}(f) = \int f u_f \, d\mu = \lVert f \rVert_p . $$
Quindi $\varphi_{u_f}$ è un funzionale normante di $f$ nel senso del @thm:hahn-norming, e qui ha una formula esplicita. Per $p = 2$ la funzione normante è il vettore unitario $f / \lVert f \rVert_2$, come nel teorema di Riesz-Fréchet (@thm:hilb-riesz-frechet). La definizione si applica anche a $g \in L^q$ con $p$ e $q$ scambiati, e allora $u_g \in L^p$.

Nella disuguaglianza di Hölder vale l'uguaglianza esattamente quando $f g \ge 0$ e $|f|^p$ e $|g|^q$ sono proporzionali: è il caso di uguaglianza nel @thm:lsp-holder. La coppia $f$ e $u_f$ ha entrambe le proprietà, poiché $|u_f|^q = |f|^p / \lVert f \rVert_p^p$. La @fig:refl-holder-equality mostra una coppia di questo tipo e una coppia non proporzionale.

::: figure fig:refl-holder-equality {fig=n7-refl-holder-equality width=0.9}
La funzione $f(t) = 2 - 3t$ di $L^3[0, 1]$ e due funzioni $g$ con $f g \ge 0$. A sinistra: $g = u_f$. Le curve $|f|^3$ e $|g|^{3/2}$ sono proporzionali, e $\int_0^1 f g = \lVert f \rVert_3 \lVert g \rVert_{3/2}$. A destra: $g = f$. Le curve non sono proporzionali, e $\int_0^1 f g < \lVert f \rVert_3 \lVert g \rVert_{3/2}$.
:::

## La norma di $\varphi_g$

::: proposition prop:refl-holder-norm (La norma di un funzionale dato da una funzione)
Sia $1 \le p \le \infty$ e $g \in L^q(\mu)$. Per $p = 1$ supponiamo che $\mu$ sia σ-finita. Allora $\lVert \varphi_g \rVert = \lVert g \rVert_q$. Per $1 < p < \infty$ e $g \ne 0$, la norma è raggiunta sulla sfera unitaria di $L^p$ esattamente in $f = u_g$.
:::

::: proof
La disuguaglianza di Hölder dà $\lVert \varphi_g \rVert \le \lVert g \rVert_q$, e possiamo supporre $g \ne 0$.

Sia $1 < p < \infty$. Allora $\lVert u_g \rVert_p = 1$ e $\varphi_g(u_g) = \lVert g \rVert_q$. Viceversa, sia $\lVert f \rVert_p = 1$ e $\int f g \, d\mu = \lVert g \rVert_q$. Allora entrambe le disuguaglianze $\int f g \le \int |f g| \le \lVert f \rVert_p \lVert g \rVert_q$ sono uguaglianze. La prima dà $f g \ge 0$ quasi ovunque. La seconda dà $|f|^p = |g|^q / \lVert g \rVert_q^q$ quasi ovunque, per il caso di uguaglianza nel @thm:lsp-holder. Quindi $|f| = |u_g|$, e $f$ ha il segno di $g$. Dunque $f = u_g$.

Sia $p = \infty$ e $q = 1$. Allora $f = \operatorname{sgn} g$ ha $\lVert f \rVert_\infty \le 1$ e $\varphi_g(f) = \int |g| \, d\mu = \lVert g \rVert_1$.

Sia $p = 1$, $q = \infty$ e $0 < c < \lVert g \rVert_\infty$. L'insieme $A = \{ |g| > c \}$ ha $\mu(A) > 0$. Poiché $\mu$ è σ-finita, $A$ contiene un sottoinsieme $B$ con $0 < \mu(B) < \infty$. Poniamo $f = \mu(B)^{-1} \mathbf{1}_B \operatorname{sgn} g$. Allora $\lVert f \rVert_1 = 1$ e $\varphi_g(f) = \mu(B)^{-1} \int_B |g| \, d\mu \ge c$. Quindi $\lVert \varphi_g \rVert \ge c$ per ogni $c < \lVert g \rVert_\infty$.
:::

::: lean prop:refl-holder-norm
:::

Quindi l'applicazione $g \mapsto \varphi_g$ conserva le norme ed è iniettiva. Per $p = 1$ l'ipotesi su $\mu$ è necessaria, e la norma può non essere raggiunta (@exr:refl-l1-not-attained).

::: example ex:refl-infinite-atom (Un punto di misura infinita)
Sia $\Omega = \{ a \}$ con $\mu(\{ a \}) = \infty$. Una funzione $f$ con $\int |f| \, d\mu < \infty$ deve avere $f(a) = 0$, quindi $L^1(\mu) = \{ 0 \}$. Ogni costante appartiene a $L^\infty(\mu)$, quindi $L^\infty(\mu)$ è la retta $\mathbb{R}$. Ogni $\varphi_g$ è il funzionale $0$ su $L^1(\mu)$, e $\lVert \varphi_g \rVert = 0 < \lVert g \rVert_\infty$ per $g \ne 0$.
:::

## Il piano del capitolo

L'applicazione $g \mapsto \varphi_g$ è un'isometria di $L^q$ in $(L^p)^*$, per $p = 1$ quando $\mu$ è σ-finita. La domanda è se è suriettiva. La Sezione 6.2 dimostra che lo è per $1 < p < \infty$ e per ogni misura, e la Sezione 6.3 fa lo stesso per $p = 1$ e una misura σ-finita. Per $p = \infty$ non lo è. La Sezione 6.4 definisce quindi gli spazi riflessivi, e le Sezioni da 6.5 a 6.7 li studiano.

Per una funzione a gradini su $[0, 1]$ la funzione normante è a sua volta una funzione a gradini, e un programma può calcolarla. Sia $f$ di valore $f_i$ sull'$i$-esimo di $m$ intervalli di lunghezza $1 / m$.

::: algorithm alg:refl-norming (La funzione normante di una funzione a gradini)
1. dati $1 < p < \infty$ e i valori $f_1, \dots, f_m$ di una funzione a gradini $f$, non tutti nulli
2. poni $N = \big( \frac1m \sum_i |f_i|^p \big)^{1/p}$, la norma $\lVert f \rVert_p$
3. per ogni $i$ poni $g_i = (|f_i| / N)^{p - 1} \operatorname{sgn} f_i$, il valore di $u_f$ sull'$i$-esimo intervallo
4. restituisci $g_1, \dots, g_m$ e l'accoppiamento $\frac1m \sum_i f_i g_i$
:::

```go file=examples/N7/lpdual/lpdual.go region=norming
m := float64(len(f))
n := 0.0
for _, v := range f {
    n += math.Pow(math.Abs(v), p)
}
n = math.Pow(n/m, 1/p)
g := make([]float64, len(f))
pair := 0.0
for i, v := range f {
    g[i] = math.Copysign(math.Pow(math.Abs(v)/n, p-1), v)
    pair += v * g[i] / m
}
return g, pair
```

L'accoppiamento è uguale a $N$ a meno degli arrotondamenti, e questo verifica l'identità $\int f u_f = \lVert f \rVert_p$. Per i valori di $1 - 2t$ nei punti medi di $1000$ intervalli e $p = 3$, il programma dà $N \approx 0.62996$, vicino a $4^{-1/3}$.

::: check chk:refl-examples
1. Trova la funzione normante di $\mathbf{1}_{[0, 1/2]}$ in $L^p[0, 1]$, per $1 < p < \infty$.
2. Sia $g(t) = t^2$ su $[0, 1]$. Trova la norma di $\varphi_g$ su $L^4[0, 1]$ e il vettore unitario in cui è raggiunta.
3. Nell'@ex:refl-infinite-atom, che cos'è $L^p(\mu)$ per $1 < p < \infty$? Questo contraddice la @prop:refl-holder-norm?
:::
