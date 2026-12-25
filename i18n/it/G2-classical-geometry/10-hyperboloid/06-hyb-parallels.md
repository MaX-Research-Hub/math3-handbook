---
title: Parallele
source: content/G2-classical-geometry/10-hyperboloid/06-hyb-parallels.md
source_hash: "29d65ccb"
translator: agent
reviewed_by: ""
---

L'assioma di Playfair ammette al massimo una parallela per un punto esterno a una retta (@def:hax-playfair, [@playfair1795]). In $\mathbf{H}^2$ ce ne sono infinite. In questa sezione le contiamo, misuriamo l'angolo con cui le prime di queste partono dal punto e mostriamo che il postulato delle parallele non segue dagli altri assiomi di un piano di Hilbert.

## Estremi delle rette

La proiezione centrale $\kappa(x) = (x_1 / x_3, x_2 / x_3)$ manda $\mathbf{H}^2$ sul disco unitario aperto, poiché $x_1^2 + x_2^2 < x_3^2$. Dividiamo $n_1 x_1 + n_2 x_2 = n_3 x_3$ per $x_3$: la retta $L_n$ va nella corda $n_1 u + n_2 v = n_3$. Nel centro $\kappa(e_3) = 0$ gli angoli sono quelli veri. Il Capitolo 12 studia questa figura come un modello a sé stante.

Gli estremi delle corde vengono dal cono di luce. Sulla retta $\gamma(t) = \cosh t \, p + \sinh t \, u$ della @sec:hyb-model, $2 e^{-t} \gamma(t) \to p + u$ per $t \to \infty$, e $\langle p + u, p + u \rangle = 0$.

::: definition def:hyb-ideal-point (Punto ideale)
Un **punto ideale** è una semiretta $\{ t \ell : t > 0 \}$ di un vettore di tipo luce $\ell$ con $\ell_3 > 0$. La retta $\gamma$ ha come estremi i punti ideali $p + u$ e $p - u$.
:::

::: lean def:hyb-ideal-point
:::

L'applicazione $\kappa$ manda il punto ideale di $\ell$ nel punto $(\ell_1 / \ell_3, \ell_2 / \ell_3)$ della circonferenza unitaria. Due rette che non si incontrano possono comunque avere un estremo in comune.

::: definition def:hyb-limiting-parallel (Parallela limite)
Due rette distinte di $\mathbf{H}^2$ sono **parallele limite** se non si incontrano e hanno un punto ideale comune.
:::

::: lean def:hyb-limiting-parallel
:::

::: definition def:hyb-ultraparallel (Rette ultraparallele)
Due rette di $\mathbf{H}^2$ sono **ultraparallele** se non si incontrano e non hanno nessun punto ideale comune.
:::

::: lean def:hyb-ultraparallel
:::

::: proposition prop:hyb-two-reflections (Due rette e due riflessioni) {lean="none: the proof is long and is left to a later pass"}
Siano $m \ne \pm n$ normali unitarie e sia $c = \langle m, n \rangle$. Allora $\operatorname{tr}(r_m r_n) = 4 c^2 - 1$, e:

1. Se $|c| < 1$, le rette $L_m$ e $L_n$ si incontrano nell'angolo $\theta$ con $\cos \theta = |c|$, e $r_m r_n$ è una rotazione di $2 \theta$ attorno al punto comune.
2. Se $|c| = 1$, le rette sono parallele limite e $r_m r_n$ è parabolica.
3. Se $|c| > 1$, le rette sono ultraparallele e $r_m r_n$ è una traslazione di $2 \delta$ con $\cosh \delta = |c|$.
:::

::: proof
Sviluppiamo $(I - 2 m m^{\mathsf{T}} J)(I - 2 n n^{\mathsf{T}} J)$ e usiamo $\operatorname{tr}(a b^{\mathsf{T}} J) = \langle b, a \rangle$: la traccia è $3 - 2 - 2 + 4 c^2$. I vettori comuni di $m^{\perp}$ e $n^{\perp}$ formano la retta $V^{\perp}$, dove $V$ è generata da $m$ e $n$, con determinante di Gram $1 - c^2$. Se $|c| < 1$, la forma è definita positiva su $V$. Allora $V^{\perp}$ è di tipo tempo e contiene un punto comune $p$. In $p^{\perp}$ la forma è un prodotto scalare, le rette sono perpendicolari a $m$ e $n$, e $r_m r_n$ è il prodotto di due riflessioni nell'angolo $\theta$. Se $|c| > 1$, la forma su $V$ ha segnatura $(1, 1)$, quindi $V^{\perp}$ è di tipo spazio: le rette non si incontrano e non hanno nemmeno un estremo in comune. La traccia è $1 + 2 \cosh 2 \delta$, quindi si applica il @thm:hyb-classification. Se $|c| = 1$, il vettore $m - c n$ è di tipo luce e ortogonale a $m$ e $n$, quindi $V^{\perp}$ è un punto ideale comune, e la traccia è $3$.
:::

Nel caso 3 la retta di normale $J(m \times n)$ è perpendicolare a entrambe le rette, e $\delta$ è la distanza fra loro misurata lungo questa retta (@exr:hyb-ultraparallel-distance).

::: proposition prop:hyb-distance-to-line (Distanza da una retta) {lean="none: this library has not stated it yet"}
La distanza $d$ da un punto $p$ al punto più vicino di $L_n$ soddisfa $\sinh d = |\langle p, n \rangle|$.
:::

::: proof
Siano $s = \langle p, n \rangle$ e $q = (p - s n) / \sqrt{1 + s^2}$. Allora $q$ appartiene a $L_n$ e per ogni punto $q'$ di $L_n$,
$$\cosh d(p, q') = -\langle p, q' \rangle = -\sqrt{1 + s^2} \, \langle q, q' \rangle = \sqrt{1 + s^2} \, \cosh d(q, q').$$
Questo è minimo per $q' = q$, dove $\cosh d = \sqrt{1 + s^2}$.
:::

## Molte parallele

::: proposition prop:hyb-many-parallels (Molte parallele) {lean="none: the proof is long and is left to a later pass"}
Sia $p$ alla distanza $d > 0$ da una retta $L$. Per $p$ passano esattamente due rette parallele limite a $L$ e infinite rette ultraparallele a $L$.
:::

::: proof
Per il @lem:hyb-transitive e la @prop:hyb-distance-to-line possiamo supporre $p = e_3$ e $L = L_n$ con $n = (0, \cosh d, \sinh d)$. Le rette per $e_3$ hanno normali $m_\phi = (\cos \phi, \sin \phi, 0)$, con $0 \le \phi < \pi$, e $\langle m_\phi, n \rangle = \cosh d \sin \phi$. Per la @prop:hyb-two-reflections la retta incontra $L$ quando $\sin \phi < 1 / \cosh d$. È parallela limite per i due angoli con $\sin \phi = 1 / \cosh d$, e ultraparallela per ogni $\phi$ compreso fra questi due.
:::

La retta $\phi = 0$ è la perpendicolare da $e_3$ a $L$. La @fig:hyb-parallels disegna il caso $d = 0.9$, dove $L$ diventa la corda $v = \tanh d$.

::: figure fig:hyb-parallels {fig=g2-hyb-parallels width=0.5}
Un punto $p$ alla distanza $0.9$ da una retta $L$, disegnato mediante la proiezione centrale. La perpendicolare $d$ incontra $L$ ad angolo retto. Le due parallele limite terminano agli estremi di $L$ e partono da $p$ con un angolo $\Pi$ rispetto alla perpendicolare. Le rette grigie fra loro sono ultraparallele a $L$.
:::

::: definition def:hyb-angle-of-parallelism (Angolo di parallelismo) {lean="none: the definition uses the distance from a point to a line, which this library has not defined yet"}
Sia $p$ alla distanza $d > 0$ da una retta $L$. L'**angolo di parallelismo** $\Pi(d)$ è l'angolo in $p$ fra la perpendicolare a $L$ e una parallela limite a $L$.
:::

::: theorem thm:hyb-angle-of-parallelism (Formula di Lobačevskij) {lean="none: the statement uses the angle of parallelism, which this library has not defined yet"}
Per ogni $d > 0$ vale $\sin \Pi(d) = 1 / \cosh d$. Equivalentemente, $\tan(\Pi(d) / 2) = e^{-d}$.
:::

::: proof
In $e_3$ l'angolo fra due rette è l'angolo fra le loro normali nel piano $x_3 = 0$. Quindi $\Pi(d)$ è l'angolo $\phi < \pi / 2$ con $\sin \phi = 1 / \cosh d$. Allora $\cos \Pi = \tanh d$ e
$$\tan \frac{\Pi}{2} = \frac{\sin \Pi}{1 + \cos \Pi} = \frac{1}{\cosh d + \sinh d} = e^{-d}.$$
:::

Lobačevskij trovò la seconda forma nel 1840 [@lobachevsky1840]. L'angolo tende a $\pi / 2$ quando $d \to 0$ e a $0$ quando $d \to \infty$. Per $d = 1$ vale circa $0.71$.

## Indipendenza del postulato delle parallele

::: theorem thm:hyb-independence (Un piano di Hilbert senza l'assioma di Playfair) {lean="none: the proof needs a check of each axiom of a Hilbert plane, and it is long"}
Prendi i punti e le rette di $\mathbf{H}^2$. Diciamo che $y$ sta fra $x$ e $z$ quando i tre punti sono distinti e $d(x, y) + d(y, z) = d(x, z)$. Diciamo che i segmenti sono congruenti quando hanno la stessa lunghezza e che gli angoli sono congruenti quando hanno la stessa misura. Si ottiene così un piano di Hilbert in cui l'assioma di Playfair non vale.
:::

::: proof
Diamo un'idea dei passi. Gli assiomi di incidenza valgono per la @prop:hyb-unique-line. Ogni retta è una copia di $\mathbb{R}$, e per il @thm:hyb-triangle-inequality lo «stare fra» è l'ordine di $\mathbb{R}$ sulla retta. Questo dà B1, B2 e B3 e il trasporto dei segmenti. Per B4 (@def:hax-pasch), lungo una retta $\langle \gamma(t), n \rangle = a \cosh t + b \sinh t$ ha al massimo uno zero, a meno che non sia identicamente $0$. Quindi un segmento incontra $L_n$ esattamente quando i segni di $\langle x, n \rangle$ agli estremi sono diversi, e B4 segue da un conteggio dei segni (@exr:hyb-plane-separation). Per gli assiomi degli angoli, portiamo il vertice in $e_3$, dove gli angoli sono angoli euclidei in $e_3^{\perp}$. Per il criterio LAL, il @lem:hyb-transitive fornisce un'isometria che manda un triangolo sull'altro. L'assioma di Playfair non vale per la @prop:hyb-many-parallels.
:::

Il piano cartesiano è un piano di Hilbert in cui l'assioma di Playfair vale (@thm:hax-cartesian-model). Quindi né il [[parallel-postulate|postulato delle parallele]] né la sua negazione seguono dagli altri assiomi.

::: check chk:hyb-parallels
1. Calcola $\langle m, n \rangle$ con $m = (1, 0, 0)$ e $n = (\cosh 1, 0, \sinh 1)$. Le rette si incontrano?
2. Calcola la distanza da $e_3$ alla retta di normale $(0, \cosh 2, \sinh 2)$.
3. Calcola $\Pi(d)$ per $d = \ln 3$.
:::
