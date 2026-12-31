---
title: Campi vettoriali su varietà
source: content/G4-manifolds/05-vector-fields-flows/01-vff-fields.md
source_hash: "e323de33"
translator: agent
reviewed_by: ""
---

In N2 un campo vettoriale su un insieme aperto $U$ di $\mathbb{R}^n$ è un'applicazione $U \to \mathbb{R}^n$ (@def:vector-field): associamo il vettore $\mathbf{F}(\mathbf{p})$ al punto $\mathbf{p}$. Su una varietà il vettore in $p$ deve appartenere allo spazio tangente $T_pM$, e questi spazi variano da punto a punto. Il fibrato tangente $TM$ della @def:tgt-tangent-bundle li raccoglie in un'unica varietà, così un campo è un'applicazione in $TM$.

::: definition def:vff-vector-field (Campo vettoriale)
Sia $M$ una varietà liscia con fibrato tangente $\pi \colon TM \to M$. Un **campo vettoriale su una varietà** $M$ è un'applicazione $X \colon M \to TM$ con $\pi \circ X = \mathrm{id}_M$. Quindi $X$ associa a ogni punto $p$ un vettore tangente $X_p \in T_pM$. È un **campo vettoriale liscio** quando $X$ è liscia come applicazione tra le varietà $M$ e $TM$. I campi vettoriali lisci su $M$ formano uno spazio vettoriale $\mathfrak{X}(M)$.
:::

::: lean def:vff-vector-field
:::

La somma e i multipli si prendono in ogni punto: $(X + Y)_p = X_p + Y_p$ e $(cX)_p = c X_p$. Possiamo anche moltiplicare per una funzione liscia, $(fX)_p = f(p) X_p$. Un punto con $X_p = 0$ è uno zero di $X$. Un campo privo di zeri si dice ovunque non nullo.

In una carta $(U, (x^i))$ ogni $X_p$ con $p \in U$ ha componenti, per l'@eq:tgt-components:
$$ X_p = \sum_{i=1}^n X^i(p) \, \frac{\partial}{\partial x^i}\Big|_p , \qquad X^i(p) = X_p(x^i) . $$ {#eq:vff-components}
Le funzioni $X^i \colon U \to \mathbb{R}$ sono le funzioni componenti di $X$ nella carta. Nella carta naturale @eq:tgt-natural-chart di $TM$, il rappresentante locale di $X$ è $\mathbf{x} \mapsto (\mathbf{x}, X^1, \dots, X^n)$, con le componenti scritte come funzioni di $\mathbf{x}$. Quindi $X$ è liscio esattamente quando le sue funzioni componenti sono lisce in ogni carta di un atlante. Su un insieme aperto di $\mathbb{R}^n$ con la carta identità, un campo vettoriale liscio è un campo vettoriale liscio di N2.

## Primi esempi

::: example ex:vff-coordinate-fields (Campi coordinati)
Sia $(U, (x^i))$ una carta liscia di $M$. L'insieme aperto $U$ è una varietà, e $p \mapsto \partial/\partial x^i|_p$ è un campo vettoriale liscio su $U$, con componenti $X^j = \delta^j_i$ per $j = 1, \dots, n$. È il campo vettoriale coordinato $\partial/\partial x^i$. Ogni campo su $U$ è $X = \sum_i X^i \, \partial/\partial x^i$, per l'@eq:vff-components. Un campo coordinato è definito solo su $U$, e non è detto che si possa prolungare oltre $U$. Su $S^2$ il campo $\partial/\partial u^1$ della carta $\varphi_N$ si prolunga a un campo liscio su tutta $S^2$, con valore $0$ al polo nord, come mostra l'@exr:vff-stereographic-coordinate.
:::

::: example ex:vff-circle (Il campo di rotazione della circonferenza)
Su $S^1$, sia $\partial_\theta|_p$ la velocità in $0$ della curva $t \mapsto (\cos(\theta + t), \sin(\theta + t))$, per $p = (\cos\theta, \sin\theta)$, come nell'@ex:tgt-circle-bundle. In ogni carta angolare questo campo è il campo coordinato $\partial/\partial\theta$, con componente $1$. Quindi $\partial_\theta$ è un campo vettoriale liscio su $S^1$ privo di zeri. Come vettore di $\mathbb{R}^2$ è $(-y, x)$ in $(x, y)$, il campo del riquadro (a) della @fig:vff-odd-sphere.
:::

Molti campi su varietà in $\mathbb{R}^N$ vengono da campi di $\mathbb{R}^N$. Sia $M \subseteq \mathbb{R}^N$ una sottovarietà regolare (@def:sie-embedded-submanifold). Per la @prop:sie-tangent-subspace, ogni $T_pM$ è un sottospazio di $T_p\mathbb{R}^N = \mathbb{R}^N$, lo spazio delle velocità delle curve in $M$ per $p$.

::: proposition prop:vff-restriction (Restrizione di un campo dello spazio ambiente) {lean="none: this library has not stated it yet"}
Sia $M \subseteq \mathbb{R}^N$ una sottovarietà regolare, e sia $V \colon W \to \mathbb{R}^N$ un campo vettoriale liscio su un insieme aperto $W \supseteq M$ con $V(p) \in T_pM$ per ogni $p \in M$. Allora $p \mapsto V(p)$ è un campo vettoriale liscio su $M$.
:::

::: proof
Sia $\varphi$ una carta di $M$ con inversa $\psi = \varphi^{-1} \colon U' \to M \subseteq \mathbb{R}^N$. Allora $\psi$ è liscia in $\mathbb{R}^N$, e $d\psi$ manda $\partial/\partial u^i$ nella colonna $\partial\psi/\partial u^i$ di $D\psi$. Queste colonne sono una base di $T_{\psi(\mathbf{u})}M$, quindi $D\psi(\mathbf{u})$ ha rango $n$. Il vettore $V(\psi(\mathbf{u}))$ appartiene a questo spazio tangente, quindi $V(\psi(\mathbf{u})) = D\psi(\mathbf{u}) \, \mathbf{c}(\mathbf{u})$ per un unico $\mathbf{c}(\mathbf{u}) \in \mathbb{R}^n$, cioè
$$ \mathbf{c}(\mathbf{u}) = \big( D\psi^{\mathsf T} D\psi \big)^{-1} D\psi^{\mathsf T} \, V(\psi(\mathbf{u})) . $$
La matrice $D\psi^{\mathsf T} D\psi$ è invertibile, poiché $D\psi$ ha rango $n$. Quindi $\mathbf{c}$ è liscia, e le sue componenti sono le funzioni componenti del campo nella carta $\varphi$.
:::

::: example ex:vff-sphere-rotation (Il campo di rotazione della sfera)
Sia $Z(x, y, z) = (-y, x, 0)$ su $\mathbb{R}^3$. In $p \in S^2$ si ha $p \cdot Z(p) = -xy + yx = 0$, quindi $Z(p)$ appartiene a $T_pS^2 = p^\perp$. Per la @prop:vff-restriction, $Z$ è un campo vettoriale liscio su $S^2$, il campo del riquadro (a) della @fig:vff-opening. La sua lunghezza è $\sqrt{x^2 + y^2}$, quindi i suoi unici zeri sono i poli $(0, 0, \pm 1)$. Allo stesso modo $X(x, y, z) = (0, -z, y)$ e $Y(x, y, z) = (z, 0, -x)$ sono campi su $S^2$ che fanno ruotare la sfera attorno all'asse $x$ e all'asse $y$.
:::

::: example ex:vff-torus-fields (Campi costanti sul toro)
Sia $T^2$ il toro di rotazione @eq:smf-torus con le carte angolari dell'@ex:smf-torus. Due carte angolari differiscono per una traslazione di un multiplo di $2\pi$ in ogni angolo, la cui matrice jacobiana è l'identità. Quindi per costanti $a$ e $b$ il campo $a \, \partial/\partial u + b \, \partial/\partial v$ è lo stesso in ogni carta angolare, ed è un campo vettoriale liscio su $T^2$. Non ha zeri se $(a, b) \ne (0, 0)$. Il riquadro (b) della @fig:vff-opening mostra il caso $a = 1$, $b = \frac12$. Come vettore di $\mathbb{R}^3$ è $a \, \mathbf{x}_u + b \, \mathbf{x}_v$.
:::

## Campi privi di zeri sulle sfere di dimensione dispari

La circonferenza e il toro ammettono campi privi di zeri. Lo stesso vale per ogni sfera di dimensione dispari.

::: proposition prop:vff-odd-spheres (Sfere di dimensione dispari) {lean="none: this library has not stated it yet"}
Su $S^{2n - 1} \subseteq \mathbb{R}^{2n}$ il campo
$$ X(x_1, x_2, \dots, x_{2n - 1}, x_{2n}) = (-x_2, x_1, \dots, -x_{2n}, x_{2n - 1}) $$ {#eq:vff-odd-field}
è un campo vettoriale liscio con $\lVert X(p) \rVert = 1$ in ogni punto. In particolare non ha zeri.
:::

::: proof
L'applicazione $X$ è lineare su $\mathbb{R}^{2n}$, quindi è liscia. In $p \in S^{2n - 1}$ i termini di $p \cdot X(p)$ si cancellano a coppie, $-x_1 x_2 + x_2 x_1 = 0$ e così via. Quindi $X(p) \in p^\perp = T_pS^{2n - 1}$, e la @prop:vff-restriction si applica. La lunghezza di $X(p)$ è la lunghezza di $p$, che è $1$.
:::

Con $z_k = x_{2k - 1} + i x_{2k}$, il campo @eq:vff-odd-field è la moltiplicazione per $i$ su $\mathbb{C}^n$. Per $n = 1$ è il campo di rotazione della circonferenza. Per $n = 2$ è il campo $(-x_2, x_1, -x_4, x_3)$ su $S^3$, che chiamiamo campo di Hopf. Le sue curve sono le circonferenze $t \mapsto e^{it} z$, le fibre dell'applicazione di Hopf della @prop:sie-hopf-map. La @fig:vff-odd-sphere le disegna nella vista stereografica di $S^3$, dove diventano circonferenze allacciate.

::: figure fig:vff-odd-sphere {fig=g4-vff-odd-sphere width=1.0}
(a) Il campo di rotazione di $S^1$, il caso $n = 1$ dell'@eq:vff-odd-field. (b) Il campo di Hopf su $S^3$, il caso $n = 2$, dopo la proiezione stereografica da $(0, 0, 0, 1)$ in $\mathbb{R}^3$. Le frecce seguono cinque circonferenze $t \mapsto e^{it}z$. Due qualsiasi di queste circonferenze sono allacciate.
:::

Su una sfera di dimensione pari questa idea non funziona, poiché $\mathbb{R}^{2n + 1}$ ha dimensione dispari e non è uno spazio complesso. G3 ha dimostrato che ogni campo su $S^2$ ha uno zero, l'ultima sezione di questo capitolo richiama quel teorema, e il Capitolo 10 lo dimostra per ogni sfera di dimensione pari.

## Campi come derivazioni

Un vettore tangente deriva le funzioni in un punto. Un campo le deriva in tutti i punti insieme. Per $f \in C^\infty(M)$ definisci la funzione
$$ (Xf)(p) = X_p f . $$ {#eq:vff-xf}
In una carta, l'@eq:vff-components e la definizione di $\partial/\partial x^i$ danno $Xf = \sum_i X^i \, \partial \hat{f}/\partial x^i$, dove $\hat{f} = f \circ \varphi^{-1}$ e le derivate parziali sono valutate in $\varphi(p)$. Su $S^2$, il campo di rotazione dell'@ex:vff-sphere-rotation applicato a $f(x, y, z) = x$ dà $Zf = -y$. Un punto $(\cos\theta, \sin\theta)$ dell'equatore ruota in $(\cos(\theta + t), \sin(\theta + t))$, e la sua prima coordinata ha derivata $-\sin\theta = -y$ in $t = 0$.

::: proposition prop:vff-derivation (I campi sono derivazioni) {lean="none: this library has not stated it yet"}
Sia $X$ un campo vettoriale liscio su $M$.

1. Per $f \in C^\infty(M)$, la funzione $Xf$ è liscia. L'applicazione $f \mapsto Xf$ è lineare su $C^\infty(M)$ e soddisfa $X(fg) = f \, Xg + g \, Xf$.
2. Viceversa, sia $D \colon C^\infty(M) \to C^\infty(M)$ lineare con $D(fg) = f \, Dg + g \, Df$. Allora esiste un unico campo vettoriale liscio $X$ con $Xf = Df$ per ogni $f$.
:::

::: proof
1. In una carta, $Xf = \sum_i X^i \, \partial \hat{f}/\partial x^i$ è una somma di prodotti di funzioni lisce. La regola per $fg$ è l'@eq:tgt-leibniz in ogni punto.
2. Per $p \in M$, l'applicazione $X_p f = (Df)(p)$ è lineare e soddisfa $X_p(fg) = f(p) X_p g + g(p) X_p f$. Quindi $X_p$ è una derivazione in $p$, un vettore di $T_pM$. Questo definisce $X$, ed è unico poiché $X_p f$ è dato per ogni $f$. Per vedere che $X$ è liscio, prendi una carta $(U, (x^i))$ e un punto $q \in U$. Per il @lem:tgt-bump esiste una $\beta \in C^\infty(M)$ con supporto in $U$ che vale $1$ su un intorno $U_0$ di $q$. Le funzioni $\beta x^i$ si prolungano con $0$ a funzioni lisce su $M$. Per $p \in U_0$, la funzione $\beta x^i$ coincide con $x^i$ vicino a $p$, quindi per la @prop:tgt-local la componente $X^i(p) = X_p(x^i)$ è uguale a $X_p(\beta x^i) = D(\beta x^i)(p)$. Questa è liscia in $p$, quindi le componenti sono lisce vicino a $q$.
:::

Quindi possiamo trattare un campo liscio come una derivazione dell'algebra $C^\infty(M)$, e indichiamo tutti e due con $X$. Questo punto di vista porta alla parentesi di Lie della @sec:vff-bracket.

::: check chk:vff-fields
1. $(x, y, z) \mapsto (y, -x, 1)$ è tangente a $S^2$ in ogni punto? E $(x, y, z) \mapsto (-z, 0, x)$?
2. Scrivi il campo $\partial/\partial u$ del toro @eq:smf-torus come vettore di $\mathbb{R}^3$, e calcolane la lunghezza.
3. Per il campo $Z$ dell'@ex:vff-sphere-rotation e $f(x, y, z) = xy$, calcola $Zf$.
:::
