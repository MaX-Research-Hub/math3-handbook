---
title: Generazione delle riflessioni
source: content/G2-classical-geometry/02-plane-isometries/02-ipl-reflections.md
source_hash: "db8cff9b"
translator: agent
reviewed_by: ""
---

Sia $\ell$ una retta, $P$ un punto di $\ell$ e $\mathbf{n}$ un versore perpendicolare a $\ell$. Il numero $(x - P) \cdot \mathbf{n}$ è la distanza orientata del punto $x$ da $\ell$. Non dipende dalla scelta di $P$ su $\ell$.

::: definition def:ipl-reflection (Riflessione)
La **riflessione del piano** rispetto alla retta $\ell$ è l'applicazione
$$\sigma_\ell(x) = x - 2 \big( (x - P) \cdot \mathbf{n} \big) \mathbf{n}.$$
Chiamiamo $\ell$ il suo [specchio]{.idx}.
:::

::: lean def:ipl-reflection
:::

Il punto $\sigma_\ell(x)$ si trova dalla parte opposta di $\ell$, alla stessa distanza, sulla perpendicolare da $x$ a $\ell$. Per l'asse $x$, con $P = O$ e $\mathbf{n} = (0, 1)$, la riflessione è $(x, y) \mapsto (x, -y)$.

::: proposition prop:ipl-reflection-facts (Proprietà delle riflessioni)
Sia $\ell$ una retta.

1. $\sigma_\ell$ è un'isometria e i suoi punti fissi sono i punti di $\ell$.
2. $\sigma_\ell \sigma_\ell$ è l'identità, quindi $\sigma_\ell$ è una biiezione e coincide con la propria inversa.
3. Se $P \ne Q$ e $m$ è l'asse del segmento $PQ$, allora $\sigma_m$ scambia $P$ e $Q$.
:::

::: proof
(1) Per due punti $x$ e $y$, $\sigma_\ell(x) - \sigma_\ell(y) = u - 2 (u \cdot \mathbf{n}) \mathbf{n}$ con $u = x - y$. Questa è la riflessione di Householder di A1 applicata a $u$, e
$$\lVert u - 2 (u \cdot \mathbf{n}) \mathbf{n} \rVert^2 = \lVert u \rVert^2 - 4 (u \cdot \mathbf{n})^2 + 4 (u \cdot \mathbf{n})^2 = \lVert u \rVert^2.$$
Il punto $x$ è fisso esattamente quando $(x - P) \cdot \mathbf{n} = 0$, cioè quando $x$ appartiene a $\ell$.

(2) Il punto $y = \sigma_\ell(x)$ soddisfa $(y - P) \cdot \mathbf{n} = -(x - P) \cdot \mathbf{n}$, quindi $\sigma_\ell(y) = y + 2 \big( (x - P) \cdot \mathbf{n} \big) \mathbf{n} = x$.

(3) Prendi il punto medio $M$ di $PQ$ come punto di $m$, e $\mathbf{n} = (Q - P) / \lVert Q - P \rVert$. Allora $(P - M) \cdot \mathbf{n} = -\lVert Q - P \rVert / 2$, quindi $\sigma_m(P) = P + (Q - P) = Q$. Per (2), $\sigma_m(Q) = P$.
:::

::: lean prop:ipl-reflection-facts
:::

Le riflessioni sono i mattoni di tutte le isometrie. Scriviamo un prodotto di applicazioni da destra verso sinistra: $\sigma_m \sigma_\ell$ applica prima $\sigma_\ell$.

::: theorem thm:ipl-three-reflections (Teorema delle tre riflessioni) {lean="none: the proof is long and is left to a later pass"}
Ogni isometria del piano è un prodotto di al massimo tre riflessioni. In particolare, ogni isometria è una biiezione e la sua inversa è un'isometria.
:::

::: proof
Sia $f$ un'isometria e fissiamo tre punti $A$, $B$, $C$ non allineati. Costruiamo le riflessioni $r_1$, $r_2$, $r_3$, ciascuna eventualmente uguale all'identità, tali che $g = r_3 r_2 r_1 f$ fissi $A$, $B$ e $C$.

Passo 1. Se $f(A) = A$, poniamo $r_1 = \mathrm{id}$. Altrimenti sia $r_1$ la riflessione rispetto all'asse di $f(A)$ e $A$. In entrambi i casi $g_1 = r_1 f$ fissa $A$, per la @prop:ipl-reflection-facts (3).

Passo 2. Se $g_1(B) = B$, poniamo $r_2 = \mathrm{id}$. Altrimenti sia $r_2$ la riflessione rispetto all'asse $m$ di $g_1(B)$ e $B$. Poiché $g_1$ fissa $A$, si ha $|A g_1(B)| = |AB|$, quindi $A$ appartiene a $m$ per il @lem:ipl-bisector. Allora $g_2 = r_2 g_1$ fissa $A$ e $B$.

Passo 3. Se $g_2(C) = C$, poniamo $r_3 = \mathrm{id}$. Altrimenti sia $r_3$ la riflessione rispetto all'asse $n$ di $g_2(C)$ e $C$. Poiché $g_2$ fissa $A$ e $B$, entrambi appartengono a $n$, quindi $r_3$ li fissa. Allora $g = r_3 g_2$ fissa $A$, $B$ e $C$.

Per il @thm:ipl-three-point, $g$ è l'identità. Moltiplichiamo $r_3 r_2 r_1 f = \mathrm{id}$ a sinistra per $r_3$, poi per $r_2$, poi per $r_1$, e usiamo $r_i r_i = \mathrm{id}$. Questo dà $f = r_1 r_2 r_3$. Un prodotto di biiezioni è una biiezione, e $f^{-1} = r_3 r_2 r_1$ è un'isometria.
:::

La @fig:ipl-three-reflections segue la dimostrazione per un triangolo $ABC$ e un triangolo congruente $A'B'C'$ con orientazione opposta. Esiste un'isometria con $A \mapsto A'$, $B \mapsto B'$ e $C \mapsto C'$, ottenuta con gli stessi tre passi da $ABC$ a $A'B'C'$.

::: figure fig:ipl-three-reflections {fig=g2-ipl-three-reflections width=1}
Tre riflessioni portano il triangolo $ABC$ sul triangolo congruente $A'B'C'$. Il primo specchio $m_1$ è l'asse del segmento $AA'$. Il secondo specchio $m_2$ passa per $A'$ e porta l'immagine di $B$ in $B'$. Il terzo specchio $m_3$ è la retta $A'B'$, e porta l'immagine di $C$ in $C'$.
:::

::: corollary cor:ipl-triangles (Triangoli congruenti) {lean="none: the proof needs the three reflections theorem, which this library has not stated yet"}
Siano $ABC$ e $A'B'C'$ triangoli con $|AB| = |A'B'|$, $|BC| = |B'C'|$ e $|CA| = |C'A'|$. Esiste esattamente un'isometria $f$ con $f(A) = A'$, $f(B) = B'$ e $f(C) = C'$.
:::

::: proof
Seguiamo i passi della dimostrazione del @thm:ipl-three-reflections con $A'$, $B'$, $C'$ al posto di $f(A)$, $f(B)$, $f(C)$. Il passo 2 richiede $|A'B'| = |AB|$, e il passo 3 richiede che $C$ e il punto immagine $C'$ abbiano le stesse distanze da $A$ e da $B$. I dati danno entrambe le condizioni. Il prodotto delle riflessioni porta $A'$, $B'$, $C'$ in $A$, $B$, $C$, e la sua inversa è $f$. È l'unica per il @thm:ipl-three-point.
:::

Quindi il criterio di congruenza LLL della geometria della scuola e del Capitolo 1, ha un secondo significato. Due triangoli con lati uguali sono congruenti nel senso che un'isometria porta uno sull'altro.

::: check chk:ipl-reflections
1. Scrivi la riflessione rispetto alla retta $y = 1$ come formula $(x, y) \mapsto (\ldots, \ldots)$.
2. Trova lo specchio della riflessione che porta $(0, 0)$ in $(2, 2)$.
3. Nella dimostrazione del @thm:ipl-three-reflections, perché il secondo specchio passa per $A$?
:::
