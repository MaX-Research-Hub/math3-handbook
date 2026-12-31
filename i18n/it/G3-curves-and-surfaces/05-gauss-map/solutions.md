---
title: Soluzioni
source: content/G3-curves-and-surfaces/05-gauss-map/solutions.md
source_hash: "ca50aad4"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:gmap-gauss-map
1. Il piano è l'insieme degli zeri di $z - 2x + y$, con gradiente $(-2, 1, 1)$. Quindi $\mathbf{N} = (-2, 1, 1)/\sqrt6$ in tutti i punti, e l'immagine dell'applicazione di Gauss è questo unico punto.
2. Nei punti con $x^2 + y^2 = 3$ la normale $(-x, -y, 1)/\sqrt{1 + x^2 + y^2}$ ha coordinata $z$ pari a $1/2$. Quindi l'immagine è la circonferenza $z = 1/2$ di $S^2$, all'angolo $60^\circ$ dal polo nord.
:::

::: answer chk:gmap-shape-operator
1. Il gradiente di $h = 3x^2 - xy + y^2$ è $\mathbf{0}$ nell'origine, quindi vale la @prop:gmap-height e $B$ è la matrice hessiana. Quindi $e = 6$, $f = -1$, $g = 2$.
2. La carta $r\,\mathbf{x}$ ha la stessa normale unitaria di $\mathbf{x}$ e le derivate $r\,\mathbf{x}_\theta$, $r\,\mathbf{x}_\varphi$. Quindi $E = r^2\cos^2\varphi$, $F = 0$, $G = r^2$ e per l'@ex:gmap-forms vale $e = -r\cos^2\varphi$, $f = 0$, $g = -r$. Cioè $B = -M/r$.
:::

::: answer chk:gmap-normal-curvature
1. L'elica ha $\boldsymbol{\alpha}'' = (-r\cos t, -r\sin t, 0)$ e velocità $\sqrt{r^2 + c^2}$, e la normale esterna è $(\cos t, \sin t, 0)$. Quindi $k_n = \langle \boldsymbol{\alpha}'', \mathbf{N} \rangle/(r^2 + c^2) = -r/(r^2 + c^2)$.
2. La sfera unitaria ha $k_n = \pm 1$ in tutte le direzioni, quindi $2\lvert\cos\theta\rvert = 1$ e $\theta = 60^\circ$ oppure $120^\circ$. Il piano osculatore contiene $\mathbf{n}$, e $\mathbf{n}$ forma l'angolo $60^\circ$ con la retta normale.
:::

::: answer chk:gmap-principal
1. $k_n = 3\cos^2 60^\circ + \sin^2 60^\circ = 3/4 + 3/4 = 3/2$. L'equazione $3\cos^2\theta + \sin^2\theta = 2$ dà $\cos^2\theta = 1/2$, quindi le direzioni sono a $\pm 45^\circ$ da $\mathbf{e}_1$.
2. Per la formula di Eulero $k_n(\theta) = m + a\cos 2\theta$ con $a = (k_1 - k_2)/2 \ge 0$. Se $a > 0$, la funzione $\cos 2\theta$ assume ogni valore al massimo per due valori di $\theta$ in $[0, \pi)$, quindi $k_n$ non può essere uguale in tre direzioni diverse. Quindi $a = 0$ e $k_1 = k_2$.
:::

::: answer chk:gmap-lines
1. Per la @prop:gmap-asymptotic, $\tan^2\theta_0 = 3$, quindi le direzioni asintotiche sono a $\pm 60^\circ$ da $\mathbf{e}_1$.
2. Per l'@exr:gmap-graph il segno di $k_1k_2$ è il segno di $h_{xx}h_{yy} - h_{xy}^2 = 2 \cdot 6y - 0 = 12y$. Quindi i punti con $y > 0$ sono ellittici e quelli con $y < 0$ sono iperbolici. Sulla retta $y = 0$ la matrice $B$ ha l'elemento $e = 2/w \ne 0$, quindi questi punti sono parabolici e non ci sono punti piani.
:::

::: answer chk:gmap-coordinates
1. Per l'@ex:gmap-forms, $E = r^2$, $F = 0$, $G = 1$ ed $e = -r$, $f = g = 0$. Quindi l'@eq:gmap-principal-equation è $r^2k^2 + rk = 0$, con radici $k = 0$ e $k = -1/r$.
2. Per l'@eq:gmap-torus il parallelo ha $-\cos v/(A + R\cos v)$ e il meridiano $-1/R$. Sono uguali quando $R\cos v = A + R\cos v$, cioè $A = 0$. Poiché $A > 0$, non sono mai uguali e il toro non ha punti ombelicali.
:::

## Esercizi

::: solution exr:gmap-cylinder
1. La normale in $(x, y, z)$ è ortogonale alle generatrici e alle circonferenze, quindi è il versore $(x, y, 0)/r$, diretto verso l'esterno. La sua immagine è l'insieme dei $(\cos u, \sin u, 0)$, cioè l'equatore.
2. Lungo la circonferenza la normale ruota con il punto: $d\mathbf{N}_{\mathbf{p}}((-y, x, 0)/r) = (-y, x, 0)/r^2$. Lungo la generatrice la normale è costante, quindi $d\mathbf{N}_{\mathbf{p}}(0, 0, 1) = \mathbf{0}$. L'immagine di $d\mathbf{N}_{\mathbf{p}}$ è una retta, quindi il suo rango è $1$.
3. $W = -d\mathbf{N}$ ha autovalore $-1/r$ sul parallelo e $0$ sulla generatrice. Quindi $k_1 = 0$ lungo la generatrice, $k_2 = -1/r$ lungo il parallelo e per la formula di Eulero $k_n = -\cos^2\theta/r$ nella direzione che forma l'angolo $\theta$ con il parallelo.
:::

::: solution exr:gmap-graph
1. $\mathbf{x}_u = (1, 0, h_u)$ e $\mathbf{x}_v = (0, 1, h_v)$ danno $\mathbf{x}_u \times \mathbf{x}_v = (-h_u, -h_v, 1)$, con lunghezza $w$. Le derivate seconde $(0, 0, h_{uu})$, $(0, 0, h_{uv})$, $(0, 0, h_{vv})$ danno $e$, $f$, $g$ per l'@eq:gmap-efg.
2. Per l'@eq:gmap-det-trace, $k_1k_2 = (eg - f^2)/(EG - F^2)$. Qui $eg - f^2 = (h_{uu}h_{vv} - h_{uv}^2)/w^2$, e $EG - F^2 = \lVert \mathbf{x}_u \times \mathbf{x}_v \rVert^2 = w^2$ per l'@eq:ffm-gram.
3. Dove $\nabla h = \mathbf{0}$ vale $w = 1$, quindi $B$ è la matrice delle derivate seconde di $h$.
:::

::: solution exr:gmap-sphere-radius
1. Il vettore $\mathbf{p} - \mathbf{c}$ è ortogonale a $S$ in $\mathbf{p}$ e ha lunghezza $r$, quindi $\mathbf{N}(\mathbf{p}) = (\mathbf{p} - \mathbf{c})/r$. Questa è la restrizione di un'applicazione affine, quindi $d\mathbf{N}_{\mathbf{p}} = \frac{1}{r}\,\mathrm{id}$ e $W_{\mathbf{p}} = -\frac{1}{r}\,\mathrm{id}$. Ogni vettore è un autovettore con autovalore $-1/r$.
2. Per l'@eq:gmap-kn, $\kappa\cos\theta = -1/r$, quindi $\kappa = 1/(r\lvert\cos\theta\rvert) \ge 1/r$. Una circonferenza su $S$ ha $\kappa = 1/r$ quando $\lvert\cos\theta\rvert = 1$, cioè quando il suo piano contiene la retta normale, che passa per $\mathbf{c}$. Sono le circonferenze massime.
:::

::: solution exr:gmap-torus-meridian
1. Il meridiano $u = u_0$ è la circonferenza di raggio $R$ centrata nel punto $A(\cos u_0, \sin u_0, 0)$, nel piano dell'asse $z$ e di questo punto. La sua normale principale è diretta verso il centro, quindi $\mathbf{n} = -\mathbf{N}$ e $\theta = \pi$. Quindi $k_n = \kappa\cos\theta = -1/R$.
2. Il parallelo $v = v_0$ è una circonferenza di raggio $A + R\cos v_0$ centrata nel punto $(0, 0, R\sin v_0)$, e $\mathbf{n} = -(\cos u, \sin u, 0)$. Quindi $\cos\theta = \langle \mathbf{n}, \mathbf{N} \rangle = -\cos v_0$ e $k_n = -\cos v_0/(A + R\cos v_0)$. Questo è $e/E$ nell'@eq:gmap-torus.
3. La curvatura normale del parallelo è $0$ esattamente quando $\cos v_0 = 0$. Quindi la circonferenza superiore $v = \pi/2$ e quella inferiore $v = -\pi/2$ sono curve asintotiche.
:::

::: solution exr:gmap-hyperbolic-paraboloid
1. Nell'origine $\nabla h = \mathbf{0}$ e la matrice hessiana è $\begin{pmatrix} 2 & 0 \\ 0 & -2 \end{pmatrix}$. Quindi $k_1 = 2$ lungo l'asse $x$ e $k_2 = -2$ lungo l'asse $y$, e per la @prop:gmap-asymptotic le direzioni asintotiche sono $(1, \pm 1, 0)/\sqrt2$.
2. Per l'@exr:gmap-graph, $e = 2/w$, $f = 0$, $g = -2/w$. Quindi l'@eq:gmap-asymptotic-equation è $u'^2 - v'^2 = 0$, cioè $u' = v'$ oppure $u' = -v'$. Le soluzioni sono le curve con $u - v$ oppure $u + v$ costante.
3. Sulla curva $x - y = c$ vale $z = (x - y)(x + y) = c(x + y)$. Con $y = t$ è $(t + c, \ t, \ c(2t + c))$, che è lineare in $t$, quindi è una retta. Le curve $x + y = c$ sono rette nello stesso modo. Per ogni punto $(x_0, y_0, z_0)$ passano la retta con $c = x_0 - y_0$ e la retta con $c = x_0 + y_0$.
:::

::: solution exr:gmap-all-parabolic
1. Per l'@exr:gmap-graph, $e = h''/w \ne 0$ e $f = g = 0$. Quindi $eg - f^2 = 0$ e $B \ne 0$, e ogni punto è parabolico.
2. $\mathbf{x}_u = v(-\sin u, \cos u, 0)$ e $\mathbf{x}_v = (\cos u, \sin u, 1)$ danno $\mathbf{x}_u \times \mathbf{x}_v = v(\cos u, \sin u, -1)$, con lunghezza $v\sqrt2$. Le derivate seconde sono $\mathbf{x}_{uu} = -v(\cos u, \sin u, 0)$, $\mathbf{x}_{uv} = (-\sin u, \cos u, 0)$ e $\mathbf{x}_{vv} = \mathbf{0}$. Quindi $e = -v/\sqrt2$ e $f = g = 0$, e ogni punto è parabolico.
3. In tutti e due i casi l'@eq:gmap-asymptotic-equation è $e\,u'^2 = 0$ con $e \ne 0$, quindi $u$ è costante. Le curve asintotiche sono le rette $v \mapsto (u_0, v, h(u_0))$ e le generatrici $v \mapsto v(\cos u_0, \sin u_0, 1)$ del cono.
:::

::: solution exr:gmap-meusnier-circle
1. Il piano non è tangente a $S$, quindi taglia $S$ in una circonferenza per $\mathbf{p}$ con tangente $\mathbf{T}$. Il piano della circonferenza contiene $\mathbf{n}$, quindi $\mathbf{n}$ forma l'angolo $\theta$ con $\mathbf{N}$ oppure con $-\mathbf{N}$. Per il @thm:gmap-meusnier e l'@exr:gmap-sphere-radius, $\kappa\lvert\cos\theta\rvert = \lvert k_n \rvert = 1$. Quindi il raggio è $1/\kappa = \cos\theta$.
2. Sia $\boldsymbol{\nu}$ una normale unitaria del piano. Il piano forma l'angolo $\theta$ con $\mathbf{N}(\mathbf{p}) = \mathbf{p}$, quindi $\lvert\langle \mathbf{p}, \boldsymbol{\nu} \rangle\rvert = \sin\theta$. Questa è la distanza dal centro $\mathbf{0}$ al piano, e il raggio della circonferenza è $\sqrt{1 - \sin^2\theta} = \cos\theta$.
3. La circonferenza $t \mapsto (\cos\varphi\cos t, \cos\varphi\sin t, \sin\varphi)$ ha raggio $\cos\varphi$, quindi $\kappa = 1/\cos\varphi$, e $\mathbf{n} = -(\cos t, \sin t, 0)$ punta verso l'asse $z$. La normale è il punto stesso, quindi $\cos\theta = \langle \mathbf{n}, \mathbf{N} \rangle = -\cos\varphi$, e $\kappa\cos\theta = -1$.
:::

::: solution exr:gmap-revolution-lines
1. Per l'@ex:gmap-revolution, $F = f = 0$, quindi per la @sec:gmap-coordinates le curve coordinate sono linee di curvatura. Sono i paralleli ($v$ costante) e i meridiani ($u$ costante).
2. Un parallelo è asintotica dove la sua curvatura principale $e/E = -\psi'/\varphi$ è $0$, cioè dove $\psi' = 0$.
3. Un meridiano è asintotico su un intervallo esattamente quando $g = \varphi''\psi' - \varphi'\psi'' = 0$ su questo intervallo. Questa espressione è la curvatura orientata del profilo di velocità unitaria, cambiata di segno, e una curva piana con curvatura $0$ su un intervallo è lì un segmento di retta.
:::

::: solution exr:gmap-umbilical-proof
1. In ogni punto, $W = \lambda\,\mathrm{id}$ per un numero $\lambda$, la curvatura principale comune. Quindi $\mathbf{N}_u = -W(\mathbf{x}_u) = -\lambda\,\mathbf{x}_u$ e $\mathbf{N}_v = -\lambda\,\mathbf{x}_v$. Poiché $\lambda = -\langle \mathbf{N}_u, \mathbf{x}_u \rangle/E$, è liscia.
2. Otteniamo $\mathbf{N}_{uv} = -\lambda_v\,\mathbf{x}_u - \lambda\,\mathbf{x}_{uv}$ e $\mathbf{N}_{vu} = -\lambda_u\,\mathbf{x}_v - \lambda\,\mathbf{x}_{vu}$. I due membri di sinistra sono uguali, quindi $\lambda_v\,\mathbf{x}_u = \lambda_u\,\mathbf{x}_v$. Poiché $\mathbf{x}_u$ e $\mathbf{x}_v$ sono linearmente indipendenti, $\lambda_u = \lambda_v = 0$, e $\lambda$ è costante sull'insieme connesso $U$.
3. Se $\lambda = 0$, allora $\mathbf{N}$ è un vettore costante $\mathbf{N}_0$, e $\langle \mathbf{x}, \mathbf{N}_0 \rangle$ ha derivate parziali $\langle \mathbf{x}_u, \mathbf{N}_0 \rangle = \langle \mathbf{x}_v, \mathbf{N}_0 \rangle = 0$. Quindi è costante, e $\mathbf{x}(U)$ sta in un piano. Se $\lambda \ne 0$, allora $(\mathbf{x} + \mathbf{N}/\lambda)_u = \mathbf{x}_u - \mathbf{x}_u = \mathbf{0}$, e anche rispetto a $v$. Quindi $\mathbf{x} + \mathbf{N}/\lambda$ è un punto $\mathbf{c}$, e $\lVert \mathbf{x} - \mathbf{c} \rVert = 1/\lvert\lambda\rvert$.
4. Un cambio di orientazione della normale cambia il segno di $\lambda$ ma non $\lvert\lambda\rvert$. Per la parte 2, $\lvert k_1 \rvert$ è costante in un intorno di ogni punto, quindi è costante sulla superficie connessa $S$. Se vale $0$, il piano per $\mathbf{p}$ ortogonale a $\mathbf{N}(\mathbf{p})$ è localmente costante per la parte 3, quindi è lo stesso piano per ogni $\mathbf{p}$. Altrimenti il punto $\mathbf{p} + \mathbf{N}(\mathbf{p})/k_1(\mathbf{p})$ non dipende dal segno di $\mathbf{N}$, ed è localmente costante per la parte 3. Quindi è un unico punto $\mathbf{c}$, e $S$ sta sulla sfera di raggio $1/\lvert k_1 \rvert$ centrata in $\mathbf{c}$.
:::

::: solution exr:gmap-rodrigues-proof
1. Per la regola della catena, $(\mathbf{N} \circ \boldsymbol{\alpha})'(t) = d\mathbf{N}(\boldsymbol{\alpha}'(t)) = -W(\boldsymbol{\alpha}'(t))$. Quindi l'equazione $(\mathbf{N} \circ \boldsymbol{\alpha})' = \lambda\boldsymbol{\alpha}'$ dice che $W(\boldsymbol{\alpha}') = -\lambda\boldsymbol{\alpha}'$. Questo vale esattamente quando $\boldsymbol{\alpha}'(t)$ è un autovettore di $W$, cioè una direzione principale, con la curvatura principale $-\lambda(t)$.
2. Per la parte 1, $(\mathbf{N} \circ \boldsymbol{\alpha})' = -k\boldsymbol{\alpha}'$. Quindi $(\boldsymbol{\alpha} + \mathbf{N}/k)' = \boldsymbol{\alpha}' - \boldsymbol{\alpha}' = \mathbf{0}$, e $\boldsymbol{\alpha} + \mathbf{N}/k$ è un punto $\mathbf{c}$. Allora $\lVert \boldsymbol{\alpha} - \mathbf{c} \rVert = 1/\lvert k \rvert$.
3. Se $\boldsymbol{\alpha}' + s(\mathbf{N} \circ \boldsymbol{\alpha})' = \mathbf{0}$, allora $s \ne 0$ poiché $\boldsymbol{\alpha}' \ne \mathbf{0}$, e $(\mathbf{N} \circ \boldsymbol{\alpha})' = -\boldsymbol{\alpha}'/s$, quindi $\boldsymbol{\alpha}'$ è principale per la parte 1. Viceversa, se $\boldsymbol{\alpha}'$ è principale con curvatura $k$, allora $k \ne 0$ perché $(\mathbf{N} \circ \boldsymbol{\alpha})' = -k\boldsymbol{\alpha}' \ne \mathbf{0}$, e $s = 1/k$ funziona. Per la formula di Taylor, la differenza dei due punti è $h(\boldsymbol{\alpha}' + s(\mathbf{N} \circ \boldsymbol{\alpha})')(t) + O(h^2) = O(h^2)$. Il punto comune $\boldsymbol{\alpha}(t) + \mathbf{N}/k$ è il centro di curvatura della sezione normale.
:::

::: solution exr:gmap-joachimsthal
1. Lungo $\boldsymbol{\alpha}$, $\langle \mathbf{N}_1, \mathbf{N}_2 \rangle' = \langle \mathbf{N}_1', \mathbf{N}_2 \rangle + \langle \mathbf{N}_1, \mathbf{N}_2' \rangle$. Per il @thm:gmap-rodrigues, $\mathbf{N}_1' = \lambda_1\boldsymbol{\alpha}'$, e $\boldsymbol{\alpha}'$ è tangente a $S_2$, quindi il primo termine è $0$. Se $\boldsymbol{\alpha}$ è una linea di curvatura di $S_2$, allora anche $\mathbf{N}_2' = \lambda_2\boldsymbol{\alpha}'$, e il secondo termine è $0$. Viceversa, se il prodotto scalare è costante, allora $\langle \mathbf{N}_1, \mathbf{N}_2' \rangle = 0$. Vale anche $\langle \mathbf{N}_2, \mathbf{N}_2' \rangle = 0$, poiché $\mathbf{N}_2$ ha lunghezza $1$. Quindi $\mathbf{N}_2'$ è ortogonale a $\mathbf{N}_1$ e $\mathbf{N}_2$, così come $\boldsymbol{\alpha}'$. Le due normali sono indipendenti, quindi $\mathbf{N}_2'$ è un multiplo di $\boldsymbol{\alpha}'$, e il @thm:gmap-rodrigues completa la dimostrazione.
2. Ogni curva su un piano o su una sfera è una linea di curvatura, per l'@ex:gmap-forms. Quindi possiamo usare la parte 1 con $S_1$ uguale al piano o alla sfera.
3. Un piano orizzontale incontra una superficie di rotazione in paralleli. Per la simmetria di rotazione, l'angolo tra le normali è lo stesso in tutti i punti di un parallelo. Dove il piano è trasversale, la parte 2 mostra che il parallelo è una linea di curvatura.
:::

::: solution exr:gmap-ellipsoid-umbilics
1. Le derivate di $F(\boldsymbol{\alpha}(t)) = 1$ sono $\langle \nabla F, \boldsymbol{\alpha}' \rangle = 0$ e $\boldsymbol{\alpha}'^{\mathsf T} D^2F\,\boldsymbol{\alpha}' + \langle \nabla F, \boldsymbol{\alpha}'' \rangle = 0$, con $D^2F = 2\,\mathrm{diag}(1/a^2, 1/b^2, 1/c^2)$. Dividiamo per $\lVert \nabla F \rVert$. Per il @thm:gmap-meusnier, $\langle \boldsymbol{\alpha}''(0), \mathbf{N} \rangle = II_{\mathbf{p}}(\mathbf{w})$, quindi $II_{\mathbf{p}}(\mathbf{w}) = -2Q(\mathbf{w})/\lVert \nabla F(\mathbf{p}) \rVert$.
2. Per la parte 1, $II_{\mathbf{p}}$ è un multiplo di $\lVert \mathbf{w} \rVert^2$ esattamente quando lo è $Q$. Il quoziente $Q(\mathbf{w})/\lVert \mathbf{w} \rVert^2$ su $\mathbb{R}^3$ assume valori compresi tra $1/a^2$ e $1/c^2$. Ogni piano per $\mathbf{0}$ incontra il piano $w_3 = 0$ e il piano $w_1 = 0$ in vettori non nulli. Sul primo piano il quoziente è al più $1/b^2$, e sul secondo almeno $1/b^2$. Se il quoziente è costante su $T_{\mathbf{p}}S$, questo impone $\mu = 1/b^2$.
3. Abbiamo $Q(\mathbf{w}) - \lVert \mathbf{w} \rVert^2/b^2 = \gamma w_3^2 - \beta w_1^2$ con $\beta = 1/b^2 - 1/a^2 > 0$ e $\gamma = 1/c^2 - 1/b^2 > 0$. È il prodotto $(\sqrt\gamma\,w_3 - \sqrt\beta\,w_1)(\sqrt\gamma\,w_3 + \sqrt\beta\,w_1)$, quindi si annulla sull'unione di due piani per l'asse $y$. Un piano tangente su cui si annulla è uno di questi, quindi $\nabla F(\mathbf{p})/2 = (x/a^2, y/b^2, z/c^2)$ è un multiplo $t(\pm\sqrt\beta, 0, \sqrt\gamma)$. Quindi $y = 0$, $x = \pm a^2 t\sqrt\beta$ e $z = c^2 t\sqrt\gamma$. L'equazione di $S$ dà $t^2(a^2\beta + c^2\gamma) = 1$, con $a^2\beta + c^2\gamma = (a^2 - c^2)/b^2$. Allora $x^2 = a^4\beta b^2/(a^2 - c^2) = a^2(a^2 - b^2)/(a^2 - c^2)$, e nello stesso modo $z^2 = c^2(b^2 - c^2)/(a^2 - c^2)$. Viceversa, in questi quattro punti $T_{\mathbf{p}}S$ è uno dei due piani, e il punto è un ombelico.
:::

::: solution exr:gmap-euler1767
1. $k_n = \ell\cos^2\phi + 2m\cos\phi\sin\phi + n\sin^2\phi$. Con le formule di bisezione questo diventa $L + M\cos 2\phi + N\sin 2\phi$ con $L = (\ell + n)/2$, $M = (\ell - n)/2$, $N = m$.
2. Scrivi $(M, N) = \rho(\cos 2\phi_0, \sin 2\phi_0)$ con $\rho > 0$. Allora $k_n = L + \rho\cos(2\phi - 2\phi_0)$, con il valore massimo in $\phi_0$ e quello minimo in $\phi_0 + \pi/2$. Per la formula di Eulero, misura $\phi$ a partire dalla sezione di curvatura massima. Allora $1/r = (f + g + (f - g)\cos 2\phi)/(2fg) = \cos^2\phi/g + \sin^2\phi/f$. Questa è l'@eq:gmap-euler con $k_1 = 1/g$ e $k_2 = 1/f$.
3. I valori di $2\phi$ sono $0^\circ$, $120^\circ$, $240^\circ$. Le somme di $\cos 2\phi$, di $\sin 2\phi$ e di $\cos 2\phi\sin 2\phi$ su questi valori sono $0$, e le somme di $\cos^2 2\phi$ e di $\sin^2 2\phi$ sono $3/2$. Quindi $L = (c_0 + c_1 + c_2)/3$, $M = (2c_0 - c_1 - c_2)/3$ e $N = (c_1 - c_2)/\sqrt3$.
:::

::: solution exr:gmap-meusnier1785
1. Il piano obliquo contiene $\mathbf{T}$ e $\mathbf{n}$. Il suo angolo con il piano tangente è l'angolo tra $\mathbf{n}$ e la retta di $T_{\mathbf{p}}S$ ortogonale a $\mathbf{T}$, cioè $\pi/2 - \theta$ oppure $\theta - \pi/2$. Quindi $\sin\omega = \lvert\cos\theta\rvert$. Per il @thm:gmap-meusnier, $\lvert k_n \rvert = \kappa\lvert\cos\theta\rvert$, cioè $1/R' = \sin\omega/R$, da cui $R = R'\sin\omega$.
2. Il piano normale nella direzione del parallelo è orizzontale, e la sezione ha il semiasse minore $r$ lungo le rette orizzontali del piano obliquo. Il piano obliquo forma l'angolo $\pi/2 - \omega$ con il piano orizzontale, quindi il semiasse maggiore è $r/\cos(\pi/2 - \omega) = r/\sin\omega$. Il punto $\mathbf{p}$ è un estremo dell'asse maggiore, poiché lì la tangente è parallela all'asse minore. Un'ellisse con semiassi $\alpha > \beta$ ha curvatura $\alpha/\beta^2$ all'estremo del suo asse maggiore, quindi $R = \beta^2/\alpha = r\sin\omega$. La sezione normale è la circonferenza di raggio $R' = r$, e $R = R'\sin\omega$.
3. È il @thm:gmap-umbilical. Nell'enunciato manca il piano, dove tutti e due i raggi sono infiniti.
:::

::: solution exr:gmap-dupin1813
1. Per la @prop:gmap-dupin l'indicatrice incontra la semiretta di $\mathbf{T}$ alla distanza $1/\sqrt{\lvert k_n(\mathbf{T}) \rvert}$. Il suo quadrato è il raggio di curvatura $1/\lvert k_n(\mathbf{T}) \rvert$ della sezione normale.
2. La coniugatezza è simmetrica, poiché $W$ è autoaggiunta. Per le direzioni principali $\langle W\mathbf{e}_1, \mathbf{e}_2 \rangle = k_1\langle \mathbf{e}_1, \mathbf{e}_2 \rangle = 0$. Una direzione asintotica soddisfa $\langle W\mathbf{T}, \mathbf{T} \rangle = II(\mathbf{T}) = 0$.
3. In $\mathbf{p}$ la forma $\langle \mathbf{a}, \mathbf{b} \rangle_{II} = \langle W\mathbf{a}, \mathbf{b} \rangle$ è un prodotto scalare, poiché $k_1, k_2 > 0$. I vettori $\mathbf{w}_i/\sqrt{k_n(\mathbf{w}_i)}$ sono ortonormali rispetto a questo prodotto, così come $\mathbf{e}_i/\sqrt{k_i}$. L'applicazione $W^{-1}$ è autoaggiunta rispetto a questo prodotto scalare, e $\langle W^{-1}\mathbf{a}, \mathbf{a} \rangle_{II} = \lVert \mathbf{a} \rVert^2$. La traccia di $W^{-1}$ è la somma di $\langle W^{-1}\mathbf{a}_i, \mathbf{a}_i \rangle_{II}$ su qualsiasi base ortonormale $\mathbf{a}_1, \mathbf{a}_2$. Con le due basi si ottiene $1/k_n(\mathbf{w}_1) + 1/k_n(\mathbf{w}_2) = 1/k_1 + 1/k_2$.
:::

::: solution exr:gmap-ellipsoid-compute
1. La differenza massima tra $k_1k_2$ e $K$ sulla griglia è $1.7 \cdot 10^{-7}$. Questo è l'errore delle seconde differenze con $h = 10^{-4}$, come prevede l'@alg:gmap-principal.
2. Il valore minimo $k_1 - k_2 \approx 0.0070$ sta in $u \approx 6.2753$, $v \approx 0.6519$, cioè nel punto $(2.3848, -0.0125, 0.6067)$. L'ombelico $(3\sqrt{5/8}, 0, \sqrt{3/8}) \approx (2.3717, 0, 0.6124)$ ha $v \approx 0.6591$ e $k_1 = k_2 = -0.375$. La griglia ha passi $0.0157$ in $u$ e $v$, quindi non tocca l'ombelico, e $k_1 - k_2$ cresce linearmente con la distanza dall'ombelico.
3. Il minimo di $k_2$ è $-2.99767$ e il massimo di $k_1$ è $-0.111114$. La normale della carta punta verso l'esterno, quindi tutte e due le curvature sono negative. Agli estremi $(\pm 3, 0, 0)$ dell'asse più lungo, la sezione normale nel piano $xz$ è l'ellisse con semiassi $3$ e $1$, con curvatura $a/c^2 = 3$ in quell'estremo. In $(0, 0, \pm 1)$ la stessa ellisse ha curvatura $c/a^2 = 1/9$. La griglia si avvicina a questi punti ma non li raggiunge.
:::

::: solution exr:gmap-lean
Per una matrice simmetrica il discriminante è $(a + c)^2 - 4(ac - b^2) = (a - c)^2 + 4b^2$, quindi `nlinarith` chiude il primo obiettivo con questi quadrati. Per il secondo, $\cos(\theta + \pi/2) = -\sin\theta$ e $\sin(\theta + \pi/2) = \cos\theta$, e il resto è $(k_1 + k_2)(\sin^2\theta + \cos^2\theta - 1) = 0$.

```lean
example (a b c k₁ k₂ θ : ℝ) :
    0 ≤ (Matrix.trace !![a, b; b, c]) ^ 2 - 4 * Matrix.det !![a, b; b, c] ∧
      (k₁ * Real.cos θ ^ 2 + k₂ * Real.sin θ ^ 2)
        + (k₁ * Real.cos (θ + Real.pi / 2) ^ 2 + k₂ * Real.sin (θ + Real.pi / 2) ^ 2) = k₁ + k₂ := by
  constructor
  · simp only [Matrix.trace_fin_two_of, Matrix.det_fin_two_of]
    nlinarith [sq_nonneg (a - c), sq_nonneg b]
  · rw [Real.cos_add_pi_div_two, Real.sin_add_pi_div_two]
    linear_combination (k₁ + k₂) * Real.sin_sq_add_cos_sq θ
```
:::
