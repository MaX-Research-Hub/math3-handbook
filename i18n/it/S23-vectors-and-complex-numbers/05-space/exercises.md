---
title: Esercizi
source: content/S23-vectors-and-complex-numbers/05-space/exercises.md
source_hash: "00c903ab"
translator: agent
reviewed_by: ""
---

::: exercise exr:space-plot-points {level=1}
Sia $P = (3, 1, 2)$. Scrivi le coordinate degli otto vertici della scatola con vertici opposti $O$ e $P$ e con tre spigoli lungo gli assi. Quali vertici stanno su un asse? Fai un disegno della scatola come nella @fig:space-box.
:::

::: exercise exr:space-lengths {level=1}
(a) Trova le lunghezze di $(2, 3, 6)$ e $(1, -4, 8)$.

(b) Trova la distanza tra $A = (1, 2, 3)$ e $B = (3, -1, 9)$.

(c) Trova il versore nella direzione di $(2, 3, 6)$.
:::

::: exercise exr:space-dot {level=1}
Siano $\mathbf{u} = (1, 2, 2)$, $\mathbf{v} = (2, 1, -2)$ e $\mathbf{w} = (2, -2, 1)$. Dimostra che due qualsiasi di questi vettori sono perpendicolari e che i tre vettori hanno la stessa lunghezza.
:::

::: exercise exr:space-line-eq {level=1}
Siano $A = (2, 0, -1)$ e $B = (4, 3, 1)$. Scrivi un'equazione vettoriale e le equazioni parametriche della retta $AB$. Il punto $(8, 9, 5)$ appartiene a questa retta? Dove la retta incontra il pavimento $z = 0$?
:::

::: exercise exr:space-plane-read {level=1}
Per il piano $3x - y + 2z = 6$, dai un vettore normale e verifica che $(2, 2, 1)$ appartiene al piano. Trova i punti in cui il piano incontra i tre assi.
:::

::: exercise exr:space-right-handed {level=1}
Diamo nuovi nomi agli assi di un sistema destrorso. Il nuovo sistema è destrorso?

(a) Il nuovo asse $x$ è il vecchio asse $y$, il nuovo asse $y$ è il vecchio asse $z$ e il nuovo asse $z$ è il vecchio asse $x$.

(b) L'asse $x$ e l'asse $y$ si scambiano i nomi, e l'asse $z$ resta com'è.

(c) L'asse $x$ e l'asse $y$ restano come sono, e il nuovo asse $z$ punta verso il basso.
:::

::: exercise exr:space-face-diagonals {level=2}
Nel cubo unitario due diagonali di facce vanno dal vertice $V = (1, 1, 1)$ ad $A = (1, 0, 0)$ e a $B = (0, 1, 0)$; vedi la @fig:space-face-diagonals. Trova l'angolo $AVB$ con il prodotto scalare. Poi ritrovalo senza vettori, dal triangolo $AVB$.
:::

::: figure fig:space-face-diagonals {fig=s23-space-face-diagonals width=0.45}
Due diagonali di facce del cubo unitario si incontrano in $V$. Il segmento tratteggiato $AB$ è una terza diagonale di una faccia.
:::

::: exercise exr:space-lines-classify {level=2}
Per ciascuna coppia di rette, stabilisci se si incontrano, sono parallele o sono sghembe. Se si incontrano, trova il punto.

(a) $\mathbf{r} = (1, 2, 0) + t(1, 0, 1)$ e $\mathbf{r} = (2, 3, 0) + s(1, -1, 2)$

(b) $\mathbf{r} = (1, 0, 2) + t(2, -1, 1)$ e $\mathbf{r} = (0, 1, 0) + s(-4, 2, -2)$

(c) $\mathbf{r} = (0, 0, 1) + t(1, 2, 0)$ e $\mathbf{r} = (1, 0, 0) + s(0, 1, 1)$
:::

::: exercise exr:space-distance-plane-compute {level=2}
Trova la distanza da $P = (1, 2, 3)$ al piano $2x - y + 2z = 1$, e trova il punto del piano più vicino a $P$.
:::

::: exercise exr:space-line-plane-parallel {level=2}
La retta $\ell$ è $\mathbf{r} = (1, 2, 3) + t(1, 0, -1)$. Dimostra che $\ell$ non incontra il piano $x + y + z = 0$, e che $\ell$ sta nel piano $x + y + z = 6$. Dove $\ell$ incontra il piano $x + 2y + 3z = 8$?
:::

::: exercise exr:space-direction-cosines {level=2}
Siano $\alpha$, $\beta$ e $\gamma$ gli angoli tra un vettore non nullo $\mathbf{v}$ e i vettori $\mathbf{e}_1$, $\mathbf{e}_2$ e $\mathbf{e}_3$.

(a) Trova $\cos\alpha$, $\cos\beta$ e $\cos\gamma$ per $\mathbf{v} = (1, 2, 2)$, e poi i tre angoli.

(b) Dimostra che $\cos^2\alpha + \cos^2\beta + \cos^2\gamma = 1$ per ogni vettore non nullo $\mathbf{v}$.
:::

::: exercise exr:space-sphere {level=2}
Scrivi un'equazione per i punti alla distanza 3 da $C = (1, -2, 2)$. Questi punti formano una sfera. Dimostra che l'origine appartiene a questa sfera, e trova i punti in cui la sfera incontra l'asse $z$.
:::

::: exercise exr:space-shadow {level=2}
La luce cade verticalmente. L'ombra del vettore $\mathbf{v} = (x, y, z)$ sul pavimento è $\mathbf{s} = (x, y, 0)$, come nell'@ex:space-string-angle.

(a) Dimostra che $\mathbf{s} = \mathbf{v} - \operatorname{proj}_{\mathbf{e}_3} \mathbf{v}$ e che $\mathbf{s} \cdot \mathbf{e}_3 = 0$.

(b) Su un piano passante per $O$ con normale $\mathbf{n}$, l'ombra è $\mathbf{v} - \operatorname{proj}_{\mathbf{n}} \mathbf{v}$. Trova l'ombra di $(1, 2, 3)$ sul piano $x + y + z = 0$, e verifica che sta nel piano.
:::

::: exercise exr:space-reflect-plane {level=2}
Trova l'immagine simmetrica $P'$ del punto $P = (1, 1, 3)$ rispetto al piano $2x - y - 2z = 4$: il piano è perpendicolare a $PP'$ e passa per il punto medio di $PP'$.
:::

::: exercise exr:space-cube-diagonals-angle {level=3}
Un cubo ha quattro diagonali, che uniscono vertici opposti. Trova l'angolo tra due di esse. Spiega perché due qualsiasi delle quattro formano lo stesso angolo.
:::

::: exercise exr:space-plane-normal {level=3}
Siano $A = (1, 0, 1)$, $B = (2, 1, 1)$ e $C = (1, 2, 3)$. Trova un vettore non nullo $\mathbf{n}$ perpendicolare a $\overrightarrow{AB}$ e a $\overrightarrow{AC}$, risolvendo due equazioni. Poi scrivi un'equazione del piano $ABC$, e verificala con tutti e tre i punti.
:::

::: exercise exr:space-line-foot {level=3}
Trova il punto $F$ della retta $\mathbf{r} = (1, 1, 0) + t(1, 1, 2)$ più vicino a $P = (5, 1, 1)$, e la distanza da $P$ alla retta. Spiega perché la formula del @thm:distance-point-line con un vettore normale non funziona nello spazio, mentre il metodo con il piede $F$ sì.
:::

::: exercise exr:space-two-planes-angle {level=3}
L'angolo tra due piani che si incontrano secondo una retta è l'angolo tra i loro vettori normali, preso tra $0^\circ$ e $90^\circ$. Trova l'angolo tra i piani $x + y = 3$ e $y + z = 5$. Trova anche un vettore direzione della retta in cui si incontrano, e spiega perché è perpendicolare a entrambi i vettori normali.
:::

::: exercise exr:space-skew-distance {level=4 source=strang2016}
Nel cubo unitario, la diagonale $\mathbf{r} = s(1, 1, 1)$ e lo spigolo $\mathbf{r} = (1, t, 0)$ stanno su rette sghembe. Trova i punti $P$ sulla prima retta e $Q$ sulla seconda retta per cui $\overrightarrow{PQ}$ è perpendicolare a entrambe le rette. Dimostra che $PQ$ è la distanza minima tra le due rette, e calcolala.
:::

## Parliamone

1. Nel piano, un'equazione $n_1 x + n_2 y = c$ dà una retta. Nello spazio, $n_1 x + n_2 y + n_3 z = c$ dà un piano. Discutetene in coppia: quante equazioni servono per una retta nello spazio, e perché?
2. Spiega a un amico perché due rette in un piano che non si incontrano devono essere parallele, mentre nello spazio non è detto. Usa due matite.
3. Guarda l'angolo di una stanza. Quali pareti, spigoli e rette sul pavimento sono perpendicolari, e quali rette sono sghembe? Trova due rette sghembe nella stanza.
4. Progetto: tieni la mano destra come nella @fig:space-axes. Poi ruota la mano in modo che il pollice punti verso di te. Le dita ruotano ancora in senso antiorario, viste da te? Ripeti la prova con la mano sinistra e annota che cosa trovi.
