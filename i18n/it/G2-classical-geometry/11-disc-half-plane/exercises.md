---
title: Esercizi
source: content/G2-classical-geometry/11-disc-half-plane/exercises.md
source_hash: "29416673"
translator: agent
reviewed_by: ""
---

::: exercise exr:pdh-invert-line {level=1}
Trova l'immagine della retta $\operatorname{Re} z = 1$ mediante l'inversione rispetto alla circonferenza unitaria, con la sua terna, il centro e il raggio.
:::

::: exercise exr:pdh-distance-disc {level=1}
Trova le distanze $d(0, 1/2)$ e $d(-1/2, 1/2)$ in $\mathbb{D}$. Verifica che la seconda è il doppio della prima.
:::

::: exercise exr:pdh-distance-half {level=1}
Trova le distanze $d(i, 2i)$ e $d(i, 2 + i)$ in $\mathbb{U}$.
:::

::: exercise exr:pdh-cross-ratio-conjugate {level=2}
Dimostra che un'inversione $\iota$ manda quattro punti distinti in quattro punti con il birapporto coniugato: $(\iota a, \iota b; \iota c, \iota d) = \overline{(a, b; c, d)}$.
:::

::: exercise exr:pdh-half-turn {level=2}
Sia $0 < |a| < 1$ e $h(z) = (a - z)/(1 - \overline{a} z)$. Dimostra che $h$ è un'isometria di $\mathbb{D}$ che scambia $0$ e $a$ e che $h \circ h$ è l'identità. Quale isometria è?
:::

::: exercise exr:pdh-orthogonal-through-two {level=2}
Sia $z \ne 0$ un punto di $\mathbb{D}$. Dimostra che una circonferenza per $z$ è ortogonale alla circonferenza unitaria esattamente quando passa per $1 / \overline{z}$. Usa questo fatto per trovare la retta di $\mathbb{D}$ per $1/2$ e $(1 + i)/2$.
:::

::: exercise exr:pdh-circumference-half {level=2}
Usa il @thm:pdh-circles per scrivere la circonferenza iperbolica in $\mathbb{U}$ con centro $i$ e raggio $r$ nella forma $z = i \cosh r + \sinh r \, e^{it}$. Trova la sua lunghezza dalla @def:pdh-length. Puoi usare $\int_0^{2\pi} dt / (a + b \sin t) = 2\pi / \sqrt{a^2 - b^2}$ per $a > |b|$.
:::

::: exercise exr:pdh-triangle-area {level=2}
Trova l'area di un triangolo iperbolico con angoli $\pi/2$, $\pi/4$ e $\pi/6$, e la lunghezza del suo lato più lungo.
:::

::: exercise exr:pdh-classify-half {level=2}
Trova i punti fissi in $\mathbb{U}$ e sul suo bordo delle applicazioni $z \mapsto (2z + 1)/(z + 1)$, $z \mapsto (z - 1)/z$ e $z \mapsto z/(z + 1)$, e stabilisci quale sia ellittica, quale parabolica e quale traslazione.
:::

::: exercise exr:pdh-horocycle-length {level=2}
Dimostra che l'arco dell'orociclo $\operatorname{Im} z = 1$ da $i$ a $t + i$ ha lunghezza $|t|$, e che $d(i, t + i) = 2 \operatorname{arsinh}(|t|/2)$. Confronta i due valori per $t$ grande.
:::

::: exercise exr:pdh-inversion-circles-proof {level=3}
Dai una seconda dimostrazione del @thm:pdh-inversion-circles per una circonferenza $K$ che non passa per il centro $O$ della circonferenza di inversione $C$, usando la potenza di un punto (@prop:cir-power). Dimostra che $\iota_C(K)$ è l'immagine di $K$ mediante un'omotetia di centro $O$.
:::

::: exercise exr:pdh-disc-isometric-proof {level=3}
Dimostra il @thm:pdh-disc-isometric per calcolo. Sia $n$ un versore di tipo spazio, $B = n_1 + i n_2$, $x$ un punto di $\mathbf{H}^2$, $z = \sigma(x)$ e $k = (1 - |z|^2) \langle x, n \rangle$. Dimostra che $\sigma(r_n x) = (z - kB)/(1 - k n_3)$ e che questa è l'inversione di $z$ rispetto a $C_n$.
:::

::: exercise exr:pdh-area-gauss {level=3}
Sia $f(\theta)$ l'area di un triangolo con due vertici ideali e un vertice finito con angolo $\pi - \theta$, per $0 < \theta < \pi$. Metti un punto $P$ all'interno di un triangolo ideale e uniscilo ai tre vertici, per dimostrare che $f(\theta_1) + f(\theta_2) + f(\theta_3) = \pi$ quando $\theta_1 + \theta_2 + \theta_3 = \pi$. Supponi che $f$ sia continua e tenda a $0$ quando $\theta$ tende a $0$. Deduci che $f(\theta) = \theta$, il che dimostra il @thm:pdh-area-defect per questi triangoli a partire dalla @prop:pdh-ideal-area senza usare integrali.
:::

::: exercise exr:pdh-tiling-angles {level=3}
Sia $p \ge 3$. Dimostra che il $p$-agono regolare in $\mathbb{D}$ con vertici $s e^{2\pi i k/p}$ ha angoli che variano in modo continuo da $(p - 2)\pi/p$ a $0$ al crescere di $s$ da $0$ a $1$. Deduci che una tassellazione per $\{p, q\}$ esiste quando $1/p + 1/q < 1/2$, senza usare il teorema del coseno per gli angoli.
:::

::: exercise exr:pdh-tiling-count {level=3 compute=true}
Esegui l'@alg:pdh-tiling per $\{7, 3\}$ fino alla profondità $5$ e conta le piastrelle. Fai lo stesso per $\{5, 4\}$ e $\{4, 5\}$. Confronta la crescita dei conteggi con la crescita dell'area $4\pi \sinh^2(r/2)$ di un disco.
:::

::: exercise exr:pdh-fuchsian {level=4 source=poincare1882}
Poincaré studiò i gruppi generati dalle riflessioni rispetto ai lati di un triangolo iperbolico con angoli $\pi/l$, $\pi/m$ e $\pi/n$. Dimostra che il prodotto delle riflessioni rispetto a due lati che si incontrano con angolo $\pi/l$ è una rotazione di ordine $l$. Per $(l, m, n) = (2, 3, 7)$ trova l'area del triangolo e il numero di copie che compongono una piastrella di $\{7, 3\}$.
:::

::: exercise exr:pdh-beltrami {level=4 source=beltrami1868}
Beltrami disegnò il piano iperbolico in un disco in cui le rette sono corde. Dimostra che la proiezione centrale $x \mapsto (x_1, x_2)/x_3$ di $\mathbf{H}^2$ sul piano $x_3 = 1$ manda ogni retta in una corda del disco unitario, e che in $\mathbb{D}$ è l'applicazione $z \mapsto 2z / (1 + |z|^2)$.
:::

::: exercise exr:pdh-circle-limit {level=4 source=coxeter1979}
Nella xilografia *Circle Limit III* di Escher gli archi bianchi non sono rette. Coxeter dimostrò che sono curve equidistanti. Incontrano il bordo con un angolo $\omega$ di circa $80^\circ$, e il valore esatto soddisfa $\cos \omega = (2^{1/4} - 2^{-1/4})/2$ [@coxeter1979]. Dimostra che una curva equidistante alla distanza $h$ da una retta incontra il bordo con angolo $\varphi$ tale che $\cosh h = 1 / \sin \varphi$. Poi trova $\omega$ in gradi e la distanza $h$ degli archi bianchi dalle loro rette.
:::

## Parliamone

- Il disco e il semipiano sono due carte di uno stesso piano. Quali fatti si vedono meglio in ciascuna e quali formule sono più semplici?
- Un orociclo è il limite di circonferenze e una curva equidistante ha gli stessi punti all'infinito di una retta. Perché il piano euclideo non ha bisogno di queste curve?
- Escher realizzò le sue stampe *Circle Limit* a partire dal disegno di una tassellazione di Coxeter. Che cosa nasconde una figura che mette tutto il piano iperbolico su una pagina?
