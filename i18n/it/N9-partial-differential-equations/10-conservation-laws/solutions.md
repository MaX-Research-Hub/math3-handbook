---
title: Soluzioni
source: content/N9-partial-differential-equations/10-conservation-laws/solutions.md
source_hash: "14a55c5a"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:pcs-opening
1. Il valore di una coda piena è $u = 1$ e la sua velocità è $1 - 2u = -1$. Il segnale va all'indietro con la stessa velocità di un'automobile che viaggia su una strada vuota.
2. $g' = \frac14 \cos x$ ha valore massimo $\frac14$. Quindi $T = \frac{1}{2 \cdot 1/4} = 2$.
3. Sia $w(x, t) = v(x - ct, t) + c$. Allora $w_t = v_t - cv_x$ e $ww_x = (v + c)v_x$. La somma è $v_t + vv_x = 0$.
:::

::: answer chk:pcs-integral
1. Per $\frac12 u^2$ la velocità è $\frac{2 - 1}{2} = \frac12$. Per $u^3$ è $\frac{8 + 1}{2 + 1} = 3$.
2. Solo $s = b$, per ogni $u_-$ e $u_+$. Il salto si muove con le caratteristiche, come nell'@ex:pfo-jump.
3. Sì. La velocità $\frac12 = \frac{0 + 1}{2}$ è giusta e i dati valgono. La sezione successiva mostra che non è la soluzione che cerchiamo.
:::

::: answer chk:pcs-nonunique
1. $f'(u) = e^u$, quindi $\varphi(\xi) = \log \xi$. Il ventaglio è $u = 0$ per $x \le t$, $u = \log \frac xt$ per $t \le x \le et$, e $u = 1$ per $x \ge et$.
2. Tutti i salti, poiché $f'(u_-) = s = f'(u_+) = b$. Le caratteristiche sono parallele al salto.
3. Il ventaglio è continuo e risolve l'equazione. Il suo bordo ha velocità $c < \frac{1 + c}{2}$, quindi il salto si trova alla sua destra. La velocità del salto è la media di $c$ e $1$. I dati valgono, poiché $u = g$ per $x \le 0$ e per $x \ge t$.
:::

::: answer chk:pcs-entropy
1. $Q(u, 0) = \operatorname{sgn}(u) \cdot \frac12 u^2 = \frac12 u|u|$.
2. Tutte. Per la @prop:pfo-integrated sono della forma $u = g(x - bt)$ quasi ovunque. I dati valgono nel senso dell'@eq:pcs-data con la @prop:lsp-translation, applicata a $g$ su un intervallo limitato. Allora $|u - k|$ è la soluzione con dati $|g - k|$, e $Q(u, k) = b|u - k|$. Quindi l'@eq:pcs-entropy vale con uguaglianza.
3. La corda da $(0, 0)$ a $(1, 0)$ è l'asse, e $k(1 - k) \ge 0$. La velocità è $0$. È la coda davanti a un semaforo rosso.
:::

::: answer chk:pcs-contraction
1. Qui $M = 1$. Per l'@eq:pcs-contraction sono uguali quasi ovunque nel triangolo $|x| < 1 - t$, $0 < t < 1$.
2. Gli urti sono in $\frac t2$ e $d + \frac t2$. Quindi l'integrale vale $d$ a ogni istante, e la costante $1$ nel teorema è ottimale.
3. Nel Passo 1. Lì $k = v(y, s)$ assume tutti i valori di $v$.
:::

::: answer chk:pcs-lax-oleinik
1. $A = \frac{(x - y)^2}{2t} + \frac{y^2}{2}$ ha il punto di minimo $y = \frac{x}{1 + t}$. Quindi $u = \frac{x - y}{t} = \frac{x}{1 + t}$ e $u_x = \frac{1}{1 + t} < \frac1t$. Questa $g$ non è limitata, ma il calcolo è lo stesso.
2. $G(y) = \min(y, 0)$. Per $y \ge 0$ il valore migliore è $0$ in $y = x$ se $x \ge 0$. Per $y \le 0$ è $x - \frac t2$ in $y = x - t$ se $x \le t$. Quindi $U = \min(0, x - \frac t2)$ e ci sono due punti di minimo sulla retta $x = \frac t2$.
3. La convessità di $f$ dà $r_\varepsilon \ge 0$. La maggiorazione dell'@eq:pcs-one-sided serve per $(u_\varepsilon)_x \le \frac{1}{\theta t_0}$ nel termine $-r_\varepsilon \eta''(u_\varepsilon)(u_\varepsilon)_x\psi$. Dove $u$ decresce, questo termine è positivo e non crea problemi.
:::

::: answer chk:pcs-riemann
1. $f(u) = u^4$ è strettamente convessa nel nostro senso, poiché $f' = 4u^3$ è strettamente crescente. Da $1$ a $0$ c'è un urto con velocità $1$. Da $0$ a $1$ c'è il ventaglio $u = (\frac{x}{4t})^{1/3}$ per $0 \le x \le 4t$.
2. $\sqrt{2/t} = \frac12$ dà $t = 8$.
3. L'urto si trova in $\sqrt{16} = 4$. Per $0 < x < 4$ il valore $\frac xt$ viene da $y = 0$, mentre per $x > 4$ e per $x < 0$ viene da $y = x$. Tutti i valori di $g$ su $(0, 4)$ sono perduti, tra cui tutto l'intervallo su cui $g = 1$. Resta solo l'area $1$.
:::

::: answer chk:pcs-burgers
1. La velocità è $0$. Serve $\varepsilon w' = \frac12 (w^2 - 4)$, quindi $w(\xi) = -2\tanh \frac{\xi}{\varepsilon}$. Infatti $\varepsilon w' = -2(1 - \tanh^2 \frac\xi\varepsilon) = \frac12 (w^2 - 4)$.
2. Sia $E = e^{(t/4 - x/2)/\varepsilon}$. Allora $\phi_x = -\frac{E}{2\varepsilon}$ e $u^\varepsilon = \frac{E}{1 + E} = \frac{1}{1 + e^{(x - t/2)/(2\varepsilon)}}$, l'onda progressiva dell'@eq:pcs-traveling.
3. Non esiste $\kappa > 0$ nell'@eq:pcs-laplace-lower per $r$ piccolo, perché $A - A_0 = 0$ nel secondo punto di minimo. Entrambi i punti conservano una parte del peso.
:::

::: answer chk:pcs-godunov
1. $F(1, 1) = \frac12$, $F(1, 0) = \max(\frac12, 0) = \frac12$ e $F(0, 0) = 0$. La cella a destra del salto riceve $0 - \frac12 (0 - \frac12) = \frac14$, e tutti gli altri valori restano invariati. La quantità è aumentata di $\frac14 h = \frac12 \tau$, proprio il valore giusto.
2. $F(-1, 1) = f(0) = 0$, poiché il ventaglio ha valore $0$ in $x = 0$. $F(1, -1) = \frac12$, poiché l'urto sta fermo ed entrambi i lati hanno il flusso $\frac12$.
3. Parte 1. Se i dati sono compresi tra $0$ e $1$, tutti i valori lo sono. La parte 2 esclude anche le oscillazioni tra questi due valori.
:::

## Soluzioni

::: solution exr:pcs-first-shock
I dati decrescono, quindi c'è un urto con velocità $\frac{3 + 1}{2} = 2$: $u = 3$ per $x < 2t$ e $u = 1$ per $x > 2t$. Il punto $(1.9, 1)$ si trova a sinistra di $x = 2$, quindi $u = 3$.
:::

::: solution exr:pcs-first-fan
I dati crescono, quindi c'è un ventaglio: $u = 0$ per $x \le 0$, $u = \frac xt$ per $0 \le x \le 2t$ e $u = 2$ per $x \ge 2t$. In $x = 1$ il valore è $2$ per $t \le \frac12$ e $\frac1t$ per $t \ge \frac12$.
:::

::: solution exr:pcs-queue
La densità delle automobili in arrivo è $\alpha = \frac{30}{150} = 0.2$, in unità della coda piena. La fine della coda si muove con velocità $-0.2$, in unità della velocità su una strada vuota. Sono $12$ km/h all'indietro. Dopo un minuto la coda ha lunghezza $\frac{12}{60} = 0.2$ km e contiene $150 \cdot 0.2 = 30$ automobili.

Verifica: le automobili arrivano con velocità $(1 - 0.2) \cdot 60 = 48$ km/h, quindi $30 \cdot 48 = 1440$ automobili all'ora, cioè $24$ al minuto, passano davanti a un punto. Sugli $0.2$ km c'erano $6$ automobili all'inizio. La somma è $30$.
:::

::: solution exr:pcs-two-fluxes
Per il flusso convesso $\frac12 u^2$ il salto verso l'alto non è ammesso, e la soluzione è il ventaglio $u = \frac xt$ per $0 \le x \le t$. Per il flusso concavo un salto verso l'alto è un urto. La sua velocità è $\frac{f(1) - f(0)}{1} = 0$, quindi $u = g$ per ogni istante. Le automobili per $x > 0$ sono in coda e non possono muoversi, e dietro la coda la strada è libera.
:::

::: solution exr:pcs-standing
Sia $\psi$ come nella definizione. Per ogni $x \ne 0$ il valore $u(x, t) = g(x)$ non dipende da $t$, quindi $\int_0^\infty u\psi_t \, dt = -g(x)\psi(x, 0)$. Questo annulla l'integrale con il dato. Per l'altro termine integra prima rispetto a $x$:
$$ \iint f(u)\psi_x \, dx \, dt = \int_0^\infty \big( f(u_-)\psi(0, t) - f(u_+)\psi(0, t) \big) \, dt = \big( f(u_-) - f(u_+) \big) \int_0^\infty \psi(0, t) \, dt . $$
Questa è $0$ per ogni $\psi$ se e solo se $f(u_-) = f(u_+)$.
:::

::: solution exr:pcs-other-law
La quantità conservata è $\frac12 u^2$ e il suo flusso è $\frac13 u^3$. Il bilancio attraverso il salto è $s[\frac12 u^2] = [\frac13 u^3]$, quindi
$$ s = \frac23 \cdot \frac{u_+^3 - u_-^3}{u_+^2 - u_-^2} = \frac23 \cdot \frac{u_-^2 + u_-u_+ + u_+^2}{u_- + u_+} \qquad (u_+ \ne -u_-) . $$
Per $u_+ = -u_- \ne 0$ nessuna velocità è possibile. Da $1$ a $0$ questa vale $\frac23$, mentre per l'equazione di Burgers vale $\frac12$.
:::

::: solution exr:pcs-green-light
Il flusso è strettamente concavo e il salto decresce, quindi esiste un ventaglio per il @thm:pcs-riemann. Il valore $u$ ha velocità $1 - 2u = \frac xt$. Quindi $u = 1$ per $x \le -t$, $u = \frac12 (1 - \frac xt)$ per $-t \le x \le t$ e $u = 0$ per $x \ge t$.

L'automobile in $-d$ resta ferma fino a $t = d$, quando arriva il bordo del ventaglio. Allora la sua velocità è $1 - u$, quindi
$$ x'(t) = \tfrac12 \Big( 1 + \frac{x}{t} \Big) , \qquad x(d) = -d . $$
Poni $x = ty$. Allora $ty' = \frac12 (1 - y)$, quindi $1 - y = Ct^{-1/2}$. Per $t = d$ vale $y = -1$, quindi $C = 2\sqrt d$ e $x = t - 2\sqrt{dt}$. L'automobile passa il semaforo quando $\sqrt t = 2\sqrt d$, cioè per $t = 4d$.
:::

::: solution exr:pcs-join
Gli urti sono $x = \frac{u_1 + u_2}{2} t$ e $x = d + \frac{u_2 + u_3}{2} t$. Si incontrano quando $\frac{u_1 - u_3}{2} t = d$, quindi
$$ t_* = \frac{2d}{u_1 - u_3} , \qquad x_* = \frac{(u_1 + u_2) \, d}{u_1 - u_3} . $$
Il tempo non dipende da $u_2$, il luogo sì. Fino a $t_*$ i valori sono $u_1$, $u_2$, $u_3$ tra gli urti. Dopo c'è un solo urto da $u_1$ a $u_3$, $x = x_* + \frac{u_1 + u_3}{2}(t - t_*)$. Tutti i salti decrescono, quindi questa è la soluzione entropica. Per $u = 2, 1, 0$ e $d = 1$ ottieni l'@ex:pcs-merge.
:::

::: solution exr:pcs-four-pieces
Ci sono tre salti. Da $0$ a $-a$ la velocità è $-\frac a2$, da $-a$ a $a$ è $0$ e da $a$ a $0$ è $\frac a2$. Queste sono le velocità delle tre rette. Per il @thm:pcs-rankine-hugoniot l'equazione integrale vale per funzioni test su $t > 0$ vicino a ciascuna retta, e quindi per tutte quelle con supporti piccoli. Ogni funzione test è una somma finita di funzioni di questo tipo. I dati valgono, poiché $\int |u(x, t)| \, dx = a^2t \to 0$. Quindi $u$ è una soluzione integrale per il @lem:pcs-start. I salti in $x = \pm\frac{at}{2}$ decrescono. Il salto in $x = 0$ cresce da $-a$ a $a$ e non è ammesso. La soluzione entropica è $0$, per il @cor:pcs-unique.
:::

::: solution exr:pcs-energy
1. Sia $|u| \le B$. Fissato $u$ vale $\int_{-B}^B |u - k| \, dk = \frac12 (u + B)^2 + \frac12 (B - u)^2 = u^2 + B^2$ e
$$ \int_{-B}^B Q(u, k) \, dk = \int_{-B}^u \tfrac12 (u^2 - k^2) \, dk - \int_u^B \tfrac12 (u^2 - k^2) \, dk = \tfrac23 u^3 . $$
Integra l'@eq:pcs-entropy rispetto a $k$ da $-B$ a $B$ e scambia l'ordine degli integrali. Il risultato è $\iint \big( (u^2 + B^2)\psi_t + \frac23 u^3\psi_x \big) \ge 0$. La costante $B^2$ contribuisce con $0$. Dividendo per $2$ ottieni la tesi.
2. Sia $\eta = \frac12 u^2$ e $q = \frac13 u^3$. Come nell'@ex:pcs-entropy-loss, la perdita per unità di tempo è $q(u_-) - q(u_+) - s\big( \eta(u_-) - \eta(u_+) \big)$ con $s = \frac12 (u_- + u_+)$. Vale
$$ (u_- - u_+) \Big( \frac{u_-^2 + u_-u_+ + u_+^2}{3} - \frac{(u_- + u_+)^2}{4} \Big) = \frac{(u_- - u_+)^3}{12} . $$
Nell'@ex:pcs-box per $t > 2$ l'energia è $\int_0^{\sqrt{2t}} \frac{x^2}{2t^2} \, dx = \frac{(2t)^{3/2}}{6t^2} = \frac{\sqrt2}{3} t^{-1/2}$. Decresce con tasso $\frac{\sqrt2}{6} t^{-3/2}$. Il salto è $\sqrt{2/t}$ e $\frac{1}{12} (2/t)^{3/2} = \frac{\sqrt2}{6} t^{-3/2}$.
:::

::: solution exr:pcs-decay-proof
Sia $t > 0$, $x \notin N_t$ e $w = u(x, t)$. Sia $w > 0$. Per l'@eq:pcs-one-sided ogni $y < x$ esterno a $N_t$ soddisfa $u(y, t) \ge w - \frac{x - y}{\theta t}$. Il secondo membro è positivo per $x - \theta tw < y < x$ e il suo integrale su questo intervallo è $\frac12 \theta tw^2$. Quindi
$$ \tfrac12 \theta tw^2 \le \int_{-\infty}^\infty |u(y, t)| \, dy . $$
Se $w < 0$, usa $u(y, t) \le w + \frac{y - x}{\theta t}$ per $x < y < x + \theta t|w|$ e ottieni lo stesso risultato. Per quasi ogni $t$, l'@eq:pcs-l1 con $v = 0$ e $h = 0$ dice che l'integrale è al più $\int |g| \, dy$. Questo dimostra l'@eq:pcs-decay per quasi ogni $t$.

Per ogni altro $t$ scegli dei tempi $t_j \to t$. Sia $x \notin N_t$. Ci servono punti $x_j \to x$ con $x_j \notin N_{t_j}$ e $u(x_j, t_j) \to u(x, t)$. Qualunque $x_j \notin N_{t_j}$ con $x_j \to x$ va bene. I punti di minimo $y(x_j, t_j)$ sono limitati (@thm:phj-hopf-lax), e per la continuità di $A$ ogni loro limite è un punto di minimo per $(x, t)$. Ce n'è solo uno, quindi $y(x_j, t_j) \to y(x, t)$, e l'@eq:pcs-lax-oleinik dà la tesi.
:::

::: solution exr:pcs-cole-hopf-proof
Passo 1, l'equazione del calore. Sia $\phi_0 = e^{-G/(2\varepsilon)}$. Poiché $|G(x)| \le B|x|$, per ogni $a > 0$ esiste un numero $A_1$ tale che $|\phi_0(x)| \le e^{B|x|/(2\varepsilon)} \le A_1e^{ax^2}$. Allora il @thm:pht-cauchy dà una soluzione $v$ di $v_t = v_{xx}$ con dato iniziale $\phi_0$ per $0 < t < T_a$, con $T_a \to \infty$ per $a \to 0$. Sia $\phi(x, t) = v(x, \varepsilon t)$. Allora $\phi_t = \varepsilon\phi_{xx}$ e
$$ \phi(x, t) = \frac{1}{\sqrt{4\pi\varepsilon t}} \int_{-\infty}^\infty e^{-(x - y)^2/(4\varepsilon t)} e^{-G(y)/(2\varepsilon)} \, dy = \frac{1}{\sqrt{4\pi\varepsilon t}} \int_{-\infty}^\infty e^{-A(y; x, t)/(2\varepsilon)} \, dy . $$
Questa è positiva e ha derivate di ogni ordine. La derivata rispetto a $x$ si può portare sotto il segno di integrale. Produce il fattore $-\frac{x - y}{2\varepsilon t}$, quindi $-2\varepsilon \frac{\phi_x}{\phi}$ è l'@eq:pcs-cole-hopf-solution.

Passo 2, l'equazione. Sia $U = -2\varepsilon \log \phi$. Il calcolo precedente all'@eq:pcs-cole-hopf mostra che $U_t + \frac12 (U_x)^2 = \varepsilon U_{xx}$. Deriva rispetto a $x$. Per $u^\varepsilon = U_x$ ottieni l'@eq:pcs-viscous-burgers.

Passo 3, una media. La funzione $e^{-A(y; x, t)/(2\varepsilon)}$ è localmente lipschitziana in $y$ e tende a $0$ per $|y| \to \infty$. Per quasi ogni $y$ la sua derivata è $\frac{1}{2\varepsilon} \big( \frac{x - y}{t} - g(y) \big) e^{-A/(2\varepsilon)}$. L'integrale della derivata vale $0$. Quindi nell'@eq:pcs-cole-hopf-solution possiamo sostituire $\frac{x - y}{t}$ con $g(y)$. Quindi $u^\varepsilon(x, t)$ è una media di $g$ e $|u^\varepsilon| \le B$.

Passo 4, i dati. Sia $g$ continua in $x_0$. Poni $y = x + \sqrt t \, z$. Allora $A(y; x, t) = \frac{z^2}{2} + G(x + \sqrt t \, z)$ e dividi numeratore e denominatore per $e^{-G(x)/(2\varepsilon)}$. Per $t \le 1$ il peso di $z$ è compreso tra $e^{-(z^2/2 + B|z|)/(2\varepsilon)}$ ed $e^{-(z^2/2 - B|z|)/(2\varepsilon)}$. Quindi
$$ |u^\varepsilon(x, t) - g(x_0)| \le C \int_{-\infty}^\infty |g(x + \sqrt t \, z) - g(x_0)| \, e^{-(z^2/2 - B|z|)/(2\varepsilon)} \, dz , $$
dove $\frac1C$ è l'integrale della più piccola delle due funzioni. Per $(x, t) \to (x_0, 0)$, la funzione integranda tende a $0$ per ogni $z$. Ha una maggiorante integrabile, quindi l'integrale tende a $0$ per la convergenza dominata.
:::

::: solution exr:pcs-cubic
Un singolo urto da $1$ a $-1$ ha velocità $1$, e la corda è $y = k$. Per $-1 < k < 0$ vale $k^3 > k$, quindi l'@eq:pcs-chord non vale.

Per un urto da $1$ a $w$ la velocità è $1 + w + w^2$. È $f'(w) = 3w^2$ se $2w^2 - w - 1 = 0$, quindi $w = -\frac12$, e la velocità è $\frac34$. La condizione dell'@eq:pcs-chord è soddisfatta: $k^3 - \frac34 k - \frac14 = (k - 1)(k + \frac12)^2 \le 0$ per $k \le 1$. Da $-\frac12$ a $-1$ il flusso è concavo, quindi c'è un ventaglio con $3u^2 = \frac xt$ e $u < 0$. La soluzione è
$$ u = 1 \ \Big( \frac xt < \frac34 \Big) , \qquad u = -\sqrt{\frac{x}{3t}} \ \Big( \frac34 < \frac xt < 3 \Big) , \qquad u = -1 \ \Big( \frac xt > 3 \Big) . $$
Nel ventaglio $u$ è di classe $C^1$ e risolve $u_t + 3u^2u_x = 0$. In $x = 3t$ è continua, cioè ha un salto di altezza $0$. Quindi la @prop:pcs-entropy-jump si applica su entrambe le rette. I dati valgono, poiché $u = g$ per $x < 0$ e $x > 3t$. La soluzione è un urto e un ventaglio che si toccano.
:::

::: solution exr:pcs-l1-scheme
Basta trattare un passo. Sia $\mu = \frac\tau h$ e siano $U'$ e $V'$ i valori dopo un passo da $U$ e $V$. Sia $W_j = \max(U_j, V_j)$, con i valori $W'$ dopo un passo. Per la parte 1 della @prop:pcs-godunov, $W_j' \ge U_j'$ e $W_j' \ge V_j'$. Quindi $\max(U_j' - V_j', 0) \le W_j' - V_j'$. Somma su $|j| \le J$. I flussi interni si cancellano:
$$ \sum_{|j| \le J} (W_j' - V_j') = \sum_{|j| \le J} (W_j - V_j) - \mu \big( F(W_J, W_{J+1}) - F(V_J, V_{J+1}) \big) + \mu \big( F(W_{-J-1}, W_{-J}) - F(V_{-J-1}, V_{-J}) \big) . $$
Poiché $|W_j - V_j| \le |U_j - V_j| \to 0$ per $|j| \to \infty$ e $F$ è lipschitziana sugli insiemi limitati, gli ultimi due termini tendono a $0$ per $J \to \infty$. Poiché $W_j - V_j = \max(U_j - V_j, 0)$,
$$ \sum_j \max(U_j' - V_j', 0) \le \sum_j \max(U_j - V_j, 0) . $$
Scambia $U$ e $V$ e somma le due disuguaglianze.
:::

::: solution exr:pcs-lax1957
Usa la funzione $G(y) = \int_{-\infty}^y g \, dx$. Differisce da quella dell'@eq:pcs-action per una costante, quindi i punti di minimo sono gli stessi. Vale $0$ per $y \le -R$ e vale $m = \int g \, dx$ per $y \ge R$. Inoltre $\min G = -P$ e $Q = m + P$. I valori $y = \mp R$ mostrano che $P, Q \ge 0$.

1. Sia $U$ la soluzione di Hopf-Lax con dati $G$. Per $t$ fissato, $U(x, t) = 0$ molto a sinistra e $U(x, t) = m$ molto a destra, perché lì $u = 0$ e l'unico punto di minimo è $y = x$. Questo segue anche dal cono nell'@eq:pcs-contraction. Quindi $\int_{-\infty}^y u(x, t) \, dx = U(y, t)$. Vale $\min_y U(y, t) = \min_y \min_z \big( \frac{(y - z)^2}{2t} + G(z) \big) = \min G = -P$. L'integrale $m$ di $u(\cdot, t)$ non cambia, quindi nemmeno $Q$ cambia.

2. Sia $x > R$ e $x \notin N_t$. Per $y \ge R$ il valore minimo di $A$ è $m$, in $y = x$. Per $y < -R$ il valore è maggiore che in $y = -R$. Per $|y| \le R$ il valore minimo è compreso tra $\frac{(x - R)^2}{2t} - P$ e $\frac{(x + R)^2}{2t} - P$. Confrontiamo con $m = Q - P$. Se $x > \sqrt{2Qt} + R$, allora $y(x, t) = x$ e $u = 0 = N$. Se $x < \sqrt{2Qt} - R$, allora $|y(x, t)| \le R$ e $|u - N| = \frac{|y|}{t} \le \frac Rt$. Nell'intervallo di lunghezza al più $2R$ che resta, $u$ vale $0$ oppure $\frac{x - y}{t}$ con $|y| \le R$, quindi $|u|$ e $|N|$ sono al più $\sqrt{2Q/t} + \frac{2R}{t}$. Per $x < -R$ vale lo stesso con $P$. Per $|x| \le R$ vale $|y(x, t)| \le R$, poiché ogni $y$ esterno è peggiore dell'estremo più vicino di $[-R, R]$. Quindi $|u| \le \frac{2R}{t}$ e $|N| \le \frac Rt$. Somma le parti:
$$ \int |u - N| \, dx \le \frac Rt \big( \sqrt{2Qt} + \sqrt{2Pt} \big) + 2 \cdot 2R \cdot 2\Big( \sqrt{\frac{2\max(P, Q)}{t}} + \frac{2R}{t} \Big) + 2R \cdot \frac{3R}{t} \le \frac{C}{\sqrt t} . $$
Le aree dei due triangoli di $N$ sono $P$ e $Q$. Quindi per $t$ grande solo questi due numeri si possono osservare, a meno di un errore che tende a $0$.

3. Sia $f$ uniformemente convessa e supponi $f(0) = f'(0) = 0$ dopo un cambio di variabili come nella parte 3 del @chk:pcs-opening. Per $t$ grande i valori $u$ sono piccoli per la @prop:pcs-decay, e $f(u)$ è quasi $\frac12 f''(0)u^2$. Quindi ci si aspetta $N = \frac{x}{f''(0)t}$ per $x$ compreso tra $-\sqrt{2Pf''(0)t}$ e $\sqrt{2Qf''(0)t}$. Confronta questo con il testo dell'articolo.
:::

::: solution exr:pcs-oleinik1957
1. Nel Passo 5 della dimostrazione del @thm:pcs-lax-oleinik sono stati usati solo tre fatti su $u$. È limitata, soddisfa l'equazione integrale per funzioni test con supporto in $t > 0$ e per lei vale la maggiorazione dell'@eq:pcs-one-sided per quasi tutti i punti. Con $E$ al posto di $\frac1\theta$ i valori medi soddisfano $(u_\varepsilon)_x \le \frac{E}{t_0}$ sul supporto di $\psi$, e il resto non cambia. Quindi $u$ soddisfa l'@eq:pcs-entropy. I dati valgono per ipotesi, quindi è una soluzione entropica. Per il @cor:pcs-unique è l'unica, ed è data dall'@eq:pcs-lax-oleinik.
2. L'idea da seguire è una dimostrazione per dualità. Per due soluzioni $u$ e $v$ scrivi $f(u) - f(v) = b(x, t)(u - v)$ con $b = \int_0^1 f'(v + s(u - v)) \, ds$. Le equazioni integrali danno $\iint (u - v)(\psi_t + b\psi_x) = 0$ se i dati sono uguali. Se riesci a risolvere l'equazione di trasporto lineare $\psi_t + b\psi_x = \chi$ per ogni funzione test $\chi$, allora $u = v$. La funzione $b$ non è continua, quindi prima va regolarizzata. La maggiorazione da un solo lato dice che $b_x$ è limitata dall'alto. Quindi le caratteristiche di $b$ non si allontanano troppo rapidamente al crescere di $t$, e questo dà una maggiorazione di $\psi_x$.
:::

::: solution exr:pcs-order
Il programma `examples/N9/conservation/conservation.go` contiene lo schema e le medie esatte. Gli errori sono

| $h$ | errore per $t = 1$ | ordine | errore per $t = 4$ | ordine |
| --- | --- | --- | --- | --- |
| $1/20$ | $0.06024$ | | $0.06240$ | |
| $1/40$ | $0.03494$ | $0.79$ | $0.03638$ | $0.78$ |
| $1/80$ | $0.02000$ | $0.80$ | $0.02083$ | $0.80$ |
| $1/160$ | $0.01130$ | $0.82$ | $0.01175$ | $0.83$ |
| $1/320$ | $0.00631$ | $0.84$ | $0.00655$ | $0.84$ |

L'ordine è il logaritmo in base $2$ del quoziente di due errori. È minore di $1$ e cresce lentamente. Per $t = 1$ il quoziente tra l'errore e $h\log\frac1h$ scende da $0.40$ a $0.35$. Quindi l'errore si comporta quasi come $h\log\frac1h$. Una soluzione con un urto e senza ventaglio darebbe un errore proporzionale a $h$, poiché lo schema tiene l'urto in poche celle. Il logaritmo nasce all'inizio del ventaglio, nel salto dei dati, dove la sua pendenza $\frac1t$ è grande. Dati continui che passano da $0$ a $1$ su un intervallo danno un errore proporzionale a $h$, anche se la soluzione ha gli stessi due punti angolosi.
:::

::: solution exr:pcs-lean
Il numeratore è $\frac12 (b - a)(b + a)$ e si semplifica $b - a \ne 0$.

```lean
import Mathlib.Basic.Real.Basic
import Mathlib.Tactic.FieldSimp
import Mathlib.Tactic.Ring

theorem shock_speed (a b : ℝ) (h : a ≠ b) :
    (b ^ 2 / 2 - a ^ 2 / 2) / (b - a) = (a + b) / 2 := by
  have h' : b - a ≠ 0 := sub_ne_zero.mpr h.symm
  field_simp
  ring
```
:::
