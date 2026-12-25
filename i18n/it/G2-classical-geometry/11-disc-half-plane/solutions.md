---
title: Soluzioni
source: content/G2-classical-geometry/11-disc-half-plane/solutions.md
source_hash: "c38c3939"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:pdh-inversion
1. $1/(2 - 2i) = (1 + i)/4$.
2. La terna $(1, -2, 3)$ va in $(3, -2, 1)$, che è $|z - 2/3|^2 = 1/9$: la circonferenza di centro $2/3$ e raggio $1/3$. I punti $1$ e $3$ vanno in $1$ e $1/3$.
3. Sì: il quadrato della distanza dei centri è $4 = 1 + 3$.
:::

::: answer chk:pdh-inversive-group
1. La terna è $(1, -1, 0)$, quindi $M$ ha righe $(1, 0)$ e $(1, -1)$, e l'inversione è $z \mapsto \overline{z}/(\overline{z} - 1)$.
2. $T(z) = (iz + 1)/(-iz + 1)$. Manda $0$ in $1$, $\infty$ in $i/(-i) = -1$ e $1$ in $(1 + i)/(1 - i) = i$.
3. No. Il birapporto $(2i, 1; i, -1) = 2i/(3 + i) = (1 + 3i)/5$ non è reale. Inoltre l'unica circonferenza per $1$, $i$ e $-1$ è la circonferenza unitaria.
:::

::: answer chk:pdh-disc
1. $\ln(1.9/0.1) = \ln 19 \approx 2.944$ e $\ln 199 \approx 5.293$.
2. $\langle n, n \rangle = 2 - 1 = 1$. La terna è $(-1, \sqrt{2}, -1)$, che è $|z - \sqrt{2}|^2 = 1$: il centro $\sqrt{2}$ e il raggio $1$. È ortogonale alla circonferenza unitaria, poiché $2 = 1 + 1$.
3. $z \mapsto (z - 1/2)/(1 - z/2) = (2z - 1)/(2 - z)$, con $\theta = 0$ poiché $1$ deve andare in $1$.
:::

::: answer chk:pdh-half-plane
1. $\cosh d = 1 + 1/2 = 3/2$, quindi $d = \ln((3 + \sqrt{5})/2) \approx 0.962$.
2. la semicirconferenza $|z| = \sqrt{2}$, con estremi $\pm \sqrt{2}$.
3. La matrice ha righe $(0, -1)$ e $(1, 0)$, reale con determinante $1$. I punti fissi risolvono $z^2 = -1$, e quello in $\mathbb{U}$ è $i$.
:::

::: answer chk:pdh-metric
1. La lunghezza è $\int_0^1 dt = 1$, mentre $d(i, 1 + i) \approx 0.962$ dalla verifica precedente. Il segmento orizzontale non è una retta.
2. $\pi - \pi/2 - \pi/4 - \pi/8 = \pi/8$.
3. Il centro è $i \cosh(\ln 2) = 5i/4$ e il raggio è $\sinh(\ln 2) = 3/4$.
:::

::: answer chk:pdh-tilings
1. La circonferenza $|z - i/2| = 1/2$ senza il punto $0$.
2. $\{3, 7\}$ e $\{5, 4\}$ sono iperboliche, con piastrelle di area $\pi - 6\pi/7 = \pi/7$ e $3\pi - 10\pi/4 = \pi/2$. $\{4, 4\}$ e $\{3, 6\}$ hanno $1/p + 1/q = 1/2$ e tessellano il piano euclideo.
3. $s_3 s_2 (z) = 1/\overline{(1 - \overline{z})} = 1/(1 - z)$. Applicandola tre volte si ottiene $z \mapsto 1/(1 - z) \mapsto (z - 1)/z \mapsto z$. È la rotazione di centro $\omega$ e angolo $2\pi/3$.
:::

::: answer chk:pdh-compute
1. $\lambda(0) = (1, 0, 0)$ e $\lambda(1/2) = (5/4, 1, 0)$, con prodotto vettoriale $(0, 0, 1)$. La terna $(0, i, 0)$ è la retta $2 \operatorname{Im} z = 0$, il diametro reale.
2. $\lambda(1/2) = (5/4, 1, 0)$ e $\lambda(i/2) = (5/4, 0, 1)$, con prodotto vettoriale $(1, -5/4, -5/4)$. La terna $(1, -5(1 + i)/4, 1)$ ha centro $5(1 + i)/4$ e raggio $\sqrt{50/16 - 1} = \sqrt{34}/4 \approx 1.458$.
:::

## Esercizi

::: solution exr:pdh-invert-line
La retta $z + \overline{z} - 2 = 0$ ha terna $(0, 1, -2)$ e la sua immagine è $(-2, 1, 0)$, che è $|z|^2 = \operatorname{Re} z$, cioè $|z - 1/2| = 1/2$. È la circonferenza di centro $1/2$ e raggio $1/2$, e passa per $0$, immagine di $\infty$.
:::

::: solution exr:pdh-distance-disc
$d(0, 1/2) = \ln((1 + 1/2)/(1 - 1/2)) = \ln 3$. Per la seconda, $\cosh d = 1 + 2 \cdot 1 / (9/16) = 41/9$, e $\cosh(2 \ln 3) = (9 + 1/9)/2 = 41/9$, quindi $d = 2 \ln 3$. Il punto $0$ sta sul segmento da $-1/2$ a $1/2$, e la rotazione di angolo $\pi$ mostra che è il punto medio.
:::

::: solution exr:pdh-distance-half
$d(i, 2i) = \ln 2$. Per la seconda, $\cosh d = 1 + 4/2 = 3$, quindi $d = \ln(3 + 2\sqrt{2}) \approx 1.763$.
:::

::: solution exr:pdh-cross-ratio-conjugate
Scrivi $\iota(z) = M(\overline{z})$ con un'applicazione di Möbius $M$. Il birapporto è un quoziente di prodotti di differenze, quindi la coniugazione $z \mapsto \overline{z}$ lo trasforma nel suo coniugato, e $M$ lo lascia invariato (@thm:pmap-cross-ratio-invariant). Se un punto è $\infty$, usa la formula del @lem:pmap-cross-ratio-coordinates omettendo i fattori contenenti $\infty$, e vale lo stesso ragionamento.
:::

::: solution exr:pdh-half-turn
$h = e^{i\pi} \varphi_a$, quindi per il @thm:pdh-disc-isometries $h$ è un'isometria del primo tipo, e $h(0) = a$, $h(a) = 0$. Inoltre,
$$h(h(z)) = \frac{a - (a - z)/(1 - \overline{a} z)}{1 - \overline{a}(a - z)/(1 - \overline{a} z)} = \frac{(1 - |a|^2) z}{1 - |a|^2} = z.$$
L'applicazione $h$ lascia invariata la retta per $0$ e $a$ e scambia i due punti, quindi fissa il punto medio $m$ del segmento. È la rotazione di centro $m$ e angolo $\pi$, il mezzo giro.
:::

::: solution exr:pdh-orthogonal-through-two
Se la circonferenza $K$ per $z$ è ortogonale alla circonferenza unitaria, l'inversione $\iota_{0,1}$ manda $K$ in sé (@thm:pdh-orthogonal-fixed), quindi $1/\overline{z}$ appartiene a $K$. Viceversa, se $K$ passa per $z$ e $1/\overline{z} \ne z$, il punto 2 del @thm:pdh-orthogonal-fixed mostra che $K$ è ortogonale alla circonferenza unitaria. Per $1/2$ e $(1 + i)/2$ la circonferenza passa anche per $2$. Il suo centro sta su $\operatorname{Re} z = 5/4$, e le distanze uguali da $1/2$ e $(1 + i)/2$ danno il centro $5/4 + i/4$ e il raggio $\sqrt{10}/4$. La sua terna $(1, -(5 + i)/4, 1)$ ha $A = C$, come deve essere.
:::

::: solution exr:pdh-circumference-half
$|z'(t)| = \sinh r$ e $\operatorname{Im} z = \cosh r + \sinh r \sin t$, quindi
$$L = \int_0^{2\pi} \frac{\sinh r \, dt}{\cosh r + \sinh r \sin t} = \frac{2 \pi \sinh r}{\sqrt{\cosh^2 r - \sinh^2 r}} = 2\pi \sinh r.$$
:::

::: solution exr:pdh-triangle-area
L'area è $\pi - \pi/2 - \pi/4 - \pi/6 = \pi/12$. Il lato più lungo è l'ipotenusa $c$, poiché $\cosh c = \cosh a \cosh b$. Per il @thm:hyb-dual-law-cosines con l'angolo retto come $\gamma$, $\cosh c = \cot(\pi/4) \cot(\pi/6) = \sqrt{3}$, quindi $c \approx 1.146$.
:::

::: solution exr:pdh-classify-half
Tutte e tre le matrici hanno determinante $1$. L'applicazione $(2z + 1)/(z + 1)$ ha punti fissi $z^2 - z - 1 = 0$, quindi $(1 \pm \sqrt{5})/2$ sul bordo. È la traslazione lungo la semicirconferenza che li congiunge, e la sua traccia $3$ supera $2$. L'applicazione $(z - 1)/z$ ha $z^2 - z + 1 = 0$, quindi $\omega = (1 + i\sqrt{3})/2$ in $\mathbb{U}$. È ellittica, la rotazione di centro $\omega$ e ordine $3$ dell'@ex:pdh-two-inversions. L'applicazione $z/(z + 1)$ ha $z^2 = 0$, quindi solo il punto ideale $0$. È parabolica, con traccia $2$.
:::

::: solution exr:pdh-horocycle-length
Sull'arco $\operatorname{Im} z = 1$, quindi la lunghezza è $\int |dx| = |t|$. Per il @thm:pdh-distance-half-plane, $\cosh d = 1 + t^2/2$, quindi $2 \sinh^2(d/2) = t^2/2$ e $\sinh(d/2) = |t|/2$. Per $t$ grande, $d \approx 2 \ln |t|$, molto minore di $|t|$.
:::

::: solution exr:pdh-inversion-circles-proof
Sia $C$ di centro $O$ e raggio $r$, e sia $k \ne 0$ la potenza di $O$ rispetto a $K$. Per $P$ su $K$ sia $P^*$ il secondo punto in cui la retta $OP$ incontra $K$ ($P^* = P$ nel caso di una tangente). Per la @prop:cir-power, $\overrightarrow{OP^*} = (k / OP^2) \, \overrightarrow{OP}$ con il segno di $k$. L'inversione dà $\overrightarrow{O \iota(P)} = (r^2/OP^2) \, \overrightarrow{OP} = (r^2/k) \, \overrightarrow{OP^*}$. Al variare di $P$ su $K$ lo stesso fa $P^*$, quindi $\iota(K)$ è l'immagine di $K$ mediante l'omotetia di centro $O$ e rapporto $r^2/k$, che è una circonferenza.
:::

::: solution exr:pdh-disc-isometric-proof
Con $x = \sigma^{-1}(z)$, $k = 2 \operatorname{Re}(\overline{B} z) - n_3 (1 + |z|^2)$. Moltiplichiamo le coordinate di $r_n x = x - 2 \langle x, n \rangle n$ per $1 - |z|^2$: le prime due danno $2z - 2kB$ in forma complessa, e $1 + x_3$ dà $2 - 2k n_3$. Quindi $\sigma(r_n x) = (z - kB)/(1 - k n_3)$. L'inversione rispetto a $C_n = (-n_3, B, -n_3)$ è $(n_3 - B \overline{z})/(\overline{B} - n_3 \overline{z})$. Facciamo i prodotti in croce:
$$(z - kB)(\overline{B} - n_3 \overline{z}) - (n_3 - B \overline{z})(1 - k n_3) = 2 \operatorname{Re}(\overline{B} z) - n_3(1 + |z|^2) - k(|B|^2 - n_3^2) = k - k = 0.$$
:::

::: solution exr:pdh-area-gauss
I segmenti da $P$ ai tre vertici dividono il triangolo ideale in tre triangoli, ciascuno con due vertici ideali. I loro angoli in $P$ hanno somma $2\pi$, quindi, se li chiamiamo $\pi - \theta_i$, si ha $\theta_1 + \theta_2 + \theta_3 = \pi$, e le aree hanno somma $\pi$ (@prop:pdh-ideal-area). Spostando $P$ si ottiene ogni terna di questo tipo. Sia $\theta_3 \to 0$: allora $f(\theta) + f(\pi - \theta) = \pi$. Allora $f(\theta_1) + f(\theta_2) = \pi - f(\pi - \theta_1 - \theta_2) = f(\theta_1 + \theta_2)$. Una funzione additiva continua è $c\theta$, e $f(\theta) + f(\pi - \theta) = \pi$ dà $c = 1$.
:::

::: solution exr:pdh-tiling-angles
L'angolo al vertice $\alpha(s)$ è un angolo euclideo in $\mathbb{D}$ e dipende in modo continuo da $s$. Per $s$ piccolo le circonferenze dei lati hanno raggi che tendono a $\infty$, quindi il poligono tende a un $p$-agono regolare euclideo, con angolo $(p - 2)\pi/p$. Per $s \to 1$ i vertici tendono a punti ideali, e due rette con un estremo comune vi si incontrano con angolo $0$, quindi $\alpha(s) \to 0$. Se $1/p + 1/q < 1/2$, allora $0 < 2\pi/q < (p - 2)\pi/p$, e il teorema dei valori intermedi dà un $s$ con $\alpha(s) = 2\pi/q$.
:::

::: solution exr:pdh-tiling-count
Per $\{7, 3\}$ i conteggi alle profondità da $0$ a $5$ sono $1, 8, 29, 85, 232, 617$. Per $\{5, 4\}$ sono $1, 6, 21, 61, 166, 441$, e per $\{4, 5\}$ sono $1, 5, 17, 45, 109, 257$. I livelli crescono di un fattore vicino a $2.6$ per $\{7, 3\}$ e $\{5, 4\}$ e vicino a $2.3$ per $\{4, 5\}$. La profondità cresce come la distanza da $0$, quindi i conteggi crescono esponenzialmente, come l'area $4\pi \sinh^2(r/2) \approx \pi e^r$. Nel piano euclideo il conteggio alla profondità $k$ cresce come $k^2$.
:::

::: solution exr:pdh-fuchsian
Portiamo il vertice comune in $0$ in $\mathbb{D}$. I due lati sono diametri con angolo $\pi/l$ tra loro, le riflessioni rispetto ai lati sono riflessioni euclidee, e il loro prodotto è la rotazione di angolo $2\pi/l$ (@prop:ipl-two-reflections), di ordine $l$. Il triangolo $(2, 3, 7)$ ha area $\pi - \pi/2 - \pi/3 - \pi/7 = \pi/42$. Una piastrella di $\{7, 3\}$ ha area $\pi/3 = 14 \cdot \pi/42$, ed è composta dai $14$ triangoli $O M V$ della dimostrazione del @thm:pdh-tilings, con angoli $\pi/7$, $\pi/2$ e $\pi/3$.
:::

::: solution exr:pdh-beltrami
La retta $L_n$ sta nel piano $n^{\perp}$ per $0$, e la proiezione da $0$ la manda nella retta d'intersezione di $n^{\perp}$ con il piano $x_3 = 1$. Poiché $x_1^2 + x_2^2 < x_3^2$, l'immagine sta dentro il disco unitario, e gli estremi di $L_n$ vanno in due punti della circonferenza unitaria. Quindi l'immagine è una corda. In $\mathbb{D}$, con $x = \sigma^{-1}(z)$, $(x_1 + i x_2)/x_3 = 2z/(1 + |z|^2)$. Questo è il modello di Klein del Capitolo 12.
:::

::: solution exr:pdh-circle-limit
Portiamo la retta sull'asse immaginario di $\mathbb{U}$. Le curve equidistanti sono le semirette $\arg z = \varphi$, che incontrano l'asse reale con angolo $\varphi$, e $\cosh h = 1/\sin \varphi$. Le applicazioni di Möbius conservano gli angoli, quindi lo stesso vale in $\mathbb{D}$. Qui $\cos \omega \approx 0.1742$, quindi $\omega \approx 79.97^\circ$, e $\cosh h = 1/\sin \omega \approx 1.0155$, quindi $h \approx 0.176$.
:::
