---
title: La grandezza di una funzione
source: content/N6-measure/08-lp-spaces/01-lsp-norms.md
source_hash: "231b3ead"
translator: agent
reviewed_by: ""
---

In questo capitolo $(X, \mathcal{A}, \mu)$ è uno spazio di misura e «funzione» vuol dire funzione misurabile su $X$ a valori in $[-\infty, \infty]$. La funzione $f$ della @fig:lsp-opening ha grandezza $\int |f|$ e $(\int f^2)^{1/2}$. Lo stesso procedimento funziona con qualsiasi potenza $p \ge 1$.

## Le norme $\lVert f \rVert_p$

::: definition def:lsp-norm (Norma $L^p$)
Sia $1 \le p < \infty$. La **norma $L^p$** di una funzione $f$ è
$$ \lVert f \rVert_p = \Big( \int |f|^p \, d\mu \Big)^{1/p} , $$
un numero in $[0, \infty]$, con $\infty^{1/p} = \infty$.
:::

Per la $f$ della @fig:lsp-opening, $\int |f|^p = \frac14 2^p + \frac34$. Quindi $\lVert f \rVert_1 = 1.25$, $\lVert f \rVert_2 \approx 1.323$, $\lVert f \rVert_4 \approx 1.476$ e $\lVert f \rVert_{10} \approx 1.742$. Al crescere di $p$, i valori grandi di $|f|$ pesano sempre di più e le norme salgono verso l'altezza $2$ (@exr:lsp-limit-infinity).

L'altezza non deve accorgersi di un insieme di misura nulla, perché un insieme di misura nulla non cambia un integrale. Misuriamo quindi l'altezza a meno di insiemi di misura nulla.

::: definition def:lsp-ess-sup (Estremo superiore essenziale)
L'**estremo superiore essenziale** di una funzione $f$ è
$$ \lVert f \rVert_\infty = \operatorname*{ess\,sup} |f| = \inf \{ M \ge 0 : |f| \le M \text{ quasi ovunque} \} , $$
con $\inf \varnothing = \infty$.
:::

L'estremo inferiore è raggiunto: $|f| \le \lVert f \rVert_\infty$ quasi ovunque. Infatti, se $M = \lVert f \rVert_\infty < \infty$, l'insieme $\{|f| > M\}$ è l'unione degli insiemi di misura nulla $\{|f| > M + \frac1k\}$ per $k \ge 1$. Per esempio, l'indicatrice $\mathbf{1}_{\mathbb{Q}}$ su $\mathbb{R}$ ha estremo superiore $1$, ma $\lVert \mathbf{1}_{\mathbb{Q}} \rVert_\infty = 0$, perché $\mathbb{Q}$ è un insieme di misura nulla.

## La misura di conteggio e le palle unitarie

Sia $\mu$ la misura di conteggio su $\{1, 2\}$. Una funzione è una coppia $(x, y)$ e
$$ \lVert (x, y) \rVert_p = \big( |x|^p + |y|^p \big)^{1/p}, \qquad \lVert (x, y) \rVert_\infty = \max(|x|, |y|) , $$
dato che l'unico insieme di misura nulla è $\varnothing$. Il caso $p = 2$ è la lunghezza di un vettore nel piano. La @fig:lsp-unit-balls disegna le palle unitarie $\{\lVert (x, y) \rVert_p \le 1\}$.

::: figure fig:lsp-unit-balls {fig=n6-lsp-unit-balls width=0.7}
Le palle unitarie $\lVert (x, y) \rVert_p \le 1$ del piano per $p = 1, 1.5, 2, 4$ e $\infty$, dall'interno verso l'esterno. Per $p = 1$ la palla è un quadrato appoggiato su un vertice, per $p = 2$ è il disco e per $p = \infty$ è il quadrato $[-1, 1]^2$. Le palle crescono con $p$.
:::

La misura di conteggio su $\{1, \dots, n\}$ dà le norme di $\mathbb{R}^n$ che N2 ha usato per $p = 1$ e $p = \infty$. La misura di conteggio su $\mathbb{N}$ dà le successioni: $\lVert x \rVert_p = (\sum_k |x_k|^p)^{1/p}$, come nello spazio $\ell^p$ di N3, e $\lVert x \rVert_\infty = \sup_k |x_k|$.

## Gli spazi $L^p$

::: definition def:lsp-space (Spazio $L^p$)
Sia $1 \le p \le \infty$. Diciamo che due funzioni sono equivalenti quando sono uguali quasi ovunque. Lo **spazio $L^p$** $L^p(\mu)$ è l'insieme delle classi delle funzioni $f$ con $\lVert f \rVert_p < \infty$.
:::

Funzioni equivalenti hanno la stessa norma: se $p < \infty$ per la @prop:lint-zero-ae applicata a $|f|^p$, e se $p = \infty$ perché gli insiemi $\{|f| > M\}$ cambiano di un insieme di misura nulla. Come N3 ha fatto per $L^1[a, b]$, trattiamo una classe come una funzione e scriviamo $f \in L^p$. Scriviamo $L^p(\mathbb{R}^n)$ per la misura di Lebesgue $m$ su $\mathbb{R}^n$, e $L^p(E)$ per $m$ su un insieme misurabile $E$. Allora $L^1(\mu)$ è lo spazio delle funzioni integrabili (@def:lint-integrable), con $\lVert f \rVert_1 = \int |f| \, d\mu$.

Una funzione $f \in L^p$ è finita quasi ovunque: se $p < \infty$ per la @prop:lint-finite-ae applicata a $|f|^p$, e se $p = \infty$ perché $|f| \le \lVert f \rVert_\infty$ quasi ovunque. Quindi la somma $f + g$ di due funzioni di $L^p$ è definita quasi ovunque. Appartiene a $L^p$: per $p < \infty$,
$$ |f + g|^p \le \big( 2 \max(|f|, |g|) \big)^p \le 2^p \big( |f|^p + |g|^p \big) , $$ {#eq:lsp-sum-bound}
e per $p = \infty$, $|f + g| \le \lVert f \rVert_\infty + \lVert g \rVert_\infty$ quasi ovunque. Inoltre $\lVert c f \rVert_p = |c| \, \lVert f \rVert_p$. Quindi $L^p(\mu)$ è uno spazio vettoriale. Infine, $\lVert f \rVert_p = 0$ esattamente quando $f = 0$ quasi ovunque (@prop:lint-zero-ae), cioè quando $f$ è lo zero di $L^p$. La disuguaglianza triangolare è l'unica proprietà di una norma che manca ancora. La @sec:lsp-holder la dimostra, e allora $L^p(\mu)$ è uno spazio normato (@def:nsp-normed-space).

::: check chk:lsp-norms
1. Calcola $\lVert f \rVert_1$, $\lVert f \rVert_2$ e $\lVert f \rVert_\infty$ per $f(x) = x$ su $[0, 1]$.
2. Per la misura di conteggio su $\{1, 2\}$, calcola le tre norme $\lVert (3, 4) \rVert_1$, $\lVert (3, 4) \rVert_2$ e $\lVert (3, 4) \rVert_\infty$.
3. Modifica $f(x) = x$ su $[0, 1]$ ponendo il valore $5$ in $x = \frac12$. Perché $\lVert f \rVert_\infty$ resta $1$?
:::
