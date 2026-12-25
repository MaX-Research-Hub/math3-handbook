---
title: Positività e principio di massimo
source: content/N4-ordinary-differential-equations/07-boundary-value/04-bvp-maximum.md
source_hash: "619c5ef9"
translator: agent
reviewed_by: ""
---

Le tende della @fig:bvp-green sono positive: il calore aggiunto in un punto qualsiasi della barra alza la temperatura ovunque. Questa sezione dimostra enunciati di questo tipo per una classe di equazioni mediante un ragionamento sui massimi, senza una formula per la soluzione.

## Il principio di massimo

In un massimo interno di una funzione di classe $C^2$ la derivata prima è $0$ e la seconda è al massimo $0$. Quindi una funzione con $y'' > 0$ su $(a, b)$ non ha massimo interno e assume il suo valore massimo in $a$ oppure in $b$. Il teorema chiede solo $y'' + p y' \ge 0$, uguaglianza compresa.

::: theorem thm:bvp-maximum (Il principio di massimo forte)
Sia $p$ continua su $[a, b]$ e sia $y$ di classe $C^2$ su $[a, b]$ con
$$ y'' + p(t) \, y' \ge 0 \qquad \text{on } (a, b) . $$ {#eq:bvp-subsolution}
Se $y$ raggiunge il suo valore massimo $M$ su $[a, b]$ in un punto $c \in (a, b)$, allora $y = M$ su $[a, b]$.
:::

::: proof
Supponiamo che $y(c) = M$ per un certo $c \in (a, b)$ e $y(d) < M$ per un certo $d$. Trattiamo il caso $d > c$; il caso $d < c$ è identico, con i ruoli di $a$ e $b$ scambiati e $-\gamma$ al posto di $\gamma$ in quello che segue. Scegliamo $\gamma > \max_{[a, b]} |p|$ e poniamo
$$ z(t) = e^{\gamma (t - c)} - 1 . $$
Allora $z(t) < 0$ per $t < c$, $z(c) = 0$ e
$$ z'' + p z' = \gamma \, (\gamma + p) \, e^{\gamma (t - c)} > 0 . $$
Scegliamo $\varepsilon > 0$ abbastanza piccolo perché $w = y + \varepsilon z$ abbia $w(d) < M$. Su $[a, d]$ si ha $w(a) = y(a) + \varepsilon z(a) < M$, poiché $y(a) \le M$ e $z(a) < 0$, e $w(c) = M$. Quindi il valore massimo di $w$ su $[a, d]$ è almeno $M$ ed è assunto in un punto $t_1 \in (a, d)$, dove $w'(t_1) = 0$ e $w''(t_1) \le 0$. Ma in $t_1$
$$ w'' + p w' = (y'' + p y') + \varepsilon (z'' + p z') > 0 , $$
mentre $w'' + p w' = w''(t_1) \le 0$. Questa contraddizione dimostra che $y(d) = M$ per ogni $d$.
:::

Il teorema è il **principio di massimo forte**. Applicato a $-y$, il teorema dice che una soluzione di $y'' + p y' \le 0$ non ha minimo interno a meno che non sia costante. Il teorema non si estende con un termine $q y$ con $q > 0$: $y = \sin t$ risolve $y'' + y = 0$ su $[0, \pi]$ e ha il suo massimo $1$ in $\frac{\pi}{2}$ (@exr:bvp-maximum-q).

## Il segno della funzione di Green

Usiamo il teorema per il problema di Dirichlet nella forma fisica $-y'' + q y = g$ con $q \ge 0$, come nella barra con dispersione di calore attraverso i lati.

::: proposition prop:bvp-green-sign (Confronto e segno della funzione di Green)
Sia $q \ge 0$ e sia $g$ continua su $[a, b]$.

1. Se $v$ e $w$ sono di classe $C^2$ con $-v'' + q v \le -w'' + q w$ su $(a, b)$, $v(a) \le w(a)$ e $v(b) \le w(b)$, allora $v \le w$ su $[a, b]$.
2. Il problema $-y'' + q y = g$, $y(a) = y(b) = 0$ ha esattamente una soluzione per ogni $g$, e la sua funzione di Green soddisfa $G \ge 0$ su $[a, b]^2$.
3. Se $g \ge 0$, allora la soluzione $y$ soddisfa $y \ge 0$.
:::

::: proof
Per la prima parte poniamo $e = v - w$, così $-e'' + q e \le 0$ ed $e \le 0$ in $a$ e $b$. Supponiamo che $e$ abbia un valore massimo positivo in qualche punto $c$; allora $c$ è interno. Sia $(\alpha, \beta)$ il più grande intervallo aperto attorno a $c$ su cui $e > 0$. Agli estremi $e = 0$: un estremo interno a $(a, b)$ è uno zero di $e$ per continuità, e in $a$ o $b$ si ha $e \le 0$ ed $e \ge 0$ per continuità. Su $(\alpha, \beta)$ si ha $e'' \ge q e \ge 0$, quindi il @thm:bvp-maximum con $p = 0$ su $[\alpha, \beta]$ dice che lì $e$ è costante, uguale a $e(c) > 0$. Questo contraddice $e(\alpha) = 0$.

Se $y$ risolve il problema omogeneo, la prima parte con $(v, w) = (y, 0)$ e con $(v, w) = (0, y)$ dà $y = 0$. Quindi il @thm:bvp-alternative garantisce una e una sola soluzione, e il @thm:bvp-green dà la funzione di Green. Se $g \ge 0$, la prima parte con $(v, w) = (0, y)$ dà $y \ge 0$, che è la terza parte. Supponiamo che $G(t_0, s_0) < 0$ per qualche punto del quadrato. Allora $G(t_0, s) < 0$ per $s$ in un intervallo $J$ attorno a $s_0$ per continuità. Scegliamo $g \ge 0$ funzione continua che è positiva su un intervallo più piccolo contenuto in $J$ e $0$ fuori da $J$. Allora $y(t_0) = \int_J G(t_0, s) g(s) \, ds < 0$, in contraddizione con la terza parte. Quindi $G \ge 0$.
:::

Una funzione $v$ con $-v'' + q v \le g$ e $v \le 0$ a entrambi gli estremi è una sottosoluzione, e una funzione $w$ con $-w'' + q w \ge g$ e $w \ge 0$ agli estremi è una soprasoluzione. La prima parte della proposizione dà $v \le y \le w$ per la soluzione $y$.

::: example ex:bvp-sub-super (Stime per la barra)
Per $-u'' = 1$ su $[0, 1]$ con $u(0) = u(1) = 0$, la funzione $v = 0.09 \sin \pi t$ ha $-v'' = 0.09 \pi^2 \sin \pi t \le 0.89 < 1$ e $v = 0$ agli estremi, quindi è una sottosoluzione. La funzione $w = 0.6 \big( t (1 - t) + 0.1 \big)$ ha $-w'' = 1.2 \ge 1$ e $w = 0.06 \ge 0$ agli estremi, quindi è una soprasoluzione. Dunque
$$ 0.09 \sin \pi t \le u(t) \le 0.6 \big( t(1 - t) + 0.1 \big) , $$
come conferma la @fig:bvp-maximum con $u = \frac12 t (1 - t)$.
:::

::: figure fig:bvp-maximum {fig=n4-bvp-maximum width=1.0}
Una sottosoluzione $v = 0.09 \sin \pi t$ (tratteggiata) e una soprasoluzione $w = 0.6 (t(1 - t) + 0.1)$ (punteggiata) di $-u'' = 1$ su $[0, 1]$ con $u(0) = u(1) = 0$. La soluzione $u = \frac12 t(1 - t)$ (continua) sta tra le due, come prevede la @prop:bvp-green-sign.
:::

Una soprasoluzione di forma semplice dà una maggiorazione che useremo due volte più avanti. Sia $q \ge 0$, sia $-y'' + q y = g$ con $y(a) = y(b) = 0$, e sia $|g| \le K$. La funzione $w = \frac{K}{2} (t - a)(b - t)$ ha $-w'' = K$ e $q w \ge 0$, quindi $-w'' + q w \ge \pm g$, e $w = 0$ agli estremi. La proposizione, applicata a $y$ e a $-y$, dà
$$ |y(t)| \le \frac{K}{2} (t - a)(b - t) \le \frac{K (b - a)^2}{8} . $$ {#eq:bvp-max-bound}
Lo stesso ragionamento su una griglia darà la stima dell'errore per le differenze finite nella @sec:bvp-numerics.

::: check chk:bvp-maximum
1. Trova una funzione $y$ con $y'' \ge 0$ su $(-1, 1)$ che ha un minimo interno. Perché questo non contraddice il @thm:bvp-maximum?
2. Dimostra che la soluzione di $-y'' + e^t y = 1$ su $[0, 1]$ con $y(0) = y(1) = 0$ soddisfa $0 \le y \le \frac18$.
3. In quale punto della dimostrazione del @thm:bvp-maximum si usa $\gamma > \max |p|$?
:::
