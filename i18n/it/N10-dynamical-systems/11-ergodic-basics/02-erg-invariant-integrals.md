---
title: Integrali invarianti
source: content/N10-dynamical-systems/11-ergodic-basics/02-erg-invariant-integrals.md
source_hash: "da098072"
translator: agent
reviewed_by: ""
---

Nella @fig:erg-two-integrals l'orbita di $0.45$ dà $A_n \varphi(0.45) \to \varphi(0)$ per ogni $\varphi$, e l'orbita di $0.55$ dà $\varphi(1)$. Ogni limite è una regola che trasforma una funzione in un numero. È lineare, è $\ge 0$ sulle funzioni $\ge 0$, dà $1$ sulla costante $1$, e per l'@eq:erg-shift non cambia quando al posto di $\varphi$ c'è $\varphi \circ f$. Queste quattro proprietà sono quelle che contano.

::: definition def:erg-invariant-integral (Integrale invariante)
Un **integrale invariante** di $f$ è un'applicazione lineare $J \colon C(X) \to \mathbb{R}$ tale che
1. $J(\varphi) \ge 0$ ogni volta che $\varphi \ge 0$, e $J(1) = 1$;
2. $J(\varphi \circ f) = J(\varphi)$ per ogni $\varphi \in C(X)$.
:::

Poiché $\|\varphi\| \pm \varphi \ge 0$, la prima condizione dà $|J(\varphi)| \le \|\varphi\|$, quindi $J$ è continua. L'integrale di Riemann è il modello: sulla circonferenza, $J(\varphi) = \int_0^1 \varphi(x) \, dx$ è invariante per ogni rotazione, poiché uno spostamento di una funzione periodica non ne cambia l'integrale. La sezione di collegamento spiega il nome. Qui restiamo ai funzionali su $C(X)$.

::: proposition prop:erg-periodic-integral (L'integrale di un'orbita periodica)
Sia $x$ un punto periodico di periodo $p$. Allora
$$ J_x(\varphi) = \frac1p \sum_{k=0}^{p-1} \varphi\bigl(f^k(x)\bigr) $$
è un integrale invariante di $f$, e $A_n \varphi(x) \to J_x(\varphi)$ per ogni $\varphi \in C(X)$. Ogni combinazione convessa $\sum_j t_j J_j$ di integrali invarianti, con $t_j \ge 0$ e $\sum_j t_j = 1$, è ancora un integrale invariante.
:::

::: proof
$J_x$ è lineare e positivo, e $J_x(1) = 1$. Con $\varphi \circ f$ al posto di $\varphi$ ogni punto del ciclo si sposta nel successivo, e $f^p(x) = x$, quindi la somma è la stessa. Per $n = qp + r$ con $0 \le r < p$, la somma $n A_n \varphi(x)$ è $q p J_x(\varphi)$ più $r$ termini, ognuno al più $\|\varphi\|$. Quindi $|A_n \varphi(x) - J_x(\varphi)| \le 2p \|\varphi\| / n$. L'ultima affermazione vale perché le combinazioni convesse conservano tutte le condizioni della @def:erg-invariant-integral.
:::

Quindi l'applicazione $S$ della @fig:erg-two-integrals ha gli integrali invarianti $(1 - t) \varphi(0) + t \varphi(1)$ per $t \in [0, 1]$, e inoltre $\varphi(\frac12)$. L'applicazione di raddoppio ne ha uno per ogni ciclo, e anche l'integrale $\int_0^1 \varphi \, dx$. Su ogni metà di $[0, 1]$ la sostituzione $u = 2x$ oppure $u = 2x - 1$ dà
$$ \int_0^1 \varphi(D x) \, dx = \frac12 \int_0^1 \varphi(u) \, du + \frac12 \int_0^1 \varphi(u) \, du = \int_0^1 \varphi(u) \, du . $$
La stessa decomposizione va bene per l'applicazione a tenda $T(y) = 1 - |2y - 1|$, i cui due rami hanno pendenze $\pm 2$.

L'istogramma della @fig:erg-histogram ne suggerisce un altro.

::: proposition prop:erg-logistic-density (La densità invariante dell'applicazione logistica)
L'integrale improprio
$$ J(\varphi) = \int_0^1 \frac{\varphi(x)}{\pi \sqrt{x(1 - x)}} \, dx $$
è un integrale invariante di $L(x) = 4x(1 - x)$. Dà $J(x) = \frac12$ e $J(\cos 2\pi x) = -J_0(\pi) = 0.30424$.
:::

::: proof
Sia $h(y) = \sin^2(\pi y/2)$, una biiezione crescente di $[0, 1]$, con $L \circ h = h \circ T$ per la @prop:orb-tent-logistic. Per $x = h(y)$ vale $dx = \pi \sin(\pi y/2) \cos(\pi y/2) \, dy = \pi \sqrt{x(1 - x)} \, dy$. Quindi per ogni $\psi \in C[0, 1]$
$$ \int_0^1 \frac{\psi(x)}{\pi \sqrt{x(1 - x)}} \, dx = \int_0^1 \psi\bigl(h(y)\bigr) \, dy , $$ {#eq:erg-change}
e l'integrale improprio converge. Con $\psi = 1$ risulta $J(1) = 1$, e $J$ è lineare e positivo. Con $\psi = \varphi \circ L$ risulta $J(\varphi \circ L) = \int_0^1 \varphi(h(T y)) \, dy$. Questo è $\int_0^1 \varphi(h(y)) \, dy = J(\varphi)$, per l'invarianza di $\int_0^1 dy$ rispetto a $T$. Il valore $J(x) = \frac12$ segue dalla simmetria $x \mapsto 1 - x$ di $\rho$. Per il coseno, $2 h(y) = 1 - \cos \pi y$, quindi l'@eq:erg-change dà $\int_0^1 \cos(\pi - \pi \cos \pi y) \, dy = -\frac1\pi \int_0^\pi \cos(\pi \cos t) \, dt = -J_0(\pi)$.
:::

Ogni applicazione di questa sezione ha un integrale invariante. Krylov e Bogolyubov dimostrarono che ogni applicazione ne ha uno, con limiti di medie.

::: theorem thm:erg-krylov-bogolyubov (Krylov e Bogolyubov)
Siano $x_1, x_2, \ldots$ punti di $X$, e sia $n_i \to \infty$. Esiste una successione $i_1 < i_2 < \cdots$ con la proprietà che $J(\varphi) = \lim_{j \to \infty} A_{n_{i_j}} \varphi(x_{i_j})$ esiste per ogni $\varphi \in C(X)$. Ogni limite di questo tipo è un integrale invariante di $f$. In particolare, ogni applicazione continua di uno spazio metrico compatto ha un integrale invariante.
:::

::: proof
Per il @cor:sw-separable lo spazio $C(X)$ ha una successione densa $\varphi_1, \varphi_2, \ldots$. I numeri $A_{n_i} \varphi_1(x_i)$ stanno in $[-\|\varphi_1\|, \|\varphi_1\|]$, quindi una loro sottosuccessione converge. Da questa estrai un'altra sottosuccessione lungo cui convergono le medie di $\varphi_2$, e così via. La successione diagonale, formata dal $j$-esimo termine della $j$-esima sottosuccessione, da un certo punto in poi è una sottosuccessione di ognuna. Lungo la diagonale convergono le medie di ogni $\varphi_m$.

Scrivi $a_j(\varphi)$ per le medie lungo la successione diagonale. Siano $\varphi \in C(X)$ e $\varepsilon > 0$, e scegli $m$ con $\|\varphi - \varphi_m\| < \varepsilon$. Allora $|a_j(\varphi) - a_j(\varphi_m)| < \varepsilon$ per ogni $j$, e $a_j(\varphi_m)$ converge. Quindi $\limsup$ e $\liminf$ di $a_j(\varphi)$ differiscono al più di $2\varepsilon$, per ogni $\varepsilon$, e $J(\varphi) = \lim a_j(\varphi)$ esiste.

Ogni $a_j$ è lineare e positivo, e $a_j(1) = 1$, quindi $J$ ha queste proprietà. Per l'@eq:erg-shift, $|a_j(\varphi \circ f) - a_j(\varphi)| \le 2\|\varphi\|/n_{i_j}$, che tende a $0$. Quindi $J(\varphi \circ f) = J(\varphi)$. Per l'ultima affermazione prendi un $x$ e poni $x_i = x$, $n_i = i$.
:::

La dimostrazione non dice come calcolare $J$, e punti di partenza diversi possono dare limiti diversi, come per $S$. Mostra anche che una media temporale, quando esiste per ogni $\varphi$, è un integrale invariante. La sezione seguente si chiede quando ce n'è uno solo.

::: check chk:erg-invariant-integrals
1. Trova tutti gli integrali invarianti dell'applicazione $x \mapsto x^2$ di $[0, 1]$.
2. Perché la dimostrazione del @thm:erg-krylov-bogolyubov usa un insieme denso numerabile invece di tutto $C(X)$ in una volta?
3. È $\varphi \mapsto \varphi(\frac12)$ un integrale invariante dell'applicazione a tenda? Di $L$?
:::
