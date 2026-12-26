---
title: Una nube nel vento
source: content/N9-partial-differential-equations/02-transport-characteristics/01-pfo-opening.md
source_hash: "4dc60f68"
translator: agent
reviewed_by: ""
---

L'equazione di trasporto più semplice ha velocità costante $b \in \mathbb{R}^n$:
$$ u_t + b \cdot \nabla u = 0 , \qquad x \in \mathbb{R}^n , \; t > 0 . $$ {#eq:pfo-constant}

::: definition def:pfo-transport (Equazione di trasporto)
Sia $b$ un campo vettoriale su $\mathbb{R}^n$. L'equazione $u_t + b(x) \cdot \nabla u = 0$ per una funzione $u(x, t)$ è l'**equazione di trasporto** con velocità $b$.
:::

::: lean def:pfo-transport
:::

La @sec:pcl-models deduce l'@eq:pfo-constant da una legge di bilancio. Ecco che cosa dice. Il primo membro dell'@eq:pfo-constant è la [[directional-derivative|derivata direzionale]] di $u$ nella direzione $(b, 1)$ di $\mathbb{R}^{n+1}$ (@prop:directional-from-gradient). Quindi l'equazione dice che $u$ non varia lungo le rette con questa direzione. Un osservatore che parte da $\xi$ e si muove con velocità $b$ si trova in $\xi + bt$ al tempo $t$, e legge sempre il valore $u(\xi, 0)$.

::: proposition prop:pfo-constant (Velocità costante)
Sia $b \in \mathbb{R}^n$ e $g \in C^1(\mathbb{R}^n)$. Allora l'@eq:pfo-constant ha una e una sola soluzione $u$ di classe $C^1$ su $\mathbb{R}^n \times [0, \infty)$ con $u(x, 0) = g(x)$, vale a dire
$$ u(x, t) = g(x - bt) . $$ {#eq:pfo-shift}
:::

::: proof
Sia $u$ una soluzione e fissa $\xi \in \mathbb{R}^n$. Per la regola della catena
$$ \frac{d}{dt} u(\xi + bt, t) = b \cdot \nabla u(\xi + bt, t) + u_t(\xi + bt, t) = 0 . $$
Quindi $u(\xi + bt, t) = u(\xi, 0) = g(\xi)$ per ogni $t \ge 0$. Con $\xi = x - bt$ ottieni l'@eq:pfo-shift. Viceversa, sia $u(x, t) = g(x - bt)$. Allora $u$ è di classe $C^1$, $u(x, 0) = g(x)$, $\nabla u = \nabla g(x - bt)$ e $u_t = -b \cdot \nabla g(x - bt)$, quindi l'@eq:pfo-constant è soddisfatta.
:::

::: lean prop:pfo-constant
:::

Un'equazione differenziale ordinaria del primo ordine ha una costante libera nella soluzione. Qui la soluzione ha una funzione libera $g$, una costante per ogni retta.

## Smorzamento e una sorgente

Il fumo si deposita anche al suolo, e lungo il percorso ne può arrivare di nuovo. Supponi che una parte $cu$ vada perduta per unità di tempo, e sia $f(x, t)$ la sorgente. Allora
$$ u_t + b \cdot \nabla u + cu = f(x, t) . $$ {#eq:pfo-source}
Lungo la retta $x = \xi + bt$ la funzione $z(t) = u(\xi + bt, t)$ soddisfa l'equazione lineare $z' = -cz + f(\xi + bt, t)$. La sua soluzione è
$$ z(t) = e^{-ct} g(\xi) + \int_0^t e^{-c(t - s)} f(\xi + bs, s) \, ds . $$

::: proposition prop:pfo-source (Sorgente e smorzamento) {lean="none: Mathlib has no uniqueness for the transport equation with a source along the lines x + bt, and no differentiation of the parameter integral with the moving argument"}
Siano $b \in \mathbb{R}^n$, $c \in \mathbb{R}$ e $g \in C^1(\mathbb{R}^n)$. Sia $f$ continua su $\mathbb{R}^n \times [0, \infty)$, con derivate $\partial f/\partial x_i$ continue lì. Allora l'@eq:pfo-source ha una e una sola soluzione di classe $C^1$ su $\mathbb{R}^n \times [0, \infty)$ con $u(x, 0) = g(x)$:
$$ u(x, t) = e^{-ct} g(x - bt) + \int_0^t e^{-c(t - s)} f\big( x - b(t - s), s \big) \, ds . $$ {#eq:pfo-source-solution}
:::

::: proof
Il calcolo qui sopra mostra che una soluzione deve avere questa forma: poni $\xi = x - bt$. Quindi esiste al più una soluzione. Che l'@eq:pfo-source-solution sia di classe $C^1$ e risolva l'equazione è oggetto dell'@exr:pfo-source, dove si deriva l'integrale.
:::

Leggi l'integrale come una somma sui tempi $s$ ai quali il fumo è entrato. Il fumo che si trova in $x$ al tempo $t$ era in $x - b(t - s)$ al tempo $s$. Il fattore $e^{-c(t - s)}$ è la parte che non si è ancora depositata.

::: example ex:pfo-chimney (Un camino)
Sia $n = 1$, $b > 0$, $c > 0$ e $g = 0$, e sia $f(x, t) = q(x)$ una sorgente stazionaria, con $q \ge 0$ di classe $C^1$ e nulla fuori da $[-1, 0]$. La sostituzione $y = x - b(t - s)$ nell'@eq:pfo-source-solution dà
$$ u(x, t) = \frac{1}{b} \int_{x - bt}^{x} e^{-c(x - y)/b} q(y) \, dy . $$
Per $x \ge 0$ il valore è $0$ finché $x - bt \ge 0$, poiché il primo fumo non è ancora arrivato. Quando $x - bt \le -1$ il valore non dipende più da $t$, ed è $u(x) = u(0) e^{-cx/b}$. Dietro il fronte la concentrazione decade del fattore $e^{-c/b}$ per unità di lunghezza. Un vento forte porta il fumo più lontano e lo dirada, del fattore $\frac1b$.
:::

::: pitfall pit:pfo-sign (Il segno dello spostamento)
Il grafico di $g(x - bt)$ è il grafico di $g$ traslato di $+bt$. Per $b > 0$ la soluzione di $u_t + bu_x = 0$ si muove verso destra. Verificalo sul picco: se $g$ ha il suo massimo in $0$, allora $g(x - bt)$ ha il suo massimo in $x = bt$.
:::

::: check chk:pfo-opening
1. Risolvi $u_t - 2u_x = 0$ con $u(x, 0) = \sin x$. In quale direzione si muove l'onda?
2. Risolvi $u_t + 3u_x + u = 0$ con $u(x, 0) = x^2$, e verifica la risposta sostituendola nell'equazione.
3. Nell'@ex:pfo-chimney supponi che la stazione si trovi in $x = 6$ e sia $b = 2$. Quando rileva per la prima volta del fumo, e da quale momento la sua lettura è costante?
:::
