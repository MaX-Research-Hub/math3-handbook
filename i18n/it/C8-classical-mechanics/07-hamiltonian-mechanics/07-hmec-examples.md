---
title: Gli esempi nello spazio delle fasi
source: content/C8-classical-mechanics/07-hamiltonian-mechanics/07-hmec-examples.md
source_hash: "cc8c9aa9"
translator: agent
reviewed_by: ""
---

Ora leggiamo i sistemi dei capitoli precedenti nelle variabili $(q, p)$. Ogni esempio segue gli stessi passi: trova $p$, risolvi per le velocità, scrivi $H$ e cerca le coordinate che $H$ non contiene.

## Il pendolo

Per l'@ex:hmec-pendulum i livelli di $H$ sul cilindro $T^*S^1$ sono le orbite, perché i livelli hanno dimensione $1$. Solo il livello con la sella contiene più di un'orbita come insieme connesso. Nelle unità dell'esempio, $H = 1$ alla sella $q = \pi$, $p = 0$. La separatrice è $\frac12p^2 = 1 + \cos q = 2\cos^2(q/2)$, cioè $p = \pm2\cos(q/2)$. L'area interna è
$$ \int_{-\pi}^{\pi}4\cos\frac q2\,dq = 8\Bigl[ \sin\frac q2 \Bigr]_{-\pi}^{\pi} = 16 , $$ {#eq:hmec-sixteen}
in unità di $m\ell^2\nu$. Quindi un pendolo di massa $m$ e lunghezza $\ell$ ha area della separatrice $16m\ell^2\nu$, un'azione. Una regione di stati al suo interno non può mai riempirne una parte maggiore, qualunque forma assuma.

## Un campo centrale e il problema di Keplero

Per un punto di massa $m$ nel piano con energia potenziale $U(r)$, l'@ex:hmec-polar-momentum e l'@eq:hmec-natural danno
$$ H = \frac{p_r^2}{2m} + \frac{p_\theta^2}{2mr^2} + U(r) . $$ {#eq:hmec-central}
L'angolo $\theta$ non compare, quindi $p_\theta$ è costante. Per ogni valore $M$ di $p_\theta$ la coppia $(r, p_r)$ è un sistema con un grado di libertà e funzione hamiltoniana $p_r^2/(2m) + U_M(r)$, dove
$$ U_M(r) = \frac{M^2}{2mr^2} + U(r) $$
è l'energia potenziale efficace della @prop:nwtn-effective-potential. In $H$ possiamo sostituire la costante $M$ a $p_\theta$. Se sostituiamo $\theta' = M/(mr^2)$ in $L$, il termine prende il segno sbagliato, come spiega il @pit:hmec-express.

::: example ex:hmec-kepler (Il problema di Keplero)
Nello spazio, $Q = \mathbb{R}^3$ senza $0$, e con una costante $k > 0$
$$ H(x, p) = \frac{\lvert p\rvert^2}{2m} - \frac{k}{\lvert x\rvert} . $$ {#eq:hmec-kepler}
Le equazioni di Hamilton sono $x' = p/m$ e $p' = -kx/\lvert x\rvert^3$. Nel piano del moto, la forma polare è
$$ H = \frac{p_r^2}{2m} + \frac{p_\theta^2}{2mr^2} - \frac kr , \qquad r' = \frac{p_r}{m} , \quad \theta' = \frac{p_\theta}{mr^2} , \quad p_r' = \frac{p_\theta^2}{mr^3} - \frac{k}{r^2} , \quad p_\theta' = 0 . $$
L'orbita di esempio del Capitolo 1 ha $m = k = 1$. Parte alla distanza $1$ con velocità $1.2$ perpendicolare alla posizione. Quindi $p_r = 0$ e $p_\theta = 1.2$, e
$$ H = \frac{1.44}{2} - 1 = -0.28 . $$
Alla distanza massima è di nuovo $p_r = 0$, quindi $0.72/r^2 - 1/r = -0.28$. Le soluzioni sono $r = 1$ e $r = 18/7 = 2.571429$, come nel Capitolo 1.

L'insieme $\{H < E\}$ non è limitato, nemmeno per $E < 0$: vicino a $x = 0$ contiene momenti arbitrariamente grandi. Quindi il @cor:hmec-recurrence-energy non dice niente qui. I moti con $E < 0$ e $p_\theta \ne 0$ tornano comunque, perché ognuno di loro è periodico.
:::

## Una carica in un campo magnetico

::: proposition prop:hmec-magnetic (La funzione hamiltoniana di una carica)
Un punto di massa $m$ e carica $e$ si muova nei campi con potenziali $\phi$ e $\mathbf{A}$ dell'@eq:lagm-potentials, che possono dipendere da $t$.

1. La lagrangiana della @prop:lagm-lorentz è iperregolare, con $p = m\mathbf{v} + e\mathbf{A}$ e
    $$ H(t, x, p) = \frac{\lvert p - e\mathbf{A}(t, x)\rvert^2}{2m} + e\phi(t, x) . $$ {#eq:hmec-magnetic}
2. Sia $\chi(t, x)$ una funzione liscia. I potenziali $\mathbf{A} + \nabla\chi$ e $\phi - \partial\chi/\partial t$ danno gli stessi campi. Per ogni $t$ l'applicazione $(x, p) \mapsto (x, p + e\nabla\chi)$ conserva $\omega$, e trasforma i moti per i primi potenziali nei moti per i secondi.
:::

::: proof
1. La lagrangiana è $L = \frac12m\lvert\mathbf{v}\rvert^2 + e\mathbf{A} \cdot \mathbf{v} - e\phi$. Quindi $p = m\mathbf{v} + e\mathbf{A}$, che ha l'inversa liscia $\mathbf{v} = (p - e\mathbf{A})/m$ per ogni $t$. Allora $H = p \cdot \mathbf{v} - L = m\lvert\mathbf{v}\rvert^2 + e\mathbf{A} \cdot \mathbf{v} - L = \frac12m\lvert\mathbf{v}\rvert^2 + e\phi$, che è l'@eq:hmec-magnetic.
2. I campi sono gli stessi perché $\nabla \times \nabla\chi = 0$ e $-\nabla(-\partial\chi/\partial t) - \partial(\nabla\chi)/\partial t = 0$. Il pullback di $\omega$ è
    $$ \sum_i dx^i \wedge \Bigl( dp_i + e\sum_j\frac{\partial^2\chi}{\partial x^i\partial x^j}\,dx^j \Bigr) = \omega , $$
    poiché le derivate seconde sono simmetriche in $i$ e $j$ e i prodotti $dx^i \wedge dx^j$ cambiano segno. Per la @prop:lagm-lorentz i moti $x(t)$ sono le soluzioni di un'equazione che contiene solo i campi. Quindi tutte e due le lagrangiane hanno gli stessi moti $x(t)$. Lungo uno di essi i momenti sono $m\mathbf{v} + e\mathbf{A}$ e $m\mathbf{v} + e\mathbf{A} + e\nabla\chi$.
:::

::: lean prop:hmec-magnetic
:::

Quindi $m\mathbf{v}$ è misurabile, mentre il momento coniugato $p$ dipende dalla scelta di $\mathbf{A}$. Un campo magnetico non compie lavoro, e l'@eq:hmec-magnetic lo mostra: $H$ è l'energia cinetica più $e\phi$.

::: example ex:hmec-magnetic (Tre curve per un solo moto)
Sia $e = m = 1$, sia il campo la costante $1$ nella direzione del terzo asse, e $\mathbf{A} = \frac12(-y, x, 0)$ come nell'@ex:lagm-magnetic. La carica con $x = 1 + \cos t$ e $y = -\sin t$ si muove in senso orario su una circonferenza di raggio $1$ centrata in $(1, 0)$. La sua velocità è $m\mathbf{v} = (y, 1 - x)$, che percorre la circonferenza unitaria centrata in $0$. Il suo momento coniugato è $p = \frac12(y, 2 - x)$. Percorre la circonferenza centrata in $(0, \frac12)$ di raggio $\frac12$. Con $\chi = \frac12xy$ il nuovo potenziale è $(0, x, 0)$, e il nuovo momento coniugato è $(y, 1)$. Si muove avanti e indietro su un segmento. La @fig:hmec-magnetic mostra tutte e tre le curve. Qui $\lvert p\rvert$ non è costante, ma $\lvert p - e\mathbf{A}\rvert = 1$ lo è.
:::

::: figure fig:hmec-magnetic {fig=c8-hmec-magnetic panels=2 width=1.0}
Una carica in un campo magnetico costante diretto verso il lettore. (a) L'orbita nel piano di $x$ e $y$. (b) Le curve di $m\mathbf{v}$ e del momento coniugato $p$ in un piano dei momenti. La curva di $p$ dipende dal potenziale: è la circonferenza piccola per $\mathbf{A} = \frac12(-y, x)$ e il segmento tratteggiato per $\mathbf{A} = (0, x)$. I punti si riferiscono a un istante.
:::

## Il pendolo sferico

Un punto di massa $m$ su una sfera di raggio $\ell$, con l'angolo $\theta$ dal punto più basso e l'angolo $\varphi$ attorno all'asse verticale, ha $T = \frac12m\ell^2(\theta'^2 + \sin^2\theta\,\varphi'^2)$ (@ex:lagm-spherical-pendulum). Quindi $p_\theta = m\ell^2\theta'$, $p_\varphi = m\ell^2\sin^2\theta\,\varphi'$ e
$$ H = \frac{p_\theta^2}{2m\ell^2} + \frac{p_\varphi^2}{2m\ell^2\sin^2\theta} - m\ell^2\nu^2\cos\theta , $$ {#eq:hmec-spherical}
dove $\ell\nu^2$ è l'accelerazione di gravità. L'angolo $\varphi$ non compare, quindi $p_\varphi$ è costante. È il momento angolare attorno all'asse verticale. Per $p_\varphi \ne 0$ il moto resta lontano dai poli, poiché il secondo termine di $H$ è limitato lungo di esso. I poli sono punti di $S^2$ come tutti gli altri. Solo la carta $(\theta, \varphi)$ non funziona lì. Lo spazio delle fasi $T^*S^2$ ha dimensione $4$, e le sue regioni $\{H < E\}$ sono limitate. Quindi in ogni insieme aperto di una tale regione alcuni stati tornano, per l'argomento del @thm:hmec-poincare-recurrence con il volume di $T^*S^2$.

Il Capitolo 8 di questo volume studia le funzioni come $p_\theta$ e $p_\varphi$ che restano costanti, e il Capitolo 10 usa le aree delle regioni interne alle orbite chiuse come coordinate.

::: check chk:hmec-examples
1. Un pendolo ha massa $1$ kg e lunghezza $1$ m, e $\nu = 3.13$ al secondo. Trova l'area interna alla separatrice nelle sue unità.
2. Scrivi $H$ per un punto libero di massa $m$ nello spazio in coordinate sferiche $r$, $\theta$, $\varphi$ con $\theta$ misurato dal terzo asse.
3. Dimostra che nell'@ex:hmec-magnetic con $\mathbf{A} = (0, x, 0)$ il momento $p_y$ è costante. Che cosa dice questo sull'orbita?
:::
