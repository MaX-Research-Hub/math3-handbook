---
title: Isometrie
source: content/G2-classical-geometry/02-plane-isometries/01-ipl-isometries.md
source_hash: "9e31fed8"
translator: agent
reviewed_by: ""
---

In questo capitolo il piano è $\mathbb{R}^2$. I suoi punti sono le coppie $P = (p_1, p_2)$, e noi le sommiamo e le moltiplichiamo per numeri come vettori. La distanza di due punti è $|PQ| = \lVert Q - P \rVert$, dove $\lVert x \rVert = \sqrt{x \cdot x}$ è la lunghezza data dal [[dot-product|prodotto scalare]]. Scriviamo $O$ per l'origine $(0, 0)$.

::: definition def:ipl-isometry (Isometria)
Un'**isometria del piano** è un'applicazione $f \colon \mathbb{R}^2 \to \mathbb{R}^2$ tale che $|f(P) f(Q)| = |PQ|$ per tutti i punti $P$ e $Q$.
:::

::: lean def:ipl-isometry
:::

La [traslazione]{.idx} di un vettore $\mathbf{v}$ è l'applicazione $\tau_{\mathbf{v}}(x) = x + \mathbf{v}$. È un'isometria, poiché $\tau_{\mathbf{v}}(Q) - \tau_{\mathbf{v}}(P) = Q - P$. La [rotazione]{.idx} attorno all'origine di angolo $\theta$ è $x \mapsto R_\theta x$, con
$$R_\theta = \begin{pmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{pmatrix}.$$
La rotazione attorno a un punto $P$ di angolo $\theta$ è $\rho_{P, \theta}(x) = P + R_\theta (x - P)$. È un'isometria, perché $R_\theta$ è una matrice ortogonale e quindi conserva le lunghezze. Le riflessioni rispetto a rette sono trattate nella @sec:ipl-reflections. La composizione $g f$ di due isometrie, l'applicazione $x \mapsto g(f(x))$, è un'isometria. La definizione non chiede una biiezione; dimostreremo nel @thm:ipl-three-reflections che ogni isometria lo è.

Il primo strumento è il caso di uguaglianza nella disuguaglianza triangolare. Per tre punti $A$, $B$, $C$ si ha $|AC| \le |AB| + |BC|$. L'uguaglianza vale esattamente quando $B$ appartiene al segmento $AC$, cioè $B = A + t(C - A)$ con $0 \le t \le 1$. Ciò segue dal caso di uguaglianza nella disuguaglianza di Cauchy-Schwarz, applicata a $B - A$ e $C - B$.

::: lemma lem:ipl-lines-to-lines (Le isometrie conservano le rette)
Sia $f$ un'isometria del piano.

1. Se $B$ appartiene al segmento $AC$, allora $f(B)$ appartiene al segmento $f(A) f(C)$, e $f$ manda il punto medio di $AC$ nel punto medio di $f(A) f(C)$.
2. Tre punti sono su una retta esattamente quando le loro immagini sono su una retta.
3. $f$ manda ogni retta in una retta.
:::

::: proof
(1) L'equazione $|AB| + |BC| = |AC|$ dice che $B$ è sul segmento $AC$, e $f$ conserva tutte e tre le distanze. Il punto medio $M$ è il punto del segmento con $|AM| = |MC|$, e $f$ conserva anche questa relazione.

(2) Tre punti sono su una retta esattamente quando uno di essi appartiene al segmento degli altri due. Per il punto (1), applicato anche alle immagini, ciò vale per $A$, $B$, $C$ esattamente quando vale per le loro immagini.

(3) Sia $\ell$ la retta per $A$ e $B$, con $A \ne B$. Allora $f(A) \ne f(B)$, poiché $|f(A) f(B)| = |AB| > 0$. Per (2) ogni punto di $\ell$ va nella retta per $f(A)$ e $f(B)$.
:::

::: lean lem:ipl-lines-to-lines
:::

Il secondo strumento è l'asse di un segmento.

::: lemma lem:ipl-bisector (L'asse di un segmento)
Siano $P \ne Q$. I punti $X$ tali che $|XP| = |XQ|$ formano una retta: la retta per il punto medio di $PQ$ perpendicolare a $PQ$.
:::

::: proof
L'equazione $\lVert X - P \rVert^2 = \lVert X - Q \rVert^2$ si espande in $2 X \cdot (Q - P) = \lVert Q \rVert^2 - \lVert P \rVert^2$. Poiché $Q - P \ne 0$, questa è l'equazione di una retta con vettore normale $Q - P$. Il punto medio $(P + Q)/2$ la soddisfa.
:::

::: lean lem:ipl-bisector
:::

Questa retta è l'[asse]{.idx} del segmento $PQ$. Ora mostriamo che le immagini di tre punti fissano un'isometria.

::: theorem thm:ipl-three-point (Tre punti fissano un'isometria)
Siano $A$, $B$, $C$ tre punti non allineati.

1. Un'isometria che fissa $A$, $B$ e $C$ è l'identità.
2. Due isometrie $f$ e $g$ con $f(A) = g(A)$, $f(B) = g(B)$ e $f(C) = g(C)$ sono uguali.
:::

::: proof
Dimostriamo (2); la parte (1) è il caso $g = \mathrm{id}$. Sia $X$ un punto e supponiamo che $f(X) \ne g(X)$. Le distanze da $f(X)$ a $f(A)$, $f(B)$, $f(C)$ sono $|XA|$, $|XB|$, $|XC|$, e sono anche le distanze da $g(X)$ a $g(A) = f(A)$, $g(B) = f(B)$, $g(C) = f(C)$. Quindi ciascuno dei punti $f(A)$, $f(B)$, $f(C)$ ha la stessa distanza da $f(X)$ e da $g(X)$. Per il @lem:ipl-bisector tutti appartengono alall'asse del segmento con estremi $f(X)$ e $g(X)$. Ciò contraddice il @lem:ipl-lines-to-lines (2), poiché $A$, $B$, $C$ non sono allineati.
:::

::: lean thm:ipl-three-point
:::

La @fig:ipl-three-point illustra il ragionamento. L'immagine di un quarto punto $X$ sta su tre circonferenze, di centri $f(A)$, $f(B)$, $f(C)$. Due circonferenze si incontrano in al massimo due punti, simmetrici rispetto alla retta dei centri, e la terza circonferenza ne sceglie uno.

::: figure fig:ipl-three-point {fig=g2-ipl-three-point width=0.55}
Le immagini $A'$, $B'$, $C'$ di tre punti fissano l'immagine $X'$ di un quarto punto $X$. Le circonferenze di centri $A'$ e $B'$ e raggi $|AX|$ e $|BX|$ si incontrano in $X'$ e nel suo simmetrico $X''$ rispetto alla retta $A'B'$. La circonferenza di centro $C'$ e raggio $|CX|$ passa solo per $X'$.
:::

Quindi un'isometria è determinata quando si conoscono le immagini di tre punti non allineati. Due punti non bastano. L'identità e la riflessione rispetto all'asse $x$ fissano entrambe $(0, 0)$ e $(1, 0)$, e sono diverse.

::: check chk:ipl-isometries
1. L'applicazione $(x, y) \mapsto (x, 2y)$ è un'isometria? Quale parte del @lem:ipl-lines-to-lines soddisfa?
2. Un'isometria $f$ fissa i punti $(0, 0)$, $(1, 0)$ e $(0, 1)$. Quanto vale $f(3, 5)$?
3. Trova l'asse del segmento $P = (1, 1)$ e $Q = (3, 5)$ come equazione $ax + by = c$.
:::
