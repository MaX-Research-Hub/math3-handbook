---
title: Soluzioni
source: content/N4-ordinary-differential-equations/01-first-order/solutions.md
source_hash: "04964b57"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:foe-models
1. I modelli di raffreddamento e di miscelazione sono lineari. Tutti e quattro sono a variabili separabili, poiché in ciascuno di essi $f$ dipende solo dallo stato. I modelli del corpo che cade e della popolazione non sono lineari.
2. Per $v > v_T$ l'integrale è $\frac{v_T}{2} \ln \frac{v + v_T}{v - v_T}$, e la soluzione è $v(t) = v_T \coth\big( gt/v_T + c \big)$, con $\coth c = 2$, cioè $c = \frac12 \ln 3$. La velocità decresce verso $v_T$ senza raggiungerla, poiché $\coth > 1$ su $(0, \infty)$.
3. Qui $T - 200 = -190 e^{-kt}$, e $T(4) = 50$ dà $e^{-4k} = 150/190 = 15/19$. Quindi $T(8) = 200 - 190 (15/19)^2 = 200 - 118.4 = 81.6^\circ$.
:::

::: answer chk:foe-isoclines
1. L'isoclina di pendenza $c$ è la retta $y = t + c$, di pendenza $1$. L'isoclina di pendenza $1$ è $y = t + 1$, e lungo di essa il campo ha la pendenza della retta stessa. Quindi $y = t + 1$ è la soluzione che è una retta.
2. Per $\beta(t) = t^2$ si ha $\beta' = 2t$ e $f(t, \beta) = t^2 - t^2 = 0$. Quindi $\beta' > f(t, \beta)$ per $t > 0$, e $\beta$ è una barriera superiore. Una soluzione $y = at^2 + bt + c$ richiede $2at + b = (a - 1)t^2 + bt + c$ per ogni $t$, quindi $a = 1$, $b = 2a = 2$ e $c = b = 2$. La soluzione è $t^2 + 2t + 2$.
3. La pendenza $y^2 - t$ è negativa dove $y^2 < t$, cioè a destra della parabola $t = y^2$, tra le sue due metà $y = \pm\sqrt{t}$. Lì le soluzioni decrescono.
:::

::: answer chk:foe-exact
1. Qui $M = y \cos t + 2t$ e $N = \sin t - 1$, quindi $M_y = \cos t = N_t$, e l'equazione è esatta sul piano. Un potenziale è $F = y \sin t + t^2 - y$.
2. Qui $M_y = 1$ e $N_t = 2$, quindi $(N_t - M_y)/M = 1/y$ dipende solo da $y$, e il caso 2 della @prop:foe-integrating-factor dà $\mu = y$ per $y > 0$. L'equazione $y^2 + (2ty - y^2 e^y) y' = 0$ è esatta, con potenziale $F = t y^2 - (y^2 - 2y + 2) e^y$.
3. Il livello $F = 1$ è il grafico di una funzione di $t$ su tutta la retta, poiché $y \mapsto F(t, y)$ è crescente da $-\infty$ a $\infty$. Esso evita l'origine, dove $F = 0$. Lontano dall'origine $N = t^2 + 3y^2 > 0$, quindi per il teorema delle funzioni implicite questa funzione è derivabile e risolve l'equazione per ogni $t$.
:::

::: answer chk:foe-substitutions
1. Con $v = y/t$, l'@eq:foe-homogeneous-v diventa $t v' = 1$, quindi $v = \ln|t| + C$ e $y = t \ln|t| + Ct$. Come equazione lineare, $y' - y/t = 1$ ha fattore integrante $1/t$, e $(y/t)' = 1/t$ dà la stessa risposta.
2. È un'equazione di Bernoulli con $n = 3$, quindi $w = y^{-2}$ soddisfa $w' - 2w = -2t$.
3. Entrambi i membri si annullano per $y = 1$. Qui $q_1 + 2 q_2 y_1 = -2 + 2 = 0$ e $q_2 = 1$, quindi l'@eq:foe-riccati-known è $v' = -1$, $v = C - t$, e $y = 1 + 1/(C - t)$. L'equazione è $y' = (y - 1)^2$, e sono le stesse soluzioni che si trovano separando le variabili.
:::

::: answer chk:foe-phase-line
1. Gli equilibri sono $k\pi$ con $k$ intero, e $f'(k\pi) = \cos k\pi = (-1)^k$. Quindi i multipli pari di $\pi$ sono sorgenti e quelli dispari sono pozzi. Le frecce puntano verso l'alto su $(0, \pi)$ e verso il basso su $(\pi, 2\pi)$, e lo schema si ripete con periodo $2\pi$.
2. Gli equilibri sono $0$ e $1$. In $1$, $f'(1) = -1$, un pozzo. In $0$, $f'(0) = 0$ e il criterio non dice nulla. Poiché $f = y^2(1 - y) > 0$ da entrambe le parti di $0$, vicino a $0$, le soluzioni sotto $0$ salgono verso $0$ e quelle sopra $0$ salgono e si allontanano: $0$ è semistabile.
3. No. Il valore $0.1$ è sotto la sorgente $0.2$, quindi la popolazione decresce e raggiunge $0$ in tempo finito.
:::

::: answer chk:foe-bifurcations
1. Gli equilibri risolvono $y^2 - 2y + r = 0$, quindi $y = 1 \pm \sqrt{1 - r}$. Per $r < 1$ ce ne sono due, un pozzo $1 - \sqrt{1 - r}$ e una sorgente $1 + \sqrt{1 - r}$, e per $r > 1$ non ce ne sono, con tutte le frecce verso l'alto. L'unico valore di biforcazione è $r = 1$, una biforcazione sella-nodo.
2. Gli equilibri sono $y = \ln r$ per $r > 0$, e non ce ne sono per $r \le 0$. Quindi $r = 0$ è un valore di biforcazione. Ma non è una biforcazione sella-nodo in un punto del piano: $f_y = -e^y$ non si annulla mai, e al diminuire di $r$ verso $0$ l'unico pozzo $\ln r$ va verso $-\infty$ invece di incontrare una sorgente.
3. Per $r = 1$ gli equilibri sono $-1$, $0$ e $1$, e $0$ è una sorgente. Il valore $-0.1$ appartiene a $(-1, 0)$, dove $f < 0$, quindi $y(t) \to -1$.
:::

::: answer chk:foe-numerics
1. Qui $s_1 = 0$, $s_2 = s_3 = 1$ e $s_4 = 2$, quindi $y_1 = \tfrac16 (0 + 2 + 2 + 2) = 1 = 1^2$. Il secondo membro dipende solo da $t$, quindi il passo è la regola di Simpson, che è esatta per i polinomi di grado al massimo $3$.
2. Il fattore è $1 - h + h^2/2 - h^3/6 + h^4/24$, il polinomio di Taylor di $e^{-h}$ di grado $4$. È positivo per ogni $h$, ed è minore di $1$ esattamente per $0 < h < 2.785$. Per $h$ più grande i valori calcolati crescono, benché la soluzione decada.
3. Per un metodo d'ordine $4$ l'errore del secondo valore è circa $1/16$ dell'errore del primo, quindi la differenza $0.0001$ è circa $15$ volte l'errore del secondo. L'errore di $2.4513$ è circa $0.0001/15 \approx 7 \cdot 10^{-6}$.
:::

## Esercizi

::: solution exr:foe-classify
1. Riccati, con $q_0 = t^2$, $q_1 = 0$ e $q_2 = 1$.
2. Lineare.
3. A variabili separabili, poiché $y' = t(y + y^3)$, e di Bernoulli con $n = 3$.
4. Esatta, poiché $M_y = 1 = N_t$, e lineare, poiché $y' = -(y + 2t)/(t + 1)$. Un potenziale è $F = ty + t^2 + y$.
5. Omogenea, poiché il secondo membro è $(1 + v)/(1 - v)$ con $v = y/t$.

Per l'equazione 2, il fattore integrante è $(100 + t)^4$, e $\big( (100 + t)^4 x \big)' = (100 + t)^4$. Quindi $(100 + t)^4 x = (100 + t)^5/5 + C$, e $x(0) = 0$ dà $C = -100^5/5$:
$$ x(t) = \frac{100 + t}{5} - \frac{100^5}{5 (100 + t)^4} . $$
La concentrazione $x/(100 + t)$ tende a $\tfrac15$, la concentrazione in ingresso.
:::

::: solution exr:foe-isoclines-linear
L'isoclina di pendenza $c$ è la retta $y = t - c$. L'isoclina di pendenza $1$ è $y = t - 1$, una retta di pendenza $1$, quindi è una soluzione. Al di sopra di essa la pendenza è minore di $1$, e al di sotto la pendenza è maggiore di $1$, quindi le soluzioni le si avvicinano da entrambe le parti. La formula dà $y = t - 1 + Ce^{-t}$, e la differenza $Ce^{-t}$ dalla retta tende a $0$.
:::

::: solution exr:foe-sine
Gli equilibri in $[-2\pi, 2\pi]$ sono $-2\pi, -\pi, 0, \pi, 2\pi$. Poiché $f'(k\pi) = (-1)^k$, i punti $\pm\pi$ sono pozzi e $0, \pm 2\pi$ sono sorgenti. La soluzione con $y(0) = 1$ cresce verso $\pi$. Quella con $y(0) = 3$ cresce anch'essa verso $\pi$, poiché $3 < \pi$. Per $y(0) = -4$ si ha $-2\pi < -4 < -\pi$ e $\sin(-4) > 0$, quindi la soluzione cresce verso $-\pi$.
:::

::: solution exr:foe-cooling
Sia $t$ misurato in ore dalla mezzanotte. Allora $T - 20 = 10 e^{-kt}$, e $T(1) = 28$ dà $e^{-k} = 0.8$, quindi $k = \ln 1.25 = 0.2231$. La temperatura $37^\circ$ significa $10 e^{-kt} = 17$, quindi $t = -\ln 1.7/k = -2.38$. La morte è avvenuta circa $2$ ore e $23$ minuti prima della mezzanotte, verso le $21{:}37$.
:::

::: solution exr:foe-solve-exact
Qui $M_y = e^{ty} + ty e^{ty} = N_t$, quindi l'equazione è esatta sul piano. Con $(t_0, y_0) = (0, 0)$, l'@eq:foe-rectangle-potential dà
$$ F(t, y) = \int_0^t 2s \, ds + \int_0^y \big( t e^{ts} + 2s \big) ds = t^2 + e^{ty} - 1 + y^2 . $$
La soluzione con $y(0) = 1$ soddisfa $e^{ty} + t^2 + y^2 = 2$. È una funzione di $t$ finché $N = t e^{ty} + 2y \ne 0$. Lungo la curva di livello, $N = 0$ nei due punti $(\pm 1.0936, \mp 0.3663)$, trovati con il metodo di Newton sulle due equazioni $F = 2$ e $N = 0$. Quindi la soluzione esiste su $(-1.0936, 1.0936)$, dove la sua tangente diventa verticale a entrambi gli estremi. L'insieme di livello è una curva chiusa, poiché $t^2 + y^2 \le 2$ su di esso.
:::

::: solution exr:foe-mu-t
Qui $M_y - N_t = 2y - y = y$, e $(M_y - N_t)/N = 1/t$ dipende solo da $t$. Quindi $\mu'/\mu = 1/t$ e $\mu = t$. L'equazione $(t^3 + t y^2 + t^2) + t^2 y \, y' = 0$ è esatta, con potenziale
$$ F = \frac{t^4}{4} + \frac{t^2 y^2}{2} + \frac{t^3}{3} . $$
Il valore in $(1, 1)$ è $\frac14 + \frac12 + \frac13 = \frac{13}{12}$. Quindi
$$ y = \frac{1}{t} \sqrt{\frac{13}{6} - \frac{t^4}{2} - \frac{2t^3}{3}} , $$
sull'intervallo intorno a $t = 1$ dove la radice è positiva.
:::

::: solution exr:foe-bernoulli-solve
Qui $n = 2$, e $w = 1/y$ risolve $w' - w/t = -t$. Il fattore $1/t$ dà $(w/t)' = -1$, quindi $w = t(C - t)$ e
$$ y = \frac{1}{t (C - t)} . $$
La condizione $y(1) = y_0$ dà $C = 1 + 1/y_0 > 1$. La soluzione tende all'infinito quando $t \to C$, quindi per nessun $y_0 > 0$ essa esiste su tutto $[1, \infty)$. Esiste su $[1, 1 + 1/y_0)$. La soluzione nulla, che la sostituzione non coglie, esiste per ogni $t$.
:::

::: solution exr:foe-homogeneous
Qui $F(v) = v^2 + 2v$, e l'@eq:foe-homogeneous-v è $t v' = v^2 + v$. Le radici di $v^2 + v = 0$ danno le semirette $y = 0$ e $y = -t$. Per le altre soluzioni, la scomposizione in fratti semplici dà
$$ \ln \Big| \frac{v}{v + 1} \Big| = \ln t + c , \qquad \frac{v}{v + 1} = Ct , \qquad v = \frac{Ct}{1 - Ct} , $$
quindi $y = Ct^2/(1 - Ct)$. Il valore $y(1) = 1$ dà $C = \frac12$, e $y = t^2/(2 - t)$ tende all'infinito quando $t \to 2$.
:::

::: solution exr:foe-riccati-t
Per $y = t$ entrambi i membri valgono $1$. Qui $q_0 = 1 - t^2$, $q_1 = 0$ e $q_2 = 1$, quindi l'@eq:foe-riccati-known è $v' = -2tv - 1$. Il fattore $e^{t^2}$ dà $(e^{t^2} v)' = -e^{t^2}$, quindi
$$ v(t) = e^{-t^2} \Big( C - \int_0^t e^{s^2} ds \Big) , \qquad y = t + \frac{e^{t^2}}{C - \int_0^t e^{s^2} ds} . $$
La soluzione con $y(0) = 0$ è $y = t$ stessa, che la formula dà solo nel limite $C \to \infty$. La soluzione con $y(0) = 1$ ha $C = 1$. Essa tende all'infinito nel punto $t^*$ dove $\int_0^{t^*} e^{s^2} ds = 1$. Poiché $t \le \int_0^t e^{s^2} ds \le t e^{t^2}$, si ottiene $t^* \le 1$, e $t^* e^{t^{*2}} \ge 1$, che dà $t^* \ge 0.652$. La regola di Simpson dà $t^* = 0.795$.
:::

::: solution exr:foe-transcritical
Gli equilibri sono $0$ e $r$, e $f_y = r - 2y$ vale $r$ in $0$ e $-r$ in $r$. Per $r < 0$, $0$ è un pozzo e $r$ è una sorgente. Per $r > 0$, $0$ è una sorgente e $r$ è un pozzo. Per $r = 0$ l'equazione è $y' = -y^2$, e $0$ è semistabile. Il diagramma è dato dalle due rette $y = 0$ e $y = r$, che si intersecano nell'origine, ciascuna continua da una parte e tratteggiata dall'altra. Quindi $r = 0$ è un valore di biforcazione. La @prop:foe-saddle-node non si applica, poiché $f_r = y = 0$ in $(0, 0)$.

Con $\varepsilon$, gli equilibri risolvono $y^2 - ry - \varepsilon = 0$, con discriminante $r^2 + 4\varepsilon$. Per $\varepsilon > 0$ esso è positivo per ogni $r$, ci sono sempre due equilibri semplici, e il @lem:foe-no-bifurcation mostra che non c'è biforcazione. Per $\varepsilon < 0$ il discriminante si annulla in $r = \pm 2\sqrt{-\varepsilon}$, dove $y = r/2$, $f_{yy} = -2$ e $f_r = y \ne 0$. Quindi si tratta di due biforcazioni sella-nodo, e non ci sono equilibri per $|r| < 2\sqrt{-\varepsilon}$.
:::

::: solution exr:foe-exact-test-proof
Il secondo integrale è $\int_{y_0}^y N(t, s) \, ds$, mentre il primo non dipende da $y$. Quindi $F_y = N(t, y)$ per il teorema fondamentale del calcolo. Per $F_t$, il primo integrale dà $M(t, y_0)$. Nel secondo, $N_t$ è continua sul rettangolo, quindi possiamo derivare sotto il segno di integrale:
$$ F_t(t, y) = M(t, y_0) + \int_{y_0}^y N_t(t, s) \, ds = M(t, y_0) + \int_{y_0}^y M_y(t, s) \, ds = M(t, y_0) + M(t, y) - M(t, y_0) = M(t, y) . $$
I segmenti del cammino restano in $R$, poiché $R$ è un rettangolo. Su un insieme di forma diversa potrebbero uscirne, e in tal caso serve il lemma di Poincaré.
:::

::: solution exr:foe-continuous-f
1. Per $0 \le t \le 1$, $y' = -2(1 - t) = -2\sqrt{(1 - t)^2}$, poiché $1 - t \ge 0$. Per $t > 1$ entrambi i membri sono $0$. In $t = 1$ entrambe le derivate laterali sono $0$.
2. La funzione $f(y) = -2\sqrt{|y|}$ non è lipschitziana vicino a $0$, poiché $f(y)/y \to -\infty$ per $y \to 0^+$. La dimostrazione usa la condizione di Lipschitz due volte: nella parte 1, dove l'unicità delle soluzioni rende costante una soluzione che passa per un equilibrio, e nella parte 3, dove fa tendere $G$ all'infinito. Qui $G(z) = \int_1^z ds/(-2\sqrt{s}) = 1 - \sqrt{z}$ tende al valore finito $1$ per $z \to 0$, che è il tempo in cui la soluzione arriva.
3. La funzione $0$ e la funzione della parte 1 soddisfano entrambe l'equazione e si annullano entrambe in $t = 1$.
:::

::: solution exr:foe-monotone
Sia dapprima $a < b$ in $J$ con $y(a) = y(b)$. Mostriamo che $y$ è costante su $[a, b]$. Se non fosse così, $y$ assumerebbe su $[a, b]$ un valore maggiore di $y(a)$ o minore; prendiamo il primo caso, e sia $y$ massimo su $[a, b]$ in $m$, con $Y = y(m) > y(a)$. Per $c$ con $y(a) < c < Y$, sia $p$ l'ultimo istante in $[a, m]$ tale che $y(p) = c$. Allora $y > c$ su $(p, m]$, quindi $f(c) = y'(p) \ge 0$. Sia $q$ il primo istante in $[m, b]$ tale che $y(q) = c$. Allora $y > c$ su $[m, q)$, quindi $f(c) = y'(q) \le 0$. Quindi $f = 0$ su $(y(a), Y)$, e su $(y(a), Y]$ per continuità. Fissato un tale $c$ e il suo istante $p$, su $(p, m)$ i valori di $y$ appartengono a $(c, Y]$, quindi lì $y' = f(y) = 0$, e $y(p) = y(m)$, cioè $c = Y$, il che è falso.

Ora supponiamo che $y$ non sia monotona. Allora esistono $t_1 < t_2 < t_3$ con $y(t_2)$ maggiore sia di $y(t_1)$ sia di $y(t_3)$, oppure minore di entrambi. Nel primo caso, un valore $c$ strettamente compreso tra $\max(y(t_1), y(t_3))$ e $y(t_2)$ è assunto in un istante $a \in (t_1, t_2)$ e in un istante $b \in (t_2, t_3)$, per il teorema dei valori intermedi. Per la prima parte $y$ è costante su $[a, b]$, che contiene $t_2$, ma $y(t_2) \ne c$. Il secondo caso è analogo.
:::

::: solution exr:foe-normal-form
1. In $(1, 0)$: $f = 1 - 0 - 1 = 0$, $f_y = -1 + e^{-y} = 0$, $f_{yy} = -e^{-y} = -1$ e $f_r = 1$. Per la @prop:foe-saddle-node, $\rho''(0) = 1 > 0$, quindi $\rho$ ha un minimo, e ci sono due equilibri per $r > 1$ e nessuno per $r < 1$.
2. Con $e^{-y} = 1 - y + y^2/2 - \dots$, l'equazione è $f = (r - 1) - y^2/2 + O(y^3)$. Quindi $f = 0$ dà $y \approx \pm\sqrt{2(r - 1)}$.
3. Per $r = 1.02$ la parte 2 dà $\pm 0.2$. Il metodo di Newton per $y + e^{-y} = 1.02$ partendo da $\pm 0.3$ dà $0.2069$ e $-0.1935$. La differenza rispetto a $\pm 0.2$ deriva dal termine $y^3/6$, che trasla entrambe le radici verso l'alto di circa $y^2/6 \approx 0.007$.
:::

::: solution exr:foe-bernoulli-history
Dividi per $y^n$: $a y^{-n} \, dy = y^{1 - n} p \, dx + b q \, dx$. Con $v = y^{1 - n}$ si ha $dv = (1 - n) y^{-n} \, dy$, quindi
$$ \frac{a \, dv}{1 - n} = v p \, dx + b q \, dx , $$
un'equazione lineare in $v$. Con $P = \int p \, dx$, il fattore integrante $e^{-(1 - n)P/a}$ dà
$$ v = e^{(1 - n)P/a} \Big( C + \frac{(1 - n) b}{a} \int e^{-(1 - n)P/a} q \, dx \Big) . $$
Per il secondo metodo, poni $y = uv$ nell'equazione: $a (u \, dv + v \, du) = uv p \, dx + b u^n v^n q \, dx$. Scegli $v$ tale che $a \, dv = v p \, dx$, cioè $v = e^{P/a}$. Allora $a v \, du = b u^n v^n q \, dx$, che è l'equazione a variabili separabili $a u^{-n} du = b v^{n - 1} q \, dx$. Entrambi i metodi danno le stesse soluzioni.
:::

::: solution exr:foe-riccati-history
1. Con $y = v/t$, $y' = v'/t - v/t^2$, e l'equazione $y' = y^2 - 2/t^2$ diventa $t v' = v^2 + v - 2 = (v + 2)(v - 1)$. Nella variabile $s = \ln t$ questa è $dv/ds = (v + 2)(v - 1)$, a variabili separabili. Le soluzioni costanti $v = 1$ e $v = -2$ danno $y = 1/t$ e $y = -2/t$. Per le altre, $\frac13 \ln |(v - 1)/(v + 2)| = s + c$, quindi
$$ \frac{v - 1}{v + 2} = C t^3 , \qquad y = \frac{1 + 2Ct^3}{t (1 - Ct^3)} . $$
2. Per $m = 0$ l'equazione $y' = a y^2 + b$ è a variabili separabili. Se $ab > 0$, allora $y = \sqrt{b/a} \, \tan\big( a \sqrt{b/a} \, (t - t_0) \big)$. Se $ab < 0$, allora $y = -\sqrt{-b/a} \, \tanh\big( a \sqrt{-b/a} \, (t - t_0) \big)$, e ci sono le soluzioni costanti $\pm\sqrt{-b/a}$ e le soluzioni con $\coth$ al posto di $\tanh$.
3. Qui $q_0 = b t^m$, $q_1 = 0$ e $q_2 = a$, quindi l'@eq:foe-riccati-second è $u'' + ab \, t^m u = 0$. Per $m = 1$, $a = 1$ e $b = -1$ essa è l'equazione di Airy $u'' = tu$ dell'@ex:foe-airy, che appartiene al nostro esempio $y' = y^2 - t$.
:::

::: solution exr:foe-pitchfork-compute
Per la parte 1, un cambio di segno di $f(r, \cdot)$ tra due punti della griglia individua uno zero, e il metodo di bisezione lo trova. Lo zero $0$ dà un cambio di segno per ogni $r$, anche per $r = 0$, dove $f = -y^3$. Una griglia di $y$ che non contenga $0$ tra i suoi punti evita uno zero sulla griglia. Il metodo trova $0$ per ogni $r$ e $\pm\sqrt{r}$ per $r > 0$, e il segno di $f_y$ contrassegna $0$ come tratteggiato per $r > 0$.

Per la parte 2, ogni soluzione tende a un pozzo, quindi i valori finali si trovano solo nei pozzi. Una sorgente è raggiunta solo da un valore iniziale esattamente su di essa. Vicino a $r = 0$ l'avvicinamento è lento: per $r = 0$ le soluzioni decrescono come $t^{-1/2}$, e per $r \ne 0$ piccolo il tasso è $|r|$ in $0$ e $2r$ in $\pm\sqrt{r}$. Quindi a $t = 50$ vicino all'origine i valori finali sono ancora sparsi in una striscia.

Per $y' = ry + y^3 - y^5$, gli equilibri non nulli risolvono $y^4 - y^2 - r = 0$, quindi $y^2 = \big( 1 \pm \sqrt{1 + 4r} \big)/2$. Per $-\frac14 < r < 0$ entrambi i valori sono positivi, e ci sono quattro equilibri non nulli: la coppia esterna è formata da pozzi e la coppia interna da sorgenti, e $0$ è un pozzo. Quindi due pozzi coesistono con il pozzo $0$ esattamente per $-\frac14 < r < 0$. Per $r = -\frac14$ le coppie esterna e interna si incontrano in due biforcazioni sella-nodo, e per $r = 0$ la coppia interna incontra $0$ in un forcone subcritico. Se $r$ cresce lentamente da $-1$, lo stato resta in $0$ fino a $r = 0$ e poi salta a un ramo esterno. Se poi $r$ decresce, lo stato resta sul ramo esterno fino a $r = -\frac14$ e poi salta a $0$. Questa è l'isteresi della @sec:foe-bifurcations.
:::

::: solution exr:foe-lean
Il lemma `hasDerivAt_id'` dà la derivata $1$ di $s \mapsto s$, e `HasDerivAt.const_mul`, `HasDerivAt.exp` e `HasDerivAt.mul` sono le regole per un fattore costante, per l'$\exp$ di una funzione e per un prodotto. La tattica `convert h using 1` riduce ogni enunciato a un'equazione tra le due derivate, e `ring` la dimostra.

```lean
open Real

example (t : ℝ) :
    HasDerivAt (fun s : ℝ => Real.exp (2 * s)) (2 * Real.exp (2 * t)) t := by
  have h := ((hasDerivAt_id' t).const_mul 2).exp
  convert h using 1
  ring

example : (fun s : ℝ => Real.exp (2 * s)) 0 = 1 := by simp

example (c t : ℝ) :
    HasDerivAt (fun s : ℝ => c * Real.exp (2 * s)) (2 * (c * Real.exp (2 * t))) t := by
  have h := (((hasDerivAt_id' t).const_mul 2).exp).const_mul c
  convert h using 1
  ring

example (t : ℝ) :
    HasDerivAt (fun s : ℝ => Real.exp (-s) * Real.exp s) 0 t := by
  have h := ((hasDerivAt_neg t).exp).mul (Real.hasDerivAt_exp t)
  convert h using 1
  ring
```

L'ultimo esempio segue anche da $e^{-t} e^t = 1$, una costante. Il punto dell'esercizio è la regola del prodotto, che nella dimostrazione della @prop:foe-integrating-factor viene usata nella forma $(\mu y)' = \mu' y + \mu y'$.
:::
