---
title: Soluzioni
source: content/G3-curves-and-surfaces/04-first-fundamental-form/solutions.md
source_hash: "32cff5c3"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:ffm-definition
1. $\mathbf{x}_u = (1, 0, h_u)$ e $\mathbf{x}_v = (0, 1, h_v)$, quindi $E = 1 + h_u^2$, $F = h_u h_v$ e $G = 1 + h_v^2$.
2. $\mathbf{x}_r = (\cos\theta, \sin\theta, 1)$ e $\mathbf{x}_\theta = (-r\sin\theta, r\cos\theta, 0)$, quindi $E = 2$, $F = 0$ e $G = r^2$. Questa è la @prop:ffm-revolution con il profilo $(r, r)$ e i parametri nell'altro ordine.
:::

::: answer chk:ffm-lengths-angles
1. Il parallelo $v = v_0$ ha velocità $\sqrt{E} = A + R\cos v_0$ in $u$, quindi la sua lunghezza è $2\pi(A + R\cos v_0)$. Il meridiano ha velocità $\sqrt{G} = R$, quindi la sua lunghezza è $2\pi R$.
2. La curva $\theta = \varphi$ ha velocità $\mathbf{x}_\theta + \mathbf{x}_\varphi$. Sull'equatore $E = G = 1$ e $F = 0$, quindi per l'@eq:ffm-angle incontra l'equatore, con velocità $\mathbf{x}_\theta$, con un angolo tale che $\cos\vartheta = 1/\sqrt2$, cioè $45^\circ$.
:::

::: answer chk:ffm-area
1. $\mathbf{x}_u = (1, 0, v)$ e $\mathbf{x}_v = (0, 1, u)$ danno $EG - F^2 = (1 + v^2)(1 + u^2) - u^2v^2 = 1 + u^2 + v^2$. L'area è $\int_0^1\!\int_0^1 \sqrt{1 + u^2 + v^2}\,du\,dv$. La funzione integranda è maggiore di $1$ tranne in un punto, quindi l'area è maggiore di $1$.
2. Per l'@ex:ffm-cap la fascia ha area $2\pi(\sin 30^\circ + \sin 30^\circ) = 2\pi$, che è la metà di $4\pi$.
:::

::: answer chk:ffm-isometries
1. Sì. L'applicazione è la restrizione di un'applicazione lineare con matrice ortogonale, quindi il suo differenziale conserva i prodotti scalari, ed è l'inversa di se stessa.
2. Il segmento da $(0, 0, 0)$ a $(2\pi, 0, 0)$ va sulla circonferenza $v = 0$ del cilindro, che è chiusa. La sua lunghezza è $2\pi$.
:::

::: answer chk:ffm-conformal
1. Il suo differenziale è $2I$, quindi $\langle d\boldsymbol{\varphi}(\mathbf{w}_1), d\boldsymbol{\varphi}(\mathbf{w}_2) \rangle = 4\langle \mathbf{w}_1, \mathbf{w}_2 \rangle$, e l'applicazione è conforme con $\lambda = 2$. Moltiplica le aree per $4$, quindi non è equiareale.
2. $\lambda = 1/\cos 45^\circ = \sqrt2$. Le aree vengono moltiplicate per $\lambda^2 = 2$.
:::

::: answer chk:ffm-maps
1. La matrice $\operatorname{diag}(2, 1)$ ha valori singolari $2$ e $1$. L'indicatrice è l'ellisse $x^2/4 + y^2 = 1$, larga il doppio di quanto è alta.
2. Dalla tabella, $\sigma = 1/\cos 60^\circ = 2$ lungo i paralleli e $1$ lungo i meridiani. Le aree vengono moltiplicate per $\sigma_1\sigma_2 = 2$.
:::

## Esercizi

::: solution exr:ffm-ellipsoid
Abbiamo $\mathbf{x}_u = (-a\cos v\sin u, \ b\cos v\cos u, \ 0)$ e $\mathbf{x}_v = (-a\sin v\cos u, \ -b\sin v\sin u, \ c\cos v)$. Quindi
$$ \begin{gathered} E = \cos^2 v\,(a^2\sin^2 u + b^2\cos^2 u) , \qquad F = (a^2 - b^2)\sin u\cos u\sin v\cos v , \\ G = \sin^2 v\,(a^2\cos^2 u + b^2\sin^2 u) + c^2\cos^2 v . \end{gathered} $$
Il fattore $\sin u\cos u\sin v\cos v$ non è $0$ su una parte aperta della carta, quindi $F = 0$ ovunque esattamente quando $a = b$, cioè quando l'ellissoide è una superficie di rotazione attorno all'asse $z$.
:::

::: solution exr:ffm-loxodrome-length
Con la latitudine come parametro, $\theta' = \tan\beta/\cos\varphi$, e per l'@eq:ffm-sphere la velocità è $\sqrt{\cos^2\varphi\,\theta'^2 + 1} = \sqrt{\tan^2\beta + 1} = 1/\cos\beta$. Quindi la lunghezza è $(\varphi_1 - \varphi_0)/\cos\beta$. Da un polo all'altro la latitudine percorre un intervallo di lunghezza $\pi$, e la lunghezza è $\pi/\cos 75^\circ \approx 12.14$, circa $3.9$ volte la lunghezza di un meridiano da un polo all'altro. Poiché $\psi(\varphi) \to \pm\infty$ ai poli, $\theta$ non è limitata, e la lossodromia gira infinite volte attorno a ogni polo.
:::

::: solution exr:ffm-band
Per l'@eq:ffm-sphere l'area è $\int_0^{2\pi}\!\int_{\varphi_0}^{\varphi_1} \cos\varphi\,d\varphi\,d\theta = 2\pi(\sin\varphi_1 - \sin\varphi_0)$. Tra i tropici questa vale $4\pi\sin 23.44^\circ$, quindi la frazione è $\sin 23.44^\circ \approx 0.398$, circa due quinti.
:::

::: solution exr:ffm-cone
1. $\mathbf{x}_r = (\sin\alpha\cos\theta, \sin\alpha\sin\theta, \cos\alpha)$ è un versore, e $\mathbf{x}_\theta = r\sin\alpha\,(-\sin\theta, \cos\theta, 0)$ è ortogonale a lui. Quindi $E = 1$, $F = 0$ e $G = r^2\sin^2\alpha$.
2. Sia $s = \sin\alpha$. Allora $\bar{\mathbf{x}}_r = (\cos s\theta, \sin s\theta, 0)$ e $\bar{\mathbf{x}}_\theta = rs\,(-\sin s\theta, \cos s\theta, 0)$, quindi $\bar E = 1$, $\bar F = 0$ e $\bar G = r^2 s^2$. Su $U = (0, \infty) \times (\theta_0, \theta_0 + 2\pi)$ tutte e due le applicazioni sono carte, poiché $s < 1$ garantisce che $\bar{\mathbf{x}}$ sia iniettiva. Per il @thm:ffm-isometry-criterion, $\bar{\mathbf{x}} \circ \mathbf{x}^{-1}$ è un'isometria di $\mathbf{x}(U)$ su $\bar{\mathbf{x}}(U)$. Ogni punto di $C$ appartiene a un insieme di questo tipo.
3. L'immagine è il settore aperto del piano con angolo $2\pi\sin\alpha$ nell'origine. Un cono di carta tagliato lungo una generatrice si stende in un settore circolare con questo angolo, e le distanze dal vertice si conservano.
:::

::: solution exr:ffm-meridians
1. Il meridiano $\varphi \mapsto \mathbf{x}(\theta_i, \varphi)$ ha velocità $(-\sin\varphi\cos\theta_i, -\sin\varphi\sin\theta_i, \cos\varphi)$, che è $(-\cos\theta_i, -\sin\theta_i, 0)$ in $\varphi = \pi/2$. Questi sono versori con prodotto scalare $\cos\theta_1\cos\theta_2 + \sin\theta_1\sin\theta_2 = \cos(\theta_2 - \theta_1)$, quindi l'angolo è $\theta_2 - \theta_1$.
2. Il polo non appartiene all'immagine della carta. In $\varphi = \pi/2$ la formula dà $E = 0$ e $\mathbf{x}_\theta = \mathbf{0}$, quindi lì la carta non è regolare e l'@eq:ffm-angle non si può usare.
3. I vettori $\mathbf{x}_\theta/\cos\varphi$ e $\mathbf{x}_\varphi$ formano una base ortonormale del piano tangente. La velocità forma l'angolo $\beta$ con il secondo, quindi forma l'angolo $\pi/2 - \beta$ con il primo, che è la direzione del parallelo.
:::

::: solution exr:ffm-revolution-area
1. Per la @prop:ffm-revolution, $EG - F^2 = f^2$. Quindi l'area è $\int_c^d\!\int_0^{2\pi} f(s)\,du\,ds = 2\pi\int_c^d f\,ds$. Con $L = d - c$ e $\bar f = \frac{1}{L}\int_c^d f\,ds$ questo vale $2\pi\bar f L$.
2. Il toro ha profilo $f = A + R\cos(s/R)$, $0 \le s \le 2\pi R$, con $L = 2\pi R$ e $\bar f = A$. La sua area è $4\pi^2 AR$. La sfera ha $f = \cos s$ su $[-\pi/2, \pi/2]$, e $2\pi\int\cos s\,ds = 4\pi$.
:::

::: solution exr:ffm-mercator-formulas
1. $e^{Y} = \tan(\pi/4 + \varphi/2)$ dà $\varphi = 2\arctan e^{Y} - \pi/2$. Le altezze sono $\psi(30^\circ) = 0.5493$, $\psi(60^\circ) = 1.3170$ e $\psi(80^\circ) = 2.4362$. Il parallelo a $80^\circ$ sta più di quattro volte più in alto di quello a $30^\circ$.
2. Le aree vengono moltiplicate per $\lambda^2 = 1/\cos^2 72^\circ \approx 10.5$.
3. L'immagine è il segmento rettilineo da $(0, 0)$ a $(\pi/2, \psi(60^\circ)) = (1.5708, 1.3170)$. Il suo angolo con la verticale ha $\tan\beta = 1.5708/1.3170 = 1.1927$, quindi $\beta \approx 50.0^\circ$. Per l'@exr:ffm-loxodrome-length il cammino ha lunghezza $(\pi/3)/\cos\beta \approx 1.6299$ sulla sfera unitaria, cioè circa $10\,384$ km sulla Terra.
:::

::: solution exr:ffm-isometry-revolution
1. $\bar f'^2 + \bar g'^2 = c^2 f'^2 + 1 - c^2 f'^2 = 1$.
2. Per la @prop:ffm-revolution, $\mathbf{x}$ ha $E = f^2$, $F = 0$, $G = 1$, e $\bar{\mathbf{x}}$ ha $\bar E = c^2 f^2$, $\bar F = 0$, $\bar G = 1$. L'applicazione $\mathbf{y}(u, s) = \bar{\mathbf{x}}(u/c, s)$ ha $\mathbf{y}_u = \bar{\mathbf{x}}_u/c$ e $\mathbf{y}_s = \bar{\mathbf{x}}_s$, quindi i suoi coefficienti sono $f^2$, $0$, $1$. Su una striscia di $u$ di larghezza minore di $2\pi\min(1, c)$ sia $\mathbf{x}$ sia $\mathbf{y}$ sono carte, e possiamo applicare il @thm:ffm-isometry-criterion.
3. Qui $f = \cos s$ e $\lvert f' \rvert = \lvert \sin s \rvert$. Per $c = \frac12$ la condizione vale per ogni $s \in (-\pi/2, \pi/2)$, quindi tutta la sfera meno i poli è localmente isometrica alla superficie con $\bar f = \frac12\cos s$. Il profilo incontra l'asse agli estremi con un angolo, poiché $\bar f' \to \mp\frac12$, quindi la superficie è un fuso con un punto conico a ogni estremo. I suoi paralleli sono lunghi la metà, e la sfera si avvolge due volte attorno al fuso. Per $c = 2$ la condizione è $\lvert \sin s \rvert < \frac12$, cioè la fascia tra le latitudini $\pm 30^\circ$. La nuova superficie ha $\bar f = 2\cos s$, una botte con il profilo che diventa orizzontale ai bordi, e la fascia ne copre la metà.
:::

::: solution exr:ffm-angle-linear
I vettori $\mathbf{e}_1 + \mathbf{e}_2$ e $\mathbf{e}_1 - \mathbf{e}_2$ sono ortogonali, quindi $0 = \langle L\mathbf{e}_1 + L\mathbf{e}_2, L\mathbf{e}_1 - L\mathbf{e}_2 \rangle = \lVert L\mathbf{e}_1 \rVert^2 - \lVert L\mathbf{e}_2 \rVert^2$. Sia $\lambda = \lVert L\mathbf{e}_1 \rVert = \lVert L\mathbf{e}_2 \rVert > 0$. Poiché $L\mathbf{e}_1 \perp L\mathbf{e}_2$, per $\mathbf{w}_i = a_i\mathbf{e}_1 + b_i\mathbf{e}_2$ si ottiene $\langle L\mathbf{w}_1, L\mathbf{w}_2 \rangle = \lambda^2(a_1a_2 + b_1b_2) = \lambda^2\langle \mathbf{w}_1, \mathbf{w}_2 \rangle$.

Sia $\boldsymbol{\varphi}$ un'applicazione che conserva gli angoli delle curve. Ogni vettore tangente in $\mathbf{p}$ è la velocità di una curva, quindi $d\boldsymbol{\varphi}_{\mathbf{p}}$ manda vettori ortogonali in vettori ortogonali. Per la prima parte l'@eq:ffm-conformal vale con un opportuno $\lambda(\mathbf{p})$. In una carta, $\lambda^2 = \lVert d\boldsymbol{\varphi}(\mathbf{x}_u) \rVert^2 / E$ è liscia, quindi $\boldsymbol{\varphi}$ è conforme.
:::

::: solution exr:ffm-stereo-circles
1. Sostituisci $x = 2u/(1 + r^2)$, $y = 2v/(1 + r^2)$, $z = (r^2 - 1)/(r^2 + 1)$ nell'equazione del piano e moltiplica per $1 + r^2$. Si ottiene $2au + 2bv + c(r^2 - 1) = d(r^2 + 1)$, che è l'equazione. Poiché $\pi_{\mathbf{n}}$ è una biiezione sul piano, l'immagine è esattamente questo insieme.
2. La circonferenza passa per $\mathbf{n} = (0, 0, 1)$ esattamente quando $c = d$. Allora l'equazione è $au + bv = c$, una retta, poiché $a^2 + b^2 > d^2 - c^2 = 0$. Se $c \ne d$, dividi per $c - d$ e completa i quadrati. Il centro è $-(a, b)/(c - d)$ e il quadrato del raggio è
$$ \frac{a^2 + b^2}{(c - d)^2} + \frac{c + d}{c - d} = \frac{a^2 + b^2 + c^2 - d^2}{(c - d)^2} > 0 . $$
3. L'origine appartiene all'immagine quando $c + d = 0$, cioè quando il piano contiene il polo sud $(0, 0, -1)$. Il polo sud va nell'origine.
:::

::: solution exr:ffm-sphere-plane
1. Una composizione di diffeomorfismi locali è un diffeomorfismo locale. Se $\boldsymbol{\varphi}$ e $\boldsymbol{\chi}$ hanno fattori di scala $\lambda$ e $\mu$, la regola della catena dà $\langle d\boldsymbol{\chi}\,d\boldsymbol{\varphi}\,\mathbf{w}_1, d\boldsymbol{\chi}\,d\boldsymbol{\varphi}\,\mathbf{w}_2 \rangle = (\mu \circ \boldsymbol{\varphi})^2\lambda^2\langle \mathbf{w}_1, \mathbf{w}_2 \rangle$.
2. $\boldsymbol{\epsilon}_X = e^{Y}(-\sin X, \cos X)$ e $\boldsymbol{\epsilon}_Y = e^{Y}(\cos X, \sin X)$, quindi $\bar E = \bar G = e^{2Y}$ e $\bar F = 0$. La carta identità ha $E = G = 1$ e $F = 0$, e il @thm:ffm-conformal-criterion dà il fattore di scala $e^{Y}$ su ogni insieme dove $\boldsymbol{\epsilon}$ è iniettiva. Quindi $\boldsymbol{\epsilon}$ è un diffeomorfismo locale conforme.
3. Il punto $\mathbf{x}(\theta, \varphi)$ va in $(\theta, \psi)$ e poi in $e^{\psi}(\cos\theta, \sin\theta)$. Qui $e^{\psi} = \tan(\pi/4 + \varphi/2) = (1 + \sin\varphi)/\cos\varphi = \cos\varphi/(1 - \sin\varphi)$. Per l'@eq:rsf-stereo, $\pi_{\mathbf{n}}(\mathbf{x}(\theta, \varphi)) = (\cos\varphi\cos\theta, \cos\varphi\sin\theta)/(1 - \sin\varphi)$, lo stesso punto. Quindi $\pi_{\mathbf{n}}$ è conforme fuori da $C$, con fattore di scala $e^{\psi}/\cos\varphi = 1/(1 - \sin\varphi)$, come nella @prop:ffm-stereographic-conformal. Per la @prop:rsf-stereographic, manda $S^2 \setminus \{\mathbf{n}\}$ sul piano, e il polo sud va nell'origine. Quindi la sfera meno tutti e due i poli va sul piano meno l'origine.
:::

::: solution exr:ffm-mercator-1569
1. Sulla carta i meridiani sono verticali, e la loro distanza è proporzionale alla longitudine, quindi un parallelo di lunghezza $2\pi\cos\varphi$ è disegnato con lunghezza $2\pi$, e la scala orizzontale è $\sec\varphi$. Per l'@eq:ffm-loxodrome una lossodromia ha $d\theta/d\varphi = \tan\beta\sec\varphi$, quindi su una carta con altezza $Y(\varphi)$ la sua pendenza è $dY/dX = Y'(\varphi)\cos\varphi/\tan\beta$. Questa è costante lungo ogni lossodromia solo se $Y'\cos\varphi$ è costante, e la scala $1$ sull'equatore dà $Y' = \sec\varphi$. Allora la somma di Wright è una somma di Riemann di $\int_0^{n\Delta}\sec\varphi\,d\varphi = \psi(n\Delta)$.
2. Con $\Delta = 1^\circ$ la somma con gli estremi destri vale $1.32577$, e la somma con i punti medi vale $1.31691$. Il valore $\psi(60^\circ) = 1.31696$ è compreso tra i due. Il primo errore è circa $9 \cdot 10^{-3}$ e il secondo circa $4 \cdot 10^{-5}$.
:::

::: solution exr:ffm-lambert
1. La carta $\bar{\mathbf{x}}(\theta, \varphi) = (\theta, \sin\varphi, 0)$ del piano ha $\bar E = 1$, $\bar F = 0$ e $\bar G = \cos^2\varphi$. Quindi $\bar E\bar G - \bar F^2 = \cos^2\varphi = EG - F^2$ per l'@eq:ffm-sphere, e l'@eq:ffm-equiareal vale. L'applicazione è la proiezione del @thm:ffm-archimedes seguita dall'isometria locale del cilindro sul piano della @sec:ffm-isometries.
2. Con la distanza $\varepsilon = \pi/2 - \varphi$ dal polo, la sfera ha la carta $(\sin\varepsilon\cos\theta, \sin\varepsilon\sin\theta, \cos\varepsilon)$ con $E = \sin^2\varepsilon$, $F = 0$, $G = 1$. La carta immagine $\rho(\varepsilon)(\cos\theta, \sin\theta, 0)$ ha $\bar E = \rho^2$, $\bar F = 0$, $\bar G = \rho'^2$. Quindi l'@eq:ffm-equiareal dà $\rho^2\rho'^2 = \sin^2\varepsilon$, cioè $\rho\rho' = \sin\varepsilon$ per $\rho$ crescente. Con $\rho(0) = 0$ questo dà $\frac12\rho^2 = 1 - \cos\varepsilon = 2\sin^2(\varepsilon/2)$, quindi $\rho = 2\sin(\varepsilon/2)$.
3. Al variare di $\varepsilon$ in $[0, \pi)$, $\rho$ varia in $[0, 2)$. Il disco di raggio $2$ ha area $4\pi$, l'area della sfera.
:::

::: solution exr:ffm-gauss1825
1. $(d\theta + i\,d\psi)(d\theta - i\,d\psi) = d\theta^2 + d\psi^2$, e $d\psi = d\varphi/\cos\varphi$. Quindi il secondo membro è $\cos^2\varphi\,d\theta^2 + d\varphi^2$. Nelle coordinate $(\theta, \psi)$ questo dice $E = G = \cos^2\varphi$ e $F = 0$.
2. Per $w^k$ la derivata in $\psi$ è $i$ volte la derivata in $\theta$, quindi $X_\psi + iY_\psi = i(X_\theta + iY_\theta)$, e si ottengono le due equazioni. La carta $(\theta, \psi) \mapsto (X, Y, 0)$ ha $\bar E = X_\theta^2 + Y_\theta^2$, $\bar F = X_\theta X_\psi + Y_\theta Y_\psi = -X_\theta Y_\theta + Y_\theta X_\theta = 0$ e $\bar G = Y_\theta^2 + X_\theta^2 = \bar E$. Il suo determinante jacobiano è $X_\theta Y_\psi - X_\psi Y_\theta = \bar E$. Dove $\bar E \ne 0$ l'applicazione è un diffeomorfismo locale, e possiamo applicare il @thm:ffm-conformal-criterion con $\mu^2 = \bar E/\cos^2\varphi$.
3. $f(w) = w$ dà $X = \theta$, $Y = \psi$, la proiezione di Mercatore. Vale poi $e^{i(\theta - i\psi)} = e^{\psi + i\theta} = e^{\psi}(\cos\theta + i\sin\theta)$, che è $\pi_{\mathbf{n}}$ per l'@exr:ffm-sphere-plane.
:::

::: solution exr:ffm-mesh-area
1. Il programma stampa questi errori.

| $n$ | punti medi | $\pi^3/(6n^2)$ | maglia | combinata |
|---|---|---|---|---|
| $25$ | $8.272 \cdot 10^{-3}$ | $8.268 \cdot 10^{-3}$ | $-4.130 \cdot 10^{-2}$ | $1.03 \cdot 10^{-5}$ |
| $50$ | $2.067 \cdot 10^{-3}$ | $2.067 \cdot 10^{-3}$ | $-1.033 \cdot 10^{-2}$ | $6.46 \cdot 10^{-7}$ |
| $100$ | $5.168 \cdot 10^{-4}$ | $5.168 \cdot 10^{-4}$ | $-2.584 \cdot 10^{-3}$ | $4.04 \cdot 10^{-8}$ |
| $200$ | $1.292 \cdot 10^{-4}$ | $1.292 \cdot 10^{-4}$ | $-6.460 \cdot 10^{-4}$ | $2.52 \cdot 10^{-9}$ |

Gli errori della maglia sono da $-4.99$ a $-5.00$ volte quelli dei punti medi. La funzione integranda $\cos\varphi$ non dipende da $\theta$, e la somma nei punti medi in $\varphi$ è $h/\sin(h/2) = 2 + h^2/12 + \dots$ con $h = \pi/n$. Quindi l'errore dei punti medi è $4\pi h^2/24 + \dots = \pi^3/(6n^2) + \dots$.
2. La combinazione elimina i termini dell'ordine $1/n^2$. Il suo errore diminuisce di un fattore $16$ a ogni raddoppio, quindi è dell'ordine $1/n^4$.
3. Sul toro la funzione integranda $R(A + R\cos v)$ non dipende da $u$, e la somma di $\cos v$ sui punti medi equidistanti di un periodo completo è $0$. Quindi la somma nei punti medi coincide con l'integrale, e gli unici errori vengono dalle differenze e dagli arrotondamenti.
:::

::: solution exr:ffm-lean
Il determinante di una matrice $2 \times 2$ è $ad - bc$, e scritte le somme esplicite tutti e due i membri sono polinomi nelle sei coordinate, quindi `ring` chiude l'obiettivo. Per la seconda parte, il primo membro meno il secondo è $(\sin^2 u + \cos^2 u)(\cosh^2 v - \sinh^2 v - 1) + (\sin^2 u + \cos^2 u - 1)$, che `linear_combination` verifica.

```lean
open Matrix in
example (a b : Fin 3 → ℝ) (u v : ℝ) :
    !![a ⬝ᵥ a, a ⬝ᵥ b; a ⬝ᵥ b, b ⬝ᵥ b].det
        = (a 1 * b 2 - a 2 * b 1) ^ 2 + (a 2 * b 0 - a 0 * b 2) ^ 2 + (a 0 * b 1 - a 1 * b 0) ^ 2 ∧
      (-(Real.cosh v * Real.sin u)) ^ 2 + (Real.cosh v * Real.cos u) ^ 2
        = (-(Real.sinh v * Real.sin u)) ^ 2 + (Real.sinh v * Real.cos u) ^ 2 + 1 := by
  constructor
  · simp only [Matrix.det_fin_two_of, dotProduct, Fin.sum_univ_three]
    ring
  · linear_combination (Real.sin u ^ 2 + Real.cos u ^ 2) * Real.cosh_sq v + Real.sin_sq_add_cos_sq u
```
:::
