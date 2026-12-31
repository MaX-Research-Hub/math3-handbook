---
title: Soluzioni
source: content/C8-classical-mechanics/03-variational-principles/solutions.md
source_hash: "aba0c264"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:varp-opening
1. Con $a = 0$ il tempo è $\sqrt{2b/g}$. In caduta libera da fermo $b = \frac12 gT^2$, che è la stessa cosa.
2. $T^2 = \frac2g\big(\frac{a^2}{b} + b\big)$. La derivata rispetto a $b$ è $\frac2g(1 - a^2/b^2)$, quindi il valore minimo si ha per $b = a$, dove il filo scende di $45$ gradi. Il tempo è $2\sqrt{a/g}$.
3. La funzione integranda è $\sqrt{1 + 4s^2}/(\sqrt{2g}\,s)$ e il suo integrale diverge per $s = 0$. La perlina all'inizio è ferma in un punto in cui il filo è orizzontale. Nessuna forza agisce lungo il filo e la perlina resta lì.
:::

::: answer chk:varp-first-variation
1. $\delta S(q)[h] = \int_0^1 2q'h' \, dt = 2\int_0^1 h' \, dt = 2(h(1) - h(0)) = 0$.
2. $\delta S(q)[h] = \int_0^1 h \, dt$. Per $h = t(1 - t)$ ottieni $\frac16 \ne 0$, per ogni $q$.
3. La funzione integranda è la derivata di $q^2/2$. Quindi $S(q) = \frac12(q(b)^2 - q(a)^2)$ e non varia in una variazione con estremi fissi. Con la formula, $\delta S(q)[h] = \int_a^b (q'h + qh') \, dt = [qh]_a^b = 0$.
:::

::: answer chk:varp-euler-lagrange
1. L'equazione è $(t\,q')' = 0$. Quindi $q' = A/t$ e $q = A\log t + B$. La lagrangiana dipende da $t$. Qui $q'L_v - L = \frac12 t\,q'^2 = A^2/(2t)$ non è costante per $A \ne 0$.
2. No. Lungo $y = c$ si ha $L_v = 0$, ma $L_y = -\frac{1}{2\sqrt{2g}}\,c^{-3/2} \ne 0$. Questo è il @pit:varp-constants.
3. La cicloide con $r = 1$ passa per questo punto in $\theta_1 = \pi/2$. Per la parte 2 della @prop:varp-brachistochrone è l'unica. Il tempo è $\frac\pi2/\sqrt{9.81} = 0.501517$ s.
:::

::: answer chk:varp-hamilton
1. Il moto è $x = dt/T$, con azione $\frac12 m(d/T)^2 T = md^2/(2T)$. Per $h$ con $h(0) = h(T) = 0$ il termine misto è $m\frac dT\int h' \, dt = 0$. Quindi $S(x + h) = S(x) + \frac m2\int h'^2 \, dt$, che è maggiore per $h \ne 0$.
2. L'azione di $x = 0$ è $0$. La curva $\sin(\pi t/4)$ ha azione $\frac12 I = -0.383150$, per l'@eq:varp-second-variation-sine. La curva $\sin(\pi t/2)$ ha $I = \frac42(\frac{4\pi^2}{16} - 1) = 2.934802$ e azione $1.467401$.
3. L'azione di ogni curva su $[a, b]$ varia di $-c(b - a)$. Questo è lo stesso numero per tutte le curve, quindi le curve stazionarie restano le stesse.
:::

::: answer chk:varp-constraints
1. Qui $L = y'^2$ e $K = y$. Nessuna curva è stazionaria per $G$, poiché $K_y = 1$. Quindi $2y'' = -\lambda$, e con gli estremi $y = \frac\lambda4 x(1 - x)$. Il vincolo dà $\frac{\lambda}{24} = 1$. Quindi $\lambda = 24$ e $y = 6x(1 - x)$.
2. Per la semicirconferenza sopra l'asse, percorsa in senso orario, $y_0 = 0$. In cima $x'/\lvert v \rvert = 1$ e $y = R$, quindi $\lambda = R = \ell/\pi$. Inoltre $A(\ell) = \ell^2/(2\pi)$ e $A'(\ell) = \ell/\pi$. Quindi $\lambda = A'(\ell)$: il moltiplicatore è l'incremento di area per unità di corda.
3. Il teorema della funzione implicita richiede $\partial_u\Phi(0, 0) = \delta G(q)[h_1] \ne 0$. Poi corregge $q + sh$ con un multiplo di $h_1$, in modo che il vincolo sia soddisfatto.
:::

::: answer chk:varp-geodesics
1. Da $L = \frac12(r'^2 + r^2\theta'^2)$ ottieni $r'' - r\theta'^2 = 0$ e $(r^2\theta')' = 0$, cioè $\theta'' + \frac2r r'\theta' = 0$. Quindi $\Gamma^r_{\theta\theta} = -r$ e $\Gamma^\theta_{r\theta} = \Gamma^\theta_{\theta r} = 1/r$. Gli altri simboli sono $0$.
2. Con l'angolo $\varphi$ e $z$ la metrica è $d\varphi^2 + dz^2$. Quindi $\varphi'' = z'' = 0$, e $\varphi$ e $z$ sono funzioni affini di $t$. I moti sono: quiete, circonferenze, rette verticali ed eliche. Una geodetica da $(1, 0, 0)$ a $(1, 0, 1)$ compie un giro di $2\pi k$ con $k$ intero. Ce ne sono infinite, con lunghezze $\sqrt{1 + 4\pi^2k^2}$.
3. La metrica di Jacobi è $2gy(dx^2 + dy^2)$, e il tempo di discesa è la lunghezza per $(dx^2 + dy^2)/(2gy)$. I due fattori sono inversi l'uno dell'altro. Le geodetiche della prima sono le traiettorie di volo libero, cioè parabole e rette verticali. Quelle della seconda contengono le cicloidi.
:::

::: answer chk:varp-maupertuis
1. La quantità di moto è $mv$, quindi $S_0 = mvd = d\sqrt{2mE}$. L'azione è $S = \frac12 mv^2T = ET = md^2/(2T)$. Quindi $S_0 = 2ET$.
2. Tutte le famiglie lisce di curve da $A$ a $B$ che sono percorse con velocità costante $\sqrt{2E/m}$. Il tempo è la lunghezza divisa per questa velocità, quindi ogni altra curva richiede più tempo del segmento.
3. $\sin\alpha_2 = \frac43\sin\alpha_1$ è maggiore di $1$ per $\sin\alpha_1 > \frac34$, cioè per $\alpha_1$ superiore a $48.59$ gradi. La luce viene quindi riflessa sulla superficie.
:::

## Esercizi

::: solution exr:varp-lines
Qui $L_y = 0$ e $L_v = y'/\sqrt{1 + y'^2}$. L'equazione è $\frac{d}{dx}\big(y'/\sqrt{1 + y'^2}\big) = 0$. La funzione $w/\sqrt{1 + w^2}$ è strettamente crescente in $w$, con derivata $(1 + w^2)^{-3/2}$. Quindi $y'/\sqrt{1 + y'^2}$ è costante esattamente quando $y'$ è una costante $m$, cioè quando $y = mx + c$.
:::

::: solution exr:varp-oscillator-equation
$L_v = x'$ e $L_x = -x$, quindi l'equazione è $x'' = -x$. Il primo integrale è $x' \cdot x' - L = \frac12 x'^2 + \frac12 x^2$, l'energia. Le soluzioni con $x(0) = 0$ sono $x = c\sin t$, e $x(T) = c\sin T$. Se $T$ non è un multiplo di $\pi$, esiste esattamente una curva stazionaria, $\sin t/\sin T$. Se $T = k\pi$ con $k \ge 1$, allora $x(T) = 0$ per ogni $c$, e non ce ne è nessuna.
:::

::: solution exr:varp-beltrami
Lungo la curva di classe $C^2$ $q$ le funzioni $L_v$ e $L$ sono $C^1$ in $t$. Poiché $L$ non dipende da $t$, la regola della catena dà $\frac{d}{dt}L = L_q \cdot q' + L_v \cdot q''$. Quindi
$$ \frac{d}{dt}\big(q' \cdot L_v - L\big) = q'' \cdot L_v + q' \cdot \frac{d}{dt}L_v - L_q \cdot q' - L_v \cdot q'' = q' \cdot \Big(\frac{d}{dt}L_v - L_q\Big) . $$
Se $q$ risolve l'equazione di Euleroo-Lagrange, il secondo membro è $0$ e il primo membro è la derivata di una costante.

Viceversa, poni $n = 1$ e supponi che valga il primo integrale. Il prodotto di $q'$ e la funzione continua $f = \frac{d}{dt}L_v - L_q$ è $0$. Quindi $f(t) = 0$ in ogni $t$ con $q'(t) \ne 0$. Questi punti appartengono a ogni sottointervallo, quindi sono densi, e per continuità $f = 0$.
:::

::: solution exr:varp-total-derivative
Lungo una curva di classe $C^1$ $q$ il termine aggiunto è $\frac{d}{dt}F(q(t), t)$. Quindi i funzionali soddisfano $\tilde{S}(q) = S(q) + F(q(b), b) - F(q(a), a)$. In una variazione con estremi fissi gli ultimi due termini non cambiano. Quindi $\tilde{S}(q_s)$ e $S(q_s)$ hanno la stessa derivata in $s = 0$, e le stesse curve sono stazionarie. Il termine aggiunto $\sum_i F_{q^i}v^i + F_t$ è $C^1$, quindi $\tilde{L}$ è una lagrangiana nel senso della @def:varp-functional.
:::

::: solution exr:varp-catenary
Sia $D = \sqrt{1 + y'^2}$. Allora $L_y = D$ e $L_v = yy'/D$. Poiché $\frac{d}{dx}(y'/D) = y''/D^3$, l'equazione è
$$ \frac{y'^2}{D} + \frac{y\,y''}{D^3} = D . $$
Moltiplica per $D^3$: $y'^2D^2 + y\,y'' = D^4$. Poiché $D^4 - y'^2D^2 = D^2(D^2 - y'^2) = D^2$, ottieni $y\,y'' = 1 + y'^2$. Tutti i passaggi sono invertibili.

La catenaria $y = c\cosh((x - x_0)/c)$ ha $y' = \sinh((x - x_0)/c)$ e $y'' = \frac1c\cosh((x - x_0)/c)$. Quindi $y\,y'' = \cosh^2((x - x_0)/c) = 1 + y'^2$.

Ora sia $y$ una soluzione qualsiasi e prendi un punto $x_1$ con $y(x_1) = y_1 > 0$ e $y'(x_1) = m$. Poni $c = y_1/\sqrt{1 + m^2}$ e scegli $x_0$ tale che $\sinh((x_1 - x_0)/c) = m$. La catenaria con queste costanti ha in $x_1$ pendenza $m$ e valore $c\sqrt{1 + m^2} = y_1$. L'equazione $y'' = (1 + y'^2)/y$ ha il secondo membro regolare per $y > 0$. Per il @thm:exu-picard-lindelof due soluzioni con gli stessi valori iniziali coincidono sul loro intervallo comune. Quindi $y$ è un pezzo di questa catenaria.
:::

::: solution exr:varp-half-circles
Sia $D = \sqrt{1 + y'^2}$ e $L = D/y$. Allora $L_v = y'/(yD)$ e $L_y = -D/y^2$. L'equazione è
$$ \frac{y''}{yD^3} - \frac{y'^2}{y^2D} = -\frac{D}{y^2} . $$
Moltiplica per $y^2D^3$. Poiché $D^4 - y'^2D^2 = D^2$, essa diventa $y\,y'' = -(1 + y'^2)$.

Sulla semicirconferenza $y = \sqrt{R^2 - (x - x_0)^2}$ si ha $y\,y' = -(x - x_0)$, e un'altra derivata dà $y'^2 + y\,y'' = -1$. Quindi le semicirconferenze con centro sull'asse sono soluzioni. Sia $y$ una soluzione qualsiasi con $y(x_1) = y_1$ e $y'(x_1) = m$. La semicirconferenza con $x_0 = x_1 + y_1m$ e $R = y_1\sqrt{1 + m^2}$ ha gli stessi valori in $x_1$. L'equazione $y'' = -(1 + y'^2)/y$ è regolare per $y > 0$, quindi per il @thm:exu-picard-lindelof $y$ è un arco di questa semicirconferenza. Non può oltrepassare un estremo, perché lì $y$ sarebbe $0$.
:::

::: solution exr:varp-fundamental
Supponi $f \ne 0$. Per continuità esistono una componente $i$ e un punto $t_0$ con $a < t_0 < b$ tali che $f^i(t_0) \ne 0$. Se necessario, cambia il segno di $f$, in modo che $f^i(t_0) = 2\mu > 0$. Per continuità esiste $R > 0$ tale che $[t_0 - R, t_0 + R] \subset (a, b)$ e $f^i(t) \ge \mu$ per $\lvert t - t_0 \rvert \le R$. Sia $\beta(t) = b_{R/2,R}(t - t_0)$ con la funzione a gobba dell'@eq:pou-bump-rn per $n = 1$. Per il @lem:pou-step è liscia con valori in $[0, 1]$, vale $1$ per $\lvert t - t_0 \rvert \le R/2$ e $0$ per $\lvert t - t_0 \rvert \ge R$. Sia $h$ la funzione con componente $h^i = \beta$ e tutte le altre componenti nulle. È liscia e si annulla vicino ad $a$ e $b$. Però
$$ \int_a^b f \cdot h \, dt = \int_{t_0 - R}^{t_0 + R} f^i\beta \, dt \ge \int_{t_0 - R/2}^{t_0 + R/2} \mu \, dt = \mu R > 0 , $$
una contraddizione. Quindi $f = 0$ su $(a, b)$ e, per continuità, su $[a, b]$.
:::

::: solution exr:varp-great-circles
La lagrangiana $L = \sqrt{1 + \sin^2\theta\,\varphi'^2}$ non dipende da $\varphi$. Quindi
$$ L_{\varphi'} = \frac{\sin^2\theta\,\varphi'}{\sqrt{1 + \sin^2\theta\,\varphi'^2}} = k $$
è costante. Se $k = 0$, allora $\varphi$ è costante e la curva sta su un meridiano, in un piano passante per il centro. Sia $k \ne 0$. Una riflessione $\varphi \to -\varphi$ cambia il segno di $k$, quindi supponi $k > 0$. La formula dà $k < \sin\theta \le 1$ lungo la curva. Risolvendo per $\varphi' > 0$ si ottiene
$$ \varphi' = \frac{k}{\sin\theta\sqrt{\sin^2\theta - k^2}} . $$
Poni $w = \cot\theta$, così $dw/d\theta = -1/\sin^2\theta$ e $\sin^2\theta = 1/(1 + w^2)$. Allora
$$ \frac{d\varphi}{dw} = -\frac{k\sin\theta}{\sqrt{\sin^2\theta - k^2}} = -\frac{k}{\sqrt{1 - k^2 - k^2w^2}} . $$
Questa è la derivata di $\arccos(w/A)$ con $A = \sqrt{1 - k^2}/k$. Quindi $\varphi - \varphi_0 = \arccos(w/A)$, cioè $\cot\theta = A\cos(\varphi - \varphi_0)$. Moltiplica per $\sin\theta$. Con $x = \sin\theta\cos\varphi$, $y = \sin\theta\sin\varphi$ e $z = \cos\theta$ si ottiene
$$ z = A(x\cos\varphi_0 + y\sin\varphi_0) , $$
cioè l'equazione di un piano passante per il centro.
:::

::: solution exr:varp-tautochrone
Per la conservazione dell'energia la velocità al parametro $\theta$ è $\sqrt{2g(y(\theta) - y(\theta_0))} = \sqrt{2gr(\cos\theta_0 - \cos\theta)}$. L'elemento di lunghezza è $r\sqrt{2(1 - \cos\theta)} \, d\theta$. Quindi il tempo è
$$ T = \sqrt{\frac rg}\int_{\theta_0}^\pi \sqrt{\frac{1 - \cos\theta}{\cos\theta_0 - \cos\theta}} \, d\theta . $$
Sia $w = \cos(\theta/2)$ e $w_0 = \cos(\theta_0/2) \in (0, 1]$. Allora $1 - \cos\theta = 2\sin^2(\theta/2)$, $\cos\theta_0 - \cos\theta = 2(w_0^2 - w^2)$ e $dw = -\frac12\sin(\theta/2) \, d\theta$. Su $[\theta_0 + \delta, \pi]$ la sostituzione dà $2\int_0^{w_1} dw/\sqrt{w_0^2 - w^2} = 2\arcsin(w_1/w_0)$, con $w_1 = \cos((\theta_0 + \delta)/2)$. Per $\delta \to 0$, $w_1 \to w_0$ e il valore tende a $\pi$. Quindi l'integrale improprio converge, e $T = \pi\sqrt{r/g}$ per ogni $\theta_0$. Per $r = 1$ e $g = 9.81$ ottieni $1.00303$ s. Huygens dimostrò questa proprietà della cicloide e la usò per il suo orologio a pendolo.
:::

::: solution exr:varp-snell
Il tempo è
$$ T(x) = \frac{\sqrt{x^2 + a^2}}{v_1} + \frac{\sqrt{(d - x)^2 + b^2}}{v_2} . $$
La funzione $\sqrt{x^2 + a^2}$ ha derivata seconda $a^2(x^2 + a^2)^{-3/2} > 0$, e lo stesso vale per il secondo termine. Quindi $T'' > 0$ e $T'$ è strettamente crescente su $\mathbb{R}$. Ora
$$ T'(x) = \frac{1}{v_1}\frac{x}{\sqrt{x^2 + a^2}} - \frac{1}{v_2}\frac{d - x}{\sqrt{(d - x)^2 + b^2}} , $$
Quindi $T'(0) < 0 < T'(d)$. Per il teorema dei valori intermedi $T'$ ha uno zero $x^*$ in $(0, d)$, e uno solo. Poiché $T' < 0$ a sinistra di $x^*$ e $T' > 0$ a destra, $x^*$ è l'unico minimo. Le due frazioni in $T'(x^*)$ sono $\sin\alpha_1$ e $\sin\alpha_2$, il che dà l'@eq:varp-snell.
:::

::: solution exr:varp-short-minimum
*Passo 1.* Sia $c_k = \cos\frac{k\pi t}{T}$ e $s_k = \sin\frac{k\pi t}{T}$ per $k \ge 1$. Nello spazio delle funzioni continue su $[0, T]$ con il prodotto interno $\int_0^T fg \, dt$, le funzioni $\sqrt{2/T}\,c_k$ formano una lista ortonormale, e così anche le $\sqrt{2/T}\,s_k$. Poiché $h(0) = h(T) = 0$, l'integrazione per parti dà
$$ \frac2T\int_0^T h'c_k \, dt = \frac2T \cdot \frac{k\pi}{T}\int_0^T h\,s_k \, dt = \frac{k\pi}{T}\,b_k . $$
La disuguaglianza di Bessel per $h'$ dà $\frac T2\sum_{k \le N} \frac{k^2\pi^2}{T^2}b_k^2 \le \int_0^T h'^2 \, dt$ per ogni $N$, e quindi anche per la serie infinita.

*Passo 2.* Estendi $h$ a $[-T, T]$ come funzione dispari e poi a $\mathbb{R}$ con periodo $2T$. L'estensione è continua, poiché $h(0) = h(T) = 0$. Sia $\varepsilon > 0$. Dopo un cambio di scala, il @cor:sw-trigonometric fornisce un polinomio trigonometrico reale $P$ di periodo $2T$ con $\lvert h - P \rvert < \varepsilon$. La parte dispari $\frac12(P(t) - P(-t))$ è una combinazione lineare di $s_1, \dots, s_N$ per qualche $N$. È anch'essa più vicina a $h$ di $\varepsilon$, poiché $h$ è dispari. Tra le combinazioni lineari di $s_1, \dots, s_N$, la proiezione ortogonale $\sum_{k \le N} b_ks_k$ è quella più vicina a $h$ nella norma del prodotto interno. Quindi
$$ 0 \le \int_0^T h^2 \, dt - \frac T2\sum_{k \le N} b_k^2 = \int_0^T \Big( h - \sum_{k \le N} b_ks_k \Big)^2 dt \le \varepsilon^2T . $$
Poiché $\varepsilon$ è arbitrario, $\int_0^T h^2 \, dt = \frac T2\sum_{k \ge 1} b_k^2$.

*Passo 3.* I due passaggi danno
$$ \int_0^T h'^2 \, dt \ge \frac T2\sum_{k \ge 1}\frac{k^2\pi^2}{T^2}b_k^2 \ge \frac{\pi^2}{T^2}\int_0^T h^2 \, dt . $$
Quindi $I(h) \ge (1 - T^2/\pi^2)\int_0^T h'^2 \, dt$ per ogni $T$.

Sia $T < \pi$. Se $h \ne 0$, allora $h$ non è costante, poiché $h(0) = 0$. Quindi $\int h'^2 \, dt > 0$ e $I(h) > 0$. Per l'@eq:varp-second-variation il moto ha l'azione minima, e nessuna altra curva ha questa azione.

Sia $T = \pi$. Allora $I(h) \ge \frac\pi2\sum_k (k^2 - 1)b_k^2 \ge 0$. Se $I(h) = 0$, allora $b_k = 0$ per $k \ge 2$. Per il passo 2, $\int_0^\pi (h - b_1\sin t)^2 \, dt = 0$, quindi $h = b_1\sin t$. Viceversa, $I(c\sin t) = c^2\int_0^\pi \cos 2t \, dt = 0$.

Sia $T > \pi$. Per $h = s_k$ si ha $I(s_k) = \frac T2\big(\frac{k^2\pi^2}{T^2} - 1\big)$. Questo è negativo per $k = 1$ e positivo per $k > T/\pi$. Poiché $I(\eta h) = \eta^2I(h)$, le curve $x + \eta s_k$, vicine a $x$ quanto si vuole, hanno un'azione minore, mentre le altre hanno un'azione maggiore.
:::

::: solution exr:varp-hamilton-principle
Sia $\gamma$ un moto e $\gamma_s$ una variazione con estremi fissi. Il suo campo $h(t) = \partial_s\gamma_s(t)|_{s=0}$ è un vettore tangente a $Q$ in $\gamma(t)$. La curva $\gamma$ è coperta da domini di carte aperte. Per compattezza esistono suddivisioni $a = t_0 < \dots < t_k = b$ tali che $\gamma([t_{i-1}, t_i])$ sta nel dominio di una carta $q_{(i)}$. Ancora per compattezza, $\gamma_s([t_{i-1}, t_i])$ sta nello stesso dominio per $\lvert s \rvert$ sufficientemente piccolo. In questa carta usa il @thm:varp-first-variation su $[t_{i-1}, t_i]$. Poiché $\gamma$ risolve le equazioni di Lagrange, l'integrale nell'@eq:varp-first-variation-parts è $0$. Quindi
$$ \frac{d}{ds}S(\gamma_s)\Big|_{s=0} = \sum_{i=1}^k \big[ L_v \cdot h \big]_{t_{i-1}}^{t_i} , $$
dove $L_v \cdot h$ è calcolato nella $i$-esima carta. Ma
$$ L_v \cdot h = \frac{d}{d\eta}L\big(\gamma(t), \gamma'(t) + \eta\,h(t), t\big)\Big|_{\eta=0} . $$
Il secondo membro usa solo lo spazio vettoriale $T_{\gamma(t)}Q$, quindi ha lo stesso valore in ogni carta. I termini in $t_1, \dots, t_{k-1}$ si cancellano e $h(a) = h(b) = 0$. La derivata è $0$.

Viceversa, supponi che $\gamma$ sia stazionaria e sia $q$ una carta il cui dominio contiene $\gamma([c, d])$ con $a \le c < d \le b$. Sia $h \colon [c, d] \to \mathbb{R}^n$ liscia e nulla vicino a $c$ e $d$. Nella carta poni $\gamma_s = q + sh$ su $[c, d]$ e $\gamma_s = \gamma$ all'esterno. Per $\lvert s \rvert$ piccolo questa è una variazione con estremi fissi. Per il @thm:varp-first-variation, $\int_c^d (L_q - \frac{d}{dt}L_v) \cdot h \, dt = 0$. Per il @lem:varp-fundamental, $\gamma$ risolve le equazioni di Lagrange su $[c, d]$ nella carta $q$. Ogni istante appartiene a un simile intervallo, per ogni carta che $\gamma$ incontra. Quindi $\gamma$ è un moto.
:::

::: solution exr:varp-jacobi-metric
Sia $\gamma_s$ una variazione di $\gamma$ con estremi fissi. Poiché $U(\gamma) < E$ sull'intervallo compatto $[a, b]$, le curve $\gamma_s$ restano in $Q_E$ per $\lvert s \rvert$ piccolo. La condizione sull'energia dice che $\lvert\gamma'\rvert_g^2 = 2(E - U(\gamma)) > 0$, quindi $\gamma$ è regolare, e $\gamma_s$ è regolare per $\lvert s \rvert$ piccolo. Quindi $A = \sqrt{2(E - U(\gamma_s))}$ e $B = \lvert\gamma_s'\rvert_g$ sono funzioni lisce positive di $(s, t)$, e $A = B$ in $s = 0$. La lunghezza di $\gamma_s$ rispetto a $g_E$ è $\int_a^b AB \, dt$. L'azione è
$$ S(\gamma_s) = \int_a^b \big( \tfrac12B^2 - U(\gamma_s) \big) \, dt = \int_a^b \tfrac12(A^2 + B^2) \, dt - E(b - a) . $$
In $s = 0$,
$$ \partial_s(AB) = B\,\partial_sA + A\,\partial_sB = A\,\partial_sA + B\,\partial_sB = \partial_s\big( \tfrac12(A^2 + B^2) \big) . $$
Quindi la lunghezza rispetto a $g_E$ e l'azione hanno la stessa derivata in $s = 0$, per ogni variazione. Una si annulla per tutte le variazioni esattamente quando si annulla l'altra. Per il @thm:varp-hamilton-principle questo è l'enunciato da dimostrare.
:::

::: solution exr:varp-isoperimetric-circle
1. Una curva regolare non è stazionaria per la lunghezza. Per l'@ex:varp-lines una curva stazionaria è un segmento percorso in una direzione, e i suoi due estremi sono diversi. Quindi la @prop:varp-isoperimetric si applica con $L = y\,v_x$ e $K = \lvert v \rvert$. Le equazioni sono quelle dell'@eq:varp-dido e, come nell'@ex:varp-semicircle-multiplier, danno $(x - x_0)^2 + (y - y_0)^2 = \lambda^2$. Qui $\lambda \ne 0$, poiché una curva regolare non è un punto. Quindi la curva si muove su una circonferenza. È regolare, quindi la percorre in una direzione. Inizia e finisce in $P$, quindi la percorre interamente una o più volte.
2. Per il @thm:arc-length-parametrization supponi che la curva abbia velocità costante su $[0, 2\pi]$. Siano $P$ e $P'$ i suoi punti nei tempi $0$ e $\pi$. Ruota e sposta il piano in modo che $P$ e $P'$ stiano sull'asse $x$. Questo non cambia l'area orientata. Ogni metà ha lunghezza $\ell/2$ e i suoi estremi sull'asse. Per la @prop:varp-semicircle, per ogni metà $\int y\,x' \, dt \le (\ell/2)^2/(2\pi) = \ell^2/(8\pi)$. La somma è $A \le \ell^2/(4\pi)$.

Supponi valga l'uguaglianza. Allora vale per tutte e due le metà, e ognuna è una semicirconferenza con gli estremi sull'asse, percorsa in senso orario, di lunghezza $\ell/2$ e quindi di raggio $\ell/(2\pi)$. La prima va da $P$ a $P'$ e la seconda da $P'$ a $P$, quindi tutte e due hanno per diametro $PP'$. Tutte e due sono percorse in senso orario, così una sta sopra l'asse e l'altra sotto. Insieme formano una circonferenza percorsa una volta in senso orario. Viceversa, una simile circonferenza ha $A = \pi R^2$ e $\ell = 2\pi R$, quindi $\ell^2 = 4\pi A$.
:::

::: solution exr:varp-bernoulli
1. A ogni confine tra due strati l'@eq:varp-snell dà $\sin\alpha/v = \sin\alpha'/v'$ con le velocità dei due strati. Con $v = \sqrt{2gy}$ il rapporto $\sin\alpha/\sqrt y$ è lo stesso in tutti gli strati. Al limite chiediamo che per un raggio liscio $\sin\alpha/\sqrt y$ sia costante lungo esso. L'angolo con la verticale ha $\sin\alpha = dx/\sqrt{dx^2 + dy^2} = 1/\sqrt{1 + y'^2}$. La costante è positiva. Scriviamola come $1/\sqrt{2r}$ ed eleviamo al quadrato: $y(1 + y'^2) = 2r$.
2. Mentre il raggio scende, $y' = \sqrt{(2r - y)/y}$, quindi $dx = \sqrt{y/(2r - y)} \, dy$. Con $y = r(1 - \cos\theta)$, $0 < \theta < \pi$,
$$ \sqrt{\frac{y}{2r - y}} = \sqrt{\frac{1 - \cos\theta}{1 + \cos\theta}} = \tan\frac\theta2 , \qquad dx = \tan\frac\theta2 \cdot r\sin\theta \, d\theta = 2r\sin^2\frac\theta2 \, d\theta = r(1 - \cos\theta) \, d\theta . $$
Con $x = 0$ per $\theta = 0$ questo dà $x = r(\theta - \sin\theta)$, la cicloide.
3. Sia $A$ l'origine, sia $B = (a, b)$ con $a, b > 0$, e sia l'arco di raggio $r_0$. Un punto dell'arco appartiene alla retta $AB$ esattamente quando $x/y = a/b$. Nella dimostrazione della parte 2 della @prop:varp-brachistochrone abbiamo visto che questo vale per esattamente un $\theta_1 \in (0, 2\pi)$. Quindi esiste esattamente un punto $Q$, con distanza $AQ > 0$. Un riscalamento per $\rho = AB/AQ$ da $A$ porta $Q$ in $B$. Trasforma l'arco di raggio $r_0$ nell'arco di raggio $\rho r_0$ da $A$, poiché tutte e due le coordinate sono proporzionali al raggio. Quindi l'arco riscalato è la cicloide della parte 2 della proposizione, e per la parte 3 è la brachistocrona tra i grafici.
4. Non dimostra la parte 3. La legge della rifrazione è una condizione perché un cammino sia stazionario, e vale per un raggio liscio solo dopo un passaggio limite che richiede una dimostrazione. Quindi l'argomento trova l'unico candidato. Che la cicloide sia più veloce di ogni altro grafico è un enunciato distinto, e la @prop:varp-brachistochrone lo dimostra per convessità.
:::

::: solution exr:varp-euler
1. L'elemento di lunghezza è $\sqrt{r^2 + r'^2} \, d\theta$, quindi l'integrale è $\int v(r)\sqrt{r^2 + r'^2} \, d\theta$. La sua lagrangiana non dipende da $\theta$. Il primo integrale è
$$ r'\,\frac{v\,r'}{\sqrt{r^2 + r'^2}} - v\sqrt{r^2 + r'^2} = -\frac{v\,r^2}{\sqrt{r^2 + r'^2}} . $$
Quindi $v\,r^2/\sqrt{r^2 + r'^2} = C$ è costante.
2. In un punto dell'orbita i versori $\mathbf{e}_r$ e $\mathbf{e}_\theta$ danno la direzione tangente $(r'\mathbf{e}_r + r\mathbf{e}_\theta)/\sqrt{r^2 + r'^2}$. La posizione è $r\mathbf{e}_r$. La distanza dal centro alla tangente è la lunghezza della parte di $r\mathbf{e}_r$ normale alla tangente, $P = r \cdot r/\sqrt{r^2 + r'^2}$. Quindi $vP = C$: la velocità è inversamente proporzionale alla distanza dal centro alla tangente. Per una massa unitaria $vP = \lvert\mathbf{x} \times \mathbf{x}'\rvert$ è la lunghezza del momento angolare. Per il @cor:nwtn-areal è il doppio del tasso con cui l'area viene spazzata, quindi il risultato di Eulero è la legge delle aree.
3. Qui $v^2 = 2(E + u)$ con $u = 1/r$. Poiché $r' = -u'/u^2$, si ha $r^2 + r'^2 = (u^2 + u'^2)/u^4$, e la parte 1 diventa $C^2 = v^2/(u^2 + u'^2)$. Quindi
$$ u'^2 + u^2 = \frac{2(E + u)}{C^2} . $$
La derivata è $2u'(u'' + u - 1/C^2) = 0$. I punti con $u' = 0$ sono isolati, quindi $u'' + u = 1/C^2$ vale ovunque per continuità. Le soluzioni sono $u = \frac{1}{C^2}(1 + e\cos(\theta - \theta_0))$ con $e > 0$, cioè
$$ r = \frac{C^2}{1 + e\cos(\theta - \theta_0)} . $$
Queste sono le coniche del @thm:nwtn-kepler-orbit con $p = C^2 = \lvert\mathbf{M}\rvert^2$.
4. Il principio richiede una velocità che dipenda solo dal luogo, come dà la legge dell'energia. Con la resistenza $-kv$ e senza altra forza, $v\,dv/ds = -kv$. Quindi $v = v_0 - ks$, dove $s$ è la lunghezza del percorso che il corpo ha coperto. La velocità in un punto dipende dal percorso per arrivarci. Allora $\int v \, ds$ non è l'integrale di una funzione del luogo e della direzione, e l'energia non è costante. Il @thm:varp-maupertuis non si applica.
:::

::: solution exr:varp-compute
1. Per il pendolo $U = -\cos q$, quindi $U' = \sin q$ e $U'' = \cos q$. La chiamata è `DiscretePath(math.Sin, math.Cos, 0, 1, 2, n)`. Non dà pivot negativi, e dà i valori

| $n$ | $q(1)$ | $v_h$ |
   | --- | --- | --- |
   | $20$ | $0.844864$ | $0.995157$ |
   | $200$ | $0.844489$ | $0.996138$ |

2. Sia $F(v)$ uguale a `Shoot(math.Sin, 0, v, 2, 2000)` meno $1$. La bisezione tra $0.5$ e $1.9$ dà $v = 0.996148$ e il moto ha $q(1) = 0.844485$. Gli errori di $q(1)$ sono $3.8 \cdot 10^{-4}$ e $3.8 \cdot 10^{-6}$ e quelli di $v_h$ sono $9.9 \cdot 10^{-4}$ e $9.9 \cdot 10^{-6}$. Tutti e due diventano circa $100$ volte più piccoli quando $n$ diventa $10$ volte più grande, come per un errore dell'ordine di $h^2$.
3. Sia $q$ il moto e $\eta \ne 0$ una funzione di classe $C^1$ con $\eta(0) = \eta(2) = 0$. Poiché $U'' = \cos q \le 1$, il teorema di Taylor dà $U(q + \eta) \le U(q) + U'(q)\eta + \frac12\eta^2$. Il termine $\int (q'\eta' - U'(q)\eta) \, dt$ è nullo, poiché $q$ è un moto. Quindi
$$ S(q + \eta) - S(q) \ge \tfrac12\int_0^2 (\eta'^2 - \eta^2) \, dt > 0 $$
per la parte 1 della @prop:varp-short-minimum, poiché $2 < \pi$. Quindi il moto è l'unica curva con azione minima e esiste un solo moto con questi estremi.
:::

::: solution exr:varp-lean-stationary
La derivata di una funzione reale in un minimo locale è $0$, e `hmin.hasDerivAt_eq_zero` afferma questo fatto per `HasDerivAt`.

```lean
example {E : Type*} [AddCommGroup E] [Module ℝ E]
    (S : E → ℝ) (q h : E) (d : ℝ)
    (hmin : IsLocalMin (fun s : ℝ => S (q + s • h)) 0)
    (hd : HasDerivAt (fun s : ℝ => S (q + s • h)) d 0) :
    d = 0 :=
  hmin.hasDerivAt_eq_zero hd
```
:::
