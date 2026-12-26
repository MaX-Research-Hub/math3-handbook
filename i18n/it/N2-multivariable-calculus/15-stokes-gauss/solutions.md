---
title: Soluzioni
source: content/N2-multivariable-calculus/15-stokes-gauss/solutions.md
source_hash: "dde7a1a7"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:sg-curl-div
1. $\operatorname{curl} \mathbf{F} = (x - x, \ y - y, \ z - z) = \mathbf{0}$ e $\operatorname{div} \mathbf{F} = 0$. Infatti $\mathbf{F} = \nabla(xyz)$. Per $\mathbf{G}$ si ottiene $\operatorname{curl} \mathbf{G} = (0 - 0, \ 0 - 0, \ -2y - 0) = (0, 0, -2y)$ e $\operatorname{div} \mathbf{G} = 2x - 2x + 1 = 1$.
2. Con $F_1 = F_2 = 0$ e $F_3 = f$, l'@eq:sg-curl dà $(f_y - 0, \ 0 - f_x, \ 0 - 0) = (f_y, -f_x, 0)$. Il suo prodotto scalare con $\nabla f = (f_x, f_y, 0)$ è $f_y f_x - f_x f_y = 0$.
:::

::: answer chk:sg-stokes-patch
1. $\operatorname{curl} \mathbf{F} = (0, 0, 2)$ e $\mathbf{r}_\varphi \times \mathbf{r}_\theta = \sin\varphi \, \mathbf{r}$, quindi il flusso è $\int_0^{2\pi} \int_0^{\pi/2} 2 \cos\varphi \sin\varphi \, d\varphi \, d\theta = 2\pi$. Il lato $\varphi = 0$ viene mandato nel polo nord, dove $\mathbf{r}_\theta = \mathbf{0}$, quindi dà 0. I lati $\theta = 0$ e $\theta = 2\pi$ vengono mandati sullo stesso semimeridiano, percorso in versi opposti, quindi si annullano a vicenda. Il lato $\varphi = \pi/2$ è l'equatore, percorso con $\theta$ crescente, e lì $\oint -y \, dx + x \, dy = 2\pi$.
2. $\mathbf{r}_u = (0, 1, 0)$ e $\mathbf{r}_v = (1, 0, 0)$, quindi $\mathbf{r}_u \times \mathbf{r}_v = (0, 0, -1)$. Il bordo del quadrato passa per $(0, 0, 0)$, $(0, 1, 0)$, $(1, 1, 0)$ e $(1, 0, 0)$ in questo ordine, che è in senso orario visto dall'alto. Visto dal basso, dalla punta della normale, è in senso antiorario, come richiede la regola della mano destra.
:::

::: answer chk:sg-stokes-surface
1. La lattina è una superficie chiusa, quindi per l'@eq:sg-closed-curl si ottiene 0 per ogni campo di classe $C^1$. Non serve calcolare niente.
2. In $(1, 0, 0)$ la normale è $\mathbf{e}_1$. Sulla circonferenza inferiore la superficie sta sopra, quindi $\mathbf{e}_1 \times \mathbf{v}$ deve puntare verso l'alto, e dunque $\mathbf{v} = \mathbf{e}_2$: la circonferenza inferiore è percorsa in senso antiorario vista dall'alto. Sulla circonferenza superiore $\mathbf{e}_1 \times \mathbf{v}$ deve puntare verso il basso, quindi $\mathbf{v} = -\mathbf{e}_2$ e la circonferenza superiore è percorsa in senso orario vista dall'alto.
:::

::: answer chk:sg-gauss
1. $\operatorname{div} \mathbf{F} = y + z + x$, e ciascuno dei tre termini ha integrale $1/2$ sul cubo, quindi il flusso è $3/2$.
2. Sulla faccia nel piano $x = 0$ i punti hanno $x = 0$ e la normale è $-\mathbf{e}_1$, quindi $\mathbf{x} \cdot \mathbf{n} = -x = 0$. Lo stesso vale sulle facce nei piani $y = 0$ e $z = 0$: il vettore posizione sta sulla faccia. Sulla faccia $x + y + z = 1$ si ha $\mathbf{n} = (1, 1, 1)/\sqrt{3}$ e $\mathbf{x} \cdot \mathbf{n} = 1/\sqrt{3}$. Questa faccia è un triangolo equilatero di lato $\sqrt{2}$ e area $\sqrt{3}/2$. Quindi il volume è $\frac{1}{3} \cdot \frac{1}{\sqrt{3}} \cdot \frac{\sqrt{3}}{2} = \frac{1}{6}$.
:::

::: answer chk:sg-general
1. Con il teorema di Gauss: $\operatorname{div} \mathbf{F} = 3$, quindi il flusso è $3 \cdot \frac{4\pi}{3}(27 - 1) = 104\pi$. Direttamente: sulla sfera esterna $\mathbf{F} \cdot \mathbf{n} = 3$ e l'area è $36\pi$, il che dà $108\pi$. Sulla sfera interna la normale esterna di $E$ punta verso l'origine, quindi $\mathbf{F} \cdot \mathbf{n} = -1$ e l'area è $4\pi$, il che dà $-4\pi$. Il totale è $104\pi$.
2. Sì. L'origine non appartiene alla scatola, quindi $\mathbf{E}$ è di classe $C^1$ su un aperto che contiene la scatola, e lì $\operatorname{div} \mathbf{E} = 0$. Il @thm:gauss-box dà flusso 0.
:::

::: answer chk:sg-applications
1. Il flusso totale uscente dal cubo è $4\pi q$ per la @prop:sg-gauss-law. Le sei facce sono congruenti e la carica è al centro, quindi ogni faccia riceve lo stesso flusso, $4\pi q/6 = 2\pi q/3$.
2. $\operatorname{div} \mathbf{u} = 1 + 1 - 2 = 0$. Con $\rho$ costante l'equazione di continuità dell'@eq:sg-continuity diventa $\rho \operatorname{div} \mathbf{u} = 0$, che è verificata. Quindi sì.
:::

::: answer chk:sg-identities
1. $\operatorname{curl} \mathbf{F} = (0 - 2yz, \ 0 - z, \ 0 - x^2) = (-2yz, \ -z, \ -x^2)$. La sua divergenza è $0 + 0 + 0 = 0$.
2. $\operatorname{div} \mathbf{G} = 0 + 0 + 0 = 0$. La formula dà $A_1 = \int_0^z t \, dt - \int_0^y x \, ds = z^2/2 - xy$ e $A_2 = -\int_0^z y \, dt = -yz$. Quindi $\operatorname{curl}(A_1, A_2, 0) = (0 + y, \ z - 0, \ 0 + x) = (y, z, x)$.
:::

## Esercizi

::: solution exr:sg-compute
1. $\operatorname{curl} \mathbf{F} = (0 - y, \ 0 - z, \ 0 - x) = (-y, -z, -x)$ e $\operatorname{div} \mathbf{F} = y + z + x$.
2. $\operatorname{curl} \mathbf{F} = (0, \ 0, \ e^x \cos y - e^x \cos y) = \mathbf{0}$ e $\operatorname{div} \mathbf{F} = e^x \sin y - e^x \sin y + 1 = 1$.
3. $\boldsymbol{\omega} \times \mathbf{x} = (\omega_2 z - \omega_3 y, \ \omega_3 x - \omega_1 z, \ \omega_1 y - \omega_2 x)$. La prima componente del rotore è $\partial_y(\omega_1 y - \omega_2 x) - \partial_z(\omega_3 x - \omega_1 z) = 2\omega_1$ e le altre due si ottengono allo stesso modo, quindi $\operatorname{curl} \mathbf{F} = 2\boldsymbol{\omega}$. La divergenza è 0, poiché la componente $i$-esima non contiene $x_i$. Questo è l'@ex:sg-rotation per ciascun asse.
4. $\partial \rho / \partial x = x/\rho$, quindi $\partial_x (f(\rho) x) = f'(\rho) x^2/\rho + f(\rho)$. La somma sulle tre coordinate dà $\operatorname{div} \mathbf{F} = \rho f'(\rho) + 3 f(\rho)$. La prima componente del rotore è $\partial_y(f z) - \partial_z(f y) = f' (yz - zy)/\rho = 0$, e così $\operatorname{curl} \mathbf{F} = \mathbf{0}$. La divergenza è 0 quando $\rho f' + 3f = 0$. Moltiplichiamo per $\rho^2$: si ottiene $(\rho^3 f)' = 0$, quindi $f = c/\rho^3$, il campo inversamente proporzionale al quadrato della distanza e suoi multipli.
:::

::: solution exr:sg-gauss-flux
1. $\operatorname{div} \mathbf{F} = 3(x^2 + y^2 + z^2)$. In coordinate sferiche l'integrale sulla palla è $\int_0^1 3\rho^2 \cdot 4\pi \rho^2 \, d\rho = 12\pi/5$.
2. $\operatorname{div} \mathbf{F} = 3$ e il volume è 6, quindi il flusso è 18.
3. $\operatorname{div} \mathbf{F} = 0 + 0 + 0 = 0$, quindi il flusso è 0.
4. $\operatorname{div} \mathbf{F} = 3$ e il volume è $2\pi$, quindi il flusso è $6\pi$.
:::

::: solution exr:sg-stokes-plane
1. $(\mathbf{e}_2 - \mathbf{e}_1) \times (\mathbf{e}_3 - \mathbf{e}_2) = (-1, 1, 0) \times (0, -1, 1) = (1, 1, 1)$. Il bordo gira in senso antiorario attorno a questo vettore, quindi $\mathbf{n} = (1, 1, 1)/\sqrt{3}$.
2. $\operatorname{curl} \mathbf{F} = (1, 1, 1)$, quindi $\operatorname{curl} \mathbf{F} \cdot \mathbf{n} = \sqrt{3}$. Il triangolo ha area $\sqrt{3}/2$, e la circolazione è $\sqrt{3} \cdot \sqrt{3}/2 = 3/2$.
3. Con $\mathbf{r}(t) = (1 - t, \ t, \ 0)$ si ottiene $\mathbf{F} = (0, \ 1 - t, \ t)$ e $\mathbf{r}' = (-1, 1, 0)$, quindi l'integrale è $\int_0^1 (1 - t) \, dt = 1/2$. L'applicazione $(x, y, z) \mapsto (z, x, y)$ manda $\mathbf{e}_1$ in $\mathbf{e}_2$, $\mathbf{e}_2$ in $\mathbf{e}_3$ e $\mathbf{e}_3$ in $\mathbf{e}_1$, e $\mathbf{F}$ è invariata per essa. Quindi i tre lati danno lo stesso integrale, e il totale è $3/2$.
:::

::: solution exr:sg-orientation
1. In $(1, 0, 0)$ la normale esterna è $\mathbf{e}_1$ e la superficie sta sotto, quindi $\mathbf{e}_1 \times \mathbf{v} = -\mathbf{e}_3$ e $\mathbf{v} = -\mathbf{e}_2$. La circonferenza è percorsa in senso orario.
2. In $(1, 0, 0)$ il vettore $-\mathbf{e}_3 \times \mathbf{v}$ deve puntare verso il centro, cioè $-\mathbf{e}_1$. Questo dà $\mathbf{v} = -\mathbf{e}_2$, e la circonferenza è percorsa in senso orario.
3. La circonferenza esterna è percorsa in senso antiorario e quella interna in senso orario, come per una regione con un buco nel Capitolo 13.
4. La normale punta verso l'alto, e il bordo è la circonferenza $x^2 + y^2 = 1$ all'altezza 1. È percorsa in senso antiorario.
:::

::: solution exr:sg-inverse-square
1. L'origine non appartiene alla palla, quindi $\mathbf{E}$ è di classe $C^1$ in un intorno della palla e lì ha divergenza 0. Il flusso è 0 per il @thm:gauss-general.
2. Il cubo contiene l'origine. Per la @prop:sg-gauss-law con una carica $q = 1$, il flusso è $4\pi$. Per simmetria le sei facce ricevono parti uguali, quindi ogni faccia riceve $2\pi/3$.
3. Sulla faccia $z = 1$ la normale è $\mathbf{e}_3$ e $\mathbf{E} \cdot \mathbf{n} = (x^2 + y^2 + 1)^{-3/2}$. Quindi $\int_{-1}^{1} \int_{-1}^{1} (x^2 + y^2 + 1)^{-3/2} \, dx \, dy = 2\pi/3$, per il punto 2.
4. L'ellissoide contiene l'origine, quindi il flusso è $4\pi$, come nel punto 2.
:::

::: solution exr:sg-hemisphere
1. $(0, 0, 1) \cdot \sin\varphi \, \mathbf{r} = \sin\varphi \cos\varphi$, e $\int_0^{2\pi} \int_0^{\pi/2} \sin\varphi \cos\varphi \, d\varphi \, d\theta = 2\pi \cdot \frac{1}{2} = \pi$.
2. Sulla circonferenza $\mathbf{r}(t) = (\cos t, \sin t, 0)$, quindi $\mathbf{F} = (0, \cos t, \cos t \sin t)$ e $\mathbf{r}' = (-\sin t, \cos t, 0)$. L'integrale è $\int_0^{2\pi} \cos^2 t \, dt = \pi$.
3. Sull'emisfero inferiore $\varphi$ varia da $\pi/2$ a $\pi$, e $\int_{\pi/2}^{\pi} \sin\varphi \cos\varphi \, d\varphi = -1/2$. Il flusso è $-\pi$. Le due metà formano la sfera unitaria, una superficie chiusa, quindi la somma è 0 per l'@eq:sg-closed-curl. Un altro punto di vista: le orientazioni indotte sull'equatore dalle due metà sono opposte, quindi i due integrali di linea si annullano a vicenda.
:::

::: solution exr:sg-product-rules
1. Per la regola del prodotto, $\partial_i(f F_i) = (\partial_i f) F_i + f \partial_i F_i$. Sommando su $i$ si ottiene la prima regola. La prima componente di $\operatorname{curl}(f\mathbf{F})$ è
$$ \partial_y(f F_3) - \partial_z(f F_2) = (f_y F_3 - f_z F_2) + f(\partial_y F_3 - \partial_z F_2) , $$
che è la prima componente di $\nabla f \times \mathbf{F} + f \operatorname{curl} \mathbf{F}$. Le altre componenti si ottengono allo stesso modo.
2. Con $f = \rho^{-3}$ si ha $\nabla f = -3\rho^{-4} \, \mathbf{x}/\rho = -3\rho^{-5} \mathbf{x}$, e $\operatorname{div} \mathbf{x} = 3$. Quindi $\operatorname{div}(\rho^{-3} \mathbf{x}) = -3\rho^{-5} \rho^2 + 3\rho^{-3} = 0$.
3. Applica la prima regola a $\mathbf{F} = \nabla g$, e usa $\operatorname{div} \nabla g = \Delta g$.
:::

::: solution exr:sg-volume-flux
1. $\mathbf{r}_\varphi = (a \cos\varphi \cos\theta, \ b \cos\varphi \sin\theta, \ -c \sin\varphi)$ e $\mathbf{r}_\theta = (-a \sin\varphi \sin\theta, \ b \sin\varphi \cos\theta, \ 0)$. Il loro prodotto vettoriale è $(bc \sin^2\varphi \cos\theta, \ ac \sin^2\varphi \sin\theta, \ ab \sin\varphi \cos\varphi)$, che punta verso l'esterno di $E$. Il prodotto scalare con $\mathbf{r}$ è $abc \sin^3\varphi + abc \sin\varphi \cos^2\varphi = abc \sin\varphi$. Quindi $\operatorname{vol}(E) = \frac{1}{3} \int_0^{2\pi} \int_0^\pi abc \sin\varphi \, d\varphi \, d\theta = \frac{4}{3} \pi abc$.
2. La superficie laterale è l'immagine di $\mathbf{r}(s, \theta) = (s \cos\theta, \ s \sin\theta, \ s)$, e $\mathbf{x} = s \, \mathbf{r}_s$ è tangente a questa superficie. Quindi lì $\mathbf{x} \cdot \mathbf{n} = 0$. Sul disco superiore $\mathbf{n} = \mathbf{e}_3$ e $\mathbf{x} \cdot \mathbf{n} = h$, e il disco ha area $\pi h^2$. Il volume è $\frac{1}{3} h \cdot \pi h^2 = \pi h^3/3$.
:::

::: solution exr:sg-box-compute
1. Il membro del flusso dà 48 per ogni $m$. Sulle facce dove $x$ è costante l'integrando è $F_1 = x^3$, una costante, e lo stesso vale per le altre facce, quindi la regola del punto medio sulle facce non ha errore. La divergenza $3x^2 + 3y^2 + 2z$ non è costante, e la regola del punto medio integra $x^2$ su una cella di ampiezza $h$ con errore $h^3/12$. Sommando sulla scatola si ottiene il valore $48 - 7.5/m^2$: 47.7, 47.925, 47.98125 e 47.9953125. L'errore diminuisce di un fattore 4 quando $m$ raddoppia.
2. Entrambi i membri tendono a $3(1 - \cos 1.5) - (e - e^{-1})(2 \sin 2 - \sin 3.5 - \sin 0.5) \approx -1.18428$. L'integrale della divergenza dà circa $-1.15778$, $-1.17763$, $-1.18262$ e $-1.18386$, e il membro del flusso ha errori della stessa entità. Entrambi gli errori diminuiscono come $1/m^2$.
3. Il membro del flusso tende a $4\pi \approx 12.566$, ma l'integrale della divergenza è vicino a 0, poiché la divergenza è 0 in ogni punto medio. Il campo non è di classe $C^1$ nell'origine, quindi il @thm:gauss-box non si applica. Tutto il flusso proviene dalla carica puntiforme nell'origine, che nessun punto medio vede.
:::

## Suggerimenti

::: hint exr:sg-stokes-graph
1. Sostituisci $\mathbf{r}(t) = (x(t), y(t), f(x(t), y(t)))$ nell'integrale di linea; allora $z' = f_x x' + f_y y'$.
2. Poni $p(x, y) = P + R_3 f_x$ e $q(x, y) = Q + R_3 f_y$. Allora $q_x = Q_x + Q_z f_x + (R_{3,x} + R_{3,z} f_x) f_y + R_3 f_{yx}$, e $p_y$ è la stessa cosa con $x$ e $y$ scambiati. Il teorema di Schwarz (@thm:schwarz) elimina $R_3 f_{xy}$.
3. Dovresti ottenere $q_x - p_y = -(R_{3,y} - Q_z) f_x - (P_z - R_{3,x}) f_y + (Q_x - P_y)$, che è $\operatorname{curl} \mathbf{F} \cdot (-f_x, -f_y, 1)$.
:::

::: hint exr:sg-gauss-graphs
1. La normale della parete laterale è $(\gamma_2', -\gamma_1', 0)$ o il suo opposto, quindi la sua terza componente è 0.
2. La dimostrazione del @thm:gauss-elementary per la terza componente usa solo la descrizione nella direzione $z$. Scrivila per la parete laterale del punto 1.
3. $D$ è il disco unitario. Entrambi i membri valgono $\pi$: il volume è $\iint_D (2 - 2r^2) \, dA = \pi$, la superficie superiore dà $\iint_D (2 - r^2) \, dA = 3\pi/2$ e quella inferiore dà $-\iint_D r^2 \, dA = -\pi/2$.
:::

::: hint exr:sg-green-identities
1. Applica il @thm:gauss-general a $f \nabla g$, e usa il punto 3 dell'@exr:sg-product-rules.
2. Scambia $f$ e $g$ nel punto 1 e sottrai.
3. Usa il punto 1 con $g = f$. Allora $\iiint_E \lVert \nabla f \rVert^2 \, dV = 0$, quindi $\nabla f = \mathbf{0}$ su $E$, e $f$ è costante sull'insieme connesso $E$. Per due funzioni armoniche applica questo alla loro differenza.
:::

::: hint exr:sg-wire
1. Questo è il campo angolare del Capitolo 13 (@eq:green-angle-field) con terza componente 0.
2. Prendi $\mathbf{r}(s, t) = \big( (1 + s(1 + \cos 3t)) \cos t, \ (1 + s(1 + \cos 3t)) \sin t, \ s \sin 3t \big)$. La sua distanza dall'asse $z$ è almeno 1.
3. Il rotore è $\mathbf{0}$ in un intorno dell'immagine, quindi il flusso è 0. I lati $t = 0$ e $t = 2\pi$ del rettangolo vengono mandati sulla stessa curva, percorsa in versi opposti. Il lato $s = 1$ dà la circolazione attorno a $C$, e il lato $s = 0$ dà l'opposto della circolazione attorno alla circonferenza.
:::

::: hint exr:sg-gauss-lean
Prendi `f x = ![F₁ x, F₂ x, F₃ x]` con `f' x = fderiv ℝ f x` e l'insieme cattivo `s = ∅`. Allora `∑ i, f' x (e i) i` è la divergenza. L'ipotesi di continuità segue da `ContDiff.continuous`, l'ipotesi sulla derivata da `ContDiff.differentiable` e `DifferentiableAt.hasFDerivAt`, e l'integrabilità da `ContinuousOn.integrableOn_Icc`.
:::

::: hint exr:sg-gauss-charge
1. Per un fissato $\mathbf{y} \in B$ il flusso di $(\mathbf{x} - \mathbf{y})/\lVert \mathbf{x} - \mathbf{y} \rVert^3$ attraverso $\partial W$ è $4\pi$ per la @prop:sg-gauss-law. L'integrando è continuo sul compatto $\partial W \times B$, quindi si può scambiare l'ordine degli integrali.
2. Sostituisci $\mathbf{y} = T\mathbf{z}$ nell'integrale per $\mathbf{E}(T\mathbf{x})$, con $\lvert \det T \rvert = 1$ e $\rho(T\mathbf{z}) = \rho(\mathbf{z})$. Poi usa le rotazioni che fissano $\mathbf{x}$: il vettore $\mathbf{E}(\mathbf{x})$ è lasciato fisso da tutte, quindi sta sulla retta per $\mathbf{x}$.
3. Il flusso attraverso la sfera di raggio $r$ è $4\pi r^2 g(r)$. Il punto 1 dà $4\pi q$, quindi $g(r) = q/r^2$.
:::
