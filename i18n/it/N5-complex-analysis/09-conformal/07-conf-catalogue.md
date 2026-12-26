---
title: Un catalogo di applicazioni
source: content/N5-complex-analysis/09-conformal/07-conf-catalogue.md
source_hash: "de435b61"
translator: agent
reviewed_by: ""
---

Le trasformazioni di Möbius trasformano dischi e semipiani in dischi e semipiani. Per altre regioni servono altre funzioni: le potenze aprono e chiudono angoli, l'esponenziale trasforma strisce in angoli e l'applicazione di Joukowski apre una fessura. Componendole si arriva a molte regioni con un bordo semplice.

## Potenze e settori

Sia $0 < \theta \le 2\pi$ e sia $\Sigma_\theta = \{ z \ne 0 : 0 < \arg z < \theta \}$ il settore aperto di angolo $\theta$, con $\arg z$ preso in $(0, 2\pi)$. Per $\alpha > 0$ con $\alpha \theta \le 2\pi$, la potenza $z^\alpha = |z|^\alpha e^{i \alpha \arg z}$, un ramo della [[complex-power|potenza complessa]] (@def:cps-power), manda $\Sigma_\theta$ su $\Sigma_{\alpha\theta}$. È iniettiva lì, poiché il modulo e l'argomento di $z$ sono determinati da quelli di $z^\alpha$, e la sua derivata $\alpha z^{\alpha - 1}$ non ha zeri. Quindi $z \mapsto z^{\pi/\theta}$ è un'applicazione conforme di $\Sigma_\theta$ su $\mathbb{H}$. Per esempio $z^2$ manda il primo quadrante su $\mathbb{H}$, e la radice quadrata principale manda $\mathbb{C} \setminus (-\infty, 0]$ sul semipiano destro.

## L'esponenziale e le strisce

Per la @prop:cps-exp-strip l'esponenziale manda la striscia $\{ 0 < \operatorname{Im} z < \pi \}$ su $\mathbb{H}$. La retta orizzontale $\operatorname{Im} z = t$ va nella semiretta $\arg w = t$, e il segmento verticale $\operatorname{Re} z = s$ va nella semicirconferenza $|w| = e^s$. La semistriscia sinistra $\{ \operatorname{Re} z < 0, \ 0 < \operatorname{Im} z < \pi \}$ va sulla metà superiore di $\mathbb{D}$. La @fig:conf-exp-strip mostra entrambe. Le applicazioni inverse sono rami del logaritmo (@def:cps-branch-log), e $\operatorname{Log}$ manda $\mathbb{H}$ sulla striscia.

::: figure fig:conf-exp-strip {fig=n5-conf-exp-strip width=0.66 panels=2}
(a) La striscia $0 < \operatorname{Im} z < \pi$ con le rette $\operatorname{Im} z = k\pi/6$ e i segmenti $\operatorname{Re} z = s$ per $s = -1.5, -1, -0.5, 0, 0.5$. La semistriscia sinistra è colorata. (b) Le loro immagini tramite $e^z$: semirette con angoli $k\pi/6$ e semicirconferenze di raggio $e^s$, da $0.223$ a $1.649$. La semistriscia sinistra va sul semidisco superiore (colorato).
:::

## Il seno e le semistrisce

Il seno manda la semistriscia $P = \{ -\frac{\pi}{2} < \operatorname{Re} z < \frac{\pi}{2}, \ \operatorname{Im} z > 0 \}$ conformemente su $\mathbb{H}$. Per vederlo, scrivi $\sin z = \frac{1}{2i} (e^{iz} - e^{-iz})$ come composizione. L'applicazione $\zeta = e^{iz}$ manda $P$ sulla metà destra di $\mathbb{D}$, poiché $|e^{iz}| = e^{-\operatorname{Im} z} < 1$ e $\arg e^{iz} = \operatorname{Re} z$. La rotazione $\eta = -i\zeta$ manda la metà destra di $\mathbb{D}$ sulla metà inferiore di $\mathbb{D}$. Allora
$$ \sin z = \frac12 \Big( \eta + \frac1\eta \Big) , $$ {#eq:conf-sine-joukowski}
e la proposizione seguente mostra che $\eta \mapsto \eta + \frac1\eta$ manda la metà inferiore di $\mathbb{D}$ su $\mathbb{H}$. I due lati verticali di $P$ vanno nelle semirette $(-\infty, -1]$ e $[1, \infty)$, e il segmento $[-\frac{\pi}{2}, \frac{\pi}{2}]$ va su $[-1, 1]$.

## L'applicazione di Joukowski

::: proposition prop:conf-joukowski (Applicazione di Joukowski)
L'**applicazione di Joukowski** $J(z) = z + \frac1z$ ha le seguenti proprietà.

1. $J(z) = J(w)$ esattamente quando $z = w$ oppure $zw = 1$.
2. $J$ manda $\{ |z| > 1 \}$ conformemente su $\mathbb{C} \setminus [-2, 2]$, e manda $\mathbb{D} \setminus \{0\}$ conformemente sulla stessa regione.
3. Per $r > 0$, $r \ne 1$, la circonferenza $|z| = r$ va sull'ellisse con semiassi $r + \frac1r$ e $|r - \frac1r|$ e fuochi $\pm 2$. La circonferenza unitaria va sul segmento $[-2, 2]$, percorso due volte.
4. $J$ manda la metà inferiore di $\mathbb{D}$ su $\mathbb{H}$.
:::

::: proof
1. $J(z) - J(w) = (z - w) \big( 1 - \frac{1}{zw} \big)$.
2. Per il punto 1, $J$ è iniettiva su $|z| > 1$ e su $0 < |z| < 1$, poiché lì $zw = 1$ è impossibile quando $z \ne w$. La sua derivata $1 - \frac{1}{z^2}$ si annulla solo in $\pm 1$. Sia $w \in \mathbb{C}$. Le soluzioni di $J(z) = w$ sono le radici di $z^2 - wz + 1 = 0$, il cui prodotto è $1$. Se una radice $e^{it}$ sta sulla circonferenza unitaria, allora $w = 2 \cos t \in [-2, 2]$. Quindi per $w \notin [-2, 2]$ una radice sta fuori dalla circonferenza e una dentro.
3. Per $z = r e^{it}$, $J(z) = (r + \frac1r) \cos t + i (r - \frac1r) \sin t$. Un'ellisse con questi semiassi ha fuochi $\pm c$ con $c^2 = (r + \frac1r)^2 - (r - \frac1r)^2 = 4$.
4. Per $r < 1$ e $-\pi < t < 0$, sia $r - \frac1r$ sia $\sin t$ sono negativi, quindi $\operatorname{Im} J(z) > 0$. Ogni punto di $\mathbb{H}$ ha una sola controimmagine in $\mathbb{D}$ per il punto 2, e sta nella metà inferiore per questa regola di segno.
:::

::: lean prop:conf-joukowski
:::

La @fig:conf-joukowski mostra le circonferenze e le semirette. Le semirette $\arg z = t$ vanno in rami delle iperboli $\frac{u^2}{4\cos^2 t} - \frac{v^2}{4\sin^2 t} = 1$, con gli stessi fuochi. Una circonferenza per $-1$ che racchiude $1$ va su una curva chiusa con una cuspide in $-2$. Questi sono i profili alari della @fig:conf-opening.

::: figure fig:conf-joukowski {fig=n5-conf-joukowski width=0.66 panels=2}
(a) Le circonferenze $|z| = 1.2, 1.5, 2$ e la circonferenza unitaria, con semirette di angoli $k\pi/6$. (b) Le loro immagini tramite $J(z) = z + \frac1z$: ellissi con semiassi $2.033$, $2.167$, $2.5$ e $0.367$, $0.833$, $1.5$, tutte con fuochi $\pm 2$, il segmento $[-2, 2]$ (spesso) e rami di iperboli.
:::

## Applicazioni per composizione

::: example ex:conf-half-disc (Il semidisco sul semipiano)
Sia $U = \{ |z| < 1, \ \operatorname{Im} z > 0 \}$ il semidisco superiore. La trasformazione di Möbius $\zeta = \frac{1 + z}{1 - z}$ manda $-1, 0, 1$ in $0, 1, \infty$, quindi manda il segmento $(-1, 1)$ sull'asse reale positivo. Manda l'arco su una retta per $0$ e $\infty$ che incontra l'asse reale ad angolo retto, e il punto $i$ va in $i$. Quindi $\zeta$ manda $U$ sul primo quadrante, e $w = \zeta^2 = \big( \frac{1 + z}{1 - z} \big)^2$ manda $U$ conformemente su $\mathbb{H}$.
:::

Gli stessi passi funzionano in generale. Una regione limitata da due archi di circonferenza che si incontrano in due punti con angolo $\theta$ si chiama lunula. Una trasformazione di Möbius che manda i due vertici in $0$ e $\infty$ manda la lunula su un settore di angolo $\theta$, e una potenza manda il settore su $\mathbb{H}$. Una striscia va su $\mathbb{H}$ tramite un'esponenziale, e il disco tramite una trasformazione di Möbius.

::: check chk:conf-catalogue
1. Trova un'applicazione conforme del settore $0 < \arg z < \frac{\pi}{3}$ su $\mathbb{D}$.
2. Trova l'immagine della striscia $0 < \operatorname{Im} z < \frac{\pi}{2}$ tramite $e^z$.
3. Trova l'immagine della circonferenza $|z| = 3$ tramite $J$.
:::
