---
title: Soluzioni
source: content/G2-classical-geometry/07-spherical-geometry/solutions.md
source_hash: "8e39c608"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:sph-great-circles
1. $\arccos(1/\sqrt{2}) = \pi/4$ e $\arccos(-1) = \pi$.
2. $(1, 0, 0) \times (0, 0, 1) = (0, -1, 0)$, quindi i poli sono $\pm(0, 1, 0)$ e $x_2 = 0$.
3. I poli sono $e_3$ ed $e_1$, e $e_3 \times e_1 = e_2$. Le circonferenze si incontrano in $(0, \pm 1, 0)$.
:::

::: answer chk:sph-isometries
1. Il polo è $n = (1, -1, 0)/\sqrt{2}$ e $\sigma(x_1, x_2, x_3) = (x_2, x_1, x_3)$. Lo specchio è la circonferenza massima $x_1 = x_2$.
2. No, poiché $-I$ non fissa alcun punto. È il prodotto delle riflessioni rispetto a $x_1 = 0$, $x_2 = 0$ e $x_3 = 0$, e ne servono tre, poiché $\det(-I) = -1$.
3. La riflessione rispetto all'equatore, come nella dimostrazione del @thm:sph-three-reflections.
:::

::: answer chk:sph-trigonometry
1. $\cos(\pi/3) = \cos^2(\pi/3) + \sin^2(\pi/3) \cos A$ dà $1/2 = 1/4 + (3/4) \cos A$, quindi $\cos A = 1/3$ e $A \approx 70.5^\circ$.
2. Per la @prop:sph-polar-duality, i lati sono $\pi - \pi/2 = \pi/2$, $\pi/2$ e $\pi - \pi/3 = 2\pi/3$.
3. Il teorema duale in $A$ dà $0 = \sin C \cos a$, quindi $a = \pi/2$, e allo stesso modo $b = \pi/2$.
:::

::: answer chk:sph-area
1. La sua area è $2\pi/3$, che è un sesto di $4\pi$.
2. $\pi/2 + \pi/3 + \pi/4 - \pi = \pi/12$.
3. No. La somma degli angoli sarebbe $\pi$, quindi l'area sarebbe $0$ per il @thm:sph-girard.
:::

::: answer chk:sph-stereographic
1. $(1, 0)$, $(0, 0)$ e $(0, 3)$, poiché $1 - 4/5 = 1/5$.
2. L'equatore va sulla circonferenza unitaria, e un meridiano va su una retta per $0$, poiché è una circonferenza per $N$.
3. Con $r^2 = 2$ si ottiene $(2, 2, 1)/3$.
:::

::: answer chk:sph-elliptic
1. Il prodotto interno è $-1/\sqrt{2}$, il suo valore assoluto è $1/\sqrt{2}$ e la distanza è $\pi/4$.
2. Il prodotto vettoriale dei poli $(1, 0, 0)$ e $(0, 1, -1)$ dà la coppia $\pm (0, 1, 1)/\sqrt{2}$.
3. La distanza massima è $\pi/2$, per esempio per i punti $e_1$ ed $e_2$.
:::

::: answer chk:sph-compute
1. L'arcocoseno perde precisione per angoli vicini a $0$ e $\pi$, e i vettori tangenti richiederebbero una normalizzazione.
2. L'equatore è una circonferenza massima e anche una lossodromia con azimut $90^\circ$, quindi entrambe le distanze sono $6371 \cdot \pi/2 \approx 10008$ km.
3. I punti medi sono $(1, 1, 0)/\sqrt{2}$, $(0, 1, 1)/\sqrt{2}$ e $(1, 0, 1)/\sqrt{2}$, e due qualsiasi sono alla distanza $1$.
:::

## Esercizi

::: solution exr:sph-new-york-madrid
Il prodotto interno dei due punti è $0.6174$, quindi la distanza è $\arccos 0.6174 = 0.9054$, cioè $51.87^\circ$, oppure $6371 \cdot 0.9054 \approx 5768$ km.
:::

::: solution exr:sph-three-right
Per il @thm:sph-dual-law-cosines, $\cos a = (\cos A + \cos B \cos C)/(\sin B \sin C) = 0$, quindi $a = b = c = \pi/2$. Per il @thm:sph-girard, l'area è $3\pi/2 - \pi = \pi/2$, un ottavo della sfera.
:::

::: solution exr:sph-polar-octant
Il versore ortogonale a $e_2$ ed $e_3$ con $\langle A', e_1 \rangle > 0$ è $e_1$. Quindi il triangolo dell'ottante è il suo stesso triangolo polare, e infatti $\pi - \pi/2 = \pi/2$.
:::

::: hint exr:sph-cosines-dot
Scrivi $\langle p \times q, r \times s \rangle = \langle p, q \times (r \times s) \rangle$ e sviluppa $q \times (r \times s) = \langle q, s \rangle r - \langle q, r \rangle s$. Per le normali, $\langle C \times A, C \times B \rangle = \cos c - \cos a \cos b$, e $|C \times A| = \sin b$, $|C \times B| = \sin a$, e l'angolo tra le normali è $C$.
:::

::: hint exr:sph-law-sines
Sviluppa il determinante della matrice con gli elementi $1$ sulla diagonale e $\cos a$, $\cos b$, $\cos c$ altrove. Questa matrice è $N^{\mathsf{T}} N$, dove $N$ ha colonne $A$, $B$, $C$, quindi $\Delta = \det(N)^2$. La dimostrazione del @thm:sph-law-sines dà $\Delta = \sin^2 a \sin^2 b \sin^2 C$.
:::

::: hint exr:sph-small-cosines
Il teorema del coseno dà $\cos a = \cos^2 a + \sin^2 a \cos A$, e $\sin^2 a = (1 - \cos a)(1 + \cos a)$. I limiti sono $\pi/3$ e $\pi$, e $A = \pi/2$ per $a = \pi/2$.
:::

::: solution exr:sph-stereo-angles
1. La circonferenza $C$ incontra l'equatore in due punti antipodali $\pm w$, e $s$ fissa l'equatore.
2. Qui $\alpha = 1/\sqrt{2}$, $\beta = 0$, $\gamma = -1/\sqrt{2}$, $h = 0$. Per il @thm:sph-stereographic-circles, l'immagine è la circonferenza di centro $(1, 0)$ e raggio $\sqrt{2}$. Passa per $(0, \pm 1)$.
3. Un meridiano va su una retta per $0$, e un parallelo $x_3 = h$ va su una circonferenza di centro $0$. Si incontrano in angolo retto.
:::

::: solution exr:sph-pentagon
Dividi il pentagono in tre triangoli con gli archi da un vertice. Per il @thm:sph-girard, la sua area è $5\alpha - 3\pi$, che è $\pi/3$ per $\alpha = 2\pi/3$. L'area è positiva, quindi $\alpha > 3\pi/5 = 108^\circ$, l'angolo di un pentagono regolare nel piano.
:::

::: hint exr:sph-stereo-antipode
Usa $|z|^2 = (1 + x_3)/(1 - x_3)$, quindi $1/\bar{z} = z/|z|^2 = (x_1 + i x_2)/(1 + x_3)$. Un punto fisso di $z \mapsto -1/\bar{z}$ avrebbe $|z|^2 = -1$, e l'applicazione antipodale non ha punti fissi.
:::

::: hint exr:sph-fix-three
(1) Per il @thm:sph-isometries l'isometria è una matrice $A$ che fissa una base, quindi $A = I$. (2) Sia $w = x \times y$. Allora $A w = \det(A) \, w$. Se $\det A = 1$, usa (1). Se $\det A = -1$, allora $A$ coincide con la riflessione di polo $w/|w|$ su $x$, $y$, $w$.
:::

::: hint exr:sph-twelve-pentagons
Ogni angolo è $2\pi/3$, quindi ogni pentagono ha area $\pi/3$ per l'@exr:sph-pentagon, e $F \pi/3 = 4\pi$. Per la formula di Eulero, conta $E = 5F/2$ e $V = 5F/3$, quindi $F/6 = 2$. Il dodecaedro regolare dà la copertura.
:::

::: hint exr:sph-angle-sum-range
L'emisfero $\langle x, A' \rangle \ge 0$ è l'unione di $T$, $T_B$, $T_C$ e $-T_A$ nella dimostrazione del @thm:sph-girard, quindi $\operatorname{area}(T) < 2\pi$. Per i valori, usa l'@exr:sph-small-cosines: un triangolo equilatero di lato $a$ esiste per $0 < a < 2\pi/3$, e il suo angolo varia in $(\pi/3, \pi)$.
:::

::: hint exr:sph-two-reflections
Entrambe le riflessioni fissano $u$ e mandano il piano $P$ ortogonale a $u$ in sé. In $P$ sono riflessioni rispetto a due rette per $0$ che formano un angolo $\theta$, e il loro prodotto è la rotazione di $2\theta$. Per il viceversa, prendi due circonferenze massime per l'asse con angolo dimezzato.
:::

::: hint exr:sph-solve-sas
Trova $a$ con il @thm:sph-law-cosines. Poi risolvi la stessa legge per $\cos B$ e $\cos C$, e trova $B$ e $C$ con l'arcocoseno. Il triangolo ha $a = 50.58^\circ$, $B = 59.18^\circ$, $C = 102.42^\circ$ e area $0.5516$. Il teorema dei seni dà solo $\sin C$, e l'arcoseno dà $C = 77.58^\circ$, poiché $C$ e $\pi - C$ hanno lo stesso seno. L'angolo vero $C$ è ottuso.
:::

::: hint exr:sph-girard-invention
(1) L'emisfero ha area $2\pi$, e quattro angoli retti sono $2\pi$. (2) Dividi il poligono in $n - 2$ triangoli: la sua area è la somma degli angoli meno $(n - 2)\pi$. (3) Il quadrato è una faccia del cubo proiettata dal centro, con area $4\pi/6$ e quattro angoli $2\pi/3$.
:::

::: hint exr:sph-legendre-euler
(1) Ogni faccia va su un poligono sferico convesso, e le immagini coprono la sfera una volta. (2) La cornice ha $8 + 8$ vertici, $16$ facce quadrangolari e $12 + 12 + 8$ spigoli. Nessun punto $O$ vede tutto il bordo lungo semirette che lo incontrano una volta sola.
:::

::: hint exr:sph-euler-trig
Per le prime due, poni $\cos C = 0$ e $\sin C = 1$ nei teoremi del coseno e dei seni. Per la terza, poni $\cos a = \cos c / \cos b$ nel teorema del coseno in $A$ e usa $1 - \cos^2 b = \sin^2 b$. Per la quarta, scrivi $\tan A = \sin A / \cos A$ e usa le prime tre.
:::
