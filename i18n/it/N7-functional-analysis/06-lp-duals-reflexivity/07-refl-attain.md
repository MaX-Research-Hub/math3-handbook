---
title: Funzionali che raggiungono la loro norma
source: content/N7-functional-analysis/06-lp-duals-reflexivity/07-refl-attain.md
source_hash: "803b8810"
translator: agent
reviewed_by: ""
---

Sulla palla unitaria di $L^p$ con $1 < p < \infty$, ogni funzionale limitato raggiunge il suo massimo, nella funzione normante della @prop:refl-holder-norm. Questa sezione mostra che lo stesso vale in ogni spazio riflessivo. In $c_0$, in $\ell^1$ e in $C[0, 1]$ questo non è vero, e può mancare anche il punto più vicino.

## Spazi riflessivi

::: proposition prop:refl-attain (Le norme sono raggiunte)
Sia $X$ uno spazio riflessivo e sia $\varphi \in X^*$. Allora esiste $x \in X$ con $\lVert x \rVert \le 1$ e $\varphi(x) = \lVert \varphi \rVert$.
:::

::: proof
Se $\varphi = 0$, prendi $x = 0$. Altrimenti applica la parte 2 del @thm:hahn-norming nello spazio normato $X^*$ al vettore $\varphi$. Il teorema dà un $\Phi \in X^{**}$ con $\lVert \Phi \rVert = 1$ e $\Phi(\varphi) = \lVert \varphi \rVert$. Poiché $X$ è riflessivo, $\Phi = J x$ per un $x \in X$, e $\lVert x \rVert = \lVert \Phi \rVert = 1$ per la @prop:hahn-bidual-isometry. Dunque $\varphi(x) = (J x)(\varphi) = \Phi(\varphi) = \lVert \varphi \rVert$.
:::

::: lean prop:refl-attain
:::

Nel 1964 James dimostrò il viceversa per gli spazi di Banach [@james1964]. Se ogni funzionale limitato su uno spazio di Banach raggiunge la sua norma sulla palla unitaria, allora lo spazio è riflessivo. La dimostrazione è lunga e questo libro non la riporta. Il verso dimostrato qui sopra basta per mostrare che alcuni spazi non sono riflessivi.

In $c_0$ poni $a_k = 2^{-k}$. Il funzionale $\varphi_a(x) = \sum_k 2^{-k} x_k$ ha norma $\lVert a \rVert_1 = 1$. Sia $x^{(n)}$ la successione con i primi $n$ termini uguali a $1$ e gli altri uguali a $0$. Allora $\varphi_a(x^{(n)}) = 1 - 2^{-n}$, quindi l'estremo superiore è $1$, ma nessun $x$ nella palla unitaria di $c_0$ soddisfa $\varphi_a(x) = 1$ (@ex:bsp-no-nearest). In $\ell^1$ poni $b_k = 1 - 1/k$. Il funzionale $\varphi_b$ ha norma $\lVert b \rVert_\infty = 1$, e $|\varphi_b(x)| < \lVert x \rVert_1$ per ogni $x \ne 0$. Entrambi i fatti vengono dall'@exr:bop-dual-c0-attain. Per la @prop:refl-attain, questo dimostra di nuovo che $c_0$ e $\ell^1$ non sono riflessivi.

Per $C[0, 1]$ poni
$$ \varphi(f) = \int_0^{1/2} f(t) \, dt - \int_{1/2}^1 f(t) \, dt . $$
Allora $|\varphi(f)| \le \int_0^1 |f| \le \lVert f \rVert_\infty$. Per $n \ge 1$ sia $h_n$ la funzione che vale $1$ su $[0, \frac12 - \frac1{2n}]$, $-1$ su $[\frac12 + \frac1{2n}, 1]$ ed è lineare nel tratto in mezzo. Allora $\lVert h_n \rVert_\infty = 1$ e $\varphi(h_n) = 1 - \frac1{2n}$, quindi $\lVert \varphi \rVert = 1$. Supponi $\lVert f \rVert_\infty \le 1$ e $\varphi(f) = 1$. Allora
$$ \int_0^{1/2} (1 - f) + \int_{1/2}^1 (1 + f) = 1 - \varphi(f) = 0 , $$
ed entrambi gli integrandi sono continui e $\ge 0$. Dunque $f = 1$ su $[0, \frac12]$ e $f = -1$ su $[\frac12, 1]$, e in $\frac12$ questo è impossibile. Il funzionale $\varphi$ non raggiunge la sua norma. La @fig:refl-not-attained mostra i due casi.

::: figure fig:refl-not-attained {fig=n7-refl-not-attained width=0.9}
A sinistra: i valori $\varphi_a(x^{(n)}) = 1 - 2^{-n}$ in $c_0$ per $n = 1, \dots, 8$, tutti sotto la norma $1$. A destra: le funzioni $h_n$ in $C[0, 1]$ per $n = 1, 2, 4$, e la funzione a gradini che vale $1$ su $[0, \frac12)$ e $-1$ su $[\frac12, 1]$, che non è continua.
:::

## Punti più vicini in un nucleo

Un funzionale che non raggiunge la sua norma dà un sottospazio chiuso in cui manca il punto più vicino.

::: proposition prop:refl-no-nearest (Distanza da un nucleo)
Sia $X$ uno spazio normato, sia $\varphi \in X^*$ con $\varphi \ne 0$ e sia $x_0 \in X$ con $\varphi(x_0) \ne 0$. Allora
$$ \operatorname{dist}(x_0, \ker \varphi) = \frac{|\varphi(x_0)|}{\lVert \varphi \rVert} , $$ {#eq:refl-kernel-distance}
e c'è un $z \in \ker \varphi$ con $\lVert x_0 - z \rVert = \operatorname{dist}(x_0, \ker \varphi)$ esattamente quando $\varphi$ raggiunge la sua norma sulla palla unitaria.
:::

::: proof
Per $z \in \ker \varphi$ si ha $|\varphi(x_0)| = |\varphi(x_0 - z)| \le \lVert \varphi \rVert \, \lVert x_0 - z \rVert$. Dunque la distanza è almeno $|\varphi(x_0)| / \lVert \varphi \rVert$. Sia $u \in X$ con $\lVert u \rVert \le 1$ e $\varphi(u) \ne 0$, e poni $z = x_0 - \frac{\varphi(x_0)}{\varphi(u)} u$. Allora $\varphi(z) = 0$ e $\lVert x_0 - z \rVert \le |\varphi(x_0)| / |\varphi(u)|$. Poiché $|\varphi(u)|$ si avvicina a $\lVert \varphi \rVert$ quanto si vuole, vale l'@eq:refl-kernel-distance. Se $\varphi(u) = \lVert \varphi \rVert$, questo $z$ è un punto più vicino.

Viceversa, sia $z \in \ker \varphi$ un punto più vicino e sia $d = \lVert x_0 - z \rVert > 0$. Allora $u = (x_0 - z)/d$ ha $\lVert u \rVert = 1$ e $|\varphi(u)| = |\varphi(x_0)| / d = \lVert \varphi \rVert$. Uno tra $u$ e $-u$ raggiunge la norma.
:::

::: lean prop:refl-no-nearest
:::

In uno spazio riflessivo ogni punto ha un punto più vicino in ogni nucleo. Per $C[0, 1]$ e la $\varphi$ qui sopra, poni $x_0(t) = 2 - 4t$. Allora $\varphi(x_0) = 1$, quindi la distanza da $x_0$ a $\ker \varphi$ è $1$, e nessun punto di $\ker \varphi$ si trova alla distanza $1$. La dimostrazione dà i punti $n_k = x_0 - c_k h_k$ di $\ker \varphi$, con $c_k = 1 / \varphi(h_k)$ e $\lVert x_0 - n_k \rVert = c_k \to 1$. La @fig:refl-no-nearest li mostra.

::: figure fig:refl-no-nearest {fig=n7-refl-no-nearest width=0.8}
La funzione $x_0(t) = 2 - 4t$ e i punti $n_k = x_0 - c_k h_k$ di $\ker \varphi$ in $C[0, 1]$ per $k = 2, 4, 8$. Le loro distanze da $x_0$ sono $\frac43$, $\frac87$ e $\frac{16}{15}$. La striscia in ombra contiene le funzioni a distanza al più $1$ da $x_0$, e nessun $n_k$ sta tutto dentro la striscia.
:::

## Quasi-massimizzatori su $C[0, 1]$

Sia $w$ una funzione a gradini su $[0, 1]$ e poni $\varphi_w(f) = \int_0^1 f w$ su $C[0, 1]$. Allora $\lVert \varphi_w \rVert \le \int_0^1 |w|$. La funzione a gradini $\operatorname{sgn} w$ raggiungerebbe questo valore, ma non è continua. Una media di $\operatorname{sgn} w$ su intervalli brevi è continua, ed è vicina a $\operatorname{sgn} w$ tranne vicino ai salti di $w$.

::: algorithm alg:refl-attain (Quasi-massimizzatori di un funzionale su $C[0, 1]$)
1. data una funzione a gradini $w$ su $[0, 1]$, un intero $n \ge 1$ e un numero $m$ di punti
2. prolunga $w$ fuori da $[0, 1]$ con i suoi valori agli estremi
3. per ogni $t$ sia $f_n(t)$ la media di $\operatorname{sgn} w$ su $[t - \frac1{2n}, t + \frac1{2n}]$
4. restituisci $\int_0^1 |w|$ e $\varphi_w(f_n)$, entrambi con la formula del punto medio con $m$ punti
:::

```go file=examples/N7/lpdual/lpdual.go region=attain
h := 1 / (2 * float64(n))
total, value := 0.0, 0.0
for j := 0; j < m; j++ {
    t := (float64(j) + 0.5) / float64(m)
    w := step(cuts, vals, t)
    total += math.Abs(w) / float64(m)
    value += sgnMean(cuts, vals, t-h, t+h) * w / float64(m)
}
return total, value
```

Ogni $f_n$ è continua con $\lVert f_n \rVert_\infty \le 1$, e $f_n \to \operatorname{sgn} w$ in ogni punto che non è un salto. Per la convergenza dominata $\varphi_w(f_n) \to \int_0^1 |w|$, quindi $\lVert \varphi_w \rVert = \int_0^1 |w|$. Per $w = 1$ su $[0, \frac12)$ e $w = -1$ su $[\frac12, 1]$ la funzione $f_n$ è la $h_n$ qui sopra, e il programma dà lo scarto $\int_0^1 |w| - \varphi_w(f_n) = \frac1{2n}$.

::: check chk:refl-attain
1. In $\ell^2$ poni $b = e_1 + e_2$ e $x_0 = e_1$. Trova il punto più vicino a $x_0$ in $\ker \varphi_b$.
2. L'applicazione $f \mapsto \int_0^1 t f(t) \, dt$ raggiunge la sua norma sulla palla unitaria di $C[0, 1]$?
3. Per la $\varphi$ di questa sezione, trova la distanza da $x_0(t) = t$ a $\ker \varphi$ in $C[0, 1]$. È raggiunta?
:::
