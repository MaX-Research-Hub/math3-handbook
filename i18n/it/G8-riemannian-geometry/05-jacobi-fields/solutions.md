---
title: Soluzioni
source: content/G8-riemannian-geometry/05-jacobi-fields/solutions.md
source_hash: "0a0dea1f"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:jac-opening
1. Al più $\varepsilon = \frac{\pi}{180} = 0.01745$, dopo la lunghezza $\frac{\pi}{2}$.
2. $\sinh r = 100$, quindi $r = 5.298$.
3. $f(r) = a \sin\frac{r}{a}$.
:::

::: answer chk:jac-equation
1. $J = \cos t \, E(t)$. Sia $\sigma$ la circonferenza massima con $\sigma'(0) = E(0)$. Nella sfera massima $S^2$ di $\gamma$ e $\sigma$ le circonferenze massime che partono ortogonalmente a $\sigma$ si incontrano tutte nei due poli di $\sigma$, per $t = \pm\frac{\pi}{2}$.
2. Solo $(t - a)\gamma'(t)$.
3. $J'' - R(J, \gamma')\gamma' = 0$. Le soluzioni restano le stesse.
:::

::: answer chk:jac-dexp
1. Del fattore $\frac{\sinh 2}{2} = 1.813$. Un vettore parallelo a $v$ mantiene la sua lunghezza.
2. $J(t) = t\gamma'(t)$, con $J(1) = \gamma'(1)$ di lunghezza $|v|$.
3. $\frac{\pi}{\sqrt{k}}$ (per $n \ge 2$). A questa distanza $\mathrm{sn}_k = 0$, quindi $d\exp_p$ non è invertibile.
:::

::: answer chk:jac-conjugate
1. $\gamma(\pi), \gamma(2\pi), \dots, \gamma(5\pi)$, ognuno con molteplicità $n - 1$.
2. No. La derivata di $\exp_p$ è invertibile in ogni punto di $B_\rho(0)$.
3. Un punto, perché $c' = 0$ per l'@eq:jac-envelope.
:::

::: answer chk:jac-growth
1. $0.01 \, (\frac{1}{2} - \frac{4}{6} \cdot \frac{1}{8}) = 0.00417$.
2. $|J(2)| \ge 6$, poiché $|J|$ è convessa con $|J(0)| = 0$.
3. Dà $(|J|^2)' > 0$ per $t > 0$ piccolo. Il campo $(1 - t)w$ in $\mathbb{R}^n$ ha uno zero, ma $J(0) \ne 0$.
:::

::: answer chk:jac-volume
1. $U = \frac{1}{a} \cot\frac{t}{a}$ per l'identità, e $\theta = \big( a \sin\frac{t}{a} \big)^{n-1}$.
2. La funzione $\varphi = \theta^{1/(n-1)}$ è concava con $\varphi = t + O(t^2)$ vicino a $0$. Quindi sta sotto la sua tangente $t$ in $0$.
3. Gli autovalori sono reali, quindi $\operatorname{tr} U^2$ è una somma di quadrati $\mu_a^2$. Per una rotazione di $90^\circ$ si ha $\operatorname{tr} U^2 = -2$.
:::

::: answer chk:jac-cartan
1. $\bar{K}(\varphi(q)) = K(q)$ per ogni $q \in B_\rho(p)$, con l'applicazione $\varphi$ dell'@eq:jac-cartan-map.
2. Ce ne sono $n$ per $\bar{p}$ e $\frac{n(n-1)}{2}$ per $L$. La somma è $\frac{n(n+1)}{2}$.
3. L'applicazione $\varphi$ richiede $(\exp_p)^{-1}$, e l'ultimo passo richiede che ogni vettore in $q$ sia $J(1)$ per qualche $w$.
:::

::: answer chk:jac-killing
1. Il primo dà $\gamma'$, a meno di una costante. Il secondo, relativo a $\gamma(0)$, dà $\sin t \, E(t)$ con il campo unitario parallelo $E \perp \gamma'$.
2. $\gamma(\frac{\pi}{2})$ e $\gamma(\frac{3\pi}{2})$ con molteplicità $1$, e $\gamma(\pi)$ e $\gamma(2\pi)$ con molteplicità $5$.
3. Qui $S_\nu$ è il numero $\frac{\cos\beta}{r}$. Se $\cos\beta > 0$, il punto focale sta in $t = \frac{r}{\cos\beta}$, sull'asse della circonferenza. Altrimenti non ce ne sono.
:::

::: answer chk:jac-computing
1. Per $n$ pari, poiché la molteplicità è $n - 1$.
2. Sì. La molteplicità $2n - 1$ è dispari.
3. Prendi $v = \nu$ e una base $E_a$ di $T_pS$, e parti con $A = 1$ e $B = -S_\nu$.
:::

## Esercizi

::: solution exr:jac-euclidean
$R = 0$ e i campi costanti sono paralleli, quindi $J'' = 0$ e $J(t) = u + tw$ con $u, w \in \mathbb{R}^n$. Per $\gamma(t) = p + tv$ prendi le rette $f(s, t) = p + su + t(v + sw)$.
:::

::: solution exr:jac-equator
$K = \frac{1}{4}$ lungo l'equatore, quindi $f'' + \frac{1}{4} f = 0$ e $f = 2\sin\frac{t}{2}$. Il primo zero è in $2\pi$, dove l'equatore torna al suo punto iniziale. In generale lo zero è in $c\pi$. Questo avviene dopo mezzo giro esattamente se $c > 1$.
:::

::: solution exr:jac-tangential
$(f\gamma')'' = f''\gamma'$ e $R_\gamma(f\gamma') = 0$. Quindi l'equazione è $f'' = 0$, e $f = \alpha + \beta t$. Se $f$ ha due zeri, allora $f = 0$.
:::

::: solution exr:jac-product-conjugate
Sia $s$ la lunghezza della parte di $\gamma'$ tangente a $S^2$. Per $s = 0$ tutti i campi di Jacobi sono lineari e non esiste un punto coniugato. Per $s > 0$ i campi dell'@ex:jac-product-density sono $\frac{\sin st}{s} E_1$ e $tE_2$. Una combinazione si annulla per $t > 0$ solo se la parte lungo $E_2$ è $0$ e $\sin st = 0$. Quindi i punti coniugati sono in $t = \frac{k\pi}{s}$ per $k = 1, 2, \dots$, con molteplicità $1$.
:::

::: solution exr:jac-wronskian
La connessione è metrica, quindi
$$ \big( \langle J', V \rangle - \langle J, V' \rangle \big)' = \langle J'', V \rangle + \langle J', V' \rangle - \langle J', V' \rangle - \langle J, V'' \rangle = -\langle R_\gamma J, V \rangle + \langle J, R_\gamma V \rangle = 0 $$
per l'@eq:jac-symmetric. Se $J$ e $V$ si annullano in un punto, la costante è $0$, e $\langle J', V \rangle = \langle J, V' \rangle$ lungo tutto $\gamma$.
:::

::: solution exr:jac-two-zeros
Per l'@eq:jac-tangential $\langle J, \gamma' \rangle$ è una funzione lineare $\alpha + \beta t$. Ha due zeri, quindi è $0$.
:::

::: solution exr:jac-sphere-determinant
Sia $r = |v| > 0$ e $\gamma(t) = \exp_p(tv/r)$. La derivata manda $v/r$ in $\gamma'(r)$. Per la @prop:jac-dexp e la @prop:jac-constant manda un versore $w \perp v$ in $\frac{\sin r}{r} E(r)$. Le immagini di una base ortonormale sono ortogonali, quindi il determinante è $\pm\big( \frac{\sin r}{r} \big)^{n-1}$, con segno $+$ se la base in $\gamma(r)$ è scelta con trasporto parallelo. Per $n \ge 2$ è $0$ esattamente quando $|v| = k\pi$ con $k = 1, 2, \dots$
:::

::: solution exr:jac-conjugate-symmetric
Sia $\gamma \colon [0, b] \to M$ che va da $p$ a $q$, e sia $\bar{\gamma}(t) = \gamma(b - t)$. Per un campo $J$ lungo $\gamma$ sia $\bar{J}(t) = J(b - t)$. Allora $\bar{J}'' (t) = J''(b - t)$. Il termine $R(J, \gamma')\gamma'$ contiene il fattore $\gamma'$ due volte, quindi il cambio di segno non ha effetto. Quindi $J \mapsto \bar{J}$ è un isomorfismo dai campi di Jacobi lungo $\gamma$ con zeri in tutti e due gli estremi a quelli lungo $\bar{\gamma}$. I due spazi hanno la stessa dimensione.
:::

::: solution exr:jac-revolution
1. Sia $e = \frac{1}{f} \partial_\theta$. Allora $\gamma' = \cos\psi \, \partial_r + \sin\psi \, e$, e $N = -\sin\psi \, \partial_r + \cos\psi \, e$ è un campo unitario parallelo ortogonale a $\gamma'$. Quindi $\partial_\theta = f \sin\psi \, \gamma' + f \cos\psi \, N$. Il primo coefficiente è la costante $c$ dell'@eq:rgeo-clairaut, come richiede l'@eq:jac-tangential. Il secondo è $f r'$.
2. Per la parte 1 il campo $f(r(t)) \, r'(t) \, N$ è un campo di Jacobi. Si annulla in $t_1$ e $t_2$. Non è il campo nullo, perché $f > 0$ e $r$ non è costante.
:::

::: solution exr:jac-boundary-values
L'applicazione $J \mapsto (J(0), J(b))$ dallo spazio dei campi di Jacobi a $T_{\gamma(0)}M \times T_{\gamma(b)}M$ è lineare, e tutti e due gli spazi hanno dimensione $2n$. Un campo nel suo nucleo si annulla in tutti e due gli estremi, quindi è nullo, perché gli estremi non sono coniugati. Quindi l'applicazione è biiettiva.

Su una circonferenza massima con $b = \pi$ ogni campo di Jacobi con $J(0) = 0$ ha $J(\pi) = \beta\pi\gamma'(\pi)$. Per $w \perp \gamma'(\pi)$, $w \ne 0$, non esiste alcun campo con $u = 0$. Per $w = 0$ si hanno i campi $\sin t \, E$ per ogni campo parallelo $E \perp \gamma'$.
:::

::: solution exr:jac-cpn-ball
Per l'@ex:rgeo-cpn $\exp_p$ è un diffeomorfismo sulla palla di raggio $\frac{\pi}{2}$. La densità dell'@eq:jac-cpn è la stessa per tutte le direzioni. Quindi per l'@eq:jac-polar-volume il volume è
$$ \mathrm{vol}(S^{2n-1}) \int_0^r \sin^{2n-1} t \cos t \, dt = \frac{2\pi^n}{(n-1)!} \cdot \frac{\sin^{2n} r}{2n} = \frac{\pi^n}{n!} \sin^{2n} r . $$
Per $r = \frac{\pi}{2}$ questo dà $\frac{\pi^n}{n!}$, il volume di tutto $\mathbb{C}P^n$. Ciò che resta fuori dalla palla è un $\mathbb{C}P^{n-1}$, un insieme di volume $0$.
:::

::: solution exr:jac-linear-growth
Prendi $dx^2 + f(x)^2 dy^2$ su $\mathbb{R}^2$ con $f(x) = 1 + x^4$. Allora $K = -\frac{f''}{f} = -\frac{12x^2}{1 + x^4} \le 0$, e $K = 0$ solo per $x = 0$. Sia $\gamma(t) = (0, t)$. È una geodetica di velocità unitaria, perché $f(0) = 1$ e $f'(0) = 0$. Lungo di essa $K = 0$, quindi $J'' = 0$ e $J = tE$ con un campo parallelo $E$. Quindi $|J(t)| = t \, |J'(0)|$. Ogni insieme aperto intorno a un punto di $\gamma$ contiene punti con $K < 0$.
:::

::: solution exr:jac-biinvariant
1. Per campi invarianti a sinistra $R(X, Y)Z = -\frac{1}{4} [[X, Y], Z]$ (@exr:lcc-lie-group con $c = \frac{1}{2}$). Quindi $R_\gamma Y = -\frac{1}{4} [[Y, X], X] = -\frac{1}{4} [X, [X, Y]]$. La matrice in un riferimento invariante a sinistra è costante. Un campo con componenti $y(t)$ in questo riferimento ha derivata $y' + \frac{1}{2} (\operatorname{ad} X) y$. Quindi i campi paralleli sono $e^{-\frac{t}{2} \operatorname{ad} X} y_0$. Questa matrice commuta con $(\operatorname{ad} X)^2$, quindi $R_\gamma$ è la stessa matrice costante in un riferimento parallelo.
2. L'applicazione $\operatorname{ad} X$ è antisimmetrica. Quindi i suoi autovalori sono $0$ e coppie $\pm i\lambda_j$ con $\lambda_j > 0$, e ogni coppia dà un piano nell'algebra di Lie su cui $R_\gamma = \frac{1}{4} \lambda_j^2$. I campi di Jacobi con $J(0) = 0$ sono somme di campi $\sin(\frac{1}{2} \lambda_j t) E$ con $E$ parallelo in uno di questi piani, e $tE$ con $E$ nel nucleo. Quindi i punti coniugati sono in $t = \frac{2\pi k}{\lambda_j}$ per $k = 1, 2, \dots$. La molteplicità è il doppio del numero degli $j$ con $\lambda_j t \in 2\pi\mathbb{Z}$, quindi è pari.
3. Per la sfera unitaria $S^3$ si ha $K = 1 = \frac{1}{4} |[X, Y]|^2$ per $X, Y$ ortonormali (@prop:rcur-biinvariant). Quindi $\lambda = 2$, e i punti coniugati sono in $k\pi$ con molteplicità $2$.
:::

::: solution exr:jac-hypersurface-focal
1. Per l'@eq:jac-centres i punti focali sono in $t = \frac{1}{\kappa_i}$ per le $\kappa_i$ positive. Il più piccolo di questi numeri appartiene alla $\kappa_i$ più grande, che è $\kappa$.
2. Sia $x(s)$ una curva in $S$ con $x(0) = p$ e $x'(0) = X$, e sia $h(s) = |x(s) - q|^2$. Allora $h'(0) = -2t \langle X, \nu \rangle = 0$ e
$$ h''(0) = 2|X|^2 + 2 \langle x''(0), p - q \rangle = 2|X|^2 - 2t \langle x''(0), \nu \rangle = 2 \big( |X|^2 - t \langle S_\nu X, X \rangle \big) , $$
perché la parte normale di $x''(0)$ è $\mathrm{II}(X, X)$. Quindi $p$ è un punto critico di $|x - q|^2$ su $S$ con derivata seconda $2(1 - t\kappa_i)$ nella direzione $e_i$. Per $\kappa > 0$ e $t < \frac{1}{\kappa}$, e per $\kappa \le 0$ e ogni $t > 0$, è positiva in tutte le direzioni, e $p$ è un minimo locale stretto. Per $t > \frac{1}{\kappa} > 0$ è negativa nella direzione dell'autovettore di $\kappa$.
:::

::: solution exr:jac-four-cusps
1. Sia $p$ l'estremo del primo asse, e misura $\alpha$ a partire dal secondo asse. Le riflessioni nei due piani coordinati attraverso il primo asse sono isometrie di $E$ che fissano $p$. Trasportano geodetiche in geodetiche e punti coniugati in punti coniugati. Quindi $\rho(-\alpha) = \rho(\alpha)$ e $\rho(\pi - \alpha) = \rho(\alpha)$. La derivata della prima equazione in $0$ e $\pi$, e della seconda in $\pm\frac{\pi}{2}$, dà $\rho' = 0$ lì.

    Vicino a ognuna di queste direzioni $\rho'$ è una funzione dispari. La funzione $\rho$ è analitica e non costante, quindi $\rho'$ cambia segno lì. Per il teorema queste sono tutte le cuspidi.
2. `TestCusps` trova quattro cuspidi in ogni caso, con $180$ direzioni. Per i semiassi $1, 1.2, 1.5$ i valori di $\rho$ vanno da $3.12016$ a $4.56143$ in $(1, 0, 0)$, da $2.88773$ a $4.75553$ in $(0, 1.2, 0)$ e da $3.57073$ a $4.41406$ in $(0, 0, 1.5)$. Gli altri punti sono $(0.7821, 0.5127, 0.6804)$, $(-0.1621, 0.4249, 1.3816)$ e $(0.6442, 0, 1.1473)$ su questo ellissoide, e un punto su ognuno degli ellissoidi $2, 1.5, 1$ e $1, 1.1, 3$.
3. L'intervallo dei valori di $\rho$ si riduce a un punto. Il punto ombelicale è $(0.59330, 0, 1.20748)$. In $(0.6442, 0, 1.1473)$ i valori vanno da $3.76254$ a $4.03088$, e nel punto più vicino $(0.5972, 0.0072, 1.2031)$ da $3.94474$ a $3.97905$. Ci sono ancora quattro cuspidi, su una curva sempre più piccola. Nel punto ombelicale tutte le lunghezze sono $3.96636$, e la curva è il punto antipodale.
:::

::: solution exr:jac-analytic
1. Sia $c \colon [0, 1] \to M$ una curva da $p \in U$. Per il @lem:rgeo-uniformly-normal e per la compattezza esiste un $\rho > 0$ tale che $\exp$ è un diffeomorfismo dalla palla di raggio $\rho$ su $B_\rho(c(s))$ per ogni $s$.

    *Un passo.* Sia $\psi$ un'isometria da un intorno di $c(s)$ a un insieme aperto di $M'$. Sia $\varphi_s = \exp_{\psi(c(s))} \circ \, d\psi \circ (\exp_{c(s)})^{-1}$ su $B_\rho(c(s))$. Per l'@eq:rgeo-exp-isometry $\varphi_s = \psi$ vicino a $c(s)$. La forma $\varphi_s^* g' - g$ è analitica sulla palla e si annulla vicino al suo centro. La palla è connessa, quindi la forma è $0$, e $\varphi_s$ è un'isometria locale su tutta la palla.

    *Lungo una curva.* Scegli $0 = s_0 < \dots < s_k = 1$ con $c([s_i, s_{i+1}]) \subset B_\rho(c(s_i))$. Parti con $\psi = \varphi$ in $s_0$. Nel passo in $s_{i+1}$ prendi come $\psi$ l'applicazione $\varphi_{s_i}$ vicino a $c(s_{i+1})$. Il risultato è un'isometria locale vicino a ogni punto $c(s)$. Per il @thm:rgeo-isometry-rigidity non dipende dalla suddivisione: l'insieme degli $s$ dove due risultati coincidono vicino a $c(s)$ è aperto e chiuso.

    *Indipendenza dalla curva.* Se una curva $\tilde{c}$ con gli stessi estremi è vicina a $c$, allora anche $\tilde{c}([s_i, s_{i+1}]) \subset B_\rho(c(s_i))$. Le applicazioni $\varphi_{s_i}$ e $\varphi_{s_{i+1}}$ coincidono vicino a $\tilde{c}(s_{i+1})$, per la rigidità sulla parte dell'intersezione delle loro palle connessa con $c(s_{i+1})$. Quindi $\tilde{c}$ dà lo stesso risultato alla fine. Quindi un'omotopia a estremi fissi non cambia il risultato. Poiché $M$ è semplicemente connessa, $\Phi(c(1)) = \varphi_{s_k}(c(1))$ dipende solo da $c(1)$. È un'isometria locale, e $\Phi = \varphi$ su $U$, per curve in $U$.
2. La parte 1 per $\varphi^{-1}$ dà un'isometria locale $\Psi \colon M' \to M$. L'applicazione $\Psi \circ \Phi$ è l'identità su $U$, quindi per la rigidità è l'identità di $M$. Allo stesso modo $\Phi \circ \Psi$ è l'identità. Senza la condizione su $M'$ questo è falso: per il piano $M$ e un toro piatto $M'$ l'applicazione $\Phi$ è la proiezione, che non è iniettiva.
3. Sia $M = S^2$, e sia $M'$ la sfera $S^2$ con una metrica modificata in un piccolo disco, in modo che $K$ non sia costante. L'identità di un insieme aperto esterno al disco è un'isometria. Un'isometria locale $\Phi \colon M \to M'$ avrebbe immagine aperta e compatta. Quindi $\Phi$ sarebbe suriettiva, e $M'$ avrebbe $K = 1$ ovunque. Ambrose suppone invece che $\varphi$ abbia una proprietà come l'@eq:jac-cartan lungo tutte le spezzate geodetiche da $p$: i trasporti paralleli lungo spezzate geodetiche corrispondenti mandano $R$ in $R'$.
:::

::: solution exr:jac-hundred
Il test `TestHundred` usa i punti `Point(p, q)` con $\cos p = 1 - \frac{2i - 1}{100}$ e $q = 2\pi i\sqrt{2}$, e l'angolo $2\pi i\sqrt{3}$ della direzione, per $i = 1, \dots, 100$. La lunghezza minima è $2.85839$, la massima è $4.84296$, e la media è $3.89149$. Raddoppiare il numero di passi non cambia nessuna lunghezza di più di $10^{-8}$.

Su questo ellissoide $K$ va da $\frac{a^2}{b^2 c^2} = 0.30864$ a $\frac{c^2}{a^2 b^2} = 1.56250$. I numeri $\pi/\sqrt{K}$ sono $5.65487$ e $2.51327$, e tutte le lunghezze sono comprese tra questi due. Questo è sempre vero. Per esempio sia $K \le k$, sia $f$ la soluzione dell'@eq:jac-surface con primo zero $t_0$, e sia $g = \mathrm{sn}_k$. Allora $(f'g - fg')' = (k - K)fg \ge 0$ fintanto che $f, g \ge 0$. Se $t_0 < \frac{\pi}{\sqrt{k}}$, allora $f'(t_0) g(t_0) \ge 0$. Ma $f'(t_0) < 0$ e $g(t_0) > 0$. L'altro limite segue con i ruoli di $f$ e $g$ scambiati.
:::

::: solution exr:jac-lean
La regola del prodotto dà $(-kf)g + f'g' - \big( f'g' + f(-kg) \big)$, e `ring` mostra che questo è $0$.

```lean
example (k f g f' g' : ℝ → ℝ) (hf : ∀ t, HasDerivAt f (f' t) t)
    (hf' : ∀ t, HasDerivAt f' (-k t * f t) t) (hg : ∀ t, HasDerivAt g (g' t) t)
    (hg' : ∀ t, HasDerivAt g' (-k t * g t) t) (t : ℝ) :
    HasDerivAt (fun s => f' s * g s - f s * g' s) 0 t :=
  (((hf' t).mul (hg t)).sub ((hf t).mul (hg' t))).congr_deriv (by ring)
```
:::
