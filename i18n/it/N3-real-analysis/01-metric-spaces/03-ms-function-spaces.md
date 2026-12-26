---
title: Spazi di successioni e di funzioni
source: content/N3-real-analysis/01-metric-spaces/03-ms-function-spaces.md
source_hash: "b619527b"
translator: agent
reviewed_by: ""
---

Le tre distanze della @sec:ms-distances hanno analoghi per le successioni reali $x = (x_1, x_2, x_3, \dots)$ e per le funzioni su un intervallo, con le somme sostituite da serie o integrali e i massimi sostituiti dagli estremi superiori. L'unico problema nuovo è che una serie può divergere e un estremo superiore può essere infinito. Perciò ogni spazio qui sotto contiene solo le successioni o le funzioni per cui la distanza è finita.

## Tre spazi di successioni

::: definition def:ms-sequence-spaces (Gli spazi $\ell^1$, $\ell^2$ e $\ell^\infty$)
Siano $x = (x_k)$ e $y = (y_k)$ successioni reali, con indice $k = 1, 2, 3, \dots$

1. $\ell^1$ è l'insieme delle successioni con $\sum_{k=1}^\infty |x_k|$ finita, munito della metrica $d_1(x, y) = \sum_{k=1}^\infty |x_k - y_k|$.
2. $\ell^2$ è l'insieme delle successioni con $\sum_{k=1}^\infty x_k^2$ finita, munito della metrica $d_2(x, y) = \big( \sum_{k=1}^\infty (x_k - y_k)^2 \big)^{1/2}$.
3. $\ell^\infty$ è l'insieme delle successioni limitate, munito della metrica $d_\infty(x, y) = \sup_k |x_k - y_k|$.

Questi sono gli **spazi di successioni** di questo capitolo. Scriviamo $\lVert x \rVert_1 = d_1(x, 0)$, $\lVert x \rVert_2 = d_2(x, 0)$ e $\lVert x \rVert_\infty = d_\infty(x, 0)$.
:::

Ogni distanza è un numero finito. Per $\ell^1$, i termini $|x_k - y_k| \le |x_k| + |y_k|$ hanno una serie convergente, quindi il criterio del confronto (@thm:comparison-test) dà un $d_1(x, y)$ finito. Per $\ell^2$, la disuguaglianza $(s - t)^2 \le 2s^2 + 2t^2$, che è $(s + t)^2 \ge 0$ sotto un'altra forma, fa lo stesso. Per $\ell^\infty$, se $|x_k| \le M$ e $|y_k| \le M'$ per ogni $k$, allora $|x_k - y_k| \le M + M'$. Il nome $\ell^p$ appartiene a una famiglia con uno spazio per ogni $p \ge 1$, che l'@exr:ms-lp-spaces tratta.

::: example ex:ms-sequence-spaces (Appartenenza e non appartenenza)
1. La successione $x_k = 1/k$ appartiene a $\ell^2$, poiché $\sum 1/k^2$ converge. Non appartiene a $\ell^1$, poiché la serie armonica diverge.
2. La successione $x_k = 2^{-k}$ appartiene a tutti e tre gli spazi, con $\lVert x \rVert_1 = 1$, $\lVert x \rVert_2 = (1/3)^{1/2}$ e $\lVert x \rVert_\infty = 1/2$.
3. La successione costante $x_k = 1$ appartiene a $\ell^\infty$ e non appartiene agli altri due.
4. Sia $e^{(n)}$ la successione con un 1 in posizione $n$ e 0 altrove. Per $m \ne n$, $d_1(e^{(m)}, e^{(n)}) = 2$, $d_2(e^{(m)}, e^{(n)}) = \sqrt{2}$ e $d_\infty(e^{(m)}, e^{(n)}) = 1$. Quindi ciascuno dei tre spazi contiene infiniti punti a distanza fissa gli uni dagli altri. In $\mathbb{R}^n$ ciò non può accadere in un insieme limitato, per il teorema di Bolzano-Weierstrass, e il Capitolo 4 torna su questa differenza.
:::

Gli esempi suggeriscono le inclusioni $\ell^1 \subseteq \ell^2 \subseteq \ell^\infty$, e valgono. Una successione in $\ell^2$ ha $x_k^2 \to 0$, quindi è limitata. Una successione in $\ell^1$ ha $|x_k| \le 1$ per ogni $k$ abbastanza grande, e allora $x_k^2 \le |x_k|$, per cui il criterio del confronto mostra che appartiene a $\ell^2$.

Per $\ell^1$ e $\ell^\infty$ la disuguaglianza triangolare deriva dalla retta, come nel piano. Per $\ell^1$, sommiamo le disuguaglianze $|x_k - z_k| \le |x_k - y_k| + |y_k - z_k|$ su $k$. Per $\ell^\infty$, il secondo membro è al più $d_\infty(x, y) + d_\infty(y, z)$ per ogni $k$, quindi l'estremo superiore dei primi membri è al più questa somma. Per $\ell^2$ serve la disuguaglianza di Cauchy-Schwarz per le serie.

::: theorem thm:ms-cauchy-schwarz-sequences (Disuguaglianza di Cauchy-Schwarz per le successioni)
Siano $x$ e $y$ elementi di $\ell^2$. Allora la serie $\sum_{k=1}^\infty x_k y_k$ converge assolutamente, e
$$ \Big| \sum_{k=1}^\infty x_k y_k \Big| \le \lVert x \rVert_2 \, \lVert y \rVert_2 . $$
Inoltre $d_2$ soddisfa la disuguaglianza triangolare, quindi $\ell^2$ con $d_2$ è uno spazio metrico.
:::

::: proof
Per ogni $n$, il @lem:ms-cauchy-schwarz-sums applicato a $|x_1|, \dots, |x_n|$ e $|y_1|, \dots, |y_n|$ dà
$$ \sum_{k=1}^n |x_k y_k| \le \Big( \sum_{k=1}^n x_k^2 \Big)^{1/2} \Big( \sum_{k=1}^n y_k^2 \Big)^{1/2} \le \lVert x \rVert_2 \, \lVert y \rVert_2 . $$
Le somme parziali di $\sum |x_k y_k|$ sono crescenti e limitate, quindi la serie converge e la sua somma è al più $\lVert x \rVert_2 \lVert y \rVert_2$. Dunque $\sum x_k y_k$ converge assolutamente (@def:absolute-convergence) e la disuguaglianza $|\sum x_k y_k| \le \sum |x_k y_k|$ dà la tesi.

Per la disuguaglianza triangolare, prendiamo $x$, $y$ e $z$ in $\ell^2$. Per ogni $n$, la @prop:ms-euclidean-triangle in $\mathbb{R}^n$ dà
$$ \Big( \sum_{k=1}^n (x_k - z_k)^2 \Big)^{1/2} \le \Big( \sum_{k=1}^n (x_k - y_k)^2 \Big)^{1/2} + \Big( \sum_{k=1}^n (y_k - z_k)^2 \Big)^{1/2} \le d_2(x, y) + d_2(y, z) . $$
Per $n \to \infty$, il primo membro tende a $d_2(x, z)$, poiché la radice quadrata è continua, e la limitazione a destra non dipende da $n$. Quindi $d_2(x, z) \le d_2(x, y) + d_2(y, z)$. La positività e la simmetria sono chiare dalla formula.
:::

## Funzioni limitate e distanza uniforme

Sia $X$ un insieme qualsiasi, e sia $B(X)$ l'insieme delle funzioni limitate $f \colon X \to \mathbb{R}$. N1 ha definito la norma uniforme $\lVert f \rVert_X = \sup_{x \in X} |f(x)|$ di una funzione limitata (@def:uniform-norm) e l'ha usata per misurare la convergenza uniforme. Qui scriviamo $\lVert f \rVert_\infty$ al suo posto, come per le successioni. La distanza uniforme tra due funzioni limitate è
$$ d_\infty(f, g) = \lVert f - g \rVert_\infty = \sup_{x \in X} |f(x) - g(x)| , $$
ovvero l'estremo superiore degli scarti verticali tra i due grafici (@fig:ms-uniform-distance).

::: figure fig:ms-uniform-distance {fig=n3-ms-uniform-distance width=0.6}
Le funzioni $f(x) = \tfrac32 - (x - 1)^2$ e $g(x) = \tfrac{x}{2}$ su $[0, 2]$. Il maggior scarto verticale tra i grafici è in $x = \tfrac34$, dove $f - g = \tfrac{17}{16}$. Quindi $d_\infty(f, g) = \tfrac{17}{16}$.
:::

::: theorem thm:ms-uniform-distance (Lo spazio delle funzioni limitate)
Per ogni insieme $X$, la distanza uniforme $d_\infty$ è una metrica su $B(X)$.
:::

::: proof
La differenza di due funzioni limitate è limitata, quindi $d_\infty(f, g)$ è un numero finito, ed è almeno 0. Se $d_\infty(f, g) = 0$, allora $|f(x) - g(x)| \le 0$ per ogni $x$, quindi $f = g$. La simmetria vale perché $|f(x) - g(x)| = |g(x) - f(x)|$. Per la disuguaglianza triangolare, applichiamo la regola $\lVert u + v \rVert_\infty \le \lVert u \rVert_\infty + \lVert v \rVert_\infty$ della @prop:fs-norm-rules a $u = f - g$ e $v = g - h$, la cui somma è $f - h$.
:::

Per $X = \{1, 2, 3, \dots\}$ una funzione su $X$ è una successione, e $B(X)$ è $\ell^\infty$. Per $X = \{1, \dots, n\}$, $B(X)$ è $\mathbb{R}^n$ con $d_\infty$. Quindi $B(X)$ contiene gli esempi precedenti con la distanza del massimo.

Nel linguaggio di $B(X)$, una successione di funzioni limitate $f_n$ converge uniformemente a $f$ su $X$ esattamente quando $d_\infty(f_n, f) \to 0$, per la @prop:fs-uniform-norm. Quindi la convergenza uniforme, che N1 ha trattato come nozione a parte, è la convergenza di una successione di punti in uno spazio metrico.

## La distanza $L^1$

La distanza uniforme consideriamo il maggior scarto tra due grafici. Un'altra distanza consideriamo tutti gli scarti insieme, tramite il loro integrale. Sia $C[a, b]$ l'insieme delle funzioni continue $f \colon [a, b] \to \mathbb{R}$, e poniamo
$$ d_1(f, g) = \int_a^b |f(x) - g(x)| \, dx . $$
Questa è l'area tra i due grafici (@fig:ms-l1-distance). La funzione $|f - g|$ è continua, quindi l'integrale esiste (@thm:continuous-integrable).

::: figure fig:ms-l1-distance {fig=n3-ms-l1-distance width=0.6}
Le stesse due funzioni della @fig:ms-uniform-distance. L'area colorata tra i grafici è $d_1(f, g)$. I grafici si intersecano in $x = (3 + \sqrt{17})/4$, quindi l'area è formata da due pezzi, e il suo valore è circa $1.44$.
:::

::: proposition prop:ms-l1-distance (La distanza $L^1$)
La funzione $d_1$ è una metrica su $C[a, b]$.
:::

::: proof
L'integrale di una funzione non negativa è non negativo, quindi $d_1(f, g) \ge 0$, e la simmetria è chiara. Per la disuguaglianza triangolare, integriamo $|f - h| \le |f - g| + |g - h|$ su $[a, b]$ e usiamo la linearità e la monotonia dell'integrale (@thm:integral-properties). Per la positività, sia $f \ne g$. Allora $|f - g|$ è continua, non negativa e positiva in qualche punto. Quindi il suo integrale è positivo per la @prop:ri-positive-integral, e $d_1(f, g) > 0$.
:::

La dimostrazione della positività ha usato la continuità. Sull'insieme più grande delle funzioni integrabili, la funzione che vale 1 nel punto $a$ e 0 altrove differisce dalla funzione nulla, ma l'area tra le due è 0. Quindi in quell'insieme $d_1$ non è una metrica, e la correzione di questo difetto porta allo spazio $L^1$ di Lebesgue, che il Capitolo 13 incontra.

Le due metriche su $C[a, b]$ si confrontano in un verso. Lo scarto $|f - g|$ è al più $d_\infty(f, g)$ in ogni punto, quindi
$$ d_1(f, g) \le (b - a)\, d_\infty(f, g) . $$ {#eq:ms-l1-uniform}
Nessuna disuguaglianza vale nell'altro verso. Su $[0, 1]$ le funzioni $f_n(x) = x^n$ hanno $d_1(f_n, 0) = 1/(n + 1)$, che tende a 0, mentre $d_\infty(f_n, 0) = 1$ per ogni $n$. Quindi la successione $f_n$ tende a 0 nella metrica $d_1$ e non nella metrica $d_\infty$. A differenza delle tre distanze su $\mathbb{R}^n$, due metriche naturali su uno stesso spazio di funzioni possono non essere d'accordo su quali successioni convergono.

::: check chk:ms-function-spaces
1. Sia $x_k = 1/k$ e $y_k = 1/(k + 1)$. Calcola $d_\infty(x, y)$ in $\ell^\infty$, e la somma $\sum_k |x_k - y_k|$ con una somma telescopica. Perché questa somma non è una distanza di $\ell^1$?
2. Calcola $d_\infty(f, g)$ e $d_1(f, g)$ per $f(x) = x$ e $g(x) = x^2$ su $[0, 1]$.
3. La successione $x_k = 1/\sqrt{k}$ sta in $\ell^2$? Sta in $\ell^\infty$?
:::
