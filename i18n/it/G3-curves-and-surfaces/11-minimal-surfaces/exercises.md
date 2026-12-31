---
title: Esercizi
source: content/G3-curves-and-surfaces/11-minimal-surfaces/exercises.md
source_hash: "9c05c51d"
translator: agent
reviewed_by: ""
---

::: exercise exr:msf-helicoid {level=1}
Sia $\mathbf{x}(u, v) = (v\cos u, \ v\sin u, \ cu)$ con $c \ne 0$, la carta rigata dell'elicoide.

1. Dimostra che $E = v^2 + c^2$, $F = 0$ e $G = 1$.
2. Trova la normale unitaria, e dimostra che $e = g = 0$ e $f = c/\sqrt{v^2 + c^2}$, a meno di un segno comune.
3. Dimostra che $H = 0$ e $K = -c^2/(v^2 + c^2)^2$. Dove $\lvert K \rvert$ è massimo?
:::

::: exercise exr:msf-catenoid-isothermal {level=1}
Sia $\mathbf{x}(u, z) = \big( a\cosh(z/a)\cos u, \ a\cosh(z/a)\sin u, \ z \big)$ con $a > 0$.

1. Trova $E$, $F$ e $G$, e dimostra che la carta è isoterma solo per $a = 1$.
2. Poni $z = av$. Dimostra che la nuova carta ha $E = G = a^2\cosh^2 v$ e $F = 0$.
3. Per quale cambiamento $z = \zeta(v)$ la carta @eq:msf-revolution di una superficie di rotazione generale è isoterma? Scrivi la condizione come equazione differenziale per $\zeta$.
:::

::: exercise exr:msf-scherk-graph {level=1}
Sia $h$ la funzione di Scherk @eq:msf-scherk sul quadrato $Q = (-\pi/2, \pi/2)^2$.

1. Dimostra che $h(y, x) = -h(x, y)$ e $h(-x, y) = h(x, -y) = h(x, y)$.
2. Dimostra che $h = 0$ su tutte e due le diagonali di $Q$, quindi il grafico contiene due rette. Trova il piano tangente nell'origine.
3. Trova i limiti di $h(x, y)$ quando $(x, y)$ tende al punto medio di ogni lato, e a un vertice lungo una diagonale.
:::

::: exercise exr:msf-catenoid-harmonic {level=2}
1. Dimostra che le tre coordinate di $\mathbf{c}(u, v) = (\cosh v\cos u, \ \cosh v\sin u, \ v)$ sono armoniche.
2. La carta cilindrica $(\cos u, \sin u, v)$ è isoterma. Trova $\Delta\mathbf{x}$ e $H$, e verifica l'@eq:msf-laplace.
3. Sia $\mathbf{x}$ una carta isoterma di una superficie di rotazione attorno all'asse $z$ con terza coordinata $z = \zeta(v)$. Dimostra che $\mathbf{x}$ è minima solo se $\zeta$ è affine, e usa questo insieme all'@exr:msf-catenoid-isothermal per trovare di nuovo tutte le superfici di rotazione minime.
:::

::: exercise exr:msf-catenoid-data {level=2}
Sia $w = u + iv$, e sia $\mathbf{c}$ la carta del catenoide dell'@exr:msf-catenoid-harmonic.

1. Dimostra che i numeri @eq:msf-phi di $\mathbf{c}$ sono $\phi = (-\sin w, \ \cos w, \ -i)$, con $\sin w$ e $\cos w$ dati dalle loro serie di potenze.
2. Supponi che $\phi$ soddisfi l'@eq:msf-isotropic con $\phi_1 - i\phi_2 \ne 0$. Dimostra che $f = \phi_1 - i\phi_2$ e $g = \phi_3/f$ danno di nuovo $\phi$ con l'@eq:msf-weierstrass.
3. Dimostra che il catenoide ha $f = -ie^{-iw}$ e $g = e^{iw}$, e che l'@eq:msf-normal dà una normale unitaria di $\mathbf{c}$.
4. La dimostrazione della @prop:msf-curvature-data usa solo $\partial_u g = g'$ e $\partial_v g = ig'$, che valgono anche per $g = e^{iw}$. Trova $K$ del catenoide dall'@eq:msf-curvature, e trova la sua curvatura totale.
:::

::: exercise exr:msf-critical-distance {level=2}
1. Dimostra che $\tau(t) = t/\cosh t$ cresce su $[0, t^*]$ e decresce su $[t^*, \infty)$, dove $t^*$ è la radice positiva di $t\tanh t = 1$. Trova $\tau(0)$ e il limite di $\tau$ all'infinito.
2. Ricava quello che dice la @sec:msf-plateau sul numero di catenoidi che passano per due anelli di raggio $1$ alle quote $\pm c$.
3. Due anelli di raggio $R$ sono a distanza $\ell$. Dimostra che un catenoide li unisce solo se $\ell \le 2c^* R \approx 1.3255 \, R$.
4. Per $c = c^*$ i due catenoidi coincidono. Dimostra che $a^* = c^*/t^*$ soddisfa $a^* = 1/\cosh t^*$, e trova il raggio $a^*$ del collo.
:::

::: exercise exr:msf-graph-equation {level=2}
Sia $h$ liscia su un insieme aperto $V$, con $p = h_x$, $q = h_y$, $W = \sqrt{1 + p^2 + q^2}$, e sia $M$ il primo membro dell'@eq:msf-minimal-equation.

1. Dimostra che $W^3 \big( \partial_x(p/W) + \partial_y(q/W) \big) = M$.
2. Sia $D$ un disco con $\overline D \subseteq V$, sia $\psi$ liscia e nulla vicino al bordo di $D$, e sia $J(s) = \iint_D \sqrt{1 + (h_x + s\psi_x)^2 + (h_y + s\psi_y)^2} \, dx \, dy$. Dimostra che $J'(0) = -\iint_D \psi \operatorname{div}(\nabla h / W) \, dx \, dy$.
3. Concludi che $J'(0) = 0$ per tutte queste $\psi$ se e solo se il grafico di $h$ su $D$ è minimo. Confronta con il @cor:msf-critical: quali variazioni usa questo esercizio?
:::

::: exercise exr:msf-catenoid-proof {level=3}
Questo esercizio dimostra il passo principale del @thm:msf-catenoid senza l'unicità delle soluzioni.

1. Sia $\rho > 0$ soluzione di $\rho\rho'' = 1 + \rho'^2$ su un intervallo. Dimostra che $\rho/\sqrt{1 + \rho'^2}$ è costante.
2. Chiama la costante $a$. Dimostra che $a > 0$, e che $\rho' = \pm\sqrt{\rho^2 - a^2}/a$ sull'intervallo.
3. Dimostra che $\rho = a$ al più in un punto. Separa le variabili da ogni parte di questo punto, e dimostra che $\rho = a\cosh((z - b)/a)$ sull'intero intervallo.
4. Dimostra che il piano $z = 0$ e un catenoide non possono essere uniti in un'unica superficie di rotazione minima connessa, con un ragionamento che non usa il Passo 2 della dimostrazione.
:::

::: exercise exr:msf-no-compact-proof {level=3}
Questo esercizio dimostra il @thm:msf-no-compact con la curvatura.

1. Sia $S$ compatta, e sia $\mathbf{p}_0 \in S$ con la massima distanza $R$ dall'origine. Dimostra che il piano tangente in $\mathbf{p}_0$ è perpendicolare a $\mathbf{p}_0$.
2. Sia $\alpha$ una curva in $S$ di velocità unitaria con $\alpha(0) = \mathbf{p}_0$. Usa $\lVert \alpha(s) \rVert^2 \le R^2$ per dimostrare che $\langle \alpha''(0), \mathbf{p}_0 \rangle \le -1$.
3. Concludi che, per la normale $N = -\mathbf{p}_0/R$ in $\mathbf{p}_0$, tutte le curvature normali valgono almeno $1/R$, e che $K(\mathbf{p}_0) \ge 1/R^2$.
4. Concludi con la @prop:msf-nonpositive.
:::

::: exercise exr:msf-gauss-map-proof {level=3}
Sia $\mathbf{x}$ la superficie con dati di Weierstrass $(f, g)$, e sia $N = \boldsymbol{\sigma} \circ g$ come nella @sec:msf-gauss-map. Questo esercizio dimostra il @thm:msf-gauss-map-conformal per queste superfici senza curvature principali.

1. Dimostra che l'applicazione $(u, v) \mapsto (\operatorname{Re} g, \operatorname{Im} g)$ moltiplica tutte le lunghezze per $\lvert g' \rvert$ e conserva gli angoli dove $g' \ne 0$.
2. Dimostra che $N \circ \mathbf{x}$, come applicazione di $(u, v)$, è conforme con fattore $2\lvert g' \rvert/(1 + \lvert g \rvert^2)$, e che $\mathbf{x}$ è conforme con fattore $\lambda$.
3. Ricava l'@eq:msf-gauss-conformal con $-K$ uguale al quadrato del rapporto dei due fattori.
4. Dimostra che $N$ inverte l'orientazione: la base $dN(\mathbf{x}_u)$, $dN(\mathbf{x}_v)$ del piano tangente ha orientazione opposta a $\mathbf{x}_u$, $\mathbf{x}_v$ rispetto a $N$.
:::

::: exercise exr:msf-associate-isometry {level=3}
Sia $\mathbf{x}$ una carta minima con coordinate isoterme su un disco aperto, con i numeri $\phi$ dell'@eq:msf-phi, e sia $\mathbf{x}_t$ la sua famiglia associata come nella @prop:msf-associate-family. Indica con $e$, $f$, $g$ i coefficienti della seconda forma fondamentale di $\mathbf{x}$, e con $e_t$, $f_t$, $g_t$ quelli di $\mathbf{x}_t$.

1. Dimostra che $\langle \partial_u \phi, N \rangle = e - if$, e che $g = -e$.
2. Concludi che $e_t - if_t = e^{it}(e - if)$. Per la superficie coniugata, $t = \pi/2$, dimostra che $e_{\pi/2} = f$ e $f_{\pi/2} = -e$.
3. Dimostra che le linee di curvatura di $\mathbf{x}$ sono le curve asintotiche della superficie coniugata, e viceversa.
4. Verifica la parte 3 per il catenoide e l'elicoide dell'@eq:ffm-family: quali curve dell'elicoide corrispondono ai meridiani e ai paralleli del catenoide?
:::

::: exercise exr:msf-lagrange-source {level=4 source=lagrange1760}
Leggi la parte dell'articolo di Lagrange del 1760 sulla superficie di area minima con dato bordo [@lagrange1760]. Lagrange scrive l'area come $\iint \sqrt{1 + p^2 + q^2} \, dx \, dy$ con $p = h_x$, $q = h_y$, $W = \sqrt{1 + p^2 + q^2}$, e trova la condizione per un'area critica come condizione su una forma differenziale.

1. Dimostra che la forma a divergenza $\partial_x (p/W) + \partial_y (q/W) = 0$ dell'@exr:msf-graph-equation dice che la forma $(q \, dx - p \, dy)/W$ è chiusa. Confronta con la condizione nel testo di Lagrange.
2. Lagrange trova solo piani. Dimostra che $h(x, y) = \arctan(y/x)$ sul semipiano $x > 0$ risolve l'@eq:msf-minimal-equation, e identifica il suo grafico.
3. Spiega perché $h$ non si estende a una soluzione su $\mathbb{R}^2$ senza l'origine, e confronta con il @thm:msf-bernstein.
:::

::: exercise exr:msf-meusnier-source {level=4 source=meusnier1785}
Meusnier dimostrò nel 1785 che il catenoide e l'elicoide sono superfici minime [@meusnier1785]. Il suo ragionamento per il catenoide usa il raggio di curvatura del profilo.

1. Per la catenaria $r = a\cosh(z/a)$, dimostra che il raggio di curvatura in un punto è uguale alla lunghezza del segmento della normale dal punto all'asse.
2. Spiega con il teorema di Meusnier perché la curvatura normale della superficie nella direzione del parallelo è l'inverso di questa lunghezza, e ricava $k_1 = -k_2$.
3. Sia $h(x, y) = F(r)$ con $r = \sqrt{x^2 + y^2}$. Dimostra che il grafico è minimo se e solo se $(rF'/\sqrt{1 + F'^2})' = 0$, e trova $F(r) = a\operatorname{arcosh}(r/a)$ per $r > a$.
:::

::: exercise exr:msf-douglas-source {level=4 source=douglas1931}
Douglas risolse il problema di Plateau nel 1931 minimizzando un funzionale più semplice dell'area [@douglas1931]. Per un'applicazione $\mathbf{x}$ del disco chiuso in $\mathbb{R}^3$, sia $D(\mathbf{x}) = \frac12 \iint (\lVert \mathbf{x}_u \rVert^2 + \lVert \mathbf{x}_v \rVert^2) \, du \, dv$.

1. Dimostra che $A(\mathbf{x}) \le D(\mathbf{x})$, con uguaglianza esattamente quando $E = G$ e $F = 0$ quasi ovunque.
2. Dimostra che $D(\mathbf{x} \circ m) = D(\mathbf{x})$ per ogni diffeomorfismo conforme $m$ del disco, mentre l'area è la stessa per tutti i diffeomorfismi.
3. Douglas fissa le immagini di tre punti della circonferenza. Spiega perché per l'invarianza della parte 2 serve una condizione di questo tipo, e perché le applicazioni che minimizzano $D$ sono isoterme se ogni superficie ha coordinate isoterme.
:::

::: exercise exr:msf-costa-source {level=4 source=costa1984}
Leggi l'articolo di Costa del 1984 [@costa1984], e la formula di Jorge e Meeks [@jorge1983]. Una superficie minima completa a curvatura totale finita è una superficie compatta $\overline M$ di genere $\gamma$ senza $r$ punti, le sue estremità. Ogni estremità ha una molteplicità $I_j \ge 1$, e $I_j = 1$ per un'estremità senza autointersezioni. Jorge e Meeks dimostrano
$$ \iint K \, dA = 2\pi \Big( 2 - 2\gamma - \sum_{j=1}^r (I_j + 1) \Big) . $$

1. Verifica la formula per il piano, il catenoide e la superficie di Enneper, la cui estremità ha molteplicità $3$.
2. Dimostra che una superficie senza autointersezioni ha curvatura totale $-4\pi(\gamma + r - 1)$, e trova il grado della sua applicazione di Gauss con la @sec:msf-gauss-map.
3. La superficie di Costa ha genere $1$ e tre estremità senza autointersezioni. Trova la sua curvatura totale e il grado della sua applicazione di Gauss.
:::

::: exercise exr:msf-relax-compute {level=3 compute=true}
Sia il telaio il grafico di $x^2 - y^2$ sul bordo del quadrato $[-1, 1]^2$.

1. Dimostra che la funzione armonica $x^2 - y^2$ ha questi valori al bordo, e che non risolve l'@eq:msf-minimal-equation.
2. Esegui `Relax` con $n = 16$, $32$ e $64$, partendo da $0$ all'interno, finché la variazione massima è minore di $10^{-10}$. Trova la massima differenza tra il risultato e $x^2 - y^2$, e dove si trova.
3. Usa le simmetrie del telaio per dimostrare che il grafico minimo ha $h(0, 0) = 0$ e $h(y, x) = -h(x, y)$.
4. La differenza della parte 2 converge al crescere di $n$? Che cosa dice il risultato sull'errore delle differenze?
:::

::: exercise exr:msf-lean {level=2 lean=true}
La dimostrazione del @thm:msf-catenoid verifica che la catenaria risolve $\rho\rho'' = 1 + \rho'^2$ con l'identità $\cosh^2 - \sinh^2 = 1$, che in Mathlib è `Real.cosh_sq_sub_sinh_sq`. Completa la dimostrazione dell'identità e della formula per $\rho'$.

```lean
example (a z : ℝ) (ha : a ≠ 0) :
    a * Real.cosh (z / a) * (Real.cosh (z / a) / a) = 1 + Real.sinh (z / a) ^ 2 ∧
    deriv (fun t => a * Real.cosh (t / a)) z = Real.sinh (z / a) := by
  sorry
```

La prima parte è $\rho\rho''$ scritta esplicitamente, poiché $\rho'' = \cosh(z/a)/a$. Mathlib ha anche funzioni armoniche come `InnerProductSpace.HarmonicOnNhd`. Che cosa servirebbe in più per enunciare il @thm:msf-harmonic in Mathlib?
:::

::: lean exr:msf-lean
:::
