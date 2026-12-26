---
title: Derivate direzionali e derivata di Gâteaux
source: content/N3-real-analysis/11-banach-derivatives/03-bder-gateaux.md
source_hash: "c99ca419"
translator: agent
reviewed_by: ""
---

La derivata di Fréchet richiede una sola stima del resto, valida insieme per tutte le direzioni. Una nozione più debole esamina una direzione alla volta. Lungo la retta $t \mapsto a + t v$ la funzione $f$ diventa una curva in $Y$, e la sua derivata in $t = 0$ è un vettore di $Y$.

## Derivate lungo rette

Sia $U \subseteq X$ aperto, sia $f \colon U \to Y$, e siano $a \in U$ e $v \in X$. La [derivata direzionale]{.idx} di $f$ in $a$ nella direzione $v$ è il limite
$$ \partial_v f(a) = \lim_{t \to 0} \frac{f(a + t v) - f(a)}{t} $$ {#eq:bder-directional}
in $Y$, quando esiste. Qui $t$ è reale e $t \ne 0$. Per $X = \mathbb{R}^n$ e $v = e_i$ è la derivata parziale.

::: definition def:bder-gateaux (Derivata di Gâteaux)
La funzione $f$ è differenziabile in senso di Gâteaux in $a$ quando $\partial_v f(a)$ esiste per ogni $v \in X$, e l'applicazione $v \mapsto \partial_v f(a)$ è lineare e limitata. Questa applicazione lineare limitata è la **derivata di Gâteaux** di $f$ in $a$.
:::

::: lean def:bder-gateaux
:::

Alcuni testi non richiedono la linearità, né la limitatezza. Noi richiediamo entrambe le condizioni, affinché la derivata di Gâteaux sia un elemento di $L(X, Y)$, come la derivata di Fréchet.

::: proposition prop:bder-frechet-gateaux (Fréchet implica Gâteaux)
Sia $f$ differenziabile in $a$. Allora $f$ è differenziabile in senso di Gâteaux in $a$, e $\partial_v f(a) = Df(a) v$ per ogni $v \in X$.
:::

::: proof
Per $v = 0$ entrambi i membri sono $0$. Per $v \ne 0$ poniamo $h = t v$ nell'@eq:bder-frechet. Allora
$$ \Big\lVert \frac{f(a + t v) - f(a)}{t} - Df(a) v \Big\rVert = \frac{\lVert r(t v) \rVert}{\lVert t v \rVert} \, \lVert v \rVert , $$
e il secondo membro tende a $0$ per $t \to 0$.
:::

::: lean prop:bder-frechet-gateaux
:::

Quindi una derivata di Fréchet si può calcolare una direzione alla volta. Questo è il metodo pratico: calcolare $\partial_v f(a)$ come derivata della variabile reale $t$, verificare che il risultato sia lineare e limitato in $v$, e poi stimare il resto. Le derivate della @sec:bder-examples si ottengono in questo modo. Per $F(f) = \int_0^1 f^2$,
$$ \frac{d}{dt} \Big|_{t = 0} \int_0^1 (f + t h)^2 \, dx = \frac{d}{dt} \Big|_{t = 0} \Big( \int_0^1 f^2 + 2 t \int_0^1 f h + t^2 \int_0^1 h^2 \Big) = 2 \int_0^1 f h . $$

## Una derivata di Gâteaux che non è una derivata di Fréchet

Il viceversa della @prop:bder-frechet-gateaux non vale, già nel piano. Una funzione può avere una derivata di Gâteaux in un punto e non essere continua in quel punto.

::: proposition prop:bder-gateaux-not-frechet (Gâteaux senza Fréchet)
Sia $f(x, y) = x^3 y / (x^6 + y^2)$ per $(x, y) \ne (0, 0)$, e $f(0, 0) = 0$. Allora $f$ ha derivata di Gâteaux $0$ nell'origine, ma $f$ non è continua nell'origine, quindi non vi è differenziabile.
:::

::: proof
Sia $v = (u, w) \ne 0$. Per $t \ne 0$,
$$ \frac{f(t u, t w)}{t} = \frac{t u^3 w}{t^4 u^6 + w^2} . $$
Per $w = 0$ il rapporto è $0$. Per $w \ne 0$ tende a $0 / w^2 = 0$ per $t \to 0$. Quindi $\partial_v f(0) = 0$ per ogni $v$, e l'applicazione nulla è lineare e limitata. Lungo la curva $y = s x^3$ con $x \ne 0$,
$$ f(x, s x^3) = \frac{s x^6}{x^6 + s^2 x^6} = \frac{s}{1 + s^2} . $$
Per $s = 1$ il valore è $\frac12$, in punti arbitrariamente vicini all'origine. Quindi $f$ non è continua in $0$, e per la @prop:bder-unique non vi è differenziabile.
:::

::: lean prop:bder-gateaux-not-frechet
:::

La @fig:bder-gateaux-fail mostra le curve di livello. La funzione $f$ è costante su ciascuna cubica $y = s x^3$. Un punto $(x, m x)$ di una retta di pendenza $m \ne 0$ sta sulla cubica con $s = m / x^2$, e $s / (1 + s^2) \to 0$ per $x \to 0$. Quindi $f$ tende a $0$ lungo ogni retta, ma le cubiche entrano nell'origine tangenti all'asse $x$ e portano con sé il valore $\frac12$.

::: figure fig:bder-gateaux-fail {fig=n3-bder-gateaux-fail width=0.95}
La funzione $f(x, y) = x^3 y / (x^6 + y^2)$. (a) Le curve $y = s x^3$, su cui $f = s/(1 + s^2)$; il valore è $\frac12$ su $y = x^3$ e $-\frac12$ su $y = -x^3$. (b) I valori lungo la retta $y = x$, che tendono a $0$ in $t = 0$, e il valore costante $\frac12$ lungo la curva $y = x^3$.
:::

Le derivate direzionali possono anche esistere senza essere lineari. Per $f(x, y) = x^2 y / (x^4 + y^2)$ con $f(0, 0) = 0$, si trova $\partial_v f(0) = u^2 / w$ per $v = (u, w)$ con $w \ne 0$ (@exr:bder-gateaux-examples). Questa funzione ha derivate direzionali in tutte le direzioni e nessuna derivata di Gâteaux.

::: pitfall
Con la derivata di Gâteaux non vale la regola della catena. L'applicazione $g(t) = (t, t^3)$ è regolare, e la $f$ della @prop:bder-gateaux-not-frechet ha derivata di Gâteaux $0$ nell'origine. Ma $f(g(t)) = \frac12$ per $t \ne 0$ e $f(g(0)) = 0$, quindi $f \circ g$ non è nemmeno continua in $0$. La regola della catena della @sec:bder-rules richiede la derivata di Fréchet dell'applicazione esterna.
:::

La derivata di Gâteaux è comunque utile. Quando esiste vicino ad $a$ e dipende con continuità dal punto, è una derivata di Fréchet. Lo dimostriamo nella @sec:bder-c1 con la disuguaglianza del valor medio.

::: check chk:bder-gateaux
1. Sia $f(x, y) = x y^2 / (x^2 + y^2)$ per $(x, y) \ne 0$ e $f(0) = 0$. Calcola $\partial_v f(0)$ per $v = (u, w)$. È lineare in $v$?
2. Dimostra che la norma $f(x) = \lVert x \rVert$ di uno spazio normato $X \ne \{0\}$ non ha derivata di Gâteaux in $0$.
3. Sia $\delta(f) = f(0)^2$ su $C[0, 1]$. Calcola $\partial_h \delta(f)$.
:::
