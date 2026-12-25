---
title: Trigonometria
source: content/G2-classical-geometry/10-hyperboloid/05-hyb-trigonometry.md
source_hash: "90e3e014"
translator: agent
reviewed_by: ""
---

Il teorema del coseno del @thm:hyb-triangle-inequality è l'inizio di una trigonometria completa. In questa sezione deduciamo i teoremi del triangolo iperbolico, le confrontiamo con la @sec:sph-trigonometry e dimostriamo che la somma degli angoli è minore di $\pi$.

::: definition def:hyb-triangle (Triangolo iperbolico)
Un **triangolo iperbolico** è formato da tre punti $A$, $B$, $C$ di $\mathbf{H}^2$ che non stanno su una retta, e dai tre segmenti che li collegano. I suoi lati sono $a = d(B, C)$, $b = d(C, A)$ e $c = d(A, B)$, e i suoi angoli in $A$, $B$, $C$ sono $\alpha$, $\beta$, $\gamma$.
:::

::: lean def:hyb-triangle
:::

Ogni angolo appartiene a $(0, \pi)$ e la disuguaglianza triangolare è stretta. Nelle dimostrazioni scriviamo $x = \cosh a$, $y = \cosh b$ e $z = \cosh c$.

::: theorem thm:hyb-law-cosines (Teorema del coseno) {lean="none: the proof needs the hyperbolic triangle inequality, which this library has not stated yet"}
In un triangolo iperbolico, $\cosh c = \cosh a \cosh b - \sinh a \sinh b \cos \gamma$.
:::

::: proof
Applichiamo il @thm:hyb-triangle-inequality nel vertice $C$.
:::

Metti $i a$ e $i b$ al posto di $a$ e $b$. Poiché $\cosh(i a) = \cos a$ e $\sinh(i a) = i \sin a$, il teorema diventa quello sferico, il @thm:sph-law-cosines. Il piano iperbolico si comporta come una sfera di raggio immaginario. Per $\gamma = \pi / 2$ otteniamo il fatto seguente.

::: theorem thm:hyb-pythagoras (Triangoli rettangoli) {lean="none: the proof needs the hyperbolic law of cosines, which this library has not stated yet"}
Se $\gamma = \pi / 2$, allora $\cosh c = \cosh a \cosh b$.
:::

::: theorem thm:hyb-law-sines (Teorema dei seni) {lean="none: the proof needs the hyperbolic law of cosines, which this library has not stated yet"}
In un triangolo iperbolico,
$$\frac{\sin \alpha}{\sinh a} = \frac{\sin \beta}{\sinh b} = \frac{\sin \gamma}{\sinh c}.$$
:::

::: proof
Per il teorema del coseno, $\cos \gamma = (x y - z) / (\sinh a \sinh b)$. Allora
$$\sin^2 \gamma = \frac{(x^2 - 1)(y^2 - 1) - (x y - z)^2}{\sinh^2 a \sinh^2 b} = \frac{\Delta}{\sinh^2 a \sinh^2 b}, \qquad \Delta = 1 - x^2 - y^2 - z^2 + 2 x y z.$$
Quindi $\sin^2 \gamma / \sinh^2 c = \Delta / (\sinh^2 a \sinh^2 b \sinh^2 c)$, che è simmetrico in $a$, $b$, $c$.
:::

::: theorem thm:hyb-dual-law-cosines (Teorema del coseno per gli angoli) {lean="none: this library has not stated it yet"}
In un triangolo iperbolico, $\cos \gamma = -\cos \alpha \cos \beta + \sin \alpha \sin \beta \cosh c$.
:::

::: proof
La dimostrazione del @thm:hyb-law-sines dà $\sin \alpha = \sqrt{\Delta} / (\sinh b \sinh c)$ e $\sin \beta = \sqrt{\Delta} / (\sinh a \sinh c)$. Sostituiamo e usiamo il teorema del coseno per $\cos \alpha$ e $\cos \beta$, poi moltiplichiamo per $\sinh a \sinh b \sinh^2 c$. L'enunciato diventa
$$-(y z - x)(x z - y) + \Delta z = (z^2 - 1)(x y - z),$$
ed entrambi i membri si sviluppano in $x y z^2 - x y + z - z^3$.
:::

Questo teorema non ha un analogo euclideo. Gli angoli fissano i lati, quindi non esistono triangoli simili di dimensioni diverse (@exr:hyb-aaa).

Per il triangolo rettangolo con cateti $1$ e $1$, $\cosh c = \cosh^2 1$ e $c \approx 1.513$, mentre il valore euclideo è $\sqrt{2} \approx 1.414$. I triangoli piccoli sono quasi euclidei, come sulla sfera (@prop:sph-small-triangles), ma il terzo lato risulta più lungo.

::: theorem thm:hyb-angle-sum (Somma degli angoli) {lean="none: the proof is long and is left to a later pass"}
Gli angoli di un triangolo iperbolico soddisfano $\alpha + \beta + \gamma < \pi$.
:::

::: proof
Sostituiamo il teorema del coseno e usiamo $\sinh 2a + \sinh 2b = 2 \sinh(a + b) \cosh(a - b)$:
$$\cos \alpha + \cos \beta = \frac{(y z - x) \sinh a + (x z - y) \sinh b}{\sinh a \sinh b \sinh c} = \frac{\sinh(a + b) (\cosh c - \cosh(a - b))}{\sinh a \sinh b \sinh c}.$$
Poiché $c > |a - b|$, questa quantità è positiva. Quindi $\cos \alpha > \cos(\pi - \beta)$ e $\alpha + \beta < \pi$. Poiché $\cosh c > 1$, il @thm:hyb-dual-law-cosines dà $\cos \gamma > -\cos \alpha \cos \beta + \sin \alpha \sin \beta = \cos(\pi - \alpha - \beta)$. Entrambi gli angoli appartengono a $(0, \pi)$, quindi $\gamma < \pi - \alpha - \beta$.
:::

::: definition def:hyb-defect (Difetto)
Il **difetto di un triangolo** in $\mathbf{H}^2$ è il numero $\delta = \pi - (\alpha + \beta + \gamma)$.
:::

::: lean def:hyb-defect
:::

Il difetto è positivo. In ogni piano di Hilbert la somma degli angoli è al massimo $\pi$ (@thm:hax-saccheri-legendre), e in $\mathbf{H}^2$ non eguaglia mai $\pi$. Sulla sfera la somma degli angoli supera $\pi$ dell'eccesso (@def:sph-excess), che è l'area (@thm:sph-girard). Il Capitolo 11 dimostra che il difetto è l'area di un triangolo iperbolico.

::: example ex:hyb-equilateral (Triangoli equilateri)
Sia $a = b = c = s$, quindi tutti gli angoli sono uguali a un certo $\alpha$. Il teorema del coseno dà
$$\cos \alpha = \frac{\cosh^2 s - \cosh s}{\sinh^2 s} = \frac{\cosh s}{1 + \cosh s}.$$
Per $s \to 0$ questa quantità tende a $1/2$, quindi $\alpha \to \pi / 3$. Per $s \to \infty$ tende a $1$, quindi $\alpha \to 0$ (@fig:hyb-trigonometry).
:::

::: figure fig:hyb-trigonometry {fig=g2-hyb-trigonometry width=0.66}
La somma degli angoli $3 \alpha$ del triangolo equilatero di lato $s$. Decresce da $\pi$ a $0$. La distanza dalla linea tratteggiata $\pi$ è il difetto.
:::

::: check chk:hyb-trigonometry
1. Un triangolo rettangolo ha cateti $1$ e $1$. Trova l'ipotenusa.
2. Esiste un triangolo iperbolico con tre angoli di $\pi / 3$?
3. Che cosa succede al difetto del triangolo equilatero per $s \to \infty$?
:::
