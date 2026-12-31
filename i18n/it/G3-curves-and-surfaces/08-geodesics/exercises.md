---
title: Esercizi
source: content/G3-curves-and-surfaces/08-geodesics/exercises.md
source_hash: "4593bb9f"
translator: agent
reviewed_by: ""
---

::: exercise exr:geo-sphere-equations {level=1}
Sia $\mathbf{x}(u, v) = (\cos v\cos u, \cos v\sin u, \sin v)$ la carta della sfera unitaria dell'@ex:geo-transport-latitude.

1. Scrivi l'@eq:geo-equations in questa carta.
2. Dimostra che l'equatore $(t, 0)$ e il meridiano $(u_0, t)$ le soddisfano.
3. Dimostra che la prima equazione dice $(u'\cos^2 v)' = 0$. Quale relazione della @sec:geo-clairaut è questa?
:::

::: exercise exr:geo-torus-kg {level=1}
Sia $\mathbf{x}(u, v) = ((A + R\cos v)\cos u, (A + R\cos v)\sin u, R\sin v)$ la carta del toro con $A > R > 0$, con la normale della carta.

1. Usa l'@eq:geo-kg-lines per trovare $\kappa_g$ del parallelo $v = v_0$.
2. Quali paralleli sono geodetiche?
3. Il parallelo $v = v_0$ è una circonferenza di raggio $A + R\cos v_0$. Usa l'@eq:geo-split per trovare $\lvert k_n \rvert$ lungo il parallelo, e confronta con le curvature principali del toro.
:::

::: exercise exr:geo-cylinder-transport {level=1}
Sia $\mathbf{x}(u, z) = (\cos u, \sin u, z)$ la carta del cilindro.

1. Dimostra che tutti gli otto simboli di Christoffel di questa carta sono nulli.
2. Dimostra che un campo tangente $a\,\mathbf{x}_u + b\,\mathbf{x}_z$ lungo una qualsiasi curva della carta è parallelo esattamente quando $a$ e $b$ sono costanti. Concludi che il trasporto lungo un giro completo della circonferenza $z = 0$ riporta ogni vettore in se stesso.
3. Dimostra che lungo l'elica $(\cos t, \sin t, t)$ il campo tangente è parallelo, e che anche il campo $\mathbf{x}_z$ è parallelo.
:::

::: exercise exr:geo-helix {level=2}
Sul cilindro $x^2 + y^2 = 1$ siano $\mathbf{p} = (1, 0, 0)$ e $\mathbf{q} = (1, 0, h)$ con $h > 0$.

1. Usa la @prop:geo-cylinder per dimostrare che le geodetiche $\boldsymbol{\gamma} \colon [0, 1] \to S$ con $\boldsymbol{\gamma}(0) = \mathbf{p}$ e $\boldsymbol{\gamma}(1) = \mathbf{q}$ sono le curve $\boldsymbol{\gamma}_k(t) = (\cos 2\pi kt, \sin 2\pi kt, ht)$ con $k \in \mathbb{Z}$. Trova le loro lunghezze.
2. Ogni curva $(\cos u(t), \sin u(t), z(t))$ ha una funzione angolo continua $u$ per il @thm:gpc-lifting. Usa questo fatto per dimostrare che ogni curva liscia a tratti da $\mathbf{p}$ a $\mathbf{q}$ ha lunghezza almeno $h$. Quali delle geodetiche $\boldsymbol{\gamma}_k$ sono curve più brevi?
3. Sia $\mathbf{q}' = (-1, 0, h)$. Trova le geodetiche su $[0, 1]$ da $\mathbf{p}$ a $\mathbf{q}'$ e la più breve tra loro. Quante curve più brevi collegano $\mathbf{p}$ e $\mathbf{q}'$?
:::

::: exercise exr:geo-holonomy {level=2}
Sulla sfera unitaria siano $\mathbf{n} = (0, 0, 1)$, $\mathbf{a} = (1, 0, 0)$ e $\mathbf{b} = (0, 1, 0)$. Il triangolo geodetico $T$ con questi vertici ha per lati tre archi di circonferenza massima, ognuno di lunghezza $\pi/2$, e tre angoli retti.

1. Lungo una geodetica il campo tangente è parallelo. Usa il @thm:geo-transport-isometry per dimostrare che il trasporto parallelo lungo una geodetica conserva l'angolo tra il vettore e la tangente.
2. Trasporta il vettore $(1, 0, 0)$ in $\mathbf{n}$ lungo l'arco da $\mathbf{n}$ ad $\mathbf{a}$, poi lungo l'arco da $\mathbf{a}$ a $\mathbf{b}$, poi lungo l'arco da $\mathbf{b}$ a $\mathbf{n}$. Dimostra che il risultato è $(0, 1, 0)$.
3. Di che angolo è ruotato il vettore? Confronta con l'area di $T$.
:::

::: exercise exr:geo-cone-clairaut {level=2}
Sia $0 < \alpha < \pi/2$, e sia $\mathbf{x}(u, v) = (v\sin\alpha\cos u, v\sin\alpha\sin u, v\cos\alpha)$, $v > 0$, il cono dell'@exr:ffm-cone, con semiapertura $\alpha$.

1. Scrivi l'@eq:geo-clairaut-integral per questo cono. Dimostra che una geodetica di velocità unitaria che non è una generatrice ha $c \ne 0$, e che resta a distanza almeno $\lvert c \rvert/\sin\alpha$ dal vertice.
2. Sia $\psi = u\sin\alpha$. Dimostra che la metrica diventa $dv^2 + v^2\,d\psi^2$, la metrica del piano in coordinate polari. Concludi che ogni geodetica che non è una generatrice soddisfa $v\cos(\psi - \psi_0) = d$ per costanti $\psi_0$ e $d > 0$, con $\lvert \psi - \psi_0 \rvert < \pi/2$.
3. Dimostra che la geodetica della parte 2 incontra se stessa se e solo se $\sin\alpha < 1/2$. Quante volte incontra se stessa?
:::

::: exercise exr:geo-energy-length {level=2}
Sia $\boldsymbol{\alpha} \colon [a, b] \to S$ liscia a tratti.

1. Dimostra $L(\boldsymbol{\alpha})^2 \le 2(b - a)\,\mathcal{E}(\boldsymbol{\alpha})$, con uguaglianza se e solo se $\boldsymbol{\alpha}$ ha velocità costante.
2. Sia $\boldsymbol{\alpha}$ quella di energia minima tra le curve lisce a tratti $[a, b] \to S$ da $\mathbf{p}$ a $\mathbf{q}$ i cui tratti sono regolari. Dimostra che ha velocità costante e che è la più breve di queste curve. Puoi usare il fatto che ogni curva di questo tipo ha una parametrizzazione su $[a, b]$ a velocità costante e con tratti regolari.
3. Viceversa, sia $\boldsymbol{\alpha}$ una curva più breve da $\mathbf{p}$ a $\mathbf{q}$ a velocità costante su $[a, b]$. Dimostra che ha energia minima tra le curve della parte 2.
:::

::: exercise exr:geo-half-plane {level=2}
Sia $E = G = 1/v^2$ e $F = 0$ sul semipiano $v > 0$, la superficie astratta dell'@ex:egr-half-plane. Le sue geodetiche sono le soluzioni dell'@eq:geo-geodesic per questa metrica.

1. Usa i simboli dell'@exr:egr-half-plane-symbols per scrivere l'@eq:geo-equations. Dimostra che $(u_0, e^t)$ è una geodetica di velocità unitaria.
2. Dimostra che $u'/v^2$ è costante lungo ogni geodetica.
3. Dimostra che $(a + R\tanh t, R/\cosh t)$ è una geodetica di velocità unitaria per $a \in \mathbb{R}$ e $R > 0$, e che la sua traccia è una semicirconferenza con centro sull'asse $u$. Concludi con il @thm:geo-existence che ogni geodetica percorre una semiretta verticale o una semicirconferenza di questo tipo.
:::

::: exercise exr:geo-area-proof {level=3}
Sia $A(r)$ l'area del disco geodetico $\exp_{\mathbf{p}}(B_r(\mathbf{0}))$, dove $r$ è abbastanza piccolo perché il disco stia in un intorno normale di $\mathbf{p}$.

1. Dimostra che $A(r) = \int_0^{2\pi}\!\int_0^r g(\rho, \theta)\,d\rho\,d\theta$, con $g$ come nel @thm:geo-jacobi-polar. Spiega perché il raggio che la carta polare omette non cambia l'area.
2. Usa l'@eq:geo-g-taylor per dimostrare $A(r) = \pi r^2 - \frac{\pi}{12}K(\mathbf{p})\,r^4 + O(r^5)$. Confronta $A'(r)$ con l'@eq:geo-circumference.
3. Sulla sfera unitaria, $A(r) = 2\pi(1 - \cos r)$. Usala per controllare la formula della parte 2.
:::

::: exercise exr:geo-clairaut-region {level=3}
Sia $\boldsymbol{\gamma}$ una geodetica di velocità unitaria su una superficie di rotazione come nella @sec:geo-clairaut, con la costante di Clairaut $c$.

1. Dimostra che $\varphi \ge \lvert c \rvert$ lungo $\boldsymbol{\gamma}$, e che $\boldsymbol{\gamma}$ è tangente al parallelo in ogni punto dove $\varphi = \lvert c \rvert$.
2. Sia $S$ il catenoide $\mathbf{x}(u, v) = (\cosh v\cos u, \cosh v\sin u, v)$. Dimostra che $G v'^2 = 1 - c^2/\cosh^2 v$. Per $\lvert c \rvert < 1$, dimostra che $v$ è monotona e che $v(t) \to \pm\infty$ per $t \to \pm\infty$, o viceversa.
3. Per $\lvert c \rvert > 1$, dimostra che la geodetica non attraversa il collo $v = 0$, e che $v'$ cambia segno esattamente una volta. Che cosa succede per $\lvert c \rvert = 1$?
:::

::: exercise exr:geo-sphere-shortest {level=3}
Siano $\mathbf{p}$ e $\mathbf{q}$ punti della sfera unitaria con $\langle \mathbf{p}, \mathbf{q} \rangle = \cos r$, $0 < r < \pi$, e sia $\boldsymbol{\alpha} \colon [a, b] \to S$ una curva liscia a tratti da $\mathbf{p}$ a $\mathbf{q}$. Sia $\psi(t) = \arccos\langle \boldsymbol{\alpha}(t), \mathbf{p} \rangle$.

1. Dove $0 < \psi < \pi$, scrivi $\boldsymbol{\alpha} = \cos\psi\,\mathbf{p} + \sin\psi\,\mathbf{e}$ con un versore $\mathbf{e}(t)$ ortogonale a $\mathbf{p}$. Dimostra che $\lVert \boldsymbol{\alpha}' \rVert^2 = \psi'^2 + \sin^2\psi\,\lVert \mathbf{e}' \rVert^2$.
2. Concludi che $L(\boldsymbol{\alpha}) \ge r$. Considera gli istanti in cui $\psi = 0$ o $\psi = \pi$.
3. Dimostra che $L(\boldsymbol{\alpha}) = r$ solo se $\boldsymbol{\alpha}$ percorre una volta l'arco minore della circonferenza massima per $\mathbf{p}$ e $\mathbf{q}$. Che cosa cambia per $r = \pi$?
:::

::: exercise exr:geo-clairaut1733 {level=4 source=clairaut1733}
In una memoria letta all'Accademia di Parigi nel dicembre 1733 [@clairaut1733], Clairaut studiò la curva che Cassini aveva tracciato sulla Terra perpendicolarmente al meridiano di Parigi. Dimostrò che il metodo dei topografi traccia una curva in cui ogni lato e il prolungamento del lato precedente stanno sempre in un piano perpendicolare alla superficie. Concluse che la curva è la linea più breve tra i suoi punti. Lì compare la relazione del @thm:geo-clairaut, con l'angolo rispetto al meridiano.

1. Usa la @prop:geo-principal-normal e l'@eq:geo-split per dimostrare che una curva di velocità unitaria e $\kappa \ne 0$ i cui piani osculatori contengono la normale alla superficie è una geodetica.
2. Sia $\psi$ l'angolo tra una geodetica di velocità unitaria su una superficie di rotazione e il meridiano. Dimostra che l'@eq:geo-clairaut-integral dice $r\sin\psi = c$ finché $0 \le \theta \le \pi/2$.
3. Sia $S$ lo sferoide $(a\cos v\cos u, a\cos v\sin u, b\sin v)$ con $a > b > 0$. La perpendicolare al meridiano alla latitudine $v_0 \in (0, \pi/2)$ è la geodetica che parte da lì nella direzione di $\mathbf{x}_u$. Dimostra che resta tra le latitudini $-v_0$ e $v_0$, e che attraversa l'equatore con un angolo $v_0$.
:::

::: exercise exr:geo-gauss1827 {level=4 source=gauss1827}
Nell'Articolo 15 delle sue Disquisitiones [@gauss1827], Gauss dimostra questo: traccia infinite linee più brevi di uguale lunghezza su una superficie curva a partire dallo stesso punto; allora la linea che unisce i loro estremi è normale a ognuna di esse. Aggiunge una dimostrazione senza calcolo. Siano $AB$ e $AB'$ linee più brevi di uguale lunghezza con un angolo piccolo in $A$, e sia l'angolo in $B$ tra $BB'$ e $BA$ uguale a $\pi/2 - \omega$ con $\omega > 0$. Prendi $C$ su $BA$ con $BC = BB'/\sin\omega$, e considera piano il triangolo piccolo $BB'C$.

1. Dimostra che il teorema di Gauss è un caso particolare del @thm:geo-gauss-lemma.
2. Dimostra che $CB' = BC\cos\omega$ in un triangolo piano $BB'C$ con questi dati. Concludi che il cammino da $A$ a $C$ e poi a $B'$ ha lunghezza $AB' - BC(1 - \cos\omega)$: contraddizione. Quale passaggio non è esatto, e perché il ragionamento resta convincente per triangoli piccoli?
3. Nell'Articolo 19 Gauss scrive la metrica come $dp^2 + m^2\,dq^2$, dove $p$ è la lunghezza lungo le linee più brevi da un punto e $q$ è il loro angolo in quel punto. Trova la misura di curvatura $k = -\frac{1}{m}\frac{\partial^2 m}{\partial p^2}$, con $m = 0$ e $\partial m/\partial p = 1$ in $p = 0$. Confronta con il @thm:geo-jacobi-polar, e dimostra che $\int_0^P k\,m\,dp = 1 - \frac{\partial m}{\partial p}(P, q)$. Gauss usa questo integrale nell'Articolo 20 per la curvatura di un triangolo geodetico, e il Capitolo 9 lo riprende.
:::

::: exercise exr:geo-bertrand1848 {level=4 source=bertrand1848}
Nel 1848 Bertrand diede una breve dimostrazione del fatto che $K$ è intrinseca [@bertrand1848]. Fissa un estremo di un filo corto in un punto $O$ della superficie e lo fa ruotare, tenendolo teso sulla superficie. L'altro estremo traccia una curva, e la sua lunghezza non cambia quando pieghiamo la superficie. Bertrand calcola questa lunghezza. Diguet [@diguet1848] e Puiseux [@puiseux1848] diedero altre dimostrazioni nello stesso volume. Siano $k_1$, $k_2$ le curvature principali in $O$, sia $\omega$ l'angolo con la prima direzione principale, e sia $s$ la lunghezza del filo. Trascura i termini dell'ordine $s^4$.

1. La geodetica radiale nella direzione $\omega$ ha curvatura $\lvert k_n(\omega) \rvert$ in $O$, con $k_n(\omega) = k_1\cos^2\omega + k_2\sin^2\omega$ per la formula di Eulero del @thm:gmap-euler. Spiega perché. Dimostra che la proiezione della curva sul piano tangente in $O$ ha raggio polare $\rho(\omega) = s - k_n(\omega)^2 s^3/6$.
2. La curva sta all'altezza $h(\omega) = k_n(\omega)s^2/2$ sopra il piano tangente. Dimostra che la sua lunghezza è $\int_0^{2\pi} \big( \rho + h_\omega^2/(2s) \big)\,d\omega = 2\pi s - \frac{\pi}{3}k_1k_2\,s^3$.
3. Sulla sfera unitaria la curva è una circonferenza di lunghezza $2\pi\sin s$. Dimostra che la stima $\frac{3}{\pi}(2\pi s - C(s))/s^3$ dell'@eq:geo-circumference ha lì un errore $s^2/20 + O(s^4)$.
:::

::: exercise exr:geo-shooting-compute {level=2 compute=true}
Usa `TorusSymbols`, `Shoot` e `Geodesic` del pacchetto `examples/G3/geodesic`, con il toro $A = 2$, $R = 0.8$ e i punti $\mathbf{p} = (0, 0.3)$ e $\mathbf{q} = (1.5, 2.0)$ nella carta, come nella @sec:geo-numeric.

1. I punti $(1.5, 2.0 - 2\pi)$ e $(1.5 - 2\pi, 2.0)$ della carta danno lo stesso punto del toro di $\mathbf{q}$. Usa il metodo di tiro da $\mathbf{p}$ verso ognuno dei due, con l'ipotesi iniziale $\mathbf{w}$ uguale alla differenza tra il bersaglio e $\mathbf{p}$, e con $400$ passi. Scrivi il numero di passi del metodo di Newton, $\mathbf{w}$ e la lunghezza della geodetica.
2. Per il bersaglio $\mathbf{q}$ e l'ipotesi iniziale $(1.5, 1.7)$, calcola $\mathbf{w}$ con $n = 25, 50, 100, 200, 400$ passi, e confronta con il valore per $n = 800$. Dimostra che l'errore diminuisce di un fattore vicino a $16$ quando $n$ raddoppia. Perché?
3. Lungo la geodetica del test, calcola la costante di Clairaut dell'@eq:geo-clairaut-integral all'inizio, e verifica che resta costante nei punti restituiti da `Geodesic`.
:::

::: exercise exr:geo-lean {level=2 lean=true}
La dimostrazione che un campo parallelo ha lunghezza costante usa $\langle \mathbf{w}, \mathbf{w} \rangle' = 2\langle \mathbf{w}', \mathbf{w} \rangle$, e la dimostrazione del @thm:geo-transport-isometry usa la stessa regola per due campi. Completa le due dimostrazioni in Lean, per curve in $\mathbb{R}^3$ con derivate note. I lemmi `HasDerivAt.inner`, `is_const_of_deriv_eq_zero`, `real_inner_self_eq_norm_sq` e `sq_eq_sq₀` aiutano.

```lean
example (v a : ℝ → EuclideanSpace ℝ (Fin 3)) (hv : ∀ t, HasDerivAt v (a t) t)
    (h : ∀ t, inner ℝ (v t) (a t) = 0) (s t : ℝ) : ‖v s‖ = ‖v t‖ := by
  sorry

example (v w a b : ℝ → EuclideanSpace ℝ (Fin 3)) (hv : ∀ t, HasDerivAt v (a t) t)
    (hw : ∀ t, HasDerivAt w (b t) t) (h : ∀ t, inner ℝ (a t) (w t) + inner ℝ (v t) (b t) = 0)
    (s t : ℝ) : inner ℝ (v s) (w s) = inner ℝ (v t) (w t) := by
  sorry
```
:::

::: lean exr:geo-lean
:::
