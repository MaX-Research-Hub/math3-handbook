---
title: Esercizi
source: content/N5-complex-analysis/08-harmonic/exercises.md
source_hash: "ce34c45b"
translator: agent
reviewed_by: ""
---

::: exercise exr:harm-conjugates {level=1}
Trova un coniugato armonico e una funzione olomorfa $f$ con $\operatorname{Re} f = u$, per ciascuna funzione.

1. $u = x^2 - y^2 + 3xy$ su $\mathbb{C}$.
2. $u = e^{-y} \sin x$ su $\mathbb{C}$.
3. $u = \frac{y}{x^2 + y^2}$ su $\mathbb{C} \setminus \{0\}$.
:::

::: exercise exr:harm-poisson-trig {level=1}
Trova gli integrali di Poisson di $g(t) = \cos^3 t$ e $g(t) = \sin t \cos t$ come polinomi in $x$ e $y$. Verifica che siano armonici.
:::

::: exercise exr:harm-mean-x2y2 {level=1}
Sia $u = x^2 - y^2$ e $a = \alpha + i\beta$. Calcola la media di $u$ sulla circonferenza $|z - a| = r$ per integrazione diretta, e verifica che sia $u(a)$ per ogni $r > 0$.
:::

::: exercise exr:harm-abs-cos {level=2}
Risolvi il problema di Dirichlet nel disco con valori al bordo $g(\theta) = |\cos \theta|$, come serie. Usa $|\cos t| = \frac{2}{\pi} + \frac{4}{\pi} \sum_{k \ge 1} \frac{(-1)^{k + 1}}{4k^2 - 1} \cos 2kt$. Trova $u(0)$ e $u(1/2)$ con tre cifre decimali.
:::

::: exercise exr:harm-unbounded {level=2}
1. Dimostra che $u = \operatorname{Im} z$ e $u = \operatorname{Im}(-1/z)$ sono armoniche su $\mathbb{H}$, continue fino all'asse reale (senza lo $0$ per la seconda) e nulle su di esso. Quindi il problema di Dirichlet su una regione non limitata può avere molte soluzioni.
2. Sia $u$ limitata e armonica su $\mathbb{H}$, continua sulla sua chiusura e nulla su $\mathbb{R}$. Usa il @thm:harm-schwarz-reflection e il @cor:harm-liouville per dimostrare che $u = 0$.
:::

::: exercise exr:harm-half-plane {level=2}
Usa la @prop:harm-half-plane per trovare la funzione armonica limitata su $\mathbb{H}$ con valori al bordo $g(t) = \frac{1}{1 + t^2}$. Suggerimento: $g = \operatorname{Re} \frac{i}{t + i}$, e $\frac{i}{z + i}$ è olomorfa e limitata su $\mathbb{H}$.
:::

::: exercise exr:harm-source-vortex {level=2}
1. Sia $\Phi = \operatorname{Log} z$ sul piano tagliato. Dimostra che la velocità @eq:harm-velocity è $z/|z|^2$, e che si estende a $\mathbb{C} \setminus \{0\}$. Trova le linee di corrente e dimostra che il flusso della velocità attraverso ciascuna circonferenza $|z| = r$ è $2\pi$. Questo flusso è una sorgente.
2. Fai lo stesso per $\Phi = -i \operatorname{Log} z$. Dimostra che la velocità è $iz/|z|^2$, che le linee di corrente sono circonferenze e che la circolazione $\oint v \cdot T \, ds$ attorno a $|z| = r$ è $2\pi$. Questo flusso è un vortice.
:::

::: exercise exr:harm-step {level=2}
Dimostra l'@eq:harm-step. Usa la serie di Fourier $g(t) = \frac{1}{2} + \frac{2}{\pi} \sum_{k \text{ dispari}} \frac{\sin kt}{k}$ nell'@eq:harm-poisson-series, e la serie $\operatorname{Log} \frac{1 + z}{1 - z} = 2 \sum_{k \text{ dispari}} \frac{z^k}{k}$ per $|z| < 1$. Poi dimostra che $\operatorname{Arg} \frac{1 + z}{1 - z} = \arctan \frac{2r \sin\theta}{1 - r^2}$.
:::

::: exercise exr:harm-schwarz-example {level=2}
Sia $g(t) = \frac{1}{5 - 4\cos t}$. Dimostra che $g = \frac{1}{3} P_{1/2}$. Trova la funzione olomorfa $f$ su un intorno di $\bar{\mathbb{D}}$ con $\operatorname{Re} f = g$ sulla circonferenza e $f(0)$ reale, prima dalla @prop:harm-schwarz-formula e poi dall'@eq:harm-kernel-complex.
:::

::: exercise exr:harm-poisson-proof {level=3}
Questo esercizio dimostra il @thm:harm-poisson-formula dalla formula integrale di Cauchy. Sia $f$ olomorfa su $D(0, R)$ con $R > 1$, e sia $0 < |z| < 1$.

1. Poni $z^* = 1/\bar z$. Dimostra che $\oint_{|\zeta| = 1} \frac{f(\zeta)}{\zeta - z^*} \, d\zeta = 0$.
2. Dimostra che per $|\zeta| = 1$,
$$ \frac{1}{\zeta - z} - \frac{1}{\zeta - z^*} = \frac{1}{\zeta} \cdot \frac{1 - |z|^2}{|\zeta - z|^2} . $$
3. Concludi che $f(z) = \frac{1}{2\pi} \int_0^{2\pi} \frac{1 - |z|^2}{|e^{it} - z|^2} f(e^{it}) \, dt$, e deduci l'@eq:harm-poisson per $u = \operatorname{Re} f$.
:::

::: exercise exr:harm-dirichlet-proof {level=3}
Sia $g$ di periodo $2\pi$, limitata e continua tranne che in un numero finito di punti di salto in $[0, 2\pi)$.

1. Dimostra che $P[g]$ è armonica su $\mathbb{D}$.
2. Adatta la dimostrazione del @thm:harm-dirichlet-disc per mostrare che $P[g](z) \to g(\theta_0)$ per $z \to e^{i\theta_0}$ quando $g$ è continua in $\theta_0$.
3. In un punto di salto $\theta_0$ con limiti laterali $g(\theta_0^-)$ e $g(\theta_0^+)$, dimostra che $P[g](re^{i\theta_0}) \to \frac{1}{2} \big( g(\theta_0^-) + g(\theta_0^+) \big)$ per $r \to 1$. Suggerimento: sottrai un multiplo della funzione dell'@eq:harm-step, ruotata di $\theta_0$.
:::

::: exercise exr:harm-harnack-proof {level=3}
Sia $u \ge 0$ armonica su $D(a, R)$.

1. Usa il @thm:harm-harnack per dimostrare che $|\nabla u(a)| \le \frac{2}{R} u(a)$. Suggerimento: confronta $u(a + he)$ con $u(a)$ per un versore $e$ e $h > 0$ piccolo.
2. Dimostra che la costante $2$ è la migliore possibile, con la funzione $\operatorname{Re} \frac{1 + z}{1 - z}$ su $\mathbb{D}$.
3. Deduci di nuovo il @cor:harm-liouville: una funzione armonica positiva su $\mathbb{C}$ ha gradiente $0$.
:::

::: exercise exr:harm-reflection-proof {level=3}
1. Sia $f$ olomorfa su un insieme aperto $W$, e sia $W^* = \{ \bar z : z \in W \}$. Dimostra con i rapporti incrementali che $z \mapsto \overline{f(\bar z)}$ è olomorfa su $W^*$.
2. Dimostra il punto 2 del @thm:harm-schwarz-reflection in un secondo modo, con il [[morera-theorem|teorema di Morera]]. Dimostra prima che $\oint_{\partial T} F(z) \, dz = 0$ per un triangolo $T \subseteq U$ con un lato su $I$. Trasla questo lato verso l'alto di $\varepsilon$, e usa la continuità uniforme di $F$ sugli insiemi compatti.
:::

::: exercise exr:harm-perron {level=4 source=perron1923}
Una funzione continua $v$ su un insieme aperto $U$ è subarmonica quando per ogni $a \in U$ esiste un raggio $\rho_a$ tale che $v(a) \le \frac{1}{2\pi} \int_0^{2\pi} v(a + re^{it}) \, dt$ per $0 < r < \rho_a$. Sia $U$ una regione limitata e $g$ continua su $\partial U$.

1. Dimostra che una funzione subarmonica soddisfa il principio di massimo, e che il massimo di due funzioni subarmoniche è subarmonico.
2. Sia $v$ subarmonica e $\bar D(a, r) \subseteq U$. Sostituisci $v$ su $D(a, r)$ con l'integrale di Poisson dei suoi valori sulla circonferenza. Dimostra che la nuova funzione è subarmonica e non minore di $v$.
3. Sia $\mathcal{P}$ l'insieme delle funzioni subarmoniche $v$ su $U$ con $\limsup_{z \to \zeta} v(z) \le g(\zeta)$ per $\zeta \in \partial U$, e poni $u = \sup_{v \in \mathcal{P}} v$. Usa i punti 1 e 2 e il @thm:harm-harnack-principle per dimostrare che $u$ è armonica. Questo è il metodo di Perron.
4. Sia $U = D'(0, 1)$, $g = 0$ sulla circonferenza unitaria e $g(0) = 1$. Dimostra che $u = 0$, e quindi che il problema di Dirichlet non ha soluzione. Suggerimento: per $v \in \mathcal{P}$ e $\varepsilon > 0$, applica il principio di massimo a $v + \varepsilon \log |z|$.
:::

::: exercise exr:harm-harnack-removable {level=4 source=harnack1887}
Sia $u$ armonica e limitata sul disco privato del centro $D'(0, 1)$.

1. Sia $w$ la soluzione del problema di Dirichlet su $D(0, 1/2)$ con i valori al bordo di $u$, e poni $h = u - w$ su $0 < |z| \le 1/2$. Per $\varepsilon > 0$ dimostra che $h + \varepsilon \log(2|z|) \le 0$, usando il principio di massimo sulle corone circolari $\delta < |z| < 1/2$.
2. Fai tendere $\varepsilon$ a $0$, e ripeti lo stesso per $-h$. Concludi che $u = w$, e quindi che $u$ si estende a una funzione armonica su $D(0, 1)$.
3. Dimostra che $\log |z|$ non si estende. Quale ipotesi non è soddisfatta?
:::

::: exercise exr:harm-compute {level=2 compute=true}
1. Con `examples/N5/poisson` o con il tuo programma, calcola l'integrale di Poisson di $|\cos t|$ in $z = 0.5$ con $N = 16$, $64$ e $256$. Confronta con l'@exr:harm-abs-cos. Quanto rapidamente decresce l'errore, e perché più lentamente che per un polinomio trigonometrico?
2. Risolvi lo stesso problema con il metodo di rilassamento con $m = 20$, $40$ e $80$, e confronta il valore nel nodo $z = 0.5$ con l'integrale di Poisson.
:::

::: exercise exr:harm-lean {level=2 lean=true}
Mathlib enuncia la proprietà del valor medio come `InnerProductSpace.HarmonicOnNhd.circleAverage_eq`. Se $f$ è armonica su un intorno di `closedBall c |R|`, allora `circleAverage f c R = f c`. Usa questo fatto per dimostrare che per due funzioni armoniche $u$ e $w$ su un intorno di questo tipo, la media circolare di $u - w$ è $u(c) - w(c)$.
:::

::: lean exr:harm-lean
:::
