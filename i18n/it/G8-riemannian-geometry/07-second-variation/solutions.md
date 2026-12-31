---
title: Soluzioni
source: content/G8-riemannian-geometry/07-second-variation/solutions.md
source_hash: "363a1194"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:svar-opening
1. Per $L = 2$ ottieni $\frac12 (\frac{\pi^2}{4} - 1) = 0.7337$, mentre per $L = 2\pi$ si ha $\frac{\pi}{2} (\frac14 - 1) = -1.1781$.
2. Lo stesso calcolo dà $\frac{\varepsilon^2 L}{4} \big( \frac{4\pi^2}{L^2} - 1 \big)$. La spinta accorcia l'arco per $L > 2\pi$.
3. La lunghezza è $\int_0^L \sqrt{1 + u'^2} \, dt = L + \frac{\varepsilon^2 \pi^2}{4L} + O(\varepsilon^4)$. Non c'è un termine negativo.
:::

::: answer chk:svar-second
1. Qui $R = 0$ e $I(V, V) = \int_0^L \frac{\pi^2}{L^2} \cos^2 \frac{\pi t}{L} \, dt = \frac{\pi^2}{2L}$, e $\ell = 1$.
2. Vale $V^\perp = 0$, quindi la variazione seconda della lunghezza è $0$. Per l'energia è $I(V, V) = \ell^2 \int_a^b \varphi'^2 \, dt$, dove $\ell$ è la velocità.
3. La circonferenza $A$ è totalmente geodetica e $V$ è $0$ all'estremo $b$. Quindi i termini agli estremi sono $0$ e la variazione seconda è $\int_0^b \big( \frac{\pi^2}{4b^2} \sin^2 \frac{\pi t}{2b} - \cos^2 \frac{\pi t}{2b} \big) dt = \frac{b}{2} \big( \frac{\pi^2}{4b^2} - 1 \big)$. È negativa per $b > \frac{\pi}{2}$, cioè oltre il polo di $A$.
:::

::: answer chk:svar-jacobi
1. $w = tE$ e $J = tE$. Quindi $I(V, V) = \int_0^1 4t^2 \, dt = \frac43$ e $I(J, J) = 1$.
2. No. Il primo punto coniugato si trova alla lunghezza $\frac{\pi}{2} = 1.5708 < 1.6$ (@ex:jac-cpn), quindi il @thm:svar-jacobi si applica.
3. Sì, come sul cilindro. No: non ci sono punti coniugati (@prop:jac-nonpositive), quindi per la @prop:svar-near è minima tra le curve vicine.
:::

::: answer chk:svar-index
1. È $0$ in $\mathbb{R}^n$. In $S^2 \times \mathbb{R}$ i punti coniugati sono in $\pi$, $2\pi$ e $3\pi < 10$. Ognuno ha molteplicità $1$, perché la direzione di $\mathbb{R}$ dà i campi $tE$ privi di zeri. Quindi l'indice è $3$.
2. L'unico punto coniugato interno è in $\pi$, quindi l'indice è $3$. L'estremo è coniugato con molteplicità $3$, che è la dimensione del nucleo.
3. Nel passo a sinistra di $t_*$, con $t_* = b$: l'indice in $t_*$ è lo stesso che poco prima. Il nucleo in $t_*$ conta solo per $t > t_*$.
:::

::: answer chk:svar-cut
1. $c(\xi) = \infty$ per ogni $\xi$, e $\operatorname{Cut}(p) = \emptyset$, poiché tutte le geodetiche sono minime.
2. I segmenti da $0$ a $(\frac12, 0)$ e a $(-\frac12, 0)$. Insieme formano la circonferenza $x_2 = 0$, una geodetica chiusa di lunghezza $1$.
3. Ogni punto di taglio di $p$ è coniugato a $p$ lungo ogni geodetica minima, quindi l'ipotesi non è soddisfatta. Inoltre esistono più di due geodetiche minime.
:::

::: answer chk:svar-bonnet-myers
1. Da $3k = 12$ ottieni $k = 4$, e $\operatorname{diam} M \le \frac{\pi}{2}$.
2. Per $n = 1$ si ha $\operatorname{Ric} = 0$, quindi l'@eq:svar-ric-bound vale per ogni $k$. Ma $\mathbb{R}$ è completa e non compatta.
3. Non esiste alcun $k > 0$ con l'@eq:svar-ric-bound, poiché $\operatorname{Ric}(v, v) = 0$ per $v$ nella direzione di $\mathbb{R}$.
:::

::: answer chk:svar-sharp
1. Qui $\operatorname{Ric} = \frac14 g$ e $n = 4$, quindi $k = \frac{1}{12}$. Il limite è $\pi \sqrt{12} = 10.883$ e il diametro è $2\pi \sqrt2 = 8.886$.
2. Sui versori il valore minimo di $\operatorname{Ric}$ è $1$, sul fattore $S^2$. Poiché $n = 5$, il valore massimo possibile di $k$ è $\frac14$.
3. Il gruppo è abeliano, quindi il suo centro è tutto il toro, che è infinito.
:::

::: answer chk:svar-synge
1. Vale $K = 0$, quindi $I(E, E) = 0$. I lacci paralleli hanno tutti la stessa lunghezza.
2. Su $S^n$ è l'identità: i vettori costanti di $\mathbb{R}^{n+1}$ ortogonali al piano della circonferenza sono campi paralleli. La geodetica chiusa minima di $\mathbb{R}P^n$ si solleva a una semicirconferenza da $x$ a $-x$. Il vettore $e$ in $-x$ e il vettore $-e$ in $x$ hanno la stessa immagine. Quindi $Q = -1$.
3. No, per il @thm:svar-frankel, se le superfici sono compatte e regolari e $M$ è connessa: $2 + 2 \ge 4$.
:::

::: answer chk:svar-computing
1. Il campo cresce linearmente da $0$ a $1$ e poi ritorna a $0$. Quindi $\int |V'|^2 \, dt = \frac{4}{L}$ e $\int |V|^2 \, dt = \frac{L}{3}$. Quindi $I(V, V) = \frac{4}{L} - \frac{L}{3} < 0$ per $L > 2\sqrt3 = 3.4641$. Il limite esatto è $\pi$.
2. Tutte le geodetiche da $p$ si incontrano in $-p$ dopo una lunghezza $\pi$. Quindi $F(\alpha, \pi) = F(\beta, \pi)$ per ogni $\beta$. La soluzione non è isolata e la derivata nella direzione di $\beta$ lì è $0$. Le equazioni del metodo di Newton non hanno soluzione unica.
3. Il punto iniziale è lontano dalla geodetica più breve. Il metodo di Newton può fallire, oppure può trovare un'altra geodetica che non è più breve. Allora il programma non vede nessuna geodetica più breve e $c$ risulta troppo grande.
:::

## Esercizi

::: solution exr:svar-length-four
Per l'@eq:svar-sphere-length la variazione è $\big( \frac{\pi^2}{16} - 1 \big) \varepsilon^2 = -0.383150 \cdot 0.01 = -0.003832$. La variazione esatta è $3.996175 - 4 = -0.003825$. La differenza $7 \cdot 10^{-6}$ è dell'ordine di $\varepsilon^4 = 10^{-4}$, a meno di un piccolo fattore.
:::

::: solution exr:svar-sphere-radius
Tutte le curvature sezionali sono $\frac{1}{r^2}$, quindi $\operatorname{Ric}(v, v) = \frac{n-1}{r^2} |v|^2$ e $k = \frac{1}{r^2}$. Il limite è $\pi r$. Questa è la distanza di due punti antipodali, quindi è uguale al diametro.
:::

::: solution exr:svar-index-seven
Qui $n - 1 = 3$. I punti coniugati interni sono $\pi$ e $2\pi$, poiché $2\pi < 7 < 3\pi$. Quindi l'indice è $6$. Un indice di almeno $10$ richiede quattro punti coniugati interni, quindi $L > 4\pi = 12.566$. Allora l'indice è almeno $12$. Per $3\pi < L \le 4\pi$ è $9$.
:::

::: solution exr:svar-which
I gruppi $\pi_1(S^1 \times S^3) \cong \mathbb{Z}$ e $\pi_1(T^3) \cong \mathbb{Z}^3$ sono infiniti. Quindi per il @cor:svar-betti queste due varietà compatte non ammettono una metrica così. Il prodotto delle metriche rotonde su $S^2 \times S^2$ ha $\operatorname{Ric} = g$ (@ex:rcur-einstein-product).
:::

::: solution exr:svar-surface
1. Il campo $V$ è ortogonale a $\gamma'$, $\ell = 1$ e gli estremi sono fissi. Vale $V' = f'E$ e $\langle R_\gamma V, V \rangle = f^2 K$, poiché $E, \gamma'$ è una base ortonormale del piano tangente. Quindi l'@eq:svar-length dà l'enunciato.
2. I campi di Jacobi lungo l'equatore con $J(0) = 0$ sono i multipli di $\sin\frac{t}{c} \, E$ (@ex:jac-spheroid). Il primo punto coniugato si trova alla lunghezza $c\pi$. Quindi un arco è minimo tra le curve vicine per una lunghezza minore di $c\pi$ (@prop:svar-near) e non lo è per una lunghezza maggiore di $c\pi$ (@thm:svar-jacobi).

Per $c < 1$ il semiequatore ha lunghezza $\pi > c\pi$, quindi non è minimo. Per $c \ge 1$ è minimo. Infatti l'applicazione $(x, y, z) \mapsto (x, y, \frac{z}{c})$ dallo sferoide alla sfera non allunga alcuna curva. Quindi la distanza di due punti antipodali dell'equatore è almeno la loro distanza $\pi$ sulla sfera. Quindi la risposta è $c < 1$.
:::

::: solution exr:svar-cut-examples
*Cilindro.* Prendi circonferenze di lunghezza $2\pi$ e $p = (0, 0)$, con un angolo $\theta$ e un'altezza $h$. La distanza da $p$ a $(\theta, h)$ con $|\theta| \le \pi$ è $\sqrt{\theta^2 + h^2}$. La geodetica $t(\cos\beta, \sin\beta)$ è minima esattamente finché $t|\cos\beta| \le \pi$. Quindi $\operatorname{Cut}(p)$ è la retta $\theta = \pi$ opposta a $p$, e $c = \infty$ nelle due direzioni verticali. Il resto è la striscia $(-\pi, \pi) \times \mathbb{R}$, che è diffeomorfa a $\mathbb{R}^2$.

*Piano proiettivo.* Le geodetiche sono le immagini delle circonferenze massime. Per un punto all'angolo $t \le \pi$ da $x$ sulla sfera la distanza delle immagini è $\min(t, \pi - t)$. Quindi $c = \frac{\pi}{2}$ in ogni direzione. Il luogo di taglio è l'immagine della circonferenza massima ortogonale a $x$, una retta proiettiva. Il resto è l'immagine di un emisfero aperto, un disco aperto.
:::

::: solution exr:svar-cut-symmetric
Sia $\ell = c(\xi)$, $\gamma = \gamma_\xi$ e $q = \gamma(\ell)$, e sia $\sigma(t) = \gamma(\ell - t)$ la geodetica invertita a partire da $q$. La geodetica $\gamma$ è minima da $p$ a $q$, quindi $\sigma$ è minima da $q$ a $p$. Quindi la sua distanza di taglio è almeno $\ell$. Per la parte 1 del @thm:svar-cut-characterization ci sono due casi.

- $q$ è coniugato a $p$ lungo $\gamma$. Allora $p$ è coniugato a $q$ lungo $\sigma$ (@exr:jac-conjugate-symmetric).
- Esiste una seconda geodetica minima da $p$ a $q$. Invertita, è una geodetica di lunghezza $\ell$ da $q$ a $p$ diversa da $\sigma$.

In tutti e due i casi la parte 2 del teorema, applicata in $q$, mostra che la distanza di taglio lungo $\sigma$ è al più $\ell$. Quindi è $\ell$, e $p = \sigma(\ell)$ è il punto di taglio.
:::

::: solution exr:svar-quotients
Sia $M = S^n/\Gamma$ con la metrica che rende $\pi \colon S^n \to M$ un'isometria locale. Ha $K = 1$, quindi $\operatorname{diam} M \le \pi$. Poiché $M$ è compatta, esistono $x, y \in S^n$ tali che $d(\pi(x), \pi(y)) = \operatorname{diam} M$. La proiezione di una curva minima da $x$ a $\tau y$ ha la stessa lunghezza, per ogni $\tau \in \Gamma$. Quindi $d(x, \tau y) \ge \operatorname{diam} M$.

Supponi che $\operatorname{diam} M = \pi$. Allora $d(x, \tau y) = \pi$, quindi $\tau y = -x$ per ogni $\tau \in \Gamma$. Per $\tau = 1$ si ha $y = -x$. Quindi $\tau y = y$ per ogni $\tau$ e $\Gamma$ ha un solo elemento. Questa è una contraddizione. Quindi $\operatorname{diam} M < \pi$.
:::

::: solution exr:svar-two-closed
Siano $\alpha$ e $\beta$ le geodetiche chiuse e supponi che le loro immagini siano disgiunte. Le immagini sono compatte, quindi esiste una coppia $p = \alpha(u)$, $q = \beta(v)$ con la distanza minima $\ell > 0$. Sia $\gamma \colon [0, \ell] \to M$ una geodetica minima di velocità unitaria da $p$ a $q$ (per il @thm:hori-hopf-rinow).

Sia $A$ l'immagine di un breve pezzo di $\alpha$ attorno a $u$, e $B$ l'immagine di un breve pezzo di $\beta$ attorno a $v$. Sono curve regolari e totalmente geodetiche. Nessuna curva da $A$ a $B$ è più corta di $\ell$. Quindi $\gamma$ è ortogonale a tutte e due (@cor:rgeo-perpendicular). Sia $E$ un campo unitario parallelo lungo $\gamma$ con $E \perp \gamma'$. La dimensione è $2$, quindi $E(0)$ è tangente ad $A$ e $E(\ell)$ è tangente a $B$. Quindi per $s$ piccolo le curve $c_s(t) = \exp(sE(t))$ vanno da $A$ a $B$. Come nella dimostrazione del @thm:svar-frankel, la variazione prima della lunghezza è $0$ e la seconda è $-\int_0^\ell K \, dt < 0$. Quindi $c_s$ è più corta di $\ell$ per $s \ne 0$ piccolo. Questa è una contraddizione.
:::

::: solution exr:svar-ricci-decay
Supponi che $M$ non sia compatta. Per la @prop:hori-ray esiste una semiretta $\gamma$ da $p$, cioè una geodetica di velocità unitaria con $d(\gamma(s), \gamma(t)) = |s - t|$. Quindi il punto $\gamma(t)$ ha distanza $t$ da $p$.

Scegli $\alpha > 0$ con $\alpha^2 + \frac14 < c$. Sia $a = r_0$, $b = a e^{\pi/\alpha}$ e $f(t) = \sqrt{t} \sin(\alpha \log\frac{t}{a})$. Allora $f(a) = f(b) = 0$. La funzione $f$ è la parte immaginaria di $\sqrt{a}$ per $\sqrt{t/a} \, e^{i\alpha \log(t/a)} = (t/a)^\mu$ con $\mu = \frac12 + i\alpha$, e $\mu(\mu - 1) = -(\alpha^2 + \frac14)$. Quindi
$$ f'' = -\Big( \alpha^2 + \frac14 \Big) \frac{f}{t^2} . $$
Siano $E_2, \dots, E_n$ campi paralleli lungo $\gamma$ che formano una base ortonormale di $\gamma'(t)^\perp$. Su $[a, b]$ l'integrazione per parti dà
$$ \sum_{i=2}^{n} I(fE_i, fE_i) = \int_a^b \big( (n-1) f'^2 - \operatorname{Ric}(\gamma', \gamma') f^2 \big) dt \le (n-1) \int_a^b \Big( \alpha^2 + \frac14 - c \Big) \frac{f^2}{t^2} \, dt < 0 . $$
Quindi qualche $I(fE_i, fE_i)$ è negativo. Per il @cor:svar-minimum $\gamma$ non è minima da $\gamma(a)$ a $\gamma(b)$. Questo contraddice il fatto che $\gamma$ sia una semiretta.

*Il numero $\frac14$ non basta.* Il paraboloido dell'@ex:svar-paraboloid non è compatto, e $n = 2$, quindi $\operatorname{Ric} = Kg$. Il suo punto più basso $p$ ha distanza $s$ dai punti alla distanza $r$ dall'asse. Vale $s^2 K \ge \frac14$ esattamente quando $2s \ge 1 + r^2$, cioè
$$ \operatorname{arsinh} r \ge 1 + r^2 - r\sqrt{1 + r^2} . $$
Il secondo membro è $\sqrt{1 + r^2} \, (\sqrt{1 + r^2} - r) = \frac{\sqrt{1 + r^2}}{\sqrt{1 + r^2} + r} \le 1$. Quindi la condizione dell'esercizio vale con $c = \frac14$ in tutti i punti con $r \ge \sinh 1$.
:::

::: solution exr:svar-weinstein
Supponi che $\varphi$ non abbia punti fissi. La funzione $x \mapsto d(x, \varphi(x))$ è continua sulla varietà compatta $M$. Ha quindi un valore minimo $\ell > 0$, raggiunto in un punto $p$. Sia $\gamma \colon [0, \ell] \to M$ una geodetica minima di velocità unitaria da $p$ a $\varphi(p)$.

*La velocità.* Mostriamo che $d\varphi_p \gamma'(0) = \gamma'(\ell)$. Sia $x = \gamma(t)$ con $0 < t < \ell$. Segui $\gamma$ da $x$ a $\varphi(p)$, poi segui $\varphi \circ \gamma$ fino a $\varphi(x)$. Questo cammino ha lunghezza $(\ell - t) + t = \ell$. Poiché $d(x, \varphi(x)) \ge \ell$, è una curva minima. Quindi non ha un angolo in $\varphi(p)$ (per il @cor:rgeo-shortest-is-geodesic). Questa è l'affermazione.

*Un campo parallelo.* Sia $P \colon T_pM \to T_{\varphi(p)}M$ il trasporto parallelo lungo $\gamma$. L'applicazione $A = P^{-1} \circ d\varphi_p$ è un'applicazione ortogonale di $T_pM$. Sia $P$ sia $d\varphi_p$ conservano l'orientamento, quindi $\det A = 1$. Per il primo passo $A\gamma'(0) = \gamma'(0)$. Quindi $A$ manda $\gamma'(0)^\perp$ in se stesso con determinante $1$. Questo spazio ha dimensione dispari $n - 1$. Se $1$ non fosse un autovalore su questo spazio, il determinante sarebbe $(-1)^{n-1} = -1$, come nella dimostrazione del @thm:svar-synge. Esiste quindi un autovettore unitario $e \perp \gamma'(0)$ con $Ae = e$. Il campo parallelo $E$ con $E(0) = e$ soddisfa $E(\ell) = Pe = d\varphi_p e$.

*Curve più corte.* Sia $c_s(t) = \exp(sE(t))$ e $x_s = \exp_p(se)$. Allora $c_s$ va da $x_s$ a $\exp(s \, d\varphi_p e) = \varphi(x_s)$. La variazione prima della lunghezza è $0$, poiché $E \perp \gamma'$ e $Z = 0$. Per l'@eq:svar-length la variazione seconda è $-\int_0^\ell K(E, \gamma') \, dt < 0$. Quindi $d(x_s, \varphi(x_s)) < \ell$ per $s \ne 0$ sufficientemente piccolo. Questa è una contraddizione.

*Teorema di Synge.* Sia $M$ compatta, connessa e orientata, con $K > 0$ e $n$ pari. Il suo rivestimento universale $\tilde{M}$ con la metrica della @prop:rmet-covering-metric è compatto, come nella dimostrazione del @cor:svar-finite-group. È orientato con il sollevamento dell'orientamento e ha $K > 0$. Una trasformazione di rivestimento $\tau$ è un'isometria di $\tilde{M}$. Conserva l'orientamento, perché lo fa la proiezione e questa non cambia se la componi con $\tau$. Quindi $\tau$ ha un punto fisso, e quindi $\tau = 1$. Per il @thm:covr-deck-group $\pi_1(M)$ è banale.
:::

::: solution exr:svar-minimal
Siano $A$ e $B$ le ipersuperfici e supponi che $A \cap B = \emptyset$. Come nella dimostrazione del @thm:svar-frankel esiste una geodetica minima $\gamma \colon [0, \ell] \to M$ di velocità unitaria da $p \in A$ a $q \in B$ con $\ell = d(A, B) > 0$. È ortogonale ad $A$ e $B$. Quindi $T_pA = \gamma'(0)^\perp$ e $T_qB = \gamma'(\ell)^\perp$. Siano $E_2, \dots, E_n$ campi paralleli lungo $\gamma$ che formano una base ortonormale di $\gamma'(t)^\perp$. Allora tutti i $E_i(0)$ sono tangenti ad $A$ e tutti i $E_i(\ell)$ sono tangenti a $B$.

*Variazioni.* Fissa $i$. Scegli una curva in $A$ con velocità $E_i(0)$ in $s = 0$, e una curva in $B$ con velocità $E_i(\ell)$. Scrivile per $s$ piccolo come $\exp_p(u(s))$ e $\exp_q(w(s))$. Sia $P_t$ il trasporto parallelo lungo $\gamma$ fino a $\gamma(t)$, e sia
$$ f(s, t) = \exp_{\gamma(t)} \Big( sE_i(t) + \Big(1 - \frac{t}{\ell}\Big) P_t\big( u(s) - sE_i(0) \big) + \frac{t}{\ell} P_t\big( w(s) - sE_i(\ell) \big) \Big) . $$
Le curve $c_s = f(s, \cdot)$ collegano $A$ a $B$. I vettori $u(s) - sE_i(0)$ e $w(s) - sE_i(\ell)$ hanno derivata $0$ in $s = 0$, quindi il campo di variazione è $E_i$.

*La somma.* Vale $L(c_s) \ge \ell = L(c_0)$. Quindi la variazione seconda della lunghezza non è negativa. Per l'@eq:svar-length e l'@eq:svar-ends vale
$$ -\int_0^\ell K(E_i, \gamma') \, dt + \langle \mathrm{II}_B(E_i, E_i), \gamma' \rangle(\ell) - \langle \mathrm{II}_A(E_i, E_i), \gamma' \rangle(0) \ge 0 . $$
La somma di $\mathrm{II}_B(E_i, E_i)$ su $i$ è il vettore curvatura media di $B$ in $q$, che è $0$. Lo stesso vale per $A$ in $p$. Quindi la somma su $i$ è $-\int_0^\ell \operatorname{Ric}(\gamma', \gamma') \, dt \ge 0$. Questo contraddice $\operatorname{Ric} > 0$.
:::

::: solution exr:svar-cpn-index
Per l'@ex:jac-cpn esiste una base dei campi di Jacobi normali con $J(0) = 0$ i cui valori sono ortogonali a ogni istante. Uno ha lunghezza $\frac12 |\sin 2t|$ e due hanno lunghezza $|\sin t|$. Quindi una combinazione si annulla a un istante $t > 0$ esattamente quando si annulla ogni campo che la compone.

- Per $t = \frac{\pi}{2}, \frac{3\pi}{2}, \frac{5\pi}{2}, \dots$ solo il primo campo si annulla. La molteplicità è $1$.
- Per $t = \pi, 2\pi, \dots$ tutti e tre si annullano. La molteplicità è $3$.

Per il @thm:svar-morse-index l'indice di una geodetica di lunghezza $L$ è
$$ \#\{j \ge 1 : j\tfrac{\pi}{2} < L\} + 2 \cdot \#\{j \ge 1 : j\pi < L\} . $$
Per $L = 2$ solo $\frac{\pi}{2} = 1.571$ è interno, e l'indice è $1$. Per $L = 4$ i punti in $\frac{\pi}{2}$ e $\pi = 3.142$ sono interni, mentre $\frac{3\pi}{2} = 4.712$ non lo è. L'indice è $1 + 3 = 4$. Il programma trova gli stessi numeri.
:::

::: solution exr:svar-cut-topology
Per il @thm:svar-cut-domain $c$ è finita e per il @lem:svar-cut-continuous è continua. Sia $e$ la restrizione di $\exp_p$ a $\bar\Omega_p$.

1. L'applicazione $S_p \to M$, $\xi \mapsto \exp_p(c(\xi)\xi)$, è continua e la sua immagine è $\operatorname{Cut}(p)$. Per $n \ge 2$ la sfera $S_p$ è connessa. Quindi $\operatorname{Cut}(p)$ è connesso.
2. Per $x = \exp_p(t\xi) \ne p$ con $0 < t \le c(\xi)$ e $0 \le s \le 1$ sia
$$ H_s(x) = \exp_p\big( ((1 - s)t + s \, c(\xi)) \, \xi \big) . $$
Questa definizione non dipende dalla scelta di $t\xi$: se $x \notin \operatorname{Cut}(p)$, esiste un solo $t\xi \in \bar\Omega_p$ con immagine $x$. Se $x \in \operatorname{Cut}(p)$, allora $t = c(\xi)$ e $H_s(x) = x$. Vale $H_0(x) = x$ e $H_1(x) \in \operatorname{Cut}(p)$. Inoltre $H_s(x) \ne p$, poiché la norma del vettore sta in $(0, c(\xi)]$.

*Continuità.* L'applicazione $1 \times e \colon [0, 1] \times \bar\Omega_p \to [0, 1] \times M$ è continua da uno spazio compatto su uno spazio di Hausdorff. Quindi è chiusa. La controimmagine di $[0, 1] \times (M \setminus \{p\})$ è $[0, 1] \times (\bar\Omega_p \setminus \{0\})$, e anche la restrizione a questo insieme è chiusa. Quindi un'applicazione da $[0, 1] \times (M \setminus \{p\})$ è continua se lo è la sua composizione con $1 \times e$. Per $H$ questa composizione è $(s, t\xi) \mapsto \exp_p(((1 - s)t + s \, c(\xi))\xi)$, che è continua.
3. Per il @thm:svar-cut-domain $\bar\Omega_p$ è omeomorfa alla palla chiusa, con $\{c(\xi)\xi\}$ come sfera di bordo. L'applicazione $e$ manda il bordo nell'unico punto di $\operatorname{Cut}(p)$, ed è una biiezione da $\Omega_p$ al resto. Quindi induce un'applicazione biettiva continua dalla palla con il bordo incollato in un unico punto su $M$. Il primo spazio è compatto e $M$ è di Hausdorff, quindi si tratta di un omeomorfismo. La palla con il bordo incollato in un unico punto è omeomorfa a $S^n$.
:::

::: solution exr:svar-myers-ricci
1. Sia $v$ un versore e $v = e_1, \dots, e_n$ una base ortonormale. Allora $\operatorname{Ric}(v, v) = \sum_{i \ge 2} K(e_i, v) \ge (n - 1)k$. Il viceversa è falso: $S^2 \times S^2$ ha $\operatorname{Ric} = g$, quindi l'@eq:svar-ric-bound vale con $k = \frac13$. Ma $K = 0$ per un piano contenente un vettore di ogni fattore.
2. Per $q \ne p$ esiste una geodetica minima $\gamma$ da $p$ a $q$. La dimostrazione del @thm:svar-bonnet-myers usa il limite per $\operatorname{Ric}$ solo lungo $\gamma$. Quindi $d(p, q) \le \frac{\pi}{\sqrt{k}}$. Per la disuguaglianza triangolare la distanza di due punti è al più $\frac{2\pi}{\sqrt{k}}$. Quindi $M$ è limitata e per il @thm:hori-hopf-rinow è compatta.
3. Supponi che $M$ non sia compatta. Per la @prop:hori-ray esiste una semiretta $\gamma$ da $p$. È minima tra due qualsiasi dei suoi punti. Quindi per il @thm:svar-jacobi nessun $\gamma(t)$ con $t > 0$ è coniugato a $p$. Quindi la matrice simmetrica $U$ della @prop:jac-radial esiste per ogni $t > 0$. Sia $u = \operatorname{tr} U$. La traccia di $R_\gamma$ è $\operatorname{Ric}(\gamma', \gamma')$, e $\operatorname{tr} U^2 \ge \frac{u^2}{n - 1}$ per la disuguaglianza di Cauchy-Schwarz sugli autovalori. Quindi la traccia dell'@eq:jac-radial dà
$$ u' \le -\frac{u^2}{n - 1} - \operatorname{Ric}(\gamma', \gamma') . $$
Per ipotesi esiste un $t_1 \ge 1$ tale che $\int_1^t \operatorname{Ric}(\gamma', \gamma') \, d\tau \ge 1 + u(1)$ per ogni $t \ge t_1$. Integra da $1$ a $t$. Per $t \ge t_1$
$$ -u(t) \ge -u(1) + \int_1^t \operatorname{Ric}(\gamma', \gamma') \, d\tau + \frac{1}{n - 1} \int_1^t u^2 \, d\tau \ge G(t) , \qquad G(t) = 1 + \frac{1}{n - 1} \int_{t_1}^t u^2 \, d\tau . $$
Poiché $G \ge 1$, si ha $G' = \frac{u^2}{n - 1} \ge \frac{G^2}{n - 1}$. Quindi $\big( \frac{1}{G} \big)' \le -\frac{1}{n - 1}$ e $\frac{1}{G(t)} \le 1 - \frac{t - t_1}{n - 1}$. Per $t = t_1 + n - 1$ il secondo membro è $0$, ma $\frac{1}{G} > 0$. Questa è una contraddizione.
:::

::: solution exr:svar-negative-closed
1. *Esistenza.* Per il @thm:hori-closed-geodesic la classe contiene una geodetica chiusa.

*Sollevamenti.* Siano $\gamma_0$ e $\gamma_1$ due geodetiche chiuse della classe. Diamo a tutte e due il periodo $1$, così le loro velocità sono costanti $\ell_0, \ell_1 > 0$. Sia $\pi \colon \tilde{M} \to M$ il rivestimento universale, munito della metrica che rende $\pi$ un'isometria locale. Solleviamo un'omotopia di lacci da $\gamma_0$ a $\gamma_1$ a un'applicazione $\tilde{H}(s, u)$ su $[0, 1] \times \mathbb{R}$. Per ogni $s$ esiste una trasformazione di rivestimento $\tau_s$ tale che $\tilde{H}(s, u + 1) = \tau_s \tilde{H}(s, u)$. Dipende continuamente da $s$, quindi è costante, $\tau_s = \tau$. Quindi i sollevamenti $\tilde\gamma_i(u) = \tilde{H}(i, u)$ soddisfano $\tilde\gamma_i(u + 1) = \tau \tilde\gamma_i(u)$.

*Geodetiche in $\tilde{M}$.* Per il @cor:hori-covering-complete $\tilde{M}$ è completa. Sia $x \in \tilde{M}$. Per la @prop:jac-nonpositive e il @thm:jac-conjugate-critical $\exp_x$ è un diffeomorfismo locale. Dotiamo $T_x\tilde{M}$ della metrica che rende $\exp_x$ un'isometria locale. Le rette per $0$ sono geodetiche per tutti i tempi, quindi questa metrica è completa per il @thm:hori-hopf-rinow. Per il @thm:hori-covering $\exp_x$ è un rivestimento e, poiché $\tilde{M}$ è semplicemente connessa, è un diffeomorfismo. Quindi due punti $x, y$ sono uniti da esattamente una geodetica su $[0, 1]$. Dipende in modo liscio da $x$ e $y$: l'applicazione $(x, v) \mapsto (x, \exp_x v)$ da $T\tilde{M}$ a $\tilde{M} \times \tilde{M}$ è biettiva e la sua derivata è invertibile ovunque.

*L'energia.* Sia $\sigma_u \colon [0, 1] \to \tilde{M}$ la geodetica da $\tilde\gamma_0(u)$ a $\tilde\gamma_1(u)$, $V_u = \partial_u \sigma_u$ ed $e(u) = E(\sigma_u)$. L'isometria $\tau$ manda $\sigma_u$ in $\sigma_{u+1}$, quindi $e(u + 1) = e(u)$. Usiamo l'@eq:svar-energy per ogni $u$. (La sua dimostrazione non richiede $\ell > 0$, quindi $\sigma_u$ può essere costante.) Le curve $u \mapsto \tilde\gamma_i(u)$ sono geodetiche, quindi $Z = 0$ agli estremi. Quindi
$$ e''(u) = I(V_u, V_u) = \int_0^1 \big( |V_u'|^2 - \langle R_{\sigma_u} V_u, V_u \rangle \big) dt \ge 0 . $$
    Una funzione convessa periodica è costante. Quindi $e'' = 0$ e tutti e due i termini si annullano: $V_u' = 0$ e $\langle R_{\sigma_u} V_u, V_u \rangle = 0$. Poiché $K < 0$, il secondo significa che $V_u$ e $\sigma_u'$ sono linearmente dipendenti in ogni $t$.

*Conclusione.* Se $e = 0$, allora $\tilde\gamma_0 = \tilde\gamma_1$. Sia $e > 0$ e prendi $u = 0$. Il campo $V_0$ è parallelo, e $V_0(0) = \tilde\gamma_0'(0) \ne 0$. Quindi $V_0 = \lambda \sigma_0'$ con una costante $\lambda \ne 0$. Allora $\sigma_0$ e $\tilde\gamma_0$ hanno la stessa direzione nel loro punto comune. Quindi $\sigma_0(t) = \tilde\gamma_0(t/\lambda)$, e $\sigma_0(1) = \tilde\gamma_0(a)$ con $a = \frac{1}{\lambda}$. Inoltre $\tilde\gamma_1'(0) = V_0(1) = \lambda \sigma_0'(1) = \tilde\gamma_0'(a)$. Quindi $\tilde\gamma_1(0) = \tilde\gamma_0(a)$ e $\tilde\gamma_1'(0) = \tilde\gamma_0'(a)$. Due geodetiche con una velocità comune sono uguali. Quindi $\tilde\gamma_1(u) = \tilde\gamma_0(u + a)$ per ogni $u$, e $\gamma_1(u) = \gamma_0(u + a)$.
2. Per un campo normale $V$ con $V(L) = V(0)$ si ha $\langle R_\gamma V, V \rangle = K |\gamma'|^2 |V|^2 \le 0$. Quindi $I(V, V) \ge 0$, e l'indice è $0$.
3. Sia $\gamma$ a velocità unitaria. Sia $N$ il campo normale unitario lungo $\gamma$ per cui $\gamma', N$ è una base positiva. Poiché $\gamma'$ è parallelo e il trasporto parallelo conserva lunghezze, angoli e orientamento, $N$ è parallelo. Si chiude: $N(L) = N(0)$. Quindi $I(N, N) = -\int_0^L K \, dt < 0$, e l'indice è almeno $1$.
:::

::: solution exr:svar-ellipsoid-index
`TestIndexEllipsoid` in `examples/G8/variation` fa questo. La curvatura lungo la geodetica viene calcolata con passi di lunghezza al massimo $0.05$ e la bisezione si ferma a un intervallo di lunghezza $10^{-6}$. Le lunghezze sono arrotondate.

| Direzione | Primo punto coniugato | Primo autovalore negativo | Differenza |
| --- | --- | --- | --- |
| $0$ | $4.66492$ | $4.66497$ | $5.6 \cdot 10^{-5}$ |
| $0.6283$ | $4.36958$ | $4.36965$ | $7.6 \cdot 10^{-5}$ |
| $1.2566$ | $3.26754$ | $3.26760$ | $6.0 \cdot 10^{-5}$ |
| $1.8850$ | $2.96663$ | $2.96667$ | $4.3 \cdot 10^{-5}$ |
| $2.5133$ | $3.67282$ | $3.67288$ | $5.2 \cdot 10^{-5}$ |
| $3.1416$ | $4.32354$ | $4.32359$ | $5.0 \cdot 10^{-5}$ |
| $3.7699$ | $4.13384$ | $4.13388$ | $4.0 \cdot 10^{-5}$ |
| $4.3982$ | $3.62371$ | $3.62374$ | $3.2 \cdot 10^{-5}$ |
| $5.0265$ | $3.48184$ | $3.48187$ | $3.1 \cdot 10^{-5}$ |
| $5.6549$ | $4.05263$ | $4.05268$ | $4.4 \cdot 10^{-5}$ |

L'autovalore arriva poco dopo il punto coniugato in ogni direzione. Questo deve accadere se gli integrali sono esatti: prima del punto coniugato $I$ è definita positiva su $\mathcal{V}$, anche sui campi lineari a tratti. La differenza viene dal numero finito di tratti.
:::

::: solution exr:svar-lean
Da $\pi < L\sqrt{k}$ , se elevi al quadrato, ottieni $\pi^2 < L^2 k$, quindi $\pi^2/L^2 < k$. Il resto dipende dal segno di un prodotto.

```lean
example (L k : ℝ) (hk : 0 < k) (hL : Real.pi / Real.sqrt k < L) :
    L * (Real.pi ^ 2 / L ^ 2 - k) / 2 < 0 := by
  have hs : 0 < Real.sqrt k := Real.sqrt_pos.2 hk
  have hL0 : 0 < L := lt_trans (div_pos Real.pi_pos hs) hL
  have h : Real.pi < L * Real.sqrt k := (div_lt_iff₀ hs).1 hL
  have h2 : Real.pi ^ 2 < k * L ^ 2 := by
    have h3 := pow_lt_pow_left₀ h Real.pi_pos.le two_ne_zero
    rw [mul_pow, Real.sq_sqrt hk.le] at h3
    linarith
  have h4 : Real.pi ^ 2 / L ^ 2 < k := (div_lt_iff₀ (by positivity)).2 h2
  have h5 : L * (Real.pi ^ 2 / L ^ 2 - k) < 0 := mul_neg_of_pos_of_neg hL0 (by linarith)
  linarith
```
:::
