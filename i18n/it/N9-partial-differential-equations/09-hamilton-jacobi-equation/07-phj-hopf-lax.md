---
title: La formula di Hopf-Lax
source: content/N9-partial-differential-equations/09-hamilton-jacobi-equation/07-phj-hopf-lax.md
source_hash: "69787a46"
translator: agent
reviewed_by: ""
---

Un percorso dal punto $y$ al tempo $0$ al punto $x$ al tempo $t$ a velocità costante ha velocità $q = \frac{x - y}{t}$. Lungo il percorso il valore cresce al tasso $L(q)$ a partire da $g(y)$. Il fuoco sceglie il migliore di tutti i percorsi, quindi prendiamo il minimo rispetto a $y$.

In questa sezione $H$ è convessa e superlineare, $L$ è la sua lagrangiana (@eq:phj-lagrangian), e $g$ è lipschitziana con costante $K$. La **formula di Hopf-Lax** è
$$ u(x, t) = \min_{y \in \mathbb{R}^n} \Big\{ tL\Big( \frac{x - y}{t} \Big) + g(y) \Big\} \quad (t > 0) , \qquad u(x, 0) = g(x) . $$ {#eq:phj-hopf-lax}

::: theorem thm:phj-hopf-lax (La formula di Hopf-Lax) {lean="none: Mathlib has no Hopf-Lax formula and no Legendre transform"}
Sia $H \colon \mathbb{R}^n \to \mathbb{R}$ convessa e superlineare, sia $g$ lipschitziana con costante $K$, e sia $u$ definita dall'@eq:phj-hopf-lax.

1. Esiste un numero $R$ che dipende solo da $H$ e $K$ tale che il minimo esiste e ogni punto di minimo $y$ soddisfa $|x - y| \le Rt$.
2. Per $0 \le s < t$ e $x \in \mathbb{R}^n$
$$ u(x, t) = \min_{y \in \mathbb{R}^n} \Big\{ (t - s)L\Big( \frac{x - y}{t - s} \Big) + u(y, s) \Big\} . $$ {#eq:phj-steps}
3. Per $x, x' \in \mathbb{R}^n$ e $s, t \ge 0$ vale $|u(x, t) - u(x', t)| \le K|x - x'|$ e $|u(x, t) - u(x, s)| \le C|t - s|$ con $C = \max\big( |L(0)|, \max_{|p| \le K} |H(p)| \big)$.
4. Se $u$ è differenziabile in $(x, t)$ con $t > 0$, allora $u_t + H(\nabla u) = 0$ in questo punto.
:::

La parte 2 è la proprietà dei passi nel tempo: ci si può fermare al tempo $s$, prendere $u(\cdot, s)$ come nuovi dati e continuare. Per la parte 1 il valore in $(x, t)$ dipende solo dai dati sulla base di un cono, come nella @fig:phj-cone.

::: figure fig:phj-cone {fig=n9-phj-cone width=0.7}
La formula di Hopf-Lax per $n = 1$, $H(p) = \frac12 p^2$ e $K = 1$, quindi $R = 2$. Qui $g(y) = |y - 1|$, $x = 0$, $t = 1$, $s = \frac25$, e il punto migliore è $y = 1$. Il valore in $(x, t)$ è un minimo sui percorsi rettilinei dai punti $y$ della base $|x - y| \le Rt$. Il percorso spesso è il migliore. A partire dal tempo $s$ è anche il percorso migliore a partire dai dati $u(\cdot, s)$.
:::

::: proof
Parte 1. Sia $q = \frac{x - y}{t}$. Poiché $g(y) \ge g(x) - Kt|q|$, il valore per $y$ è almeno $g(x) + t(L(q) - K|q|)$. Il valore per $y = x$ è $g(x) + tL(0)$. Poiché $L$ è superlineare (@prop:phj-duality), esiste $R$ tale che $L(q) - K|q| > L(0)$ per $|q| > R$. Quindi conta solo la palla $|x - y| \le Rt$. $L$ è continua, come funzione convessa su $\mathbb{R}^n$, e il minimo su questa palla esiste.

Parte 2. Per $s = 0$ questa è la definizione. Sia $s > 0$. Prima sia $y$ un punto qualsiasi e sia $w$ un punto di minimo per $u(y, s)$. Poiché
$$ \frac{x - w}{t} = \Big( 1 - \frac st \Big) \frac{x - y}{t - s} + \frac st \cdot \frac{y - w}{s} $$
e $L$ è convessa, $tL\big( \frac{x - w}{t} \big) \le (t - s)L\big( \frac{x - y}{t - s} \big) + sL\big( \frac{y - w}{s} \big)$. Aggiungendo $g(w)$ ottieni
$$ u(x, t) \le (t - s)L\Big( \frac{x - y}{t - s} \Big) + u(y, s) . $$ {#eq:phj-below}
Ora sia $w$ un punto di minimo per $u(x, t)$, sia $q = \frac{x - w}{t}$ e prendi il punto $y = w + sq$ sul percorso. Allora $\frac{x - y}{t - s} = \frac{y - w}{s} = q$. Quindi il secondo membro dell'@eq:phj-below è al più $(t - s)L(q) + sL(q) + g(w) = u(x, t)$. Quindi il minimo esiste e vale l'uguaglianza.

Parte 3. Sia $t > 0$ e sia $y$ un punto di minimo per $u(x', t)$. Trasla l'intero percorso di $x - x'$, cioè usa $y + x - x'$ per $u(x, t)$. Allora $u(x, t) \le tL\big( \frac{x' - y}{t} \big) + g(y + x - x') \le u(x', t) + K|x - x'|$. Scambia $x$ e $x'$ e ottieni la prima disuguaglianza.

Sia $0 \le s < t$. Con $y = x$ nell'@eq:phj-steps, $u(x, t) \le u(x, s) + (t - s)L(0)$. Per l'altra disuguaglianza usa $u(y, s) \ge u(x, s) - K|x - y|$ nell'@eq:phj-steps. Questo dà $u(x, t) \ge u(x, s) + (t - s) \min_q (L(q) - K|q|)$. Qui $K|q| = \max_{|p| \le K} p \cdot q$, quindi $L(q) - K|q| \ge -\max_{|p| \le K} H(p)$ per l'@eq:phj-young. Le due disuguaglianze insieme danno la costante $C$.

Parte 4. Sia $q \in \mathbb{R}^n$ e $h > 0$. Per l'@eq:phj-below ai tempi $t$ e $t + h$, $u(x + hq, t + h) \le hL(q) + u(x, t)$. Dividi per $h$ e fai tendere $h \to 0$. Poiché $u$ è differenziabile in $(x, t)$,
$$ u_t + q \cdot \nabla u \le L(q) \qquad \text{per ogni } q . $$
Il massimo di $q \cdot \nabla u - L(q)$ su $q$ è $H(\nabla u)$ per la @prop:phj-duality. Quindi $u_t + H(\nabla u) \le 0$.

Ora sia $w$ un punto di minimo per $u(x, t)$ e $q = \frac{x - w}{t}$. Torna indietro lungo il percorso. Per $0 < h < t$ il punto $x - hq$ soddisfa $\frac{(x - hq) - w}{t - h} = q$, quindi $u(x - hq, t - h) \le (t - h)L(q) + g(w) = u(x, t) - hL(q)$. Dividi di nuovo per $h$. Per $h \to 0$ ottieni $u_t + q \cdot \nabla u \ge L(q)$. Per l'@eq:phj-young, $H(\nabla u) \ge q \cdot \nabla u - L(q) \ge -u_t$. Quindi $u_t + H(\nabla u) \ge 0$.
:::

::: example ex:phj-abs (Ancora i due punti angolosi)
Sia $n = 1$ e $H(p) = \frac12 p^2$, quindi $L(q) = \frac12 q^2$ e $u(x, t) = \min_y \big\{ \frac{(x - y)^2}{2t} + g(y) \big\}$.

Per $g(y) = |y|$ la funzione tra parentesi graffe è convessa in $y$. Per $x > t$ la sua derivata $\frac{y - x}{t} + 1$ è $0$ in $y = x - t > 0$, con valore $\frac t2 + x - t = x - \frac t2$. Il caso $x < -t$ è analogo per simmetria. Per $|x| \le t$ il minimo è nel punto angoloso $y = 0$, con valore $\frac{x^2}{2t}$. Questa è l'@eq:phj-ramp.

Per $g(y) = -|y| = \min(y, -y)$ puoi prendere i minimi per i dati $y$ e $-y$ separatamente. Sono $x - \frac t2$ e $-x - \frac t2$, e il più piccolo è $-|x| - \frac t2$. Questa è l'@eq:phj-corner. In $x = 0$ ci sono due punti minimi, $y = t$ e $y = -t$.
:::

## Quasi ogni punto

Quanti sono i punti in cui $u$ è differenziabile? La risposta è il teorema di Rademacher [@rademacher1919].

::: proposition prop:phj-rademacher (Teorema di Rademacher)
Sia $f \colon \mathbb{R}^m \to \mathbb{R}$ lipschitziana. Allora $f$ è differenziabile in quasi ogni punto di $\mathbb{R}^m$.
:::

::: proof
Sia $K$ una costante di Lipschitz.

Passo 1: una direzione. Fissa un versore $v$. L'insieme di tutti gli $x$ per cui $D_vf(x) = \lim_{h \to 0} \frac{f(x + hv) - f(x)}{h}$ non esiste è un insieme di Borel, poiché $f$ è continua e i valori razionali di $h$ bastano per calcolare il limite superiore e il limite inferiore. Su ogni retta nella direzione $v$, $f$ è una funzione lipschitziana di una variabile. Quindi è assolutamente continua e derivabile quasi ovunque (@thm:ldiff-ftc). Dopo una rotazione (@prop:cvar-rotation), il teorema di Tonelli (@thm:fub-tonelli) mostra che l'insieme ha misura $0$. In particolare $\nabla f = (f_{x_1}, \dots, f_{x_m})$ esiste quasi ovunque, con componenti di valore assoluto al più $K$.

Passo 2: linearità. Mostriamo che $D_vf = v \cdot \nabla f$ quasi ovunque. Sia $\varphi$ una funzione liscia a supporto compatto. Un cambio di variabili dà
$$ \int \frac{f(x + hv) - f(x)}{h} \varphi(x) \, dx = -\int f(x) \frac{\varphi(x) - \varphi(x - hv)}{h} \, dx . $$
Per $h \to 0$ le funzioni integrande convergono quasi ovunque. Per $|h| \le 1$ sono $0$ fuori da un insieme limitato fissato, e sono limitate da una costante. Per la convergenza dominata (@thm:mct-dominated) $\int D_vf \, \varphi = -\int f \, v \cdot \nabla \varphi$. Il secondo membro è lineare in $v$. Usa la stessa formula per i versori $e_i$ e ottieni
$$ \int D_vf \, \varphi \, dx = -\sum_i v_i \int f \varphi_{x_i} \, dx = \int v \cdot \nabla f \, \varphi \, dx . $$
Quindi $w = D_vf - v \cdot \nabla f$ è limitato e $\int w\varphi = 0$ per ogni $\varphi$ di questo tipo. Se $\varphi$ è un mollificatore intorno a $x$, questo dice $w * \varphi_\varepsilon = 0$. Poiché $w$ è localmente integrabile, $w * \varphi_\varepsilon \to w$ quasi ovunque (@prop:ldiff-approximate-identity), quindi $w = 0$ quasi ovunque.

Passo 3: tutte le direzioni insieme. Sia $v_1, v_2, \dots$ una successione densa sulla sfera unitaria. Per quasi ogni $x$ il gradiente esiste e $D_{v_k}f(x) = v_k \cdot \nabla f(x)$ per ogni $k$. Mostriamo che $f$ è differenziabile in un $x$ di questo tipo. Sia $Q(v, h) = \frac1h (f(x + hv) - f(x)) - v \cdot \nabla f(x)$. Allora $|Q(v, h) - Q(v', h)| \le (K + |\nabla f(x)|)|v - v'|$. Sia $\varepsilon > 0$. Poiché la sfera è compatta, bastano un numero finito dei $v_k$ perché ogni versore $v$ ne abbia uno a distanza minore di $\varepsilon$. Per questi $k$, in numero finito, vale $|Q(v_k, h)| < \varepsilon$ se $0 < |h| < \delta$. Quindi $|Q(v, h)| \le (1 + K + |\nabla f(x)|)\varepsilon$ per ogni versore $v$ e $0 < |h| < \delta$. Questa è la differenziabilità in $x$.
:::

::: lean prop:phj-rademacher
:::

Prolunghiamo la funzione $u$ del @thm:phj-hopf-lax a $t < 0$ ponendo $u(x, -t) = u(x, t)$. Per la parte 3 è lipschitziana su $\mathbb{R}^{n+1}$. Quindi $u$ è differenziabile in quasi ogni punto di $\mathbb{R}^n \times (0, \infty)$, dove soddisfa l'equazione.

::: check chk:phj-hopf-lax
1. Sia $H(p) = \frac12 |p|^2$. Dimostra che $R = 2K$ va bene nella parte 1 del teorema.
2. Calcola $u$ per $g(x) = b \cdot x$ con una $H$ generale, e confronta con la soluzione per caratteristiche.
:::
