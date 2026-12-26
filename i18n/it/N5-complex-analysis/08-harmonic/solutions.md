---
title: Soluzioni
source: content/N5-complex-analysis/08-harmonic/solutions.md
source_hash: "fc1097e7"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:harm-conjugates
1. La funzione $e^z = e^x \cos y + i e^x \sin y$ è intera, quindi $v = e^x \sin y$ è un coniugato armonico.
2. No. Il [[laplacian|laplaciano]] di $x^2 + y^2$ è $4$, quindi la funzione non è armonica, e la parte reale di una funzione olomorfa è armonica.
3. Sia $w = (z - 1)/(z + 1)$. Un valore reale $w = t \le 0$ dà $z = (1 + t)/(1 - t) \in (-1, 1]$, e $z = -1$ non appartiene all'insieme. Quindi su $\mathbb{C} \setminus [-1, 1]$ il valore $w$ non appartiene a $(-\infty, 0]$ e $\operatorname{Log} w$ è olomorfa lì. La sua parte reale è la funzione data e $\operatorname{Arg} w$ è un coniugato armonico.
:::

::: answer chk:harm-mean-value
1. Sulla circonferenza $u(re^{it}) = r^2 \cos 2t$ e la media di $\cos 2t$ è $0$. Quindi la media è $0 = u(0)$.
2. Per la proprietà del valor medio $u(0) = 3$. La costante $3$ e $u$ risolvono lo stesso problema di Dirichlet su $D(0, 1)$, quindi $u = 3$ su $D(0, 1)$ per il @cor:harm-uniqueness.
3. No. Un punto di questo tipo è un massimo locale di $u$, quindi il punto 1 del @thm:harm-maximum implica che $u$ sia costante.
:::

::: answer chk:harm-poisson
1. Con $r = 0.5$ si ha $1 - r^2 = 0.75$. Quindi $P_{0.5}(0) = 0.75/0.25 = 3$, $P_{0.5}(\pi/2) = 0.75/1.25 = 0.6$ e $P_{0.5}(\pi) = 0.75/2.25 = \frac{1}{3}$.
2. La costante $u = 1$ è armonica, e l'@eq:harm-poisson dà $1 = \frac{1}{2\pi} \int_0^{2\pi} P_r(\theta - t) \, dt$. Per la periodicità, questo è il punto 2.
3. Per il punto 2 del @thm:harm-maximum il massimo e il minimo di $u$ su $\bar{\mathbb{D}}$ sono assunti sulla circonferenza, quindi appartengono a $[0, 1]$. Per la formula di Poisson, $u(z)$ è una media dei valori $u(e^{it}) \in [0, 1]$ con il peso positivo $P_r(\theta - t)$ di media $1$. Quindi $u(z) \in [0, 1]$.
:::

::: answer chk:harm-dirichlet
1. Scrivi $\sin^2 \theta = \frac{1}{2} - \frac{1}{2} \cos 2\theta$. Il termine $\cos 2\theta$ è $\operatorname{Re} z^2$ sulla circonferenza, quindi $u = \frac{1}{2} - \frac{1}{2}(x^2 - y^2)$.
2. Sulla circonferenza $\cos 2\theta = \operatorname{Re} z^2$ e $\sin \theta = \operatorname{Re}(-iz)$. Quindi $f(z) = z^2 - iz$.
3. Per $r = 0$ l'arcotangente vale $0$, quindi $u(0) = \frac{1}{2}$. Per $z = ir$ il rapporto $2r/(1 - r^2)$ tende a $+\infty$, quindi $u(ir) \to \frac{1}{2} + \frac{1}{2} = 1$. Questo è il valore al bordo in $i$.
:::

::: answer chk:harm-harnack
1. Qui $a = 0$, $R = 1$ e $r = \frac{1}{2}$, quindi $\frac{R - r}{R + r} = \frac{1}{3}$. Allora l'@eq:harm-harnack dà $\frac{2}{3} \le u(1/2) \le 6$.
2. Per $z \to 0$ il valore $\log |z|$ tende a $-\infty$, e per $z \to \infty$ tende a $+\infty$. Il corollario richiede una funzione armonica su tutto $\mathbb{C}$, e $\log |z|$ non è definita in $0$.
3. No. La differenza $u_1 - u_0 = x/2$ è negativa per $x < 0$. La somma converge localmente uniformemente su $\mathbb{D}$ a $\operatorname{Re} \frac{1}{1 - z/2} = \operatorname{Re} \frac{2}{2 - z}$.
:::

::: answer chk:harm-reflection
1. Per $\operatorname{Im} z < 0$ si ottiene $V(z) = -v(\bar z) = -2x(-y) = 2xy$. Quindi $V$ è il polinomio $2xy$ su tutto $\mathbb{C}$.
2. Il punto 2 del @thm:harm-schwarz-reflection, con $U = \mathbb{D}$, estende $f$ a una funzione olomorfa $F$ su $\mathbb{D}$. Gli zeri su $[-\frac{1}{2}, \frac{1}{2}]$ hanno un punto di accumulazione in $\mathbb{D}$, quindi $F = 0$ per il [[identity-theorem|teorema d'identità]]. Dunque $f = 0$.
3. All'inizio non sappiamo che $V$ abbia derivate nei punti di $I$. I valori sui due lati sono incollati, e solo la continuità è chiara. Perciò la dimostrazione usa il @thm:harm-mean-value-converse, che richiede solo la continuità.
:::

::: answer chk:harm-physics
1. La derivata $\Phi'(z) = 1 - 1/z^2$ è $0$ in $z = \pm 1$, quindi questi sono i punti di ristagno. In $z = 2$ la velocità è $|\Phi'(2)| = \frac{3}{4}$.
2. Qui $\psi = \operatorname{Im} z^2 = 2xy$, quindi le linee di corrente sono le iperboli $xy = c$. La velocità $\overline{2z} = 2x - 2iy$ punta verso il basso vicino all'asse $y$ e verso l'esterno vicino all'asse $x$. Questo è il flusso in un angolo, con un punto di ristagno in $0$.
3. La formula dà $u = \frac{1}{\pi} \int_0^\infty \frac{y \, dt}{(x - t)^2 + y^2} = \frac{1}{\pi} \big( \frac{\pi}{2} + \arctan \frac{x}{y} \big)$. Quindi $u = \frac{1}{2} + \frac{1}{\pi} \arctan \frac{x}{y} = 1 - \frac{\arg z}{\pi}$, con $\arg z \in (0, \pi)$.
:::

## Esercizi

::: solution exr:harm-conjugates
1. Poiché $x^2 - y^2 = \operatorname{Re} z^2$ e $2xy = \operatorname{Im} z^2 = \operatorname{Re}(-iz^2)$, poni $f = (1 - \frac{3i}{2}) z^2$. Allora $v = \operatorname{Im} f = 2xy - \frac{3}{2}(x^2 - y^2)$.
2. La funzione $e^{iz} = e^{-y}(\cos x + i \sin x)$ ha parte immaginaria $u$. Quindi $u = \operatorname{Re}(-ie^{iz})$, $f = -ie^{iz}$ e $v = -e^{-y} \cos x$.
3. Poiché $\frac{i}{z} = \frac{i(x - iy)}{x^2 + y^2} = \frac{y + ix}{x^2 + y^2}$, poni $f = i/z$ su $\mathbb{C} \setminus \{0\}$. Allora $v = \frac{x}{x^2 + y^2}$.
:::

::: solution exr:harm-poisson-trig
L'identità $\cos^3 t = \frac{3}{4} \cos t + \frac{1}{4} \cos 3t$ e l'@eq:harm-poisson-series danno $P[g] = \frac{3}{4} x + \frac{1}{4}(x^3 - 3xy^2)$, poiché $\cos 3t$ corrisponde a $\operatorname{Re} z^3$. Il [[laplacian|laplaciano]] di $x^3 - 3xy^2$ è $6x - 6x = 0$. L'identità $\sin t \cos t = \frac{1}{2} \sin 2t$ dà $P[g] = \frac{1}{2} \operatorname{Im} z^2 = xy$, e $xy$ è armonica.
:::

::: solution exr:harm-mean-x2y2
Sulla circonferenza $x = \alpha + r \cos t$ e $y = \beta + r \sin t$. Quindi
$$ x^2 - y^2 = \alpha^2 - \beta^2 + 2r(\alpha \cos t - \beta \sin t) + r^2 \cos 2t . $$
Le funzioni $\cos t$, $\sin t$ e $\cos 2t$ hanno media $0$ su $[0, 2\pi]$. Perciò la media è $\alpha^2 - \beta^2 = u(a)$, per ogni $r > 0$.
:::

::: solution exr:harm-abs-cos
Per l'@eq:harm-poisson-series ogni $\cos 2kt$ diventa $r^{2k} \cos 2k\theta$, quindi
$$ u(re^{i\theta}) = \frac{2}{\pi} + \frac{4}{\pi} \sum_{k \ge 1} \frac{(-1)^{k + 1}}{4k^2 - 1} r^{2k} \cos 2k\theta . $$
In $0$ si ottiene $u(0) = 2/\pi \approx 0.637$, la media di $g$. In $z = 1/2$ la somma è $\frac{1}{12} - \frac{1}{240} + \frac{1}{2240} - \frac{1}{16128} + \cdots \approx 0.07956$. Dunque $u(1/2) \approx 0.6366 + 1.2732 \cdot 0.07956 \approx 0.738$.
:::

::: solution exr:harm-unbounded
1. La funzione $\operatorname{Im} z = y$ è armonica e vale $0$ su $\mathbb{R}$. Inoltre $-1/z = -\bar z/|z|^2$, quindi $\operatorname{Im}(-1/z) = y/(x^2 + y^2)$. È la parte immaginaria di una funzione olomorfa su $\mathbb{H}$, continua su $\bar{\mathbb{H}} \setminus \{0\}$ e vale $0$ su $\mathbb{R} \setminus \{0\}$. Con $u = 0$ si hanno tre soluzioni per i valori al bordo $0$.
2. Prendi $U = \mathbb{C}$, così che $U^+ = \mathbb{H}$ e $I = \mathbb{R}$. Il punto 1 del @thm:harm-schwarz-reflection fornisce una funzione armonica $V$ su $\mathbb{C}$ con $V(z) = -u(\bar z)$ sotto l'asse. È limitata, quindi il @cor:harm-liouville la rende costante. Vale $0$ su $\mathbb{R}$, dunque $u = 0$.
:::

::: solution exr:harm-half-plane
Per $z \in \mathbb{H}$ si ha $|z + i| \ge 1$, quindi $f = \frac{i}{z + i}$ è olomorfa in un intorno di $\bar{\mathbb{H}}$ e $|f| \le 1$. Con $z = x + iy$,
$$ \operatorname{Re} \frac{i}{z + i} = \frac{y + 1}{x^2 + (y + 1)^2} , $$
e per $y = 0$ questa è $g(x)$. La funzione della @prop:harm-half-plane e $\operatorname{Re} f$ sono entrambe limitate, armoniche su $\mathbb{H}$ e continue fino a $\mathbb{R}$ con valori $g$. Il punto 2 dell'@exr:harm-unbounded implica che la loro differenza è $0$. Quindi $u = \frac{y + 1}{x^2 + (y + 1)^2}$.
:::

::: solution exr:harm-source-vortex
1. Qui $\Phi'(z) = 1/z$, quindi $v = \overline{1/z} = 1/\bar z = z/|z|^2$, e questa formula vale su $\mathbb{C} \setminus \{0\}$. La funzione corrente $\psi = \operatorname{Arg} z$ è costante sulle semirette da $0$, quindi le linee di corrente sono semirette. Su $|z| = r$ la normale unitaria è $z/r$, e $v \cdot (z/r) = |z|^2/(r^2 \cdot r) = 1/r$. Il flusso è $2\pi r \cdot \frac{1}{r} = 2\pi$.
2. Qui $\Phi'(z) = -i/z$, quindi $v = \overline{-i/z} = i/\bar z = iz/|z|^2$. La funzione corrente $\psi = -\log |z|$ è costante sulle circonferenze $|z| = r$. La tangente unitaria della circonferenza, nel verso positivo, è $T = iz/r$, e $v \cdot T = 1/r$. La circolazione è $2\pi r \cdot \frac{1}{r} = 2\pi$.
:::

::: solution exr:harm-step
Nell'@eq:harm-poisson-series ogni $\sin kt$ diventa $r^k \sin k\theta = \operatorname{Im} z^k$. Quindi
$$ P[g](z) = \frac{1}{2} + \frac{2}{\pi} \operatorname{Im} \sum_{k \text{ dispari}} \frac{z^k}{k} = \frac{1}{2} + \frac{1}{\pi} \operatorname{Im} \operatorname{Log} \frac{1 + z}{1 - z} . $$
La serie del logaritmo è la differenza tra $\operatorname{Log}(1 + z) = \sum_k (-1)^{k + 1} z^k/k$ e $\operatorname{Log}(1 - z) = -\sum_k z^k/k$. Il quoziente è
$$ \frac{1 + z}{1 - z} = \frac{(1 + z)(1 - \bar z)}{|1 - z|^2} = \frac{1 - r^2 + 2ir \sin\theta}{|1 - z|^2} . $$
La sua parte reale è positiva, quindi il suo argomento è $\arctan \frac{2r \sin\theta}{1 - r^2}$. Questo dà l'@eq:harm-step.
:::

::: solution exr:harm-schwarz-example
Dall'@eq:harm-kernel, $P_{1/2}(t) = \frac{3/4}{5/4 - \cos t} = \frac{3}{5 - 4\cos t}$, quindi $g = \frac{1}{3} P_{1/2}$. La sua serie di Fourier è $g(t) = \frac{1}{3} \sum_n 2^{-|n|} e^{int}$. Con $\frac{e^{it} + z}{e^{it} - z} = 1 + 2 \sum_{n \ge 1} z^n e^{-int}$, l'integrale della @prop:harm-schwarz-formula dà
$$ f(z) = \frac{1}{3} \Big( 1 + 2 \sum_{n \ge 1} \frac{z^n}{2^n} \Big) = \frac{1}{3} \Big( 1 + \frac{2z}{2 - z} \Big) = \frac{2 + z}{3(2 - z)} . $$
Per il secondo metodo, il calcolo alla base dell'@eq:harm-kernel-complex dà $\operatorname{Re} \frac{A + B}{A - B} = \frac{|A|^2 - |B|^2}{|A - B|^2}$. Con $A = 2$ e $B = e^{it}$ si ottiene $\frac{3}{5 - 4\cos t}$. Quindi $\operatorname{Re} \frac{2 + z}{2 - z} = 3g$ sulla circonferenza e si trova la stessa $f$. È olomorfa su $D(0, 2)$ e $f(0) = \frac{1}{3}$ è reale.
:::

::: solution exr:harm-poisson-proof
1. Qui $|z^*| = 1/|z| > 1$. La funzione $\zeta \mapsto f(\zeta)/(\zeta - z^*)$ è olomorfa sul disco $D(0, \min(R, |z^*|))$, che contiene il disco unitario chiuso. Quindi l'integrale è $0$ per il @thm:cint-cauchy-disc.
2. Abbiamo $z - z^* = (|z|^2 - 1)/\bar z$ e $\zeta - z^* = (\zeta \bar z - 1)/\bar z$. Quindi la differenza è
$$ \frac{z - z^*}{(\zeta - z)(\zeta - z^*)} = \frac{1 - |z|^2}{(\zeta - z)(1 - \zeta \bar z)} . $$
Per $|\zeta| = 1$ si ha $1 - \zeta \bar z = \zeta (\bar\zeta - \bar z)$, quindi il denominatore è $\zeta |\zeta - z|^2$.
3. Per la [[cauchy-integral-formula|formula integrale di Cauchy]] e il punto 1, $f(z) = \frac{1}{2\pi i} \oint f(\zeta) \big( \frac{1}{\zeta - z} - \frac{1}{\zeta - z^*} \big) d\zeta$. Poniamo $\zeta = e^{it}$, quindi $d\zeta = i\zeta \, dt$, e usiamo il punto 2. Si ottiene la formula per $f$; per $z = 0$ è la proprietà del valor medio. Il nucleo è reale, quindi le parti reali danno l'@eq:harm-poisson per $u = \operatorname{Re} f$. Una funzione armonica $u$ in un intorno di $\bar{\mathbb{D}}$ è $\operatorname{Re} f$ su un disco $D(0, R)$ per il @thm:harm-conjugate-exists.
:::

::: solution exr:harm-dirichlet-proof
1. Sia $|g| \le M$ e siano $c_n$ i coefficienti di Fourier di $g$, quindi $|c_n| \le M$. Per $|z| \le \rho < 1$ la serie $\frac{e^{it} + z}{e^{it} - z} = 1 + 2 \sum_{n \ge 1} z^n e^{-int}$ converge uniformemente in $t$. Integriamo termine a termine e otteniamo $H[g](z) = c_0 + 2 \sum_{n \ge 1} c_n z^n$. Questa serie di potenze converge su $\mathbb{D}$, quindi $H[g]$ è olomorfa e $P[g] = \operatorname{Re} H[g]$ è armonica.
2. La dimostrazione del @thm:harm-dirichlet-disc usa la continuità di $g$ solo vicino a $\theta_0$ e la limitatezza di $g$ altrove. Scrivi $P[g](z) - g(\theta_0) = \frac{1}{2\pi} \int P_r(\theta - t)(g(t) - g(\theta_0)) \, dt$. Scegli $\delta$ tale che $|g(t) - g(\theta_0)| < \varepsilon$ per $|t - \theta_0| < \delta$. Quella parte dell'integrale è minore di $\varepsilon$. Per $|\theta - \theta_0| < \delta/2$ il resto è al più $2M \max_{\delta/2 \le |s| \le \pi} P_r(s)$, che tende a $0$ per la @prop:harm-kernel-properties.
3. Ruota il disco in modo che $\theta_0 = 0$. Sia $s$ la funzione a gradini dell'@eq:harm-step, con $s = 0$ su $(-\pi, 0)$ e $s = 1$ su $(0, \pi)$. Poni $d = g(0^+) - g(0^-)$ e $h = g - ds$. Entrambi i limiti unilaterali di $h$ in $0$ valgono $g(0^-)$, quindi $h$ è continua in $0$ dopo aver cambiato un singolo valore. Per il punto 2, $P[h](r) \to g(0^-)$. Per l'@eq:harm-step, $P[s](r) = \frac{1}{2}$ per ogni $r$. Quindi $P[g](r) = P[h](r) + \frac{d}{2} \to \frac{1}{2}(g(0^-) + g(0^+))$.
:::

::: solution exr:harm-harnack-proof
1. Per l'@eq:harm-harnack con $r = h$,
$$ -\frac{2h}{R + h} u(a) \le u(a + he) - u(a) \le \frac{2h}{R - h} u(a) . $$
Dividi per $h$ e fai tendere $h$ a $0$. Allora $|\nabla u(a) \cdot e| \le \frac{2}{R} u(a)$. Prendi $e$ nella direzione di $\nabla u(a)$.
2. La funzione $u = \operatorname{Re} \frac{1 + z}{1 - z} = \frac{1 - |z|^2}{|1 - z|^2}$ è positiva su $\mathbb{D}$ e $u(0) = 1$. Da $\frac{1 + z}{1 - z} = 1 + 2z + 2z^2 + \cdots$ si ottiene $u = 1 + 2x + \cdots$, quindi $|\nabla u(0)| = 2 = \frac{2}{R} u(0)$ con $R = 1$.
3. Per una funzione armonica positiva $u$ su $\mathbb{C}$, il punto 1 vale su ogni disco $D(a, R)$. Quindi $|\nabla u(a)| \le 2u(a)/R$ per ogni $R > 0$ e $\nabla u(a) = 0$. Una funzione con gradiente nullo su $\mathbb{C}$ è costante.
:::

::: solution exr:harm-reflection-proof
1. Poniamo $g(z) = \overline{f(\bar z)}$. Per $z$ e $z + h$ in $W^*$,
$$ \frac{g(z + h) - g(z)}{h} = \overline{\Big( \frac{f(\bar z + \bar h) - f(\bar z)}{\bar h} \Big)} \to \overline{f'(\bar z)} $$
per $h \to 0$. Quindi $g$ è olomorfa su $W^*$ e $g'(z) = \overline{f'(\bar z)}$.
2. Per il punto 1, $F$ è olomorfa su $U^+$ e su $U^-$. È continua su $U$, perché $f$ è reale su $I$ e quindi $\overline{f(x)} = f(x)$ lì. Prendi un disco $D \subseteq U$ centrato in un punto di $I$. Per il [[morera-theorem|teorema di Morera]] basta mostrare che $\oint_{\partial T} F \, dz = 0$ per ogni triangolo $T \subseteq D$. Dividi $T$ lungo l'asse reale in triangoli che stanno su un solo lato e che hanno un lato o un vertice su $I$. Sia $T$ un triangolo di questo tipo sopra l'asse e sia $T_\varepsilon$ la sua parte con $\operatorname{Im} z \ge \varepsilon$. Allora $\oint_{\partial T_\varepsilon} F \, dz = 0$ per il @thm:cint-cauchy-disc nell'insieme convesso $D \cap \mathbb{H}$. Per $\varepsilon \to 0$ i cammini $\partial T_\varepsilon$ tendono a $\partial T$. $F$ è uniformemente continua su $T$, quindi gli integrali tendono a $\oint_{\partial T} F \, dz$, che è dunque $0$.
:::

::: solution exr:harm-perron
Diamo i passi principali. Ognuno usa solo gli strumenti di questo capitolo.

1. Sia $v$ con massimo $M$ su $U$ in un punto. L'insieme $\{v = M\}$ è chiuso in $U$. In un punto $b$ di esso la media di $v$ su circonferenze piccole è almeno $M$, e $v \le M$, quindi $v = M$ su queste circonferenze. Così l'insieme è anche aperto, ed è $U$. Allo stesso modo, una funzione subarmonica $v$ con $\limsup v \le 0$ in ogni punto del bordo soddisfa $v \le 0$ su $U$. Per $w = \max(v_1, v_2)$ con $w(a) = v_1(a)$, la media di $v_1$ è almeno $v_1(a)$, e la media di $w$ è almeno la media di $v_1$.
2. Chiama la nuova funzione $V$. È continua per il @thm:harm-dirichlet-disc. Su $D(a, r)$ la funzione $v - V$ è subarmonica con valori al bordo $0$, quindi $v \le V$ per il punto 1. Nei punti di $D(a, r)$ vale la proprietà del valor medio di $V$ con uguaglianza. Vicino ai punti esterni a $\bar D(a, r)$, $V = v$. In un punto $b$ della circonferenza, $V(b) = v(b)$ è al più la media di $v$, che è al più la media di $V$.
3. La costante $\min g$ appartiene a $\mathcal{P}$, e il punto 1 dà $v \le \max g$ per ogni $v \in \mathcal{P}$. Quindi $u$ è finita. Fissa $\bar D(a, r) \subseteq U$ e $b \in D(a, r)$. Prendi $v_n \in \mathcal{P}$ con $v_n(b) \to u(b)$. Sostituisci $v_n$ con $\max(v_1, \dots, v_n)$ e poi con la funzione del punto 2. Si ottiene una successione crescente in $\mathcal{P}$ di funzioni armoniche su $D(a, r)$ e limitate superiormente. Il @thm:harm-harnack-principle dà un limite armonico $W \le u$ su $D(a, r)$ con $W(b) = u(b)$. Per un secondo punto $c$, fai lo stesso con una successione che prende anche i valori $\max(v_n, w_n)$, dove $w_n(c) \to u(c)$. Il nuovo limite $W'$ soddisfa $W \le W' \le u$ e $W'(b) = W(b)$. Quindi $W - W' \le 0$ ha massimo $0$ in $b$, e il punto 1 del @thm:harm-maximum dà $W' = W$. Così $u(c) = W(c)$, e $u = W$ è armonica su $D(a, r)$.
4. Sia $v \in \mathcal{P}$ e $\varepsilon > 0$. La funzione $v + \varepsilon \log |z|$ è subarmonica su $D'(0, 1)$. Il suo limite superiore è al più $0$ sulla circonferenza e $-\infty$ in $0$, perché $v$ è limitata superiormente vicino a $0$. Per il punto 1 è al più $0$, quindi $v \le -\varepsilon \log |z|$. Fai tendere $\varepsilon$ a $0$. Allora $v \le 0$, e poiché $0 \in \mathcal{P}$ si ottiene $u = 0$. Una soluzione del problema di Dirichlet apparterrebbe a $\mathcal{P}$, quindi sarebbe al più $0$ e non potrebbe tendere a $1$ in $0$.
:::

::: solution exr:harm-harnack-removable
1. Sia $|u| \le M$. Allora $|w| \le M$ per il @thm:harm-maximum, quindi $|h| \le 2M$, e $h = 0$ su $|z| = \frac{1}{2}$. La funzione $\phi = h + \varepsilon \log(2|z|)$ è armonica su $\delta < |z| < \frac{1}{2}$. È $0$ sulla circonferenza esterna. Sulla circonferenza interna è al più $2M + \varepsilon \log(2\delta)$, che è negativa per $\delta$ piccolo. Per il @thm:harm-maximum, $\phi \le 0$ nella corona circolare. Ogni $z$ con $0 < |z| < \frac{1}{2}$ appartiene a una corona circolare di questo tipo.
2. Per $\varepsilon \to 0$ si ottiene $h \le 0$. Lo stesso ragionamento applicato a $-h$ dà $h \ge 0$. Quindi $u = w$ su $0 < |z| < \frac{1}{2}$. Poniamo $u(0) = w(0)$. Allora $u$ è armonica in un intorno di $0$, e quindi su $D(0, 1)$.
3. Un'estensione armonica sarebbe continua in $0$, quindi limitata in un intorno di $0$. Ma $\log |z| \to -\infty$ per $z \to 0$. L'ipotesi che non vale è la limitatezza.
:::

::: solution exr:harm-compute
1. Il valore esatto è $0.7379180882$. Il programma dà $0.7330827781$ con $N = 16$, $0.7376114319$ con $N = 64$ e $0.7378989140$ con $N = 256$. Gli errori sono $4.8 \cdot 10^{-3}$, $3.1 \cdot 10^{-4}$ e $1.9 \cdot 10^{-5}$. Ogni passo moltiplica $N$ per $4$ e divide l'errore per $16$, quindi l'errore decresce come $N^{-2}$. Il metodo dei trapezi su $N$ punti aggiunge alla media i coefficienti di Fourier della funzione integranda con indice multiplo di $N$. Per $|\cos t|$ questi coefficienti sono dell'ordine di $1/N^2$. Per un polinomio trigonometrico di grado $d$ sono dell'ordine di $r^{N - d}$, quindi l'errore decresce geometricamente.
2. Il valore nel nodo $(0.5, 0)$ è $0.731818$ con $m = 20$ (1377 scansioni), $0.734475$ con $m = 40$ (4971 scansioni) e $0.736057$ con $m = 80$ (18062 scansioni). Gli errori sono $6.1 \cdot 10^{-3}$, $3.4 \cdot 10^{-3}$ e $1.9 \cdot 10^{-3}$, quindi decrescono come $h$. I valori al bordo si trovano nei nodi della griglia vicini alla circonferenza, non su di essa, e questo introduce un errore dell'ordine di $h$. L'integrale di Poisson con $N = 256$ è più accurato della griglia più fine, e richiede $256$ termini invece di milioni di aggiornamenti.
:::

::: solution exr:harm-lean
Le due ipotesi danno una differenza armonica per `HarmonicOnNhd.sub`. La proprietà del valor medio di questa differenza trasforma la media in $(u - w)(c)$, e questa è $u(c) - w(c)$ per definizione.

```lean
import Mathlib

open InnerProductSpace Metric

/-- The mean value property for one harmonic function. -/
example (u : ℂ → ℝ) (c : ℂ) (R : ℝ) (hu : HarmonicOnNhd u (closedBall c |R|)) :
    Real.circleAverage u c R = u c :=
  hu.circleAverage_eq

/-- The mean of a difference of two harmonic functions. -/
example (u w : ℂ → ℝ) (c : ℂ) (R : ℝ) (hu : HarmonicOnNhd u (closedBall c |R|))
    (hw : HarmonicOnNhd w (closedBall c |R|)) :
    Real.circleAverage (u - w) c R = u c - w c := by
  rw [(hu.sub hw).circleAverage_eq]
  rfl
```
:::
