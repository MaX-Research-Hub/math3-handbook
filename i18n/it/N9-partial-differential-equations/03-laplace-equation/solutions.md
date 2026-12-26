---
title: Soluzioni
source: content/N9-partial-differential-equations/03-laplace-equation/solutions.md
source_hash: "2965a226"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:plp-opening
1. Per ogni $c$: il laplaciano è $2 - 2 = 0$, e $xy$ e $z$ non aggiungono nulla.
2. La funzione è $\frac{A}{r} + B$ con $A + B = 1$ e $\frac{A}{2} + B = 0$. Quindi $A = 2$, $B = -1$, e il valore in $r = \frac32$ è $\frac43 - 1 = \frac13$.
3. La prima è armonica, per la @prop:plp-rotation con $R = -I$. La seconda ha laplaciano $2|\nabla u|^2$. È armonica solo se $\nabla u = 0$ ovunque, quindi solo per $u$ costante.
:::

::: answer chk:plp-mean-values
1. Per simmetria le medie di $x_1^2, \dots, x_n^2$ sono uguali, e la loro somma è $r^2$. Quindi ciascuna è $\frac{r^2}{n}$. La media di $x_2$ è $0$, quindi la media di $3x_1^2 - x_2$ è $\frac{3r^2}{n}$.
2. No. La palla contiene il punto $0$, dove $u$ può non essere definita. Per $u = \log |x|$ la media su una circonferenza di questo tipo è $\log r$, e $\log r > \log |x|$. Infatti, sia $s = |x|/r < 1$ e sia $e$ un versore. Per simmetria la media di $\log|x + r\xi| - \log r$ sulla circonferenza unitaria è la media di $\log |e + s\xi|$. La funzione $y \mapsto \log |e + y|$ è armonica per $|y| < 1$, quindi questa media è $\log |e| = 0$.
3. Nell'@eq:plp-mollified il fattore $\psi_\varepsilon(s)$ è costante su ogni sfera attorno a $x$. Quindi esce dall'integrale sulla sfera, e resta la media di $u$.
:::

::: answer chk:plp-maximum
1. No. Allora $1$ sarebbe il massimo su $\bar U$, raggiunto in $U$, e $u$ sarebbe costante su $U$ e su $\bar U$. Ma sia $0$ sia $1$ sono valori al bordo.
2. Al più $0.01$, per il @cor:plp-uniqueness.
3. Per l'@eq:plp-bound con $F = 1$, $R = 1$ e $n = 3$, $|u(x)| \le \frac16 (1 - |x - c|^2) \le \frac16$.
:::

::: answer chk:plp-hopf
1. È negativo. Il principio del massimo forte per $-u$ dà $u > u(z)$ all'interno della palla. Quindi il lemma di Hopf si applica a $-u$ e dà $\partial_\nu(-u)(z) > 0$.
2. I dati devono soddisfare $n\omega_n = \int h \, dS = -\int f \, dx = -f \omega_n$, quindi $f = -n$. Allora $u = \frac12 |x|^2$ è una soluzione, poiché $\Delta u = n$ e $\partial_\nu u = |x| = 1$ sulla sfera.
3. Vicino al centro $\Delta v < 0$, quindi il principio del massimo lì non si applica a $u + \eta v$. La corona dà inoltre una sfera interna sulla quale $u$ è minore di $u(z)$ di una quantità fissata $m$.
:::

::: answer chk:plp-derivatives
1. Per ogni $r < 1$, $|\nabla u(0)| \le \frac{4}{\pi r}$. Quindi $|\nabla u(0)| \le \frac4\pi \approx 1.27$. Per $u = x_1$ il valore è $1$.
2. Sì. Poiché $5 + \sqrt{|x|} \le 6(1 + |x|)$, la parte 2 del @cor:plp-liouville mostra che $u$ è affine. Una funzione affine non costante cresce come $|x|$ lungo qualche retta, cioè più in fretta di $\sqrt{|x|}$.
3. È $0$, per l'osservazione dopo la @prop:plp-analytic: $\mathbb{R}^2$ è connesso.
:::

::: answer chk:plp-harnack
1. Con $\frac{\rho}{R} = \frac13$ i fattori dell'@eq:plp-harnack-r3 sono $\frac{2/3}{16/9} = \frac38$ e $\frac{4/3}{4/9} = 3$. Quindi $\frac34 \le u(x) \le 6$.
2. La successione non è crescente dove $x_1 < 0$. La disuguaglianza $u_k \le u_{k+1}$ deve valere su tutto $U$.
3. Una funzione affine $u \ge 0$ su $(-1, 1)$ è $a + bx$ con $|b| \le a$. Il rapporto $\frac{a + |b|/2}{a - |b|/2}$ è massimo per $|b| = a$ e allora vale $3$. Quindi $C = 3$.
:::

::: answer chk:plp-weyl
1. Sì. L'insieme dei punti con $x_1$ razionale è di misura nulla, quindi gli integrali sono quelli di $x_2$, che è armonica. Quindi $v = x_2$.
2. Sia $\varphi \in C_c^\infty(U)$ nulla fuori dal compatto $K$. Allora $\int_U u_k \, \Delta\varphi \, dx = 0$, e $\big| \int_U (u - u_k) \Delta\varphi \, dx \big| \le \max |\Delta\varphi| \int_K |u - u_k| \, dx \to 0$. Quindi l'@eq:plp-weyl vale per $u$, e il @thm:plp-weyl dà la tesi.
3. La funzione $u$ può non essere integrabile su $U$, solo sui sottoinsiemi compatti. Inoltre, per $x$ vicino a $\partial U$ la palla $B(x, \varepsilon)$ esce da $U$, e allora $\psi$ non sta in $C_c^\infty(U)$.
:::

::: answer chk:plp-subharmonic
1. Il laplaciano è $2 + 2a$. Per la @prop:plp-subharmonic-rules è subarmonica se e solo se $a \ge -1$.
2. No. La funzione $\max(x_1, 0)$ è subarmonica su $\mathbb{R}^n$, ed è $0$ su un semispazio.
3. Sulla sfera i valori sono $1$, quindi $h = 1$. Il sollevamento è $1$ sulla palla e $|x|^2$ all'esterno.
:::

::: answer chk:plp-discrete
1. Ci sono quattro incognite. Per simmetria le due superiori hanno valore $a$ e le due inferiori valore $b$. Allora $4a = 1 + a + b$ e $4b = a + b$. Quindi $a = 3b$ e $9b = 1 + b$. Questo dà $b = \frac18$ e $a = \frac38$.
2. Serve $N^2 \ge \frac{\pi^4}{48} \cdot 10^6$, quindi $N \ge 1425$. Dalla tabella l'errore effettivo per quella funzione è minore.
3. Per l'@eq:plp-energy-step non cambia $J$. La soluzione è l'unico punto di minimo di $J$, quindi un altro punto di partenza ha $J$ più grande. I valori non possono convergere alla soluzione, poiché $J$ è continua. Non possono convergere nemmeno ad altri valori. In un limite tutte le variazioni $2d$ sarebbero $0$, quindi tutte le equazioni varrebbero, e il limite sarebbe la soluzione.
:::

::: answer chk:plp-c1-link
1. $\omega_{\mathrm{opt}} = 1.9391$ e $\rho = 0.9391$. Il numero di passate è circa $\log 10 / (-\log 0.9391) = 37$.
2. Con $|\Delta_h E| \le \tau$ vale $AE = -h^2 \Delta_h E$. Quindi $|E| \le \frac{\tau}{8}$ implica che la norma del massimo di $A^{-1}$ è al più $\frac{1}{8h^2} = \frac{N^2}{8}$.
:::

## Esercizi

::: solution exr:plp-which
1. $6x - 6x = 0$: armonica.
2. $4e^{2x} \sin y - e^{2x} \sin y = 3e^{2x} \sin y$: non armonica.
3. $2 + 2 - 4 = 0$: armonica.
4. Armonica: è $|x|^{2 - n}$ con $n = 4$. Per l'@eq:plp-radial-laplacian il laplaciano è $6r^{-4} + \frac3r (-2r^{-3}) = 0$.
5. $2r^{-3} + \frac1r (-r^{-2}) = r^{-3}$: non armonica.
:::

::: solution exr:plp-constant
Il laplaciano è $2 + 2 + 2a$. È $0$ per $a = -2$. La funzione è subarmonica se e solo se $4 + 2a \ge 0$, quindi per $a \ge -2$.
:::

::: solution exr:plp-mean
Per simmetria le medie di $x^2$, $y^2$ e $z^2$ sono uguali, e la loro somma è $1$. La media di $y$ è $0$. Quindi la media è $\frac13$.

Un punto della seconda sfera è $(1 + 2\xi_1, 2 + 2\xi_2, 2\xi_3)$ con $|\xi| = 1$. La funzione lì vale $1 + 4\xi_1 + 4\xi_1^2 + 6 + 6\xi_2$. La sua media è $1 + \frac43 + 6 = \frac{25}{3}$. Il valore al centro è $7$. La funzione $x^2$ non è armonica, quindi i due numeri differiscono.
:::

::: solution exr:plp-max-disc
La funzione è armonica, quindi il massimo e il minimo si trovano sulla circonferenza. Lì $x^2 - y^2 = \cos 2\theta$. Il massimo $1$ è raggiunto in $(\pm 1, 0)$ e il minimo $-1$ in $(0, \pm 1)$. La funzione non è costante e il disco è connesso, quindi non ci sono altri punti interni.
:::

::: solution exr:plp-radial
1. Per $x \ne 0$, $\frac{\partial r}{\partial x_j} = \frac{x_j}{r}$, quindi $u_{x_j} = \varphi'(r) \frac{x_j}{r}$. Allora
$$ u_{x_j x_j} = \varphi''(r) \frac{x_j^2}{r^2} + \varphi'(r) \Big( \frac1r - \frac{x_j^2}{r^3} \Big) . $$
Somma su $j$. Poiché $\sum x_j^2 = r^2$, la somma è $\varphi'' + \varphi' \big( \frac{n}{r} - \frac1r \big)$.
2. $\frac{d}{dr} \big( r^{n-1} \varphi' \big) = r^{n-1} \big( \varphi'' + \frac{n-1}{r} \varphi' \big)$. Quindi $u$ è armonica se e solo se $r^{n-1} \varphi'(r)$ è una costante $c$ su $(a, b)$, cioè $\varphi'(r) = c r^{1-n}$. Per $n = 2$ vale $\varphi = c \log r + B$. Per $n \ge 3$ vale $\varphi = \frac{c}{2 - n} r^{2-n} + B$. Con $A = c$ e $A = \frac{c}{2-n}$ ottieni l'@eq:plp-radial.
:::

::: solution exr:plp-square-harmonic
Vale $\Delta(u^2) = 2|\nabla u|^2 + 2u \Delta u = 2|\nabla u|^2$. Quindi $\nabla u = 0$ su $U$, e $u$ è costante sull'insieme connesso $U$. Se $U$ non è connesso, $u$ è costante su ogni componente, e le costanti possono essere diverse: allora sia $u$ sia $u^2$ sono armoniche.
:::

::: solution exr:plp-ball-source
La parte 2 della @prop:plp-bound con $g = 0$, $F = 1$, $c = 0$, $R = 1$ dà $u \le \frac{1 - |x|^2}{2n}$. La parte 1 con $0$ e $u$ dà $u \ge 0$. La funzione $v = \frac{1 - |x|^2}{2n}$ è essa stessa una soluzione: $-\Delta v = \frac{2n}{2n} = 1$ e $v = 0$ sulla sfera. Per l'unicità $u = v$, e la maggiorazione è raggiunta ovunque.
:::

::: solution exr:plp-gradient-subharmonic
Scrivi $u_i$ e $u_{ij}$ per le derivate. Ogni $u_i$ è armonica per il @cor:plp-smooth, quindi $\Delta(u_i^2) = 2|\nabla u_i|^2$. La somma su $i$ dà
$$ \Delta |\nabla u|^2 = 2 \sum_{i,j} u_{ij}^2 \ge 0 . $$
Per la @prop:plp-subharmonic-rules, $|\nabla u|^2$ è subarmonica. Se ha un massimo in un punto dell'insieme connesso $U$, è costante. Allora tutte le $u_{ij}$ sono $0$, tutte le $u_i$ sono costanti, e $u$ è affine. Quindi per $u$ diverse da queste la funzione $|\nabla u|$ non ha massimo in $U$. Per un campo senza sorgenti, l'intensità massima è al bordo.
:::

::: solution exr:plp-positive
Siano $x, y \in \mathbb{R}^n$ e $d = |x - y|$. Per $R > 0$ vale $B(x, R) \subseteq B(y, R + d)$. Poiché $u > 0$, la proprietà del valor medio su entrambe le palle dà
$$ u(x) \le \frac{1}{\omega_n R^n} \int_{B(y, R + d)} u \, d\xi = \Big( \frac{R + d}{R} \Big)^n u(y) . $$
Passa al limite per $R \to \infty$. Allora $u(x) \le u(y)$. I due punti si possono scambiare, quindi $u(x) = u(y)$.

Se $u \le M$, allora $M + 1 - u$ è armonica e positiva, quindi è costante.
:::

::: solution exr:plp-gradient
1. Sia $B = B(x, r)$. La funzione $e \cdot \nabla u = \operatorname{div}(ue)$ è armonica per il @cor:plp-smooth. Per la proprietà del valor medio e per l'@eq:plp-divergence con $F = ue$,
$$ e \cdot \nabla u(x) = \frac{1}{\omega_n r^n} \int_B \operatorname{div}(ue) \, dy = \frac{1}{\omega_n r^n} \int_{\partial B} u \, (e \cdot \nu) \, dS . $$
Qui $|e \cdot \nu| \le 1$, e l'area di $\partial B$ è $n \omega_n r^{n-1}$. Quindi $|e \cdot \nabla u(x)| \le \frac{n}{r} \max_{\partial B} |u|$. Se $\nabla u(x) \ne 0$, prendi $e = \nabla u(x)/|\nabla u(x)|$.
2. La stessa formula dà $|e \cdot \nabla u(x)| \le \frac{n}{r} \max_{\partial B} |u| \cdot \mu$, dove $\mu$ è la media di $|e \cdot \nu|$ sulla sfera. Per $n = 3$, con $t = e \cdot \nu$ come nell'@ex:plp-shell, $\mu = \frac12 \int_{-1}^1 |t| \, dt = \frac12$. La maggiorazione è $\frac{3}{2r} \max_{\partial B} |u|$.
:::

::: solution exr:plp-polynomial
Sia $|\alpha| = m = k + 1$, $x \in \mathbb{R}^n$ e $r > 0$. Su $\bar B(x, r)$ vale $|u| \le C(1 + |x| + r)^k$. Per l'@eq:plp-derivative-bound
$$ |D^\alpha u(x)| \le \Big( \frac{nm}{r} \Big)^{k+1} C (1 + |x| + r)^k . $$
Al crescere di $r$ il secondo membro tende a $0$. Quindi tutte le derivate di ordine $k + 1$ sono $0$ su $\mathbb{R}^n$. La formula di Taylor in $0$ (parte 1 del @thm:taylor-higher-order-rn) ha resto nullo, quindi $u$ è il suo polinomio di Taylor di grado al più $k$.
:::

::: solution exr:plp-removable
1. Sia $w = u - h$ per $0 < |x| < \rho$. Entrambe le funzioni sono limitate, quindi $|w| \le K$, e $w$ è continua fino a $|x| = \rho$ con valore $0$ lì. Sia $G(x) = \log \frac{\rho}{|x|}$ per $n = 2$ e $G(x) = |x|^{2-n} - \rho^{2-n}$ per $n \ge 3$. Per la @prop:plp-radial, $G$ è armonica. È positiva per $0 < |x| < \rho$, vale $0$ per $|x| = \rho$ e $G \to \infty$ per $x \to 0$.
   Sia $\varepsilon > 0$. Per $\delta > 0$ abbastanza piccolo vale $\varepsilon G \ge K$ sulla sfera $|x| = \delta$. Così $\pm w - \varepsilon G \le 0$ su entrambe le sfere di bordo della corona $\delta < |x| < \rho$. Per il principio del massimo $|w| \le \varepsilon G$ nella corona. Poiché $\delta$ si può rendere piccolo quanto si vuole, questo vale per $0 < |x| < \rho$. Passando al limite per $\varepsilon \to 0$ ottieni $w = 0$, quindi $u = h$ per $0 < |x| < \rho$. La funzione $h$ è armonica anche in $0$ e prolunga $u$.
2. La limitatezza serve solo per avere $\varepsilon G \ge |w|$ sulla sfera piccola. Per $n \ge 3$ basta che $|x|^{n-2} u(x) \to 0$ per $x \to 0$. La funzione $|x|^{2-n}$ mostra che non basta una condizione più debole.
:::

::: solution exr:plp-exterior
1. Per la @prop:plp-radial prendi $\log |x|$ per $n = 2$ e $1 - |x|^{2-n}$ per $n \ge 3$. Con $u = 0$ si ottengono due soluzioni con gli stessi valori al bordo.
2. Sia $w$ la differenza di due soluzioni. È armonica su $E$, vale $0$ per $|x| = 1$, e tende a $0$ all'infinito. Sia $\varepsilon > 0$ e prendi $S$ tale che $|w| \le \varepsilon$ per $|x| \ge S$. Per il principio del massimo su $1 < |x| < S$, $|w| \le \varepsilon$ lì. Quindi $|w| \le \varepsilon$ su $E$ per ogni $\varepsilon$, e $w = 0$.
3. Sia $|w| \le K$ la differenza di due soluzioni limitate, e sia $\varepsilon > 0$. Per $S > 1$ con $\varepsilon \log S \ge K$ vale $\pm w \le \varepsilon \log |x|$ per $|x| = 1$ e per $|x| = S$. Quindi questo vale per $1 < |x| < S$. Poiché $S$ può essere grande a piacere, $|w| \le \varepsilon \log |x|$ su $E$. Passa al limite per $\varepsilon \to 0$.
:::

::: solution exr:plp-corner
1. $\Delta(xy) = 0$. In $Q$ entrambe le coordinate sono positive, quindi $u < 0 = u(0)$ e $u \le 0$ su $\bar Q$. Il gradiente $(-y, -x)$ è $0$ nell'origine.
2. Sia $B(c, \rho) \subseteq Q$ con $0$ sul bordo. Allora $|c| = \rho$. La palla sta in $x > 0$, quindi $c_1 \ge \rho$, e nello stesso modo $c_2 \ge \rho$. Allora $|c| \ge \sqrt2 \, \rho > \rho$, e questo è assurdo. Perciò il @thm:plp-hopf non si applica in $0$.
3. Sia $u = -r^{\pi/\alpha} \sin \frac{\pi\theta}{\alpha}$, meno la parte immaginaria di $z^{\pi/\alpha}$. È armonica su $S$, è negativa lì, e vale $0$ sui due lati rettilinei. Poiché $\frac{\pi}{\alpha} > 1$, $\frac{u}{r} \to 0$ per $r \to 0$. Quindi la derivata in $0$ è $0$ in ogni direzione. Per $\alpha = \frac\pi2$ questa è $-2xy$.
:::

::: solution exr:plp-harnack-1887
1. Sia $r < S < R$. La formula di Poisson nel disco di raggio $S$ è
$$ u(re^{i\theta}) = \frac{1}{2\pi} \int_0^{2\pi} \frac{S^2 - r^2}{S^2 - 2Sr \cos(\theta - t) + r^2} \, u(Se^{it}) \, dt . $$
Il denominatore sta tra $(S - r)^2$ e $(S + r)^2$. Quindi il nucleo sta tra $\frac{S - r}{S + r}$ e $\frac{S + r}{S - r}$. Poiché $u \ge 0$, e poiché la media di $u(Se^{it})$ è $u(0)$, si ottengono le maggiorazioni con $S$ al posto di $R$. Passa al limite per $S \to R$.
2. Scrivi $q = q(r)$. La funzione $M - u$ è almeno $0$, e $q(|z|) \le q$ per $|z| \le r$. Quindi $M - u(z) \ge \frac1q (M - u(0))$. Allo stesso modo $u(z) - m \ge \frac1q (u(0) - m)$. Quindi
$$ \max_{|z| \le r} u \le M - \frac{M - u(0)}{q} , \qquad \min_{|z| \le r} u \ge m + \frac{u(0) - m}{q} . $$
La differenza è al più $(M - m) \big( 1 - \frac1q \big)$, e $1 - \frac{R - r}{R + r} = \frac{2r}{R + r}$.
3. Per la parte 2, $\omega(r) \le \frac{2r}{R + r} \, \omega(R) \le 2r \, \frac{\omega(R)}{R}$ per ogni $R > r$. Se $\frac{\omega(R)}{R}$ non resta sopra un numero positivo, è piccolo a piacere per qualche $R$ grande. Quindi $\omega(r) = 0$ per ogni $r$, e $u$ è costante. La funzione $x$ con $\omega(R) = 2R$ mostra che la condizione è ottimale.
:::

::: solution exr:plp-hopf-1952
1. Sia $w$ con un massimo locale in $x$. Allora $\nabla w(x) = 0$, e la matrice $H$ delle derivate seconde soddisfa $e^{\mathsf T} H e \le 0$ per ogni $e$. Siano $e_1, \dots, e_n$ autovettori ortonormali della matrice $(a_{ij}(x))$ con autovalori $\mu_k \ge \lambda > 0$. Allora $Lw(x) = \sum_{i,j} a_{ij} H_{ij} = \sum_k \mu_k \, e_k^{\mathsf T} H e_k \le 0$.
2. Le derivate di $e^{-\alpha|x|^2}$ sono $-2\alpha x_i e^{-\alpha|x|^2}$ e $(4\alpha^2 x_i x_j - 2\alpha \delta_{ij}) e^{-\alpha|x|^2}$, dove $\delta_{ij}$ vale $1$ per $i = j$ e $0$ altrimenti. Ogni $a_{ii}$ è al più $\Lambda$. Quindi per $\frac R2 < |x| < R$
$$ Lv \ge 2\alpha e^{-\alpha|x|^2} \big( 2\alpha\lambda|x|^2 - n\Lambda - \beta|x| \big) \ge 2\alpha e^{-\alpha|x|^2} \Big( \frac{\alpha\lambda R^2}{2} - n\Lambda - \beta R \Big) . $$
   Questo è positivo per $\alpha > \frac{2(n\Lambda + \beta R)}{\lambda R^2}$. Nella dimostrazione del @thm:plp-hopf la funzione $w = u - u(z) + \eta v$ ora ha $Lw > 0$ nella corona. Per la parte 1 non ha massimo nella corona, quindi il suo massimo sulla corona chiusa si trova su una delle due sfere. Lì $w \le 0$. Il resto della dimostrazione non cambia.
3. Sia $M$ il massimo e $W = \{ x \in U : u(x) = M \}$. Supponi che $W \ne U$. Poiché $U$ è connesso, $W$ è chiuso in $U$ e non vuoto, $W$ non è aperto. Quindi esiste $y \in W$ tale che ogni palla attorno a $y$ contiene punti di $U \setminus W$. Prendi $d > 0$ con $B(y, 2d) \subseteq U$ e un punto $p \in B(y, d)$ con $u(p) < M$. La distanza $\rho$ da $p$ a $W$ soddisfa $0 < \rho \le |p - y| < d$. La palla $\bar B(p, d)$ sta in $U$. Quindi la distanza è raggiunta in un punto $z \in W$, e $u < M$ su $B(p, \rho)$.
   Per la parte 2 la derivata di $u$ in $z$ nella direzione $z - p$ è positiva. Ma $z$ è un punto di $U$ in cui $u$ ha un massimo, quindi $\nabla u(z) = 0$. Questo è assurdo, e $W = U$.
:::

::: solution exr:plp-best-factor
La funzione `BestFactor` del pacchetto dà questi numeri.

| $N$ | $\omega$ ottimale | Passate | Passate per $\omega = 1$ | $\frac{2}{\omega} - 1$ | $\sin\frac{\pi}{N}$ |
| --- | --- | --- | --- | --- | --- |
| $8$ | $1.45$ | $33$ | $131$ | $0.379$ | $0.383$ |
| $16$ | $1.68$ | $67$ | $491$ | $0.190$ | $0.195$ |
| $32$ | $1.83$ | $135$ | $1820$ | $0.093$ | $0.098$ |

Il fattore migliore tende a $2$ al crescere di $N$. Ogni volta che $N$ raddoppia, il numero di passate raddoppia per il fattore migliore, e cresce di un fattore vicino a $4$ per $\omega = 1$. Le ultime due colonne sono vicine, e questo suggerisce $\omega = \frac{2}{1 + \sin(\pi/N)}$. Questa è la formula di Young [@young1954]. Il fattore con il minor numero di passate è un po' più grande della formula, perché la regola di arresto vede solo un numero finito di passate.
:::

::: solution exr:plp-lean-add
In Mathlib `HarmonicOnNhd f s` dice che `f` è armonica in ogni punto di `s`: lì è di classe $C^2$, e il suo laplaciano è $0$ in un intorno del punto. Per un aperto questa è la nostra definizione.

```lean
import Mathlib.Analysis.InnerProductSpace.Harmonic.Basic

open InnerProductSpace

theorem harmonic_sum {U : Set (EuclideanSpace ℝ (Fin 3))}
    {u v : EuclideanSpace ℝ (Fin 3) → ℝ}
    (hu : HarmonicOnNhd u U) (hv : HarmonicOnNhd v U) :
    HarmonicOnNhd (u + v) U :=
  hu.add hv
```

Su carta la dimostrazione è $\Delta(u + v) = \Delta u + \Delta v = 0$.
:::
