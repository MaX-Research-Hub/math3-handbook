---
title: Il teorema di Riesz-Fréchet
source: content/N7-functional-analysis/02-hilbert-spaces/04-hilb-riesz.md
source_hash: "46aff9bf"
translator: agent
reviewed_by: ""
---

Cominciamo dal piano. La funzione lineare $f(x) = 3 x_1 + 4 x_2$ è il prodotto scalare $\langle y, x \rangle$ con $y = (3, 4)$. Per Cauchy-Schwarz, $|f(x)| \le 5 \lVert x \rVert$, e $x = y / 5$ dà $f(x) = 5$. Quindi la norma di $f$ come applicazione lineare limitata (@sec:nsp-operators) è $\lVert y \rVert = 5$. Il riquadro sinistro della @fig:hilb-riesz-vector mostra il nucleo di $f$, una retta ortogonale a $y$, e le curve di livello $f = 5$ e $f = 10$. Ogni funzionale lineare su $\mathbb{K}^n$ ha un vettore $y$ di questo tipo. Questa sezione mostra che ce l'ha anche ogni funzionale lineare limitato su uno spazio di Hilbert.

::: figure fig:hilb-riesz-vector {fig=n7-hilb-riesz-vector width=0.95}
A sinistra: il funzionale $f(x) = 3 x_1 + 4 x_2$ su $\mathbb{R}^2$, con il suo vettore $y = (3, 4)$, il suo nucleo e le sue curve di livello $f = 5$ e $f = 10$, tutte ortogonali a $y$. A destra: i vettori $G_a$ delle valutazioni puntuali $f \mapsto f(a)$ su $H_0^1$ per $a = \frac14, \frac12, \frac34$. Ogni $G_a$ è una funzione a tenda con altezza $a (1 - a)$ in $x = a$.
:::

## Il teorema

Un funzionale lineare su uno spazio normato $X$ su $\mathbb{K}$ è un'applicazione lineare $f : X \to \mathbb{K}$ (@def:dual-functional). È limitato se $|f(x)| \le A \lVert x \rVert$ per un $A$ e per ogni $x$. Il più piccolo $A$ con questa proprietà è la sua norma $\lVert f \rVert$. Per ogni $y \in H$ il funzionale $x \mapsto \langle y, x \rangle$ è lineare, poiché il prodotto scalare è lineare nel secondo argomento. È limitato, con norma al più $\lVert y \rVert$, per Cauchy-Schwarz.

::: theorem thm:hilb-riesz-frechet (Teorema di Riesz-Fréchet)
Sia $H$ uno spazio di Hilbert su $\mathbb{K}$ e sia $f : H \to \mathbb{K}$ un funzionale lineare limitato. Allora esiste un unico $y \in H$ con
$$ f(x) = \langle y, x \rangle \qquad \text{per ogni } x \in H , $$
e $\lVert f \rVert = \lVert y \rVert$.
:::

::: proof
Per $\mathbb{K} = \mathbb{R}$ l'esistenza e l'unicità sono date dalla @prop:lsp-l2-functional. La sua dimostrazione richiede una modifica per $\mathbb{K} = \mathbb{C}$. Se $f = 0$, prendi $y = 0$. Altrimenti il nucleo $M$ di $f$ è un sottospazio chiuso, poiché $f$ è continuo, e $M \ne H$. Per il @thm:hilb-decomposition esiste un vettore $z \ne 0$ in $M^\perp$. Per ogni $x$, il vettore $f(x) z - f(z) x$ appartiene a $M$, poiché $f$ lo manda a $0$. È quindi ortogonale a $z$:
$$ 0 = \langle z, f(x) z - f(z) x \rangle = f(x) \lVert z \rVert^2 - f(z) \langle z, x \rangle . $$
Poni $y = \overline{f(z)} \, z / \lVert z \rVert^2$. Il prodotto scalare è semilineare nel primo argomento, quindi $\langle y, x \rangle = f(z) \langle z, x \rangle / \lVert z \rVert^2 = f(x)$. Se $y$ e $y'$ rappresentano entrambi $f$, allora $\langle y - y', x \rangle = 0$ per ogni $x$, e $x = y - y'$ dà $y = y'$.

Per la norma, Cauchy-Schwarz dà $|f(x)| \le \lVert y \rVert \lVert x \rVert$, quindi $\lVert f \rVert \le \lVert y \rVert$. Inoltre $f(y) = \langle y, y \rangle = \lVert y \rVert^2$, quindi $\lVert f \rVert \ge \lVert y \rVert$ quando $y \ne 0$.
:::

::: lean thm:hilb-riesz-frechet
:::

Questo è il **teorema di Riesz-Fréchet**. Chiamiamo $y$ il vettore di $f$. Nel piano, il nucleo di $3 x_1 + 4 x_2$ è la retta generata da $(4, -3)$, il vettore $z = (3, 4)$ le è ortogonale, e $f(z) = 25 = \lVert z \rVert^2$, quindi $y = z$.

Il vettore $y$ nel teorema sta nel primo argomento, dove il prodotto scalare è semilineare. Su $\mathbb{C}^2$, il funzionale $f(z) = i z_1 + z_2$ ha vettore $y = (-i, 1)$, poiché $\langle y, z \rangle = \overline{-i} \, z_1 + z_2 = i z_1 + z_2$.

::: corollary cor:hilb-dual (I funzionali di uno spazio di Hilbert)
Sia $H$ uno spazio di Hilbert e sia $J$ l'applicazione che associa a $y \in H$ il funzionale $J y = \langle y, \cdot \rangle$. Allora $J$ è una biiezione da $H$ sull'insieme dei funzionali lineari limitati su $H$. È semilineare, $J(a y + b y') = \overline a \, J y + \overline b \, J y'$, e $\lVert J y \rVert = \lVert y \rVert$ per ogni $y$.
:::

::: proof
$J$ è suriettiva e iniettiva per il teorema, e conserva le norme per il teorema. È semilineare perché il prodotto scalare è semilineare nel primo argomento.
:::

::: lean cor:hilb-dual
:::

Il Capitolo 3 chiama questo spazio dei funzionali il duale di $H$. Quindi il duale di uno spazio di Hilbert è una copia dello spazio, con scalari coniugati quando $\mathbb{K} = \mathbb{C}$.

## Estensione dei funzionali

Un funzionale su un sottospazio chiuso ha una e una sola estensione a tutto lo spazio con la stessa norma.

::: proposition prop:hilb-extension (Estensione con la stessa norma)
Sia $M$ un sottospazio chiuso di uno spazio di Hilbert $H$ e sia $g$ un funzionale lineare limitato su $M$. Esiste un unico funzionale lineare limitato $F$ su $H$ tale che $F = g$ su $M$ e $\lVert F \rVert = \lVert g \rVert$. È $F = g \circ P_M$.
:::

::: proof
$M$ è chiuso in uno spazio completo, quindi è uno spazio di Hilbert. Sia $y \in M$ il vettore di $g$ in $M$. Allora $F(x) = \langle y, x \rangle$ coincide con $g$ su $M$, e $\lVert F \rVert = \lVert y \rVert = \lVert g \rVert$. Poiché $y \in M$, si ha $\langle y, x \rangle = \langle y, P_M x \rangle$, quindi $F = g \circ P_M$. Sia $F'$ un'altra estensione con la stessa norma e sia $w$ il suo vettore in $H$. Allora $\langle w - y, m \rangle = 0$ per ogni $m \in M$, quindi $w - y \in M^\perp$. Per il @thm:hilb-decomposition, $\lVert w \rVert^2 = \lVert y \rVert^2 + \lVert w - y \rVert^2$. Poiché $\lVert w \rVert = \lVert y \rVert$, si ottiene $w = y$.
:::

::: lean prop:hilb-extension
:::

Per esempio, sia $M$ la retta generata da $(1, 1)$ in $\mathbb{R}^2$ e sia $g(t, t) = t$. Il vettore di $g$ in $M$ è $y = (\frac12, \frac12)$, poiché $\langle y, (t, t) \rangle = t$. Quindi $\lVert g \rVert = \frac{1}{\sqrt 2}$ e l'estensione è $F(x) = \frac12 (x_1 + x_2)$. Anche l'estensione $x \mapsto x_1$ coincide con $g$ su $M$, ma la sua norma è $1$.

## Valori puntuali in $H_0^1$

Per la @prop:hilb-h01, il funzionale $\delta_a(f) = f(a)$ su $H_0^1$ è limitato, con $\lVert \delta_a \rVert \le \sqrt{a (1 - a)}$. Ha quindi un vettore $G_a \in H_0^1$. Lo troviamo, e con lui la norma di $\delta_a$.

::: example ex:hilb-green (Il vettore di una valutazione puntuale)
Fissa $a \in (0, 1)$ e poni $G_a(x) = \min(x, a) - a x$. Questa funzione a tenda vale $(1 - a) x$ su $[0, a]$ e $a (1 - x)$ su $[a, 1]$, quindi $G_a \in H_0^1$ e $G_a' = 1 - a$ su $(0, a)$ e $G_a' = -a$ su $(a, 1)$. Per $f \in H_0^1$,
$$ \langle G_a, f \rangle = (1 - a) \int_0^a f' - a \int_a^1 f' = (1 - a) f(a) + a f(a) = f(a) . $$
Quindi $G_a$ è il vettore di $\delta_a$, e $\lVert \delta_a \rVert = \lVert G_a \rVert$. Poiché $\lVert G_a \rVert^2 = \langle G_a, G_a \rangle = G_a(a) = a (1 - a)$, la disuguaglianza della @prop:hilb-h01 è un'uguaglianza per $f = G_a$. Per $a = \frac12$, $\lVert \delta_{1/2} \rVert = \frac12$.
:::

La stessa idea trasforma un integrale in un vettore. Sia $\ell(v) = \int_0^1 v$ su $H_0^1$. Per la @prop:hilb-h01 e Cauchy-Schwarz in $L^2$, $|\ell(v)| \le \lVert v \rVert_{L^2} \le \frac{1}{\sqrt 6} \lVert v \rVert$, quindi $\ell$ è limitato. Sia $u(x) = \frac12 x (1 - x)$. Allora $u' = \frac12 - x$, e un'integrazione per parti dà
$$ \langle u, v \rangle = \int_0^1 \Big( \frac12 - x \Big) v'(x) \, dx = \Big[ \Big( \frac12 - x \Big) v(x) \Big]_0^1 + \int_0^1 v = \ell(v) . $$
Quindi $u$ è il vettore di $\ell$, e $\lVert \ell \rVert = \lVert u \rVert = \big( \int_0^1 (\frac12 - x)^2 \, dx \big)^{1/2} = \frac{1}{\sqrt{12}} \approx 0.289$. La funzione $u$ risolve $-u'' = 1$ con $u(0) = u(1) = 0$.

Non è un caso. Sia $f$ una funzione reale in $L^2[0, 1]$, sia $\ell_f(v) = \int_0^1 f v$ e sia $u$ il vettore di $\ell_f$. Poiché $H_0^1$ è uno spazio di Hilbert reale, il suo prodotto scalare è simmetrico, e l'@ex:hilb-green dà
$$ u(x) = \langle G_x, u \rangle = \langle u, G_x \rangle = \ell_f(G_x) = \int_0^1 \big( \min(x, t) - x t \big) f(t) \, dt . $$
Il membro di destra è $K f$, dove $K$ è l'operatore della corda della @sec:bsp-examples, con nucleo $\min(x, t) - x t$. Per $f = 1$ si ottiene di nuovo $u = \frac12 x (1 - x)$. La @sec:hilb-lax-milgram usa questa idea per l'equazione $-u'' + u = f$.

## La completezza è necessaria

Il teorema non vale in uno spazio con prodotto scalare non completo. Su $c_{00}$ con il prodotto scalare di $\ell^2$, il funzionale $f(x) = \sum_k 2^{-k} x_k$ è limitato, poiché $|f(x)| \le \frac{1}{\sqrt 3} \lVert x \rVert$ per Cauchy-Schwarz. Un vettore $y$ di $f$ dovrebbe avere $y_k = \overline{f(e_k)} = 2^{-k}$ per ogni $k$, e questo $y$ non appartiene a $c_{00}$.

::: check chk:hilb-riesz
1. Trova il vettore $y$ e la norma di $f(x) = 2 x_1 - x_2 + 2 x_3$ su $\mathbb{R}^3$.
2. Trova il vettore di $f(z) = z_1 + (1 + i) z_2$ su $\mathbb{C}^2$, e $\lVert f \rVert$.
3. Trova $\lVert \delta_{1/3} \rVert$ su $H_0^1$, e la funzione $f \in H_0^1$ con $\lVert f \rVert = 1$ e il valore massimo $f(\frac13)$.
:::
