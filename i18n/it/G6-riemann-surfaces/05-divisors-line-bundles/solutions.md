---
title: Soluzioni
source: content/G6-riemann-surfaces/05-divisors-line-bundles/solutions.md
source_hash: "abb28910"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:divl-examples
1. $2 [0] - [1] - \infty$, per l'@eq:divl-rational-divisor. La funzione $(z - i)^2/z$ ha divisore $2 [i] - [0] - \infty$.
2. $\operatorname{div}(1/x) = 2 \infty - P_+ - P_-$, e $\operatorname{div}(x^2/y) = 2 P_+ + 2 P_- - Q_0 - \dots - Q_4 + \infty$, poiché $x^2/y$ ha ordine $-4 + 5 = 1$ in $\infty$.
3. $\operatorname{div} x + \operatorname{div}(dx/y) = P_+ + P_- - 2 \infty + 2 \infty = P_+ + P_-$.
:::

::: answer chk:divl-divisors
1. $\deg D = 2 - 3 + 1 = 0$, e $f = (z - 1)^2/z^3$ ha ordine $3 - 2 = 1$ in $\infty$.
2. Per la @prop:divl-torus-classes questo vale esattamente quando $4a = 0$ in $\mathbb{C}/\Lambda$. Le soluzioni sono $a = \frac{1}{4} (m \omega_1 + n \omega_2)$ con $0 \leq m, n \leq 3$, quindi ce ne sono $16$.
3. $\operatorname{div}(x - 1) = 2 Q_0 - 2 \infty$, poiché $x - 1$ ha uno zero doppio in $Q_0$ e il polo di $x$ in $\infty$. Se $Q_0 \sim \infty$, allora $X$ sarebbe biolomorfa a $\mathbb{P}^1$, ma il suo genere è $2$.
:::

::: answer chk:divl-spaces
1. $1, 1/z, 1/z^2$ per $L(2 [0])$. Una funzione in $L(\infty - [1])$ è un polinomio di grado al più $1$ con uno zero in $1$, quindi $z - 1$ è una base.
2. $1/(\wp - \wp(a))$. Per l'@eq:divl-wp il suo divisore è $2 [0] - [a] - [-a]$, quindi appartiene allo spazio. Il divisore $[a] + [-a] - 2 [0]$ è principale, quindi la dimensione è $1$.
3. Le funzioni in $L(2 \infty)$ sono $\alpha + \beta x$. Il valore in $P_+$ è $\alpha$, quindi $L(2 \infty - P_+)$ ha base $x$. Poiché $x$ si annulla anche in $P_-$, $L(2 \infty - P_+ - P_-)$ è lo stesso spazio. Tutte e due le dimensioni sono $1$.
:::

::: answer chk:divl-bundles
1. $f_0 = z - 1$ su $U_0$ e $f_1 = 1$ su $U_1$, quindi $g_{10} = 1/(z - 1)$. La funzione $f = 1/(z - 1)$ ha $\operatorname{div} f + [1] = \infty$.
2. Le carte $z$ di $\mathbb{C}/\Lambda$ differiscono per costanti, quindi tutti i $dz_j/dz_i$ valgono $1$. Inoltre $dz$ è una sezione senza zeri né poli, quindi $K = 0$.
3. $t = f s$ con $f$ funzione meromorfa, rapporto tra le coordinate. Quindi $\operatorname{div} t - \operatorname{div} s = \operatorname{div} f$.
:::

::: answer chk:divl-degree
1. La costante $\lambda_1 = 1/5$ nell'@eq:divl-isomorphic la trasforma in $z^3$, che è l'@eq:divl-on con $n = -3$. Il grado è $-3$.
2. Il divisore di $s$ è effettivo di grado $0$, quindi è $0$. Per la parte 2 del @thm:divl-bundle-divisor, $L \cong O(0)$, il fibrato banale.
3. Le carte $z$ hanno funzioni di transizione $1$, quindi $h = 1$ in tutte le carte soddisfa l'@eq:divl-metric, e $|dz|^2 = 1$. La curvatura è $\bar{\partial} \partial \log 1 = 0$, in accordo con il grado $0$.
:::

::: answer chk:divl-linear-systems
1. $L(2 \infty)$ è formato dalle funzioni $a + b z + c z^2$, quindi $|2 \infty|$ è un piano proiettivo con coordinate $(a : b : c)$. I suoi elementi sono le coppie di punti di $\mathbb{P}^1$. Il polinomio $z$ dà $\operatorname{div} z + 2 \infty = [0] + \infty$.
2. Un divisore effettivo di grado $0$ è $0$, e $0 \sim [p] - [q]$ significherebbe $p = q$ per la @prop:divl-torus-classes.
3. La retta ha divisore $3 [a]$, quindi $3a = 0$. I punti di questo tipo sono $9$, $a = \frac{1}{3} (m \omega_1 + n \omega_2)$ con $0 \leq m, n \leq 2$, e $a = 0$ è uno di essi. Viceversa, se $3a = 0$, allora $3 [a] \sim 3 [0]$, quindi una retta ha divisore $3 [a]$.
:::

## Esercizi

::: solution exr:divl-rational
1. $f = (z - 1)(z + 1)/z$, quindi $\operatorname{div} f = [1] + [-1] - [0] - \infty$, di grado $0$.
2. $df = (1 + z^{-2}) \, dz = \frac{z^2 + 1}{z^2} \, dz$. Ha zeri semplici in $\pm i$ e un polo doppio in $0$. In $\infty$ la funzione $f$ ha un polo semplice, quindi $df$ ha un polo doppio per l'@eq:sdf-order-df. Quindi $\operatorname{div}(df) = [i] + [-i] - 2 [0] - 2 \infty$, di grado $-2$.
:::

::: solution exr:divl-equivalence
1. I divisori principali formano un sottogruppo di $\operatorname{Div}(X)$ per l'@eq:divl-div-product e perché $\operatorname{div} 1 = 0$. La relazione $\sim$ è la congruenza modulo questo sottogruppo. Nel dettaglio, $D - D = \operatorname{div} 1$. Se $D - E = \operatorname{div} f$, allora $E - D = \operatorname{div}(1/f)$. Se inoltre $E - F = \operatorname{div} g$, allora $D - F = \operatorname{div}(fg)$. Se $D - D' = \operatorname{div} f$ e $E - E' = \operatorname{div} g$, allora $(D + E) - (D' + E') = \operatorname{div}(fg)$.
2. Tutti i coefficienti sono almeno $0$ e la loro somma è $0$, quindi ognuno è $0$.
:::

::: solution exr:divl-sphere-space
1. $1, z, z^2$ e $l(D) = 3 = 2 + 1$.
2. Una funzione con al più poli semplici in $0$ e $1$ e nessun polo in $\infty$ è $a + b/z + c/(z - 1)$ per la decomposizione in fratti semplici. La base è $1, 1/z, 1/(z - 1)$ e $l(D) = 3 = 2 + 1$.
3. Sono i polinomi di grado al più $3$ divisibili per $(z - 1)^2$. La base è $(z - 1)^2, z (z - 1)^2$ e $l(D) = 2 = 1 + 1$.
:::

::: solution exr:divl-base-points
Il punto $\infty$ è un punto base di $|n \infty|$ esattamente quando $l((n - 1) \infty) = l(n \infty)$. Per $n = 0$ si ha $l(- \infty) = 0$ e $l(0) = 1$, quindi non lo è. Per l'@eq:divl-genus-two-dimensions i valori per $n = 0, \dots, 6$ sono $1, 1, 2, 2, 3, 4, 5$. Il valore non cambia per $n = 1$ e $n = 3$. Quindi $\infty$ è un punto base per $n = 1$ e $n = 3$, e non lo è per $n = 0, 2, 4, 5, 6$. La costante $1 \in L(n \infty)$ dà il divisore $n \infty \in |n \infty|$, che non contiene nessun punto $p \neq \infty$. Quindi nessun punto $p$ è un punto base.
:::

::: solution exr:divl-sphere-bundle
1. Su $U_0$ la funzione $z (z - 1)$ ha zeri semplici in $0$ e $1$ e nessun altro zero. Su $U_1$ la funzione $1 - w = (z - 1)/z$ è olomorfa, con uno zero semplice in $w = 1$, cioè in $z = 1$, e nessun altro zero. Quindi tutte e due sono equazioni locali di $[0] + [1]$. La funzione di transizione è $g_{10} = f_1/f_0 = \frac{z - 1}{z} \cdot \frac{1}{z (z - 1)} = z^{-2}$, che è l'@eq:divl-on con $n = 2$.
2. Qui $s_1 = w^2 s_0(1/w)$. Per $s_0 = z^2 + 1$ ottieni $1 + w^2$, con valore $1$ in $\infty$, quindi il divisore è $[i] + [-i]$. Per $s_0 = z$ ottieni $w$, quindi il divisore è $[0] + \infty$. Per $s_0 = 1$ ottieni $w^2$, quindi il divisore è $2 \infty$. Tutti hanno grado $2$.
:::

::: solution exr:divl-torsion
1. Vale $(y - i)(y + i) = y^2 + 1 = x^5$. In $P_+$ il fattore $y + i$ ha valore $2i$, e $x$ è una carta, quindi $y - i$ ha ordine $5$. Uno zero di $y - i$ ha $x = 0$ e $y = i$, quindi non ce n'è un altro. Il polo in $\infty$ è quello di $y$, di ordine $5$.
2. Per la parte 1, cinque volte la classe è $0$. Quindi il suo ordine è $1$ oppure $5$. Se fosse $1$, allora $P_+ \sim \infty$ e $X$ sarebbe biolomorfa a $\mathbb{P}^1$. Ma $X$ ha genere $2$.
3. $x - 1$ ha uno zero doppio in $Q_0$, quindi $\operatorname{div}(x - 1) = 2 Q_0 - 2 \infty$. Da $2y \, dy = 5x^4 \, dx$: dove $y \neq 0$, $x$ è una carta e $dy = \frac{5 x^4}{2y} \, dx$ ha zeri di ordine $4$ in $P_+$ e $P_-$. In $Q_k$ la funzione $y$ è una carta, quindi $dy$ ha ordine $0$. In $\infty$ l'ordine è $-5 - 1 = -6$. Quindi $\operatorname{div}(dy) = 4 P_+ + 4 P_- - 6 \infty$, di grado $2 = 2g - 2$.
:::

::: solution exr:divl-degree-zero
1. Se $f \in L(D)$ non è $0$, allora $\operatorname{div} f + D$ è effettivo di grado $0$, quindi è $0$ per l'@exr:divl-equivalence, e $D = \operatorname{div}(1/f)$ è principale. Quindi $l(D) = 0$ se $D$ non è principale. Se $D$ è principale, allora $D \sim 0$ e $l(D) = l(0) = 1$.
2. Il grado di $K$ è $2g - 2 = 0$. Per la @prop:divl-canonical-bundle $\dim \Omega(X) = l(K)$. Per la parte 1 questo vale $1$ se $K$ è principale e $0$ altrimenti. Se $\omega \in \Omega(X)$ non è $0$, allora $\operatorname{div} \omega$ è effettivo di grado $0$, quindi è $0$, e $\omega$ non ha zeri.
:::

::: solution exr:divl-tensor
1. Prendi un ricoprimento con equazioni locali $f_i$ di $D$ ed $e_i$ di $E$ sugli stessi insiemi $U_i$. Allora $f_i e_i$ è un'equazione locale di $D + E$. La funzione di transizione di $O(D + E)$ è $f_i e_i/(f_j e_j)$, il prodotto di $f_i/f_j$ ed $e_i/e_j$, e questa è la funzione di transizione di $O(D) \otimes O(E)$.
2. Le sezioni $f f_i$ e $g e_i$ hanno prodotto $f g \, f_i e_i$. Quindi l'applicazione è $(f, g) \mapsto fg$. Per $D = - \infty$ ed $E = \infty$ su $\mathbb{P}^1$ si ha $L(D) = 0$, quindi tutti i prodotti sono $0$, ma $L(D + E) = L(0) = \mathbb{C}$.
:::

::: solution exr:divl-torus-functions
1. Per la parte 3 del @thm:divl-dimension-bound, $l(n [0])$ è $l((n - 1) [0])$ oppure uno in più, ed è uno in più esattamente quando una funzione ha un polo di ordine $n$ in $[0]$ e nessun altro polo. Vale $l(0) = 1$. Per $n = 1$ non esiste una funzione di questo tipo (@cor:ell-no-order-one). Per $n = 2, 3, 4$ le funzioni $\wp$, $\wp'$ e $\wp^2$ sono esempi. Quindi i valori per $n = 0, \dots, 4$ sono $1, 1, 2, 3, 4$.
2. Deriva $\wp'^2 = 4 \wp^3 - g_2 \wp - g_3$ e dividi per $2 \wp'$. Si ottiene $\wp'' = 6 \wp^2 - \frac{g_2}{2}$. Quindi $\wp^2 = \frac{1}{6} \wp'' + \frac{g_2}{12}$.
3. Considera
$$ f(z) = \det \begin{pmatrix} 1 & \wp(z) & \wp'(z) \\ 1 & \wp(a) & \wp'(a) \\ 1 & \wp(b) & \wp'(b) \end{pmatrix} . $$
Appartiene a $L(3 [0])$ e si annulla in $a$ e $b$, dove due righe sono uguali. Il coefficiente di $\wp'$ è $\wp(b) - \wp(a)$, che non è $0$ poiché $b \neq \pm a$. Quindi $f$ ha un polo di ordine $3$, e $\operatorname{div} f = [a] + [b] + [c] - 3 [0]$ con $a + b + c = 0$ per la @prop:divl-torus-classes. Se $c$ coincide con $a$ o con $b$, quello zero è doppio.
:::

::: solution exr:divl-degree-two
1. Un divisore effettivo di grado $2$ è $[p] + [q]$. Per la @prop:divl-torus-classes è equivalente a $D$ esattamente quando $p + q = S(D)$.
2. Per la @prop:divl-torus-spaces si ha $l(D) = 2$, e $l(D - p) = 1$ per ogni $p$, poiché $D - p$ ha grado $1$. Quindi $|D|$ è privo di punti base per l'@eq:divl-base-point-free. Siano $f_0, f_1$ una base di $L(D)$. I divisori $E_0 = \operatorname{div} f_0 + D$ e $E_1 = \operatorname{div} f_1 + D$ non hanno punti comuni, perché un punto comune sarebbe un punto base: una combinazione $a_0 f_0 + a_1 f_1$ appartenerebbe a $L(D - p)$ per ogni $a_0, a_1$. La funzione $f_0/f_1$ ha divisore $E_0 - E_1$, quindi ha due zeri. Il suo grado è $2$ ed è $\varphi_D$.
3. Per il @thm:divl-linear-system-map la fibra sopra un punto di $\mathbb{P}^1$ è un divisore $[p] + [q]$ in $|D|$. Il punto $p$ è un punto di ramificazione esattamente quando $q = p$, cioè $2p = S(D)$. Questa equazione ha quattro soluzioni in $\mathbb{C}/\Lambda$, che differiscono di semiperiodi.
:::

::: solution exr:divl-dimension-equality
Scegli un punto $p$ e poni $E = D - (d - 1) p$, un divisore di grado $1$. Per la parte 3 del @thm:divl-dimension-bound ogni passo abbassa la dimensione di al più $1$, quindi $l(E) \geq d + 1 - (d - 1) = 2$. Siano $f_0, f_1 \in L(E)$ linearmente indipendenti. I divisori $\operatorname{div} f_j + E$ sono effettivi di grado $1$, quindi sono punti $q_0$ e $q_1$. Sono distinti, poiché $f_0$ e $f_1$ non sono proporzionali (@thm:divl-principal-degree). La funzione $f_0/f_1$ ha divisore $q_0 - q_1$. Ha quindi esattamente un polo, di ordine $1$, e $X$ è biolomorfa a $\mathbb{P}^1$ per il @cor:brc-simple-pole.
:::

::: solution exr:divl-trivial-bundle
1. Un isomorfismo dal fibrato banale a $L$ manda la sezione $1$ in una sezione olomorfa senza zeri. Viceversa, sia $s$ una sezione di questo tipo con coordinate $s_i$. Allora $g_{ij} = s_i s_j^{-1}$, che è l'@eq:divl-isomorphic con $\lambda_i = s_i$ e funzioni di transizione banali $1$. Quindi $L$ è banale.
2. Se $L$ è banale, lo è anche $L^{-1}$, e tutti e due hanno la sezione $1$. Viceversa, siano $s$ e $t$ sezioni olomorfe non nulle di $L$ e $L^{-1}$. Allora $s_i t_i = (g_{ij} s_j)(g_{ij}^{-1} t_j) = s_j t_j$, quindi questi prodotti formano un'unica funzione olomorfa su $X$. È costante per il @thm:rsurf-compact-constant. Non è $0$, poiché $s$ e $t$ hanno solo un numero finito di zeri. Quindi $s$ non ha zeri e si applica la parte 1.
3. Un isomorfismo da $L$ a se stesso è dato da funzioni olomorfe $\lambda_i$ senza zeri e $g_{ij} = \lambda_i g_{ij} \lambda_j^{-1}$. Quindi $\lambda_i = \lambda_j$ sulle intersezioni. Formano un'unica funzione olomorfa su $X$, che è costante.
:::

::: solution exr:divl-canonical-metric
1. Da $dw = - dz/z^2$ ottieni $|dw|^2 = |z|^{-4} (1 + |z|^2)^2 = (1 + |z|^{-2})^2 = (1 + |w|^2)^2$. Questa funzione è liscia e positiva in $w = 0$.
2. Nel riferimento $dz$ la metrica è $h = (1 + |z|^2)^2$, quindi $\log h = -2 \log h_0$ con la funzione $h_0$ della @prop:divl-fubini-study. La curvatura è $-2$ volte quella di $h_0$, quindi l'integrale è $-2 = 2 \cdot 0 - 2$.
3. La forma $\alpha = \partial \log h_0 = - \bar{z} \, dz/(1 + |z|^2)$ è liscia sul disco, e $d \alpha = \Theta$. Su $|z| = R$ si ha $\bar{z} \, dz = R^2 \, dz/z$. Quindi
$$ \int_{|z| < R} \Theta = \oint_{|z| = R} \alpha = - \frac{R^2}{1 + R^2} \, 2 \pi i , \qquad \frac{i}{2 \pi} \int_{|z| < R} \Theta = \frac{R^2}{1 + R^2} . $$
:::

::: solution exr:divl-quartic
1. Le funzioni hanno poli di ordine $0, 2, 3, 4$ in $[0]$ e nessun altro polo. Quindi appartengono a $L(4 [0])$ e sono linearmente indipendenti, e $l(4 [0]) = 4$ per la @prop:divl-torus-spaces.
2. Vicino a $0$ dividi per $\wp^2$. L'applicazione è $(1/\wp^2 : 1/\wp : \wp'/\wp^2 : 1)$, quindi $\varphi(0) = (0 : 0 : 0 : 1)$. La coordinata $\wp'/\wp^2 = -2z + \cdots$ ha derivata non nulla in $0$. Fuori da $[0]$ la prima coordinata è $1$, quindi $\varphi(0)$ viene assunta solo in $0$. Fuori da $[0]$ le coordinate $\wp$ e $\wp'$ separano i punti per la @prop:ell-torus-curve, e una tra $\wp'$, $\wp''$ non è $0$, come nella dimostrazione della @prop:divl-torus-cubic. Quindi $\varphi$ è un embedding.
3. L'immagine soddisfa tutte e due le equazioni, per il @thm:ell-differential-equation. Viceversa, supponi che $(X_0 : X_1 : X_2 : X_3)$ le soddisfi. Se $X_0 = 0$, allora $X_1 = 0$, quindi $X_2 = 0$, e il punto è $\varphi(0)$. Se $X_0 = 1$, allora $X_3 = X_1^2$ e $X_2^2 = 4 X_1^3 - g_2 X_1 - g_3$. Per la @prop:ell-torus-curve esiste un $z \notin \Lambda$ con $\wp(z) = X_1$ e $\wp'(z) = X_2$.
:::

::: solution exr:divl-dedekind-weber
Usiamo due fatti. Se $v(a) < v(b)$, allora $v(a + b) = v(a)$, altrimenti $v(a) \geq \min(v(a + b), v(-b)) > v(a)$. Inoltre per la @prop:divl-hyperelliptic-basis, $\mathbb{C}[x, y]$ è l'anello delle funzioni in $M$ senza poli fuori da $\infty$. Ogni $f \in M$ è un quoziente $q_1/q_2$ di queste funzioni con $q_2 \neq 0$, poiché un polinomio $q_2$ in $x$ con zeri di ordine sufficientemente alto nei poli finiti di $f$ li elimina.

1. Da $2 v(y) = v(h(x)) \geq 0$ ottieni $v(y) \geq 0$. Quindi $v \geq 0$ sugli elementi non nulli di $\mathbb{C}[x, y]$. Supponi che $v(x - a) = 0$ per ogni $a \in \mathbb{C}$. Allora $v = 0$ sui polinomi non nulli in $x$ e quindi su $\mathbb{C}(x)$, e $v(y) = 0$. Ogni $f \in M$ è della forma $a + b y$ con $a, b \in \mathbb{C}(x)$, quindi $v(f) \geq 0$ per ogni $f \neq 0$. Con $1/f$ si ha anche $v(f) \leq 0$. Questo contraddice il fatto che $v$ è suriettiva. Quindi esiste un $a$ con $v(x - a) > 0$. Sia $b^2 = h(a)$. Allora $(y - b)(y + b) = h(x) - h(a)$ è un multiplo di $x - a$, quindi $v(y - b) > 0$ oppure $v(y + b) > 0$. Scegli il segno di $b$ in modo che $v(y - b) > 0$ e poni $P = (a, b)$. Ogni $q \in \mathbb{C}[x, y]$ è della forma $q(P) + (x - a) q' + (y - b) q''$ con $q', q'' \in \mathbb{C}[x, y]$. Quindi $v(q) = 0$ se $q(P) \neq 0$, e $q \in I$ se $q(P) = 0$.
2. Sia $f = q_1/q_2$ come sopra. Poiché $\operatorname{ord}_P f = 0$, $q_1$ e $q_2$ hanno lo stesso ordine $m \geq 0$ in $P$. Sia $r = (y + b)/(x - a)$. Se $b \neq 0$, allora $r$ ha ordine $-1$ in $P$ e non ha polo in $(a, -b)$, dove $y + b$ si annulla e $x - a$ ha uno zero semplice. Se $b = 0$, allora $r$ ha ordine $1 - 2 = -1$ in $P$. In tutti e due i casi $r$ non ha altri poli fuori da $\infty$. Quindi $q_1 r^m$ e $q_2 r^m$ appartengono a $\mathbb{C}[x, y]$, non hanno zero in $P$ e hanno quoziente $f$. Per la parte 1, $v(f) = 0$. Ora poni $t = x - a$ se $b \neq 0$ e $t = y$ se $b = 0$. Allora $\operatorname{ord}_P t = 1$ e $v(t) > 0$. Per $f \in M$ con $k = \operatorname{ord}_P f$, la funzione $f t^{-k}$ ha ordine $0$ in $P$, quindi $v(f) = k \, v(t)$. Poiché $v$ è suriettiva, $v(t) = 1$, e $v = \operatorname{ord}_P$.
3. Sia $v(x) = -m < 0$. Per il primo fatto $v(h(x)) = -(2g + 1) m$, e questo è $2 v(y)$. Quindi $m = 2e$ con un intero $e \geq 1$, e $v(x^i y^j) = - e (2i + (2g + 1) j) = e \operatorname{ord}_\infty(x^i y^j)$. Per $j \leq 1$ questi numeri sono distinti per $(i, j)$ diversi. Quindi per il primo fatto $v(q) = e \operatorname{ord}_\infty q$ per ogni $q \in \mathbb{C}[x, y]$ non nullo, e poi per ogni $f \in M$. Poiché $v$ è suriettiva, $e = 1$. Punti diversi danno valutazioni diverse: $\operatorname{ord}_\infty$ è negativo su $x$, e $P = (a, b)$ è l'unico punto in cui sia $x - a$ sia $y - b$ hanno ordine positivo.
:::

::: solution exr:divl-brill-noether
1. Il differenziale $f \omega_i$ ha al più poli semplici, e solo nei punti $p_k$. Lì $f \omega_i = (c_k/z_k + \cdots)(w_i(p_k) + \cdots) \, dz_k$, quindi il suo residuo è $c_k B_{ik}$. Per il @thm:sdf-residue-theorem la somma dei residui è $0$.
2. L'applicazione $L(D) \to \mathbb{C}^d$, $f \mapsto (c_1, \dots, c_d)$, è lineare. Il suo nucleo è formato dalle funzioni olomorfe, cioè le costanti, di dimensione $1$. Per la parte 1 la sua immagine sta nello spazio dei $c$ con $B c = 0$, di dimensione $d - \operatorname{rank} B$. Quindi $l(D) \leq 1 + d - \operatorname{rank} B$.
3. Per la @prop:divl-canonical-bundle con $K = 2 \infty$, $dx/y$ e $x \, dx/y$ formano una base di $\Omega(X)$. Se $x(p) = x(q)$, allora $q = \sigma(p)$, e $x - x(p)$ ha divisore $p + q - 2 \infty$. Quindi $D \sim 2 \infty$ e $l(D) = 2$. Supponi $x(p) \neq x(q)$. Il differenziale $dx/y$ non ha zeri fuori da $\infty$, quindi i suoi coefficienti $e_1$ in $p$ e $e_2$ in $q$ non sono $0$. La matrice è
$$ B = \begin{pmatrix} e_1 & e_2 \\ x(p) \, e_1 & x(q) \, e_2 \end{pmatrix} , \qquad \det B = e_1 e_2 (x(q) - x(p)) \neq 0 . $$
Quindi $\operatorname{rank} B = 2$ e $l(D) \leq 1$. Le costanti stanno in $L(D)$, quindi $l(D) = 1$.
:::

::: solution exr:divl-compute
1. Le dimensioni per $n = 0, 1, \dots, 10$ sono $1, 1, 2, 2, 3, 4, 5, 6, 7, 8, 9$, e $n + 1 - g = n - 1$ assume i valori $-1, 0, 1, \dots, 9$. I numeri differiscono per $n = 0, 1, 2$, dove $l(n \infty)$ è maggiore di $2$, $1$ e $1$. Coincidono per $3 \leq n \leq 10$. Per $n = 10$ la base è $1, x, x^2, y, x^3, xy, x^4, x^2 y, x^5$, nell'ordine dei poli.
2. Il programma stampa $P_+ + P_- - 2 \infty$ per $x$, i cinque punti $Q_k$ e $-5 \infty$ per $y$, e per $x - 1 + y$ il punto $Q_0$, quattro punti $(r, 1 - r)$ con $r^4 + r^3 + r^2 + 2 = (r^2 - r + 1)(r^2 + 2r + 2) = 0$, e $-5 \infty$. Tutti i gradi sono $0$. Il test del pacchetto lo verifica.
:::

::: solution exr:divl-lean
I due teoremi sono i due enunciati. Il secondo richiede $c \neq 0$, poiché per $c = 0$ il prodotto è la funzione nulla, a cui Mathlib assegna il divisore $0$.

```lean
import Mathlib.Analysis.Complex.Basic
import Mathlib.Analysis.Meromorphic.Divisor

open MeromorphicOn

example (c : ℂ) (U : Set ℂ) : divisor (fun _ : ℂ => c) U = 0 := by
  exact divisor_const c

example (c : ℂ) (hc : c ≠ 0) (f : ℂ → ℂ) (U : Set ℂ) :
    divisor (c • f) U = divisor f U := by
  exact divisor_const_smul hc
```
:::
