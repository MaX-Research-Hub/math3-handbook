---
title: "Rose"
source: content/S24-precalculus/07-polar-curves/04-plr-roses.md
source_hash: "758021a0"
translator: agent
reviewed_by: ""
---

L'equazione $r = \cos 2\theta$ disegna quattro petali, mentre $r = \cos 3\theta$ ne disegna solo tre. In questa sezione spieghiamo perché, con l'aiuto della simmetria e dei raggi negativi, e troviamo l'area di un petalo tagliandolo in settori sottili.

## Criteri di simmetria

La tabella di una curva polare si dimezza se conosciamo già una simmetria.

::: proposition prop:plr-symmetry (Criteri di simmetria)
Sia $C$ la curva $r = f(\theta)$, dove $f$ è definita per ogni $\theta$ reale.

1. Se $f(-\theta) = f(\theta)$ per ogni $\theta$, allora $C$ è simmetrica rispetto all'asse $x$.
2. Se $f(\pi - \theta) = f(\theta)$ per ogni $\theta$, allora $C$ è simmetrica rispetto all'asse $y$.
3. Se $f(\theta + \pi) = f(\theta)$ per ogni $\theta$, allora $C$ è simmetrica rispetto al polo: mezzo giro attorno a $O$ la porta in sé stessa.
:::

::: proof
Il punto di nome $(r, \theta)$ è $(r\cos\theta, r\sin\theta)$. La sua immagine simmetrica rispetto all'asse $x$ è
$$ (r\cos\theta, -r\sin\theta) = \big(r\cos(-\theta), r\sin(-\theta)\big), $$
il punto di nome $(r, -\theta)$. Se $f(-\theta) = f(\theta)$, l'immagine simmetrica del punto di nome $\big(f(\theta), \theta\big)$ ha il nome $\big(f(-\theta), -\theta\big)$, quindi appartiene a $C$. Allo stesso modo, l'immagine simmetrica rispetto all'asse $y$ è $(-r\cos\theta, r\sin\theta)$, di nome $(r, \pi - \theta)$, e mezzo giro dà $(-r\cos\theta, -r\sin\theta)$, di nome $(r, \theta + \pi)$.
:::

La cardioide soddisfa il primo criterio, e la circonferenza $r = 2\sin\theta$ il secondo.

::: pitfall pit:plr-tests (Un criterio non soddisfatto non dimostra nulla)
I criteri sono condizioni sufficienti, non necessarie, perché un punto ha altri nomi. Per $r = \sin 2\theta$ il primo criterio non è soddisfatto: $f(-\theta) = -f(\theta)$. Eppure la curva è simmetrica rispetto all'asse $x$. L'immagine simmetrica del punto di nome $(r, \theta)$ ha anche il nome $(-r, \pi - \theta)$, e $f(\pi - \theta) = \sin(2\pi - 2\theta) = -\sin 2\theta = -f(\theta)$. Quindi l'immagine simmetrica di $\big(f(\theta), \theta\big)$ ha il nome $\big(f(\pi - \theta), \pi - \theta\big)$, un punto della curva.
:::

## Rose

::: definition def:plr-rose (Rosa)
Sia $k \ge 2$ un numero intero. La curva polare $r = \cos k\theta$ si chiama **rosa**.
:::

La rosa $r = \sin k\theta$ è la stessa curva ruotata: $\sin k\theta = \cos\left(k\theta - \frac{\pi}{2}\right) = \cos k\left(\theta - \frac{\pi}{2k}\right)$, quindi per la @prop:plr-turn è la rosa $r = \cos k\theta$ ruotata di $\frac{\pi}{2k}$. E $r = a\cos k\theta$ è la stessa rosa ingrandita del fattore $|a|$.

La @fig:plr-roses mostra quattro rose. Tra due zeri consecutivi di $\cos k\theta$, il punto lascia il polo, si allontana fino alla distanza 1 e torna indietro. L'arco che disegna è un petalo. Gli zeri di $\cos k\theta$ sono gli angoli $\frac{\pi}{2k} + \frac{j\pi}{k}$, uno ogni $\frac{\pi}{k}$, quindi un giro completo $0 \le \theta < 2\pi$ è diviso in $2k$ intervalli, e ciascuno disegna un petalo. Ma i disegni mostrano $2k$ petali solo per $k$ pari.

::: figure fig:plr-roses {fig=s24-plr-roses width=0.95}
Le rose $r = \cos k\theta$ per $k = 2, 3, 4, 5$. Per $k$ pari ci sono $2k$ petali, per $k$ dispari solo $k$. Gli archi disegnati quando $r < 0$ sono più scuri. Per $k$ pari riempiono gli spazi tra gli altri. Per $k$ dispari è disegnata solo la parte $0 \le \theta \le \pi$, poiché la seconda metà del giro ridisegna la rosa.
:::

::: theorem thm:plr-petals (Il numero di petali)
La rosa $r = \cos k\theta$ ha $2k$ petali se $k$ è pari e $k$ petali se $k$ è dispari. Per $k$ dispari la rosa intera è disegnata una volta mentre $\theta$ va da 0 a $\pi$.
:::

::: proof
Per $j = 0, 1, \dots, 2k - 1$ sia $I_j$ l'intervallo degli angoli $\theta$ con $\frac{(2j - 1)\pi}{2k} < \theta < \frac{(2j + 1)\pi}{2k}$, di ampiezza $\frac{\pi}{k}$ e centro $\frac{j\pi}{k}$. Su $I_j$ l'angolo $k\theta$ varia tra $j\pi - \frac{\pi}{2}$ e $j\pi + \frac{\pi}{2}$, quindi lì $\cos k\theta$ non è 0 e ha il segno di $\cos j\pi = (-1)^j$. Sia $P_j$ il petalo disegnato per $\theta$ in $I_j$. Sta in un settore di angolo $\frac{\pi}{k}$ con vertice nel polo, e la sua punta, alla distanza 1, si trova nel centro di quel settore.

Se $j$ è pari, $r > 0$ su $I_j$, quindi $P_j$ sta nel settore delle direzioni $I_j$, con la punta nella direzione $\frac{j\pi}{k}$. Se $j$ è dispari, $r < 0$ su $I_j$, quindi $P_j$ sta nel settore opposto, con la punta nella direzione $\frac{j\pi}{k} + \pi = \frac{(j + k)\pi}{k}$.

Sia $k$ pari. Allora $j + k$ è dispari quando $j$ è dispari. Le punte dei petali con $j$ pari puntano nelle direzioni $\frac{m\pi}{k}$ con $m$ pari, e quelle con $j$ dispari nelle direzioni $\frac{m\pi}{k}$ con $m$ dispari. Quindi le $2k$ punte puntano nelle $2k$ direzioni distinte $\frac{m\pi}{k}$, $0 \le m < 2k$. I loro settori hanno ampiezza $\frac{\pi}{k}$ e i loro centri sono a $\frac{\pi}{k}$ l'uno dall'altro, quindi non si sovrappongono, e i $2k$ petali sono distinti.

Sia $k$ dispari. Allora $\cos(k\theta + k\pi) = -\cos k\theta$, quindi il punto di nome $\big(r(\theta + \pi), \theta + \pi\big)$ ha anche il nome $\big(-r(\theta), \theta + \pi\big)$, che è il punto di nome $\big(r(\theta), \theta\big)$ per la @prop:plr-names. Quindi per $\pi \le \theta < 2\pi$ il punto percorre di nuovo la curva disegnata per $0 \le \theta < \pi$. Su $[0, \pi)$ incontriamo i petali $P_0, P_1, \dots, P_{k-1}$, a meno degli estremi degli intervalli, e il pezzo finale di $[0, \pi)$ appartiene a $P_k$, che ridisegna $P_0$. Per $j < k$ le punte puntano nelle direzioni $\frac{m\pi}{k}$ con $m = j$ per $j$ pari e $m = j + k$ per $j$ dispari, e questi $m$ sono $k$ numeri pari distinti tra 0 e $2k$. Quindi le $k$ punte puntano in $k$ direzioni distinte, una ogni $\frac{2\pi}{k}$, e ci sono $k$ petali distinti.
:::

::: example ex:plr-rose3 (Disegnare la rosa a tre petali)
Per $r = \cos 3\theta$, la tabella
$$ \begin{array}{c|ccccccc} \theta & 0 & \frac{\pi}{6} & \frac{\pi}{3} & \frac{\pi}{2} & \frac{2\pi}{3} & \frac{5\pi}{6} & \pi \\ \hline r & 1 & 0 & -1 & 0 & 1 & 0 & -1 \end{array} $$
mostra l'ordine. Fino a $\frac{\pi}{6}$ il punto disegna la metà superiore del petalo nella direzione 0. Fino a $\frac{\pi}{2}$, con $r \le 0$, disegna il petalo nella direzione $\frac{\pi}{3} + \pi = \frac{4\pi}{3}$. Fino a $\frac{5\pi}{6}$ disegna il petalo nella direzione $\frac{2\pi}{3}$, e l'ultimo pezzo, con $r < 0$, disegna la metà inferiore del petalo nella direzione 0.
:::

## L'area di un petalo

Un settore circolare di raggio $r$ e angolo $\Delta\theta$ ha area $\frac{1}{2}r^2\Delta\theta$, per la @prop:rad-arc-sector. Dividi gli angoli $0 \le \theta < 2\pi$ in $N$ passi uguali $\Delta\theta = \frac{2\pi}{N}$, con gli angoli $\theta_i = \frac{2\pi i}{N}$. Su ogni passo, sostituisci la curva $r = f(\theta)$ con un settore sottile di raggio $|f(\theta_i)|$, come nella @fig:plr-sectors. La somma delle loro aree,
$$ S_N = \sum_{i = 0}^{N - 1} \frac{1}{2}f(\theta_i)^2\,\Delta\theta, $$
si avvicina all'area spazzata dalla curva al crescere di $N$. N1 rende precisa quest'idea e scrive il limite come integrale $\int \frac{1}{2}r^2\,d\theta$. Per la rosa, le somme non cambiano nemmeno, al variare di $N$.

::: figure fig:plr-sectors {fig=s24-plr-sectors width=0.45}
Il petalo di $r = \cos 2\theta$ per $-\frac{\pi}{4} \le \theta \le \frac{\pi}{4}$, coperto da 12 settori sottili di angolo $\frac{\pi}{24}$. Ogni settore ha area $\frac{1}{2}r^2\Delta\theta$, dove $r$ è il raggio della curva sul suo primo lato.
:::

::: proposition prop:plr-rose-area (Le somme dei settori di una rosa)
Siano $k \ge 1$ e $N > 2k$ numeri interi. Per $f(\theta) = \cos k\theta$, la somma dei settori è $S_N = \frac{\pi}{2}$.
:::

::: proof
Per la formula di duplicazione, $\cos^2 k\theta_i = \frac{1}{2}(1 + \cos 2k\theta_i)$. Quindi
$$ S_N = \frac{1}{2} \cdot \frac{2\pi}{N} \sum_{i = 0}^{N - 1} \frac{1 + \cos 2k\theta_i}{2} = \frac{\pi}{2N}\left(N + \sum_{i = 0}^{N - 1} \cos\left(i \cdot \frac{4\pi k}{N}\right)\right). $$
L'ultima somma è la somma del @thm:moivre-cos-sum con l'angolo $\varphi = \frac{4\pi k}{N}$. Poiché $0 < 2k < N$, il numero $\frac{\varphi}{2\pi} = \frac{2k}{N}$ non è intero, quindi il teorema si applica, e il suo fattore $\sin\frac{N\varphi}{2} = \sin 2\pi k$ è 0. Quindi la somma è 0, e $S_N = \frac{\pi}{2N} \cdot N = \frac{\pi}{2}$.
:::

Poiché tutte le somme dei settori valgono $\frac{\pi}{2}$, lo stesso vale per il loro limite. Per $k$ pari, un giro completo disegna ciascuno dei $2k$ petali una volta, quindi i petali hanno area totale $\frac{\pi}{2}$: la metà del disco di raggio 1 che contiene la rosa. Per $k$ dispari, un giro completo disegna ciascuno dei $k$ petali due volte, quindi la loro area totale è $\frac{\pi}{4}$. In entrambi i casi un singolo petalo ha area $\frac{\pi}{4k}$.

::: check chk:plr-roses
1. Quanti petali hanno $r = \cos 6\theta$, $r = \sin 7\theta$ e $r = 3\cos 2\theta$?
2. Quali dei tre criteri della @prop:plr-symmetry soddisfa $r = 1 + \sin\theta$?
3. Trova l'area di un petalo di $r = \cos 3\theta$ e di un petalo di $r = 2\cos 2\theta$.
4. Di quale angolo deve essere ruotata $r = \cos 3\theta$ per ottenere $r = \sin 3\theta$?
:::
