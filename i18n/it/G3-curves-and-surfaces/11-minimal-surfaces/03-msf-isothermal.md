---
title: Coordinate isoterme
source: content/G3-curves-and-surfaces/11-minimal-surfaces/03-msf-isothermal.md
source_hash: "161310ab"
translator: agent
reviewed_by: ""
---

Nelle coordinate isoterme la curvatura media è un laplaciano. Questa sezione dimostra che una superficie in coordinate isoterme è minima esattamente quando le sue tre funzioni coordinate sono armoniche. Dimostra che ogni superficie minima ha coordinate isoterme, il caso del @thm:ffm-isothermal-existence che il Capitolo 4 ha lasciato aperto, e ricava che nessuna superficie compatta è minima.

## Il laplaciano della carta

Sia $\mathbf{x}$ una parametrizzazione con coordinate isoterme (@def:ffm-isothermal), con $E = G = \lambda^2$ e $F = 0$, dove $\lambda > 0$. Per un'applicazione $\mathbf{x}$ in $\mathbb{R}^3$ scriviamo $\Delta\mathbf{x} = \mathbf{x}_{uu} + \mathbf{x}_{vv}$, il [[laplacian|laplaciano]] di ogni coordinata.

::: theorem thm:msf-harmonic (Superfici minime e funzioni armoniche)
Sia $\mathbf{x} \colon U \to \mathbb{R}^3$ una parametrizzazione con coordinate isoterme, $E = G = \lambda^2$ e $F = 0$. Allora
$$ \mathbf{x}_{uu} + \mathbf{x}_{vv} = 2\lambda^2 H N . $$ {#eq:msf-laplace}
Quindi $\mathbf{x}$ è minima se e solo se le sue tre funzioni coordinate sono [[harmonic-function|armoniche]].
:::

::: proof
Deriviamo $\langle \mathbf{x}_u, \mathbf{x}_u \rangle = \langle \mathbf{x}_v, \mathbf{x}_v \rangle$ rispetto a $u$, e $\langle \mathbf{x}_u, \mathbf{x}_v \rangle = 0$ rispetto a $v$:
$$ \langle \mathbf{x}_{uu}, \mathbf{x}_u \rangle = \langle \mathbf{x}_{uv}, \mathbf{x}_v \rangle , \qquad \langle \mathbf{x}_{uv}, \mathbf{x}_v \rangle + \langle \mathbf{x}_u, \mathbf{x}_{vv} \rangle = 0 . $$
Insieme danno $\langle \mathbf{x}_{uu} + \mathbf{x}_{vv}, \mathbf{x}_u \rangle = 0$. Nello stesso modo $\langle \mathbf{x}_{uu} + \mathbf{x}_{vv}, \mathbf{x}_v \rangle = 0$. Quindi $\Delta\mathbf{x}$ è un multiplo di $N$, e il multiplo è $\langle \Delta\mathbf{x}, N \rangle = e + g$. Con $E = G = \lambda^2$ e $F = 0$, l'@eq:msf-mean dice $H = (e + g)/(2\lambda^2)$. Questo dà l'@eq:msf-laplace. Poiché $\lambda \ne 0$, vale $H = 0$ esattamente quando $\Delta\mathbf{x} = \mathbf{0}$.
:::

::: lean thm:msf-harmonic
:::

Il teorema dà una seconda dimostrazione che la superficie di Enneper è minima: le sue coordinate $u - u^3/3 + uv^2$, $v - v^3/3 + vu^2$ e $u^2 - v^2$ sono armoniche. Dà anche la seconda parte della storia della @prop:ffm-helicoid-catenoid.

::: example ex:msf-family (La famiglia del catenoide e dell'elicoide)
Le superfici $\mathbf{x}_t = \cos t \, \mathbf{c} + \sin t \, \mathbf{h}$ dell'@eq:ffm-family hanno $E = G = \cosh^2 v$ e $F = 0$, quindi sono isoterme. Le coordinate dell'elicoide sono armoniche:
$$ \Delta(\sinh v\sin u) = -\sinh v\sin u + \sinh v\sin u = 0 , \qquad \Delta(-\sinh v\cos u) = 0 , \qquad \Delta u = 0 . $$
Anche le coordinate del catenoide $\mathbf{c}$ sono armoniche (@exr:msf-catenoid-harmonic), poiché il catenoide è minimo. Quindi le coordinate di ogni $\mathbf{x}_t$ sono armoniche, e per il @thm:msf-harmonic ogni superficie della famiglia è minima. Da dove viene la famiglia lo spiega la @sec:msf-weierstrass.
:::

## Coordinate isoterme su una superficie minima

Il Capitolo 4 ha enunciato il @thm:ffm-isothermal-existence senza dimostrazione. Per una superficie minima la dimostrazione è esplicita: le nuove coordinate vengono dai potenziali di due campi, che sono chiusi grazie all'equazione delle superfici minime.

::: theorem thm:msf-isothermal (Coordinate isoterme sulle superfici minime)
Ogni punto di una superficie minima appartiene all'immagine di una parametrizzazione con coordinate isoterme.
:::

::: proof
**Passo 1: un grafico.** Sia $\mathbf{p} \in S$. Una rotazione di $\mathbb{R}^3$ conserva $H$ e le coordinate isoterme. Quindi per la @prop:rsf-local-graph possiamo prendere un intorno di $\mathbf{p}$ in $S$ che è il grafico di una funzione liscia $h$ su un disco aperto $B$. Scriviamo $p = h_x$, $q = h_y$, $W = \sqrt{1 + p^2 + q^2}$, e sia $M$ il primo membro dell'@eq:msf-minimal-equation, in modo che $M = 0$ su $B$ per la @prop:msf-minimal-equation.

**Passo 2: due campi chiusi.** Con $r = h_{xx}$, $s = h_{xy}$ e $t = h_{yy}$, la regola della catena dà
$$ \frac{\partial}{\partial y} \frac{1 + p^2}{W} - \frac{\partial}{\partial x} \frac{pq}{W} = \frac{ps - qr}{W} - \frac{(1 + p^2)(ps + qt) - pq(pr + qs)}{W^3} = -\frac{qM}{W^3} . $$ {#eq:msf-closed}
Per la seconda uguaglianza sviluppiamo $(ps - qr)(1 + p^2 + q^2)$ e raggruppiamo i termini. Nello stesso modo
$$ \frac{\partial}{\partial y} \frac{pq}{W} - \frac{\partial}{\partial x} \frac{1 + q^2}{W} = \frac{pM}{W^3} . $$
Poiché $M = 0$, i campi $\big( (1 + p^2)/W, \, pq/W \big)$ e $\big( pq/W, \, (1 + q^2)/W \big)$ sono chiusi sul disco $B$. Per il @thm:poincare-lemma hanno potenziali $F_1$ e $F_2$:
$$ \nabla F_1 = \Big( \frac{1 + p^2}{W}, \ \frac{pq}{W} \Big) , \qquad \nabla F_2 = \Big( \frac{pq}{W}, \ \frac{1 + q^2}{W} \Big) . $$

**Passo 3: le nuove coordinate.** Sia $\boldsymbol{\psi}(x, y) = (x + F_1, \ y + F_2)$. La carta del grafico $\mathbf{y}(x, y) = (x, y, h)$ ha matrice della prima forma fondamentale
$$ g = \begin{pmatrix} 1 + p^2 & pq \\ pq & 1 + q^2 \end{pmatrix} , \qquad \det g = W^2 , \qquad \operatorname{tr} g = 2 + p^2 + q^2 , $$
e il Passo 2 dice che $D\boldsymbol{\psi} = I + g/W$. Il suo determinante è $2 + (2 + p^2 + q^2)/W > 0$. Per il @thm:inverse-function, $\boldsymbol{\psi}$ manda un intorno $B'$ del punto corrispondente a $\mathbf{p}$ in modo biunivoco su un insieme aperto $V$, con inversa liscia.

**Passo 4: la prima forma fondamentale.** La carta $\mathbf{z} = \mathbf{y} \circ \boldsymbol{\psi}^{-1}$ su $V$ ha matrice $P^{\mathsf T} g P$ con $P = (D\boldsymbol{\psi})^{-1}$, per l'@eq:ffm-change. Le matrici $g$ e $D\boldsymbol{\psi} = (W I + g)/W$ sono simmetriche e commutano, quindi questa matrice è $W^2 g \, (WI + g)^{-2}$. Per il teorema di Cayley-Hamilton, $g^2 = (\operatorname{tr} g) \, g - W^2 I$, quindi
$$ (WI + g)^2 = W^2 I + 2Wg + g^2 = (2W + \operatorname{tr} g) \, g . $$
Quindi $W^2 g \, (WI + g)^{-2} = \dfrac{W^2}{2W + \operatorname{tr} g} \, I$. Quindi $\mathbf{z}$ ha $E = G = W^2/(2W + 2 + p^2 + q^2)$ e $F = 0$.
:::

Per il catenoide e l'elicoide le carte isoterme sono esplicite. La dimostrazione serve per le superfici date come grafici, come la superficie di Scherk, e per il prossimo teorema.

## Nessuna superficie minima compatta

::: theorem thm:msf-no-compact (Nessuna superficie minima compatta)
Non esiste una superficie minima compatta in $\mathbb{R}^3$.
:::

::: proof
Supponiamo che $S$ sia compatta e minima. La funzione continua $\lVert \mathbf{p} \rVert^2$ su $S$ raggiunge il suo valore massimo in un punto $\mathbf{p}_0$. Per il @thm:msf-isothermal esiste una carta isoterma $\mathbf{x} \colon V \to S$ con $\mathbf{x}(w_0) = \mathbf{p}_0$. La funzione $\ell = \langle \mathbf{x}, \mathbf{x} \rangle$ su $V$ ha un massimo locale in $w_0$. Per il @thm:msf-harmonic, $\Delta\mathbf{x} = \mathbf{0}$, quindi
$$ \Delta \ell = 2\lVert \mathbf{x}_u \rVert^2 + 2\lVert \mathbf{x}_v \rVert^2 + 2\langle \mathbf{x}, \Delta\mathbf{x} \rangle = 4\lambda^2 > 0 . $$
Questo contraddice la @prop:hder-no-interior-max.
:::

Il Capitolo 6 ha dato una dimostrazione diversa (@cor:gcv-no-compact-minimal): una superficie compatta ha un punto ellittico, dove $K > 0$, ma una superficie minima ha $K \le 0$ (@prop:msf-nonpositive). La dimostrazione qui sopra mostra di più. Un pezzo di superficie minima non può toccare una sfera dall'interno, quindi un pezzo compatto con bordo sta nella più piccola palla centrata nell'origine che contiene il suo bordo.

::: check chk:msf-isothermal
1. Calcola $\Delta\mathbf{x}$ per la carta sferica dell'@eq:rsf-stereo-inverse, e confronta con l'@eq:msf-laplace.
2. Nel Passo 3 della dimostrazione del @thm:msf-isothermal, trova $\boldsymbol{\psi}$ quando $h$ è costante.
3. Perché la dimostrazione del @thm:msf-no-compact non funziona per la sfera?
:::
