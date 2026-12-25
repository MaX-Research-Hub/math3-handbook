---
title: Soluzioni
source: content/G2-classical-geometry/02-plane-isometries/solutions.md
source_hash: "527ecbc6"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:ipl-isometries
1. No. I punti $(0, 0)$ e $(0, 1)$ hanno distanza $1$, e le loro immagini $(0, 0)$ e $(0, 2)$ hanno distanza $2$. L'applicazione è una biiezione lineare, quindi soddisfa tutte e tre le condizioni del @lem:ipl-lines-to-lines. Il lemma non caratterizza le isometrie.
2. $f(3, 5) = (3, 5)$. I tre punti non sono su un'unica retta, quindi $f$ è l'identità per il @thm:ipl-three-point.
3. $Q - P = (2, 4)$ e $\lVert Q \rVert^2 - \lVert P \rVert^2 = 34 - 2 = 32$. L'equazione $2X \cdot (2, 4) = 32$ è $x + 2y = 8$. Il punto medio $(2, 3)$ la soddisfa.
:::

::: answer chk:ipl-reflections
1. $(x, y) \mapsto (x, 2 - y)$. Prendi $P = (0, 1)$ e $\mathbf{n} = (0, 1)$ nella @def:ipl-reflection.
2. L'asse del segmento da $(0, 0)$ a $(2, 2)$, che è la retta $x + y = 2$.
3. L'applicazione $g_1$ fissa $A$ e conserva le distanze, quindi $|A\, g_1(B)| = |g_1(A)\, g_1(B)| = |AB|$. Quindi $A$ ha la stessa distanza da $g_1(B)$ e da $B$, e appartiene all'asse del segmento che li unisce per il @lem:ipl-bisector.
:::

::: answer chk:ipl-affine
1. $\rho_{P, \pi/2}(x) = R_{\pi/2} x + (P - R_{\pi/2} P)$. Qui $R_{\pi/2} P = (-2, 1)$, quindi $A = R_{\pi/2}$ e $b = (3, 1)$.
2. No. Il suo determinante è $-9/25 - 16/25 = -1$. È $S_\varphi$ con $\cos 2\varphi = 3/5$ e $\sin 2\varphi = 4/5$. I vettori fissi soddisfano $-\frac{2}{5} u_1 + \frac{4}{5} u_2 = 0$, quindi lo specchio è la retta per $O$ di direzione $(2, 1)$, cioè $y = x/2$.
3. Per la regola del prodotto si ottiene $(R_{\pi/2}, R_{\pi/2}(0, 1) + (1, 0)) = (R_{\pi/2}, (0, 0))$, la rotazione attorno a $O$ di $\pi/2$.
:::

::: answer chk:ipl-classification
1. Il vettore da $\ell$ a $m$ è $(3, 0)$. Quindi $\sigma_m \sigma_\ell = \tau_{(6, 0)}$ e $\sigma_\ell \sigma_m = \tau_{(-6, 0)}$.
2. La matrice è $\mathrm{diag}(-1, 1)$ con determinante $-1$, e $b = (2, 3)$. Poiché $Ab + b = (0, 6) \ne 0$, è una glissoriflessione. Il suo vettore è $(0, 3)$, e $f - (0, 3)$ è $(x, y) \mapsto (-x + 2, y)$, la riflessione rispetto alla retta $x = 1$. Quindi l'asse è $x = 1$.
3. No, un prodotto di quattro riflessioni è diretto per il @cor:ipl-orientation, mentre una glissoriflessione è opposta. Sì: $\sigma_\ell \sigma_\ell \sigma_n \sigma_m$ è la rotazione $\sigma_n \sigma_m$ quando $m$ e $n$ si intersecano.
:::

::: answer chk:ipl-composition
1. La traslazione $\tau_{2(P - Q)}$. Infatti $\rho_{P, \pi}(x) = 2P - x$, quindi il prodotto manda $x$ in $2P - (2Q - x) = x + 2(P - Q)$.
2. L'applicazione $g$ è opposta e $g(0, 1) = (0, -1)$, quindi per la @prop:ipl-conjugation il coniugato è $\rho_{(0, -1), -\pi/2}$.
3. No. Le potenze $\tau_{\mathbf{v}}^n = \tau_{n\mathbf{v}}$ sono tutte distinte, quindi un gruppo che contiene $\tau_{\mathbf{v}}$ è infinito.
:::

::: answer chk:ipl-similarities
1. Il rapporto è $|2| = 2$, e il punto fisso è $3/(1 - 2) = -3$.
2. $\delta_{C, 3}(z) = C + 3(z - C) = 3z - 2C = 3z - 2 - 2i$.
3. No. È opposta, per la @prop:ipl-complex-form, mentre una rotomotetia è diretta.
:::

::: answer chk:ipl-compute
1. La matrice scambia le coordinate e ha determinante $-1$, e $b = (1, 1)$. Allora $Ab + b = (2, 2) \ne 0$, quindi $f$ è una glissoriflessione. Il suo vettore è $(1, 1)$ e il suo asse è la retta $y = x$.
2. Intanto $g(O) = (2, 0)$, e $r_1$ è la riflessione rispetto a $x = 1$. Allora $r_1 \tau_{(2, 0)}$ è $(x, y) \mapsto (-x, y)$, che manda $\mathbf{e}_1$ in $(-1, 0)$, e $r_2$ è la riflessione rispetto a $x = 0$. Ora $g$ è l'identità, e la lista è $\sigma_{x = 1}, \sigma_{x = 0}$.
3. Se $\det A = -1$, allora $A \ne I$. I due tipi opposti, la riflessione e la glissoriflessione, differiscono solo per il quadrato di $f$.
:::

## Esercizi

::: solution exr:ipl-reflection-matrix
Prendi $P = (0, 1)$ sulla retta e il versore normale $\mathbf{n} = (2, -1)/\sqrt{5}$. Allora $(x - P) \cdot \mathbf{n} = (2x - y + 1)/\sqrt{5}$, e
$$\sigma(x, y) = (x, y) - \tfrac{2}{5}(2x - y + 1)(2, -1) = \Big( \frac{-3x + 4y - 4}{5}, \frac{4x + 3y + 2}{5} \Big).$$
In $(0, 1)$ si ottiene $(0, 5/5) = (0, 1)$, e in $(1, 3)$ si ottiene $(5/5, 15/5) = (1, 3)$.
:::

::: solution exr:ipl-two-meeting
L'applicazione $\sigma_\ell$ è $(x, y) \mapsto (x, -y)$, e $\sigma_m$ scambia le coordinate. Quindi $\sigma_m \sigma_\ell(x, y) = (-y, x)$, la rotazione attorno a $O$ di $\pi/2$, e $\sigma_\ell \sigma_m(x, y) = (y, -x)$, la rotazione di $-\pi/2$. Questo è coerente con la @prop:ipl-two-reflections, poiché l'angolo da $\ell$ a $m$ è $\pi/4$.
:::

::: solution exr:ipl-type
1. La riflessione rispetto alla retta $y = x$, per la @prop:ipl-o2 con $\varphi = \pi/4$.
2. La matrice è $-I = R_\pi$, quindi è un mezzo giro. Il suo punto fisso soddisfa $x = -x + 4$ e $y = -y + 2$, quindi è $\rho_{(2, 1), \pi}$.
3. La matrice scambia le coordinate, e $b = (2, 0)$. Allora $Ab + b = (2, 2) \ne 0$, quindi è una glissoriflessione con vettore $(1, 1)$. L'applicazione $f - (1, 1)$ è $(x, y) \mapsto (y + 1, x - 1)$, con retta fissa $y = x - 1$. Questo è l'asse.
4. La traslazione $\tau_{(1, -3)}$.
:::

::: solution exr:ipl-glide-three
L'applicazione è $\tau_{(2, 0)} \sigma_\ell$ per l'asse $x$ come $\ell$, e $\tau_{(2, 0)} = \sigma_{x = 1} \sigma_{x = 0}$ per la @prop:ipl-two-reflections. Quindi $f = \sigma_{x = 1} \sigma_{x = 0} \sigma_{y = 0}$. L'applicazione è opposta, quindi per il @cor:ipl-orientation non è un prodotto di due riflessioni né di nessuna. Non ha punti fissi, quindi non è una singola riflessione.

Sì, gli specchi possono evitare l'asse $x$. Il prodotto $\sigma_{x = 0} \sigma_{y = 0}$ è la mezzo giro attorno a $O$, e lo è anche $\sigma_{y = x} \sigma_{y = -x}$. Quindi $f = \sigma_{x = 1} \sigma_{y = x} \sigma_{y = -x}$. Verifica: $(x, y) \mapsto (-y, -x) \mapsto (-x, -y) \mapsto (x + 2, -y)$.
:::

::: solution exr:ipl-conj-translation
La traslazione $\tau_{\mathbf{v}}$ è diretta e manda $O$ in $\mathbf{v}$, quindi $\tau_{\mathbf{v}} \rho_{O, \theta} \tau_{\mathbf{v}}^{-1} = \rho_{\mathbf{v}, \theta}$ per la @prop:ipl-conjugation. Se $\mathbf{v} \ne 0$ e $\theta$ non è un multiplo di $2\pi$, questa rotazione manda $O$ in $\mathbf{v} - R_\theta \mathbf{v} \ne O$, quindi non è una rotazione attorno a $O$. Quindi il sottogruppo delle rotazioni attorno a $O$ non è normale.
:::

::: solution exr:ipl-rotation-centre
La rotazione $\rho_{O, \pi/2}$ è $(x, y) \mapsto (-y, x)$, e $\rho_{(1, 0), \pi/2}(x, y) = (1, 0) + R_{\pi/2}(x - 1, y) = (1 - y, x - 1)$. Il prodotto manda $(x, y)$ in $(-y, x)$ e poi in $(1 - x, -y - 1)$. La sua matrice è $-I$, e il suo punto fisso è $(1/2, -1/2)$. Quindi è il mezzo giro attorno a $(1/2, -1/2)$.

Nella @prop:ipl-rotation-product, $\alpha = \beta = \pi/2$ e $\alpha + \beta = \pi$. La retta $m$ per $O$ forma l'angolo $\pi/4$ con l'asse $x$, misurato da $m$, quindi $m$ è $y = -x$. La retta $n$ per $(1, 0)$ è $y = x - 1$. Si intersecano in $(1/2, -1/2)$, e il triangolo con vertici $O$, $(1, 0)$, $(1/2, -1/2)$ ha angoli $\pi/4$ in $O$ e in $(1, 0)$.
:::

::: solution exr:ipl-similarity-fixed
Scrivi $1 + i = \sqrt{2}\, e^{i\pi/4}$. Il rapporto è $\sqrt{2}$ e l'angolo è $\pi/4$. Il centro è $2/(1 - (1 + i)) = 2/(-i) = 2i$. Quindi l'applicazione è $\delta_{2i, \sqrt{2}}\, \rho_{2i, \pi/4}$. Verifica: $2i + (1 + i)(z - 2i) = (1 + i)z + 2i - 2i + 2 = (1 + i)z + 2$.
:::

::: solution exr:ipl-segment-isometries
Gli estremi sono l'unica coppia di punti di $s$ a distanza $2$, quindi $f$ li manda sugli estremi. Per il @lem:ipl-lines-to-lines, $f$ fissa il punto medio $O$. Se $f$ fissa entrambi gli estremi, allora $f$ fissa $O$ e $(1, 0)$, e per l'@exr:ipl-two-fixed è l'identità o la riflessione rispetto all'asse $x$. Se $f$ li scambia, allora $\sigma f$ li fissa entrambi, dove $\sigma$ è la riflessione rispetto all'asse $y$, quindi $f$ è $\sigma$ o il mezzo giro attorno a $O$. Tutte e quattro queste applicazioni mandano $s$ su $s$.

Le isometrie che mandano $s$ su $s$ formano un gruppo, poiché i prodotti e gli inversi conservano questa proprietà. Ognuno dei quattro elementi è il proprio inverso, quindi è il gruppo diedrale $D_2$ con $4$ elementi.
:::

::: solution exr:ipl-two-fixed
Prendi un punto $C$ fuori dalla retta $PQ$. Se $f(C) = C$, allora $f$ è l'identità per il @thm:ipl-three-point. Altrimenti $P$ e $Q$ hanno le stesse distanze da $C$ e da $f(C)$, poiché $f$ li fissa. Per il @lem:ipl-bisector entrambi appartengono all'asse di $C$ e $f(C)$, quindi questo asse è la retta $PQ$. Allora $\sigma_{PQ}$ manda $C$ in $f(C)$ per la @prop:ipl-reflection-facts, e coincide con $f$ in $P$, $Q$ e $C$. Quindi $f = \sigma_{PQ}$ per il @thm:ipl-three-point.
:::

::: solution exr:ipl-three-concurrent
Per la @prop:ipl-two-reflections, $\sigma_n \sigma_m$ è la rotazione attorno a $P$ del doppio dell'angolo $\theta$ da $m$ a $n$. Sia $k$ la retta per $P$ che forma l'angolo $\theta$ con $\ell$. Allora $\sigma_k \sigma_\ell$ è la stessa rotazione, quindi
$$\sigma_n \sigma_m \sigma_\ell = \sigma_k \sigma_\ell \sigma_\ell = \sigma_k.$$
Per tre rette parallele, $\sigma_n \sigma_m = \tau_{2\mathbf{w}}$, dove $\mathbf{w}$ è il vettore da $m$ a $n$. Sia $k = \ell + \mathbf{w}$. Allora $\sigma_k \sigma_\ell = \tau_{2\mathbf{w}}$, e di nuovo il prodotto è $\sigma_k$.
:::

::: solution exr:ipl-chasles-synthetic
Sia $f = \sigma_n \sigma_m \sigma_\ell$. Supponiamo prima che $m$ e $n$ si intersechino in un punto $Q$. Ruotiamo la coppia attorno a $Q$: $\sigma_n \sigma_m = \sigma_{n'} \sigma_{m'}$, dove $m'$ è la retta per $Q$ perpendicolare a $\ell$. Sia $R$ il punto in cui $m'$ incontra $\ell$. Il prodotto $\sigma_{m'} \sigma_\ell$ è il mezzo giro attorno a $R$, quindi è uguale a $\sigma_p \sigma_q$ per ogni coppia di rette perpendicolari $p$ e $q$ per $R$. Scegliamo $p$ perpendicolare a $n'$ e $q$ parallela a $n'$. Allora
$$f = \sigma_{n'} \sigma_p \sigma_q = \sigma_p \sigma_{n'} \sigma_q,$$
poiché le riflessioni rispetto a rette perpendicolari commutano. Il prodotto $\sigma_{n'} \sigma_q$ è una traslazione perpendicolare a $n'$, quindi parallela a $p$, e $f$ è una glissoriflessione con asse $p$.

La traslazione non è l'identità. Se $q = n'$, allora $n'$ passa per $R$ e per $Q$. Se $R \ne Q$ si avrebbe $n' = m'$, quindi $\sigma_n \sigma_m = \mathrm{id}$ e $m = n$, e allora $\ell$, $m$, $n$ passano per un unico punto oppure sono tutte parallele. Se $R = Q$, la retta $\ell$ passa per $Q$, e tutte e tre le rette passano per $Q$. Entrambi i casi sono esclusi.

Se $m$ e $n$ sono parallele, allora $\ell$ e $m$ si intersecano, poiché le tre rette non sono tutte parallele. Applichiamo il primo caso a $f^{-1} = \sigma_\ell \sigma_m \sigma_n$. L'inversa di una glissoriflessione $\tau_{\mathbf{v}} \sigma_k$ è la glissoriflessione $\tau_{-\mathbf{v}} \sigma_k$.
:::

::: solution exr:ipl-dihedral-mirrors
Scegli l'orientazione in modo che l'angolo da $\ell$ a $m$ sia $\pi/k$. Allora $\rho = \sigma_m \sigma_\ell$ è la rotazione attorno a $O$ di $2\pi/k$, e le sue potenze formano un gruppo ciclico $H$ con $k$ elementi. Poiché $\sigma_m = \rho \sigma_\ell$, il gruppo $G$ generato da $\sigma_\ell$ e $\sigma_m$ è generato da $\rho$ e $\sigma_\ell$. Per la @prop:ipl-conjugation, $\sigma_\ell \rho \sigma_\ell = \rho^{-1}$, quindi $\sigma_\ell H = H \sigma_\ell$, e $H \cup \sigma_\ell H$ è chiuso rispetto al prodotto. Quindi $G = H \cup \sigma_\ell H$. Gli elementi di $\sigma_\ell H$ sono opposti e fissano $O$, quindi sono $k$ riflessioni rispetto a rette per $O$. Quindi $G$ ha $2k$ elementi, come nel caso 2 del @thm:ipl-leonardo.
:::

::: solution exr:ipl-finite-order
Esamina i tipi del @thm:ipl-chasles. Una traslazione $\tau_{\mathbf{v}}$ con $\mathbf{v} \ne 0$ ha $\tau_{\mathbf{v}}^n = \tau_{n\mathbf{v}} \ne \mathrm{id}$. Una glissoriflessione $g$ con vettore $\mathbf{v}$ ha $g^{2n} = \tau_{2n\mathbf{v}} \ne \mathrm{id}$ e $g^{2n + 1}$ opposta, quindi nessuna potenza è l'identità. Una riflessione ha ordine $2$. Una rotazione ha $\rho_{P, \theta}^n = \rho_{P, n\theta}$, e questa è l'identità esattamente quando $n\theta$ è un multiplo di $2\pi$, cioè quando $\theta = 2\pi j/n$ per un intero $j$.
:::

::: hint exr:ipl-decompose-random
Costruisci i prodotti casuali con `Product` e punti e normali interi piccoli, come in `TestRandomProducts`. Confronta `len(Decompose(f))` con una tabella indicizzata da `Classify(f)`. Con dati casuali una riflessione dà sempre una riflessione, due danno una rotazione a meno che gli specchi non siano paralleli, e tre danno una glissoriflessione a meno che gli specchi non si intersechino in un punto o non siano paralleli. Con dati interi piccoli questi casi speciali si presentano abbastanza spesso da poter essere contati.
:::

::: hint exr:ipl-chasles-motion
Dimostra prima che $\det(A - I) = 0$: da $A^{\mathsf{T}} A = I$, $\det(A - I) = \det(I - A^{\mathsf{T}}) = \det(I - A) = -\det(A - I)$ in dimensione $3$. Quindi $A$ fissa un versore $\mathbf{u}$, e agisce sul piano perpendicolare a $\mathbf{u}$ come un elemento di $SO(2)$. Scrivi $b = s\mathbf{u} + b'$ con $b'$ perpendicolare a $\mathbf{u}$. Se $A \ne I$, il caso diretto della dimostrazione del @thm:ipl-chasles dà un punto $c$ con $c = Ac + b'$.
:::

::: hint exr:ipl-bounded-orbit
L'orbita $X$ è limitata, e ogni $g$ in $G$ manda $X$ su $X$. Se due dischi chiusi di raggio minimo $r$ contengono $X$ e hanno centri distinti, allora $X$ è contenuta nella loro intersezione. Questa intersezione è contenuta in un disco di raggio minore di $r$ centrato nel punto medio dei centri. Quindi il disco minimo è unico. Ogni $g$ lo manda in un disco di raggio $r$ che contiene $X$, quindi $g$ fissa il suo centro.
:::

::: hint exr:ipl-napoleon
Siano $P$, $Q$, $R$ i centri dei triangoli su $AB$, $BC$, $CA$, e orientiamo $ABC$ in modo che le rotazioni $\rho_P$, $\rho_Q$, $\rho_R$ di $2\pi/3$ mandino $A \mapsto B$, $B \mapsto C$ e $C \mapsto A$. Il prodotto $\rho_R \rho_Q \rho_P$ ha angolo $2\pi$ e fissa $A$, quindi è l'identità. Allora $\rho_Q \rho_P = \rho_R^{-1} = \rho_{R, 4\pi/3}$. Ora la @prop:ipl-rotation-product afferma che il triangolo $PQR$ ha angoli $\pi/3$ in $P$ e in $Q$.
:::
