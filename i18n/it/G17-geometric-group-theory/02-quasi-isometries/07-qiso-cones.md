---
title: Coni asintotici
source: content/G17-geometric-group-theory/02-quasi-isometries/07-qiso-cones.md
source_hash: "fbb17c7d"
translator: agent
reviewed_by: ""
---

Per uno spazio metrico $(X, d)$ lo spazio $(X, \frac1n d)$ è $X$ visto dalla distanza $n$, come nella @fig:qiso-opening. Vogliamo un limite di questi spazi, ma i numeri $\frac1n d(x_n, y_n)$ possono non convergere. Un ultrafiltro sceglie un limite per ogni successione limitata.

Sia $\omega$ un [[set-ultrafilter|ultrafiltro]] su $\{1, 2, 3, \dots\}$ che contiene tutti gli insiemi con complemento finito. Per il @thm:club-ultrafilter-exists ne esiste uno. Sia $(a_n)$ una successione limitata di numeri reali. Allora esiste esattamente un $a \in \mathbb{R}$ tale che $\{ n : |a_n - a| < \epsilon \} \in \omega$ per ogni $\epsilon > 0$. Scrivi $a = \lim_\omega a_n$. Per trovare $a$, taglia a metà un intervallo che contiene tutti gli $a_n$. Per una delle metà, l'insieme degli $n$ con $a_n$ in questa metà sta in $\omega$. Continua con questa metà. Gli intervalli si restringono a un punto $a$. C'è un solo $a$, poiché due insiemi disgiunti non possono stare tutti e due in $\omega$. L'insieme $\omega$ è chiuso per intersezioni finite, quindi valgono le regole usuali per somme, multipli, valori assoluti e $\leq$. Se $a_n$ converge, allora $\lim_\omega a_n$ è il limite usuale.

::: definition def:qiso-asymptotic-cone (Cono asintotico)
Sia $(X, d)$ uno spazio metrico e $p \in X$. Prendi tutte le successioni $(x_n)$ in $X$ per cui i numeri $\frac1n d(p, x_n)$ sono limitati, e poni
$$ d_\omega\big( (x_n), (y_n) \big) = \lim_\omega \frac{d(x_n, y_n)}{n} . $$ {#eq:qiso-cone-metric}
Identifica due successioni se questo numero è $0$. L'insieme delle classi $[x_n]$ con la metrica $d_\omega$ è il **cono asintotico** $\operatorname{Cone}_\omega(X)$.
:::

Un altro punto $p$ dà le stesse successioni e lo stesso cono. Il cono può dipendere da $\omega$ [@drutukapovich2018, Capitolo 10]. Il cono di uno spazio limitato è un punto.

::: theorem thm:qiso-cone-invariant (Coni di spazi quasi-isometrici)
Sia $f \colon X \to Y$ un embedding quasi-isometrico con costanti $(L, C)$. Allora $\hat f[x_n] = [f(x_n)]$ definisce un'applicazione $\hat f \colon \operatorname{Cone}_\omega(X) \to \operatorname{Cone}_\omega(Y)$ con
$$ \frac1L d_\omega(\xi, \eta) \leq d_\omega(\hat f(\xi), \hat f(\eta)) \leq L \, d_\omega(\xi, \eta) . $$ {#eq:qiso-cone-map}
Se $f$ è una quasi-isometria, allora $\hat f$ è un omeomorfismo.
:::

::: proof
Dividi l'@eq:qiso-embedding per $n$. Ottieni
$$ \frac1L \frac{d(x_n, y_n)}{n} - \frac{C}{n} \leq \frac{d(f(x_n), f(y_n))}{n} \leq L \frac{d(x_n, y_n)}{n} + \frac{C}{n} . $$
Con $y_n = p$ questo mostra che $(f(x_n))$ è una delle successioni per $Y$ con punto base $f(p)$. Il limite $\lim_\omega$ dà l'@eq:qiso-cone-map, poiché $\frac{C}{n} \to 0$. Quindi $\hat f$ è ben definita, continua e iniettiva, e la sua inversa sull'immagine è continua. Se $f$ è una quasi-isometria, sia $g$ la quasi-inversa della @prop:qiso-inverse, e sia $[y_n] \in \operatorname{Cone}_\omega(Y)$. Allora $x_n = g(y_n)$ dà un punto di $\operatorname{Cone}_\omega(X)$, e $d(f(x_n), y_n) \leq C$. Quindi $\hat f[x_n] = [y_n]$.
:::

L'errore $C$ scompare, e resta solo il fattore $L$. La @fig:qiso-cone mostra le palle di $\mathbb{Z}^2$ che si avvicinano al cono.

::: figure fig:qiso-cone {fig=g17-qiso-cone width=1.0}
La palla di raggio $n$ attorno a $0$ in $\mathbb{Z}^2$ per la metrica delle parole, disegnata in scala $\frac1n$. (a) $n = 1$ con $5$ punti. (b) $n = 4$ con $41$ punti. (c) $n = 16$ con $545$ punti. La linea è la sfera unitaria $|u_1| + |u_2| = 1$ nel cono.
:::

::: example ex:qiso-cone-lattice (Il cono di $\mathbb{Z}^k$)
Sia $\mathbb{Z}^k$ munito della metrica delle parole rispetto alla base standard, $d(x, y) = \|x - y\|_1$ con $\|u\|_1 = |u_1| + \dots + |u_k|$. Per una successione con $\frac1n \|x_n\|_1$ limitata poni $\Phi[x_n] = \lim_\omega \frac{x_n}{n} \in \mathbb{R}^k$, in ogni coordinata. Le regole del $\lim_\omega$ danno
$$ d_\omega([x_n], [y_n]) = \lim_\omega \Big\| \frac{x_n}{n} - \frac{y_n}{n} \Big\|_1 = \big\| \Phi[x_n] - \Phi[y_n] \big\|_1 . $$
Quindi $\Phi$ è ben definita e conserva le distanze. È suriettiva: per $v \in \mathbb{R}^k$ arrotonda ogni coordinata di $nv$ per difetto per ottenere $x_n$. Quindi $\operatorname{Cone}_\omega(\mathbb{Z}^k)$ è $\mathbb{R}^k$ con la norma $\|\cdot\|_1$, per ogni $\omega$ (@fig:qiso-cone).
:::

::: corollary cor:qiso-dimension (La dimensione di un reticolo)
Se $\mathbb{Z}^m$ e $\mathbb{Z}^n$ sono quasi-isometrici, allora $m = n$.
:::

::: proof
Per il @thm:qiso-cone-invariant e l'@ex:qiso-cone-lattice, $\mathbb{R}^m$ e $\mathbb{R}^n$ sono omeomorfi. Per il @cor:exc-invariance-dimension, $m = n$.
:::

::: check chk:qiso-cones
1. Supponi che $\omega$ contenga l'insieme dei numeri pari. Quanto vale $\lim_\omega (-1)^n$?
2. Quale punto di $\operatorname{Cone}_\omega(\mathbb{Z}^2)$ è determinato da $x_n = (\lfloor \sqrt n \rfloor, 3n)$?
3. Qual è il cono della semiretta $[0, \infty)$?
:::
