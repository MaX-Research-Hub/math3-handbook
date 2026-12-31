---
title: Soluzioni
source: content/G3-curves-and-surfaces/03-regular-surfaces/solutions.md
source_hash: "e783cbf6"
translator: agent
reviewed_by: ""
---

## Verifica

::: answer chk:rsf-definition
1. L'applicazione $\mathbf{x}(u, v) = (u, v, 0)$ su $\mathbb{R}^2$ è liscia, la sua inversa è la restrizione della proiezione $(x, y, z) \mapsto (x, y)$, e $\mathbf{x}_u \times \mathbf{x}_v = \mathbf{e}_3 \ne \mathbf{0}$. Gli insiemi aperti di $\mathbb{R}^3$ che incontrano il piano nel disco unitario aperto sono gli insiemi aperti $V$ con $V \cap \{ z = 0 \} = \{ x^2 + y^2 < 1, \ z = 0 \}$, per esempio la palla unitaria aperta e il cilindro pieno $x^2 + y^2 < 1$.
2. Qui $1 - z = \frac95$, quindi $\pi_{\mathbf{n}}(\mathbf{p}) = (0, \frac13)$. Nell'@eq:rsf-stereo-inverse, $u = 0$ e $v = \frac13$ danno $u^2 + v^2 + 1 = \frac{10}{9}$ e $\frac{9}{10}(0, \frac23, -\frac89) = (0, \frac35, -\frac45)$.
3. $\mathbf{x}_u \times \mathbf{x}_v = (3u^2, 0, 0) \times (0, 1, 0) = (0, 0, 3u^2)$, che è $\mathbf{0}$ sulla retta $u = 0$. Quindi la condizione sul differenziale lì non vale. Il piano è comunque una superficie regolare, poiché la definizione richiede solo una carta attorno a ogni punto, e $(u, v, 0)$ è una carta.
:::

::: answer chk:rsf-graphs-levels
1. $\nabla F = (2x, 2y, 0)$ è $\mathbf{0}$ solo sull'asse $z$, dove $F = 0 \ne 1$. Quindi $1$ è un valore regolare e l'insieme di livello è il cilindro $x^2 + y^2 = 1$.
2. È il grafico $x = z^3$ sul piano $yz$, che è regolare per il @thm:rsf-graph dopo aver cambiato nome alle coordinate. È anche l'insieme di livello $F = 0$ di $F = x - z^3$, con $\nabla F = (1, 0, -3z^2) \ne \mathbf{0}$.
3. $\nabla F = 2(x, y, -z)$ è $\mathbf{0}$ solo nell'origine, dove $F = 0$. Quindi ogni $c \ne 0$ è un valore regolare. Per $c = 0$ il teorema non dice nulla, e l'insieme di livello è il cono della @prop:rsf-cone.
:::

::: answer chk:rsf-change-of-parameters
1. La carta dal polo sud ha inversa $\pi_{-\mathbf{n}}(x, y, z) = (x, y)/(1 + z)$. Per $\mathbf{p} = \pi_{\mathbf{n}}^{-1}(u, v)$ con $r^2 = u^2 + v^2 > 0$ si ottiene $1 + z = 2r^2/(r^2 + 1)$, quindi $\pi_{-\mathbf{n}}(\mathbf{p}) = \frac{(2u, 2v)}{r^2 + 1} \cdot \frac{r^2 + 1}{2r^2} = \frac{(u, v)}{r^2}$.
2. $f \circ \mathbf{x}(u, v) = (u^2 + v^2 - 1)/(u^2 + v^2 + 1)$, un rapporto di polinomi il cui denominatore è almeno $1$, quindi è liscia. In $\mathbf{n}$ la carta dal polo sud dà $(1 - r^2)/(1 + r^2)$, e anche questa è liscia.
3. La continuità rende $\boldsymbol{\varphi}^{-1}(\mathbf{y}(V))$ aperto in $S_1$. Quindi la rappresentazione locale è definita su un insieme aperto di $\mathbb{R}^2$, dove la regolarità ha un senso.
:::

::: answer chk:rsf-tangent-plane
1. Per $F = x^2 + y^2 - z^2$, $\nabla F(\mathbf{p}) = (2, 2, -2)$. Per il @cor:rsf-level-tangent, $T_{\mathbf{p}}S = \{ \mathbf{w} : w_1 + w_2 - w_3 = 0 \}$, e il piano tangente affine è $x + y - z = 1$.
2. $\boldsymbol{\varphi}$ è la restrizione dell'applicazione lineare $-I$, quindi $d\boldsymbol{\varphi}_{\mathbf{p}}(\mathbf{w}) = -\mathbf{w}$. Trasforma $T_{\mathbf{p}}S^2 = \mathbf{p}^\perp$ in $T_{-\mathbf{p}}S^2 = \mathbf{p}^\perp$ ed è invertibile. Per il @thm:rsf-inverse-function, $\boldsymbol{\varphi}$ è un diffeomorfismo locale in ogni punto. È anche un diffeomorfismo, poiché è l'inversa di se stessa.
3. La carta $\mathbf{x}(u, v) = (u, v, f(u, v))$ ha $\mathbf{x}_u = (1, 0, f_x)$ e $\mathbf{x}_v = (0, 1, f_y)$. Per il @thm:rsf-tangent-plane generano $T_{\mathbf{p}}S$.
:::

::: answer chk:rsf-orientation
1. $\mathbf{N}(x, y, z) = (x, y, 0)$. È continuo, ha lunghezza $1$ sul cilindro, ed è $\nabla F / \lVert \nabla F \rVert$ per $F = x^2 + y^2$.
2. $\mathbf{x}_u \times \mathbf{x}_v = (1, 0, f_u) \times (0, 1, f_v) = (-f_u, -f_v, 1)$. La sua terza coordinata è positiva, quindi la normale della carta punta verso l'alto.
3. Su un disco, che è connesso per archi, il segno in $\mathbf{N} = \pm\mathbf{N}_{\mathbf{x}}$ è lo stesso in tutti i punti. Su un insieme aperto con due componenti il segno può essere diverso nelle due, e scambiare $u$ e $v$ non le sistema tutte e due. Lo scambio manda comunque un disco in un disco.
:::

::: answer chk:rsf-gallery
1. La carta è $\mathbf{x}(u, v) = (\cos v\cos u, \ \cos v\sin u, \ \sin v)$ con $-\pi/2 < v < \pi/2$, così che $f > 0$. È l'@eq:rsf-spherical. I meridiani sono metà di circonferenze massime, dal polo sud al polo nord, esclusi i poli. I paralleli sono le circonferenze di latitudine costante, di raggio $\cos v$ all'altezza $\sin v$.
2. $\mathbf{x}_t = (1, -v\sin t, v\cos t)$ e $\mathbf{x}_v = (0, \cos t, \sin t)$, quindi $\mathbf{x}_t \times \mathbf{x}_v = (-v, -\sin t, \cos t)$. La sua lunghezza è $\sqrt{1 + v^2} \ge 1$, quindi la superficie è regolare ovunque.
3. Sia $\boldsymbol{\beta}(s) = A(\cos(s/A), \sin(s/A), 0)$ e $u = s/A$. Allora $\mathbf{N} = -(\cos u, \sin u, 0)$ e $\mathbf{B} = \mathbf{e}_3$, quindi l'@eq:rsf-tube dà $\big( (A - r\cos\theta)\cos u, \ (A - r\cos\theta)\sin u, \ r\sin\theta \big)$. Il cambio $\theta \mapsto \pi - \theta$ la trasforma nell'@eq:surf-torus con $a = r$, $R = A$ e $v = \theta$.
:::

::: answer chk:rsf-numeric
1. Il test non dice nulla tra i punti della griglia. La funzione $a$ può essere $0$ in un punto intermedio, e il test non dice neppure se la carta è iniettiva. Per dimostrarlo serve una stima delle derivate di $a$, oppure un calcolo a mano.
2. I dati danno l'errore $25.8/n^2$, per esempio $6.46 \cdot 10^{-4} \cdot 200^2 = 25.8$. È minore di $10^{-6}$ per $n > 5100$, cioè per circa $2n^2 \approx 5 \cdot 10^7$ celle. A questa dimensione anche gli errori di arrotondamento nella somma cominciano a contare.
:::

## Esercizi

::: solution exr:rsf-ellipsoid
1. $\mathbf{x}_u = (-a\cos v\sin u, \ b\cos v\cos u, \ 0)$ e $\mathbf{x}_v = (-a\sin v\cos u, \ -b\sin v\sin u, \ c\cos v)$. Il prodotto vettoriale ha coordinate $bc\cos^2 v\cos u$, $ac\cos^2 v\sin u$ e $ab\cos v\sin v$, che è il vettore dato. Su $U$ vale $\cos v > 0$. Le prime due coordinate del prodotto vettoriale sono tutte e due $0$ solo se $\cos v = 0$, quindi il prodotto vettoriale non è $\mathbf{0}$.
2. $L$ è lineare e invertibile e trasforma $S^2$ in $E$. Quindi $L \circ \mathbf{y}$ è liscia, il suo differenziale $L \circ d\mathbf{y}$ ha rango $2$ e la sua inversa $\mathbf{y}^{-1} \circ L^{-1}$ è continua. La sua immagine $L(\mathbf{y}(V))$ è aperta in $E$, poiché $L^{-1}$ è continua. Le due carte stereografiche composte con $L$ coprono $E$ privato di $(0, 0, c)$ e di $(0, 0, -c)$.
:::

::: solution exr:rsf-graph-tangent
$f(1, 1) = -2$, $f_x = 3x^2 - 3y^2 = 0$ e $f_y = -6xy = -6$ in $(1, 1)$. Il piano tangente è $z = -2 - 6(y - 1) = 4 - 6y$. Per il @chk:rsf-orientation la normale verso l'alto è $(-f_x, -f_y, 1) = (0, 6, 1)$, quindi le normali unitarie sono $\pm(0, 6, 1)/\sqrt{37}$. Nell'origine $f_x = f_y = 0$ e il piano tangente è $z = 0$. La superficie incontra questo piano nelle tre rette $x = 0$ e $x = \pm\sqrt3\,y$, poiché $f = x(x - \sqrt3 y)(x + \sqrt3 y)$.
:::

::: solution exr:rsf-level-normal
1. In $\mathbf{x}(u, v)$, $\rho = \sqrt{x^2 + y^2} = A + R\cos v > 0$ e $\rho - A = R\cos v$. Quindi $\nabla F = 2\big( (\rho - A)x/\rho, \ (\rho - A)y/\rho, \ z \big) = 2R(\cos v\cos u, \ \cos v\sin u, \ \sin v)$. La sua lunghezza è $2R \ne 0$, quindi $R^2$ è un valore regolare.
2. $\mathbf{x}_u = \rho\,(-\sin u, \cos u, 0)$ e $\mathbf{x}_v = R\,(-\sin v\cos u, \ -\sin v\sin u, \ \cos v)$. Il loro prodotto vettoriale è $R\rho\,(\cos v\cos u, \ \cos v\sin u, \ \sin v) = R(A + R\cos v)\,\nabla F/\lVert \nabla F \rVert$. Il fattore è positivo, quindi le due normali unitarie coincidono. Tutte e due puntano all'esterno rispetto alla circonferenza centrale.
:::

::: solution exr:rsf-cylinder
1. $\mathbf{x}_u \times \mathbf{x}_v = (-\sin u, \cos u, 0) \times (0, 0, 1) = (\cos u, \sin u, 0) \ne \mathbf{0}$. Il punto $(\cos u, \sin u)$ determina in modo univoco $u \in (0, 2\pi)$, quindi $\mathbf{x}$ è iniettiva. La sua immagine è $C$ privato della retta $\{ (1, 0, z) \}$, che è aperto in $C$ poiché la retta è chiusa. L'inversa è $(\theta(x, y), z)$ con la funzione angolo $\theta$ della @sec:rsf-definition, che è continua. La carta $\mathbf{y}$ è la stessa con il taglio lungo la retta $\{ (-1, 0, z) \}$. Le due immagini coprono $C$.
2. La parte comune è $C$ privato di tutte e due le rette. Per $u \in (0, \pi)$, $\mathbf{h}(u, v) = (u, v)$, e per $u \in (\pi, 2\pi)$, $\mathbf{h}(u, v) = (u - 2\pi, v)$. In tutti e due i pezzi $D\mathbf{h} = I$, con determinante $1$.
3. $\mathbf{N}_{\mathbf{x}} = (\cos u, \sin u, 0) = (x, y, 0)$, che è la normale $\nabla F/\lVert \nabla F \rVert$ di $F = x^2 + y^2$ dal @chk:rsf-orientation. L'atlante $\{ \mathbf{x}, \mathbf{y} \}$ ha la proprietà del @thm:rsf-orientable-atlas, benché la parte comune non sia connessa per archi.
:::

::: solution exr:rsf-cone-tangent
1. $\mathbf{x}_t = v\,\mathbf{w}'$ e $\mathbf{x}_v = \mathbf{w}$, quindi $\mathbf{x}_t \times \mathbf{x}_v = v\,\mathbf{w}' \times \mathbf{w} \ne \mathbf{0}$ per $v > 0$. Il piano tangente in $\mathbf{x}(t, v)$ è generato da $\mathbf{w}(t)$ e $\mathbf{w}'(t)$, che non dipendono da $v$.
2. $\mathbf{p} - \mathbf{a} = v\,\mathbf{w}(t)$ appartiene a $T_{\mathbf{p}}S$, quindi $\mathbf{a} = \mathbf{p} - v\,\mathbf{w}(t)$ appartiene a $\mathbf{p} + T_{\mathbf{p}}S$.
3. Con $\mathbf{a} = \mathbf{0}$ e $\mathbf{w}(t) = (\cos t, \sin t, 1)$, si ottiene $\mathbf{w} \times \mathbf{w}' = (-\cos t, -\sin t, 1) \ne \mathbf{0}$. Per $F = x^2 + y^2 - z^2$, $\nabla F(\mathbf{p}) = 2(x, y, -z)$, e il piano tangente affine è $(\mathbf{q} - \mathbf{p}) \cdot (x, y, -z) = 0$. Il punto $\mathbf{q} = \mathbf{0}$ dà $-(x^2 + y^2 - z^2) = 0$, quindi appartiene al piano. Lungo la retta generatrice, $\nabla F(\lambda\mathbf{p}) = \lambda\nabla F(\mathbf{p})$ per $\lambda > 0$, quindi il piano è lo stesso.
:::

::: solution exr:rsf-saddle-ruled
1. $(a + sd_1)(b + sd_2) = ab + sd_3$ per ogni $s$ significa $d_1d_2 = 0$ e $d_3 = ad_2 + bd_1$. A meno di un fattore le soluzioni sono $(1, 0, b)$ e $(0, 1, a)$. Quindi per ogni punto passano esattamente due rette.
2. $\mathbf{x}(t, v) = (t, 0, 0) + v\,(0, 1, t) = (t, v, tv)$. Qui $\boldsymbol{\alpha}' \times \mathbf{w} = (0, -t, 1)$ e $\mathbf{w}' \times \mathbf{w} = (-1, 0, 0)$, quindi l'@eq:rsf-ruled-normal è $(-v, -t, 1) \ne \mathbf{0}$. La seconda famiglia è $(0, t, 0) + v\,(1, 0, t) = (v, t, tv)$, con $\boldsymbol{\alpha}' \times \mathbf{w} + v\,\mathbf{w}' \times \mathbf{w} = (t, v, -1) \ne \mathbf{0}$.
:::

::: solution exr:rsf-helix-tube
Sia $c^2 = a^2 + b^2$. Allora $\boldsymbol{\beta}' \times \boldsymbol{\beta}'' = (ab\sin t, -ab\cos t, a^2)$ ha lunghezza $ac$, e $\det(\boldsymbol{\beta}', \boldsymbol{\beta}'', \boldsymbol{\beta}''') = a^2 b$. Quindi $\kappa = ac/c^3 = a/c^2$ e $\tau = a^2b/(ac)^2 = b/c^2$. Per l'@eq:rsf-tube-normal il tubo è regolare in ogni punto quando $r\kappa\cos\theta \ne 1$ per ogni $\theta$. Questo vale esattamente quando $r\kappa < 1$, cioè per $r < (a^2 + b^2)/a$. Con $b = 0$ l'elica è la circonferenza di raggio $a$, e la condizione $r < a$ è quella del toro nel @chk:rsf-gallery. Il tubo può comunque incontrare se stesso, per esempio quando $r$ è grande rispetto alla distanza $2\pi\lvert b \rvert$ tra due spire.
:::

::: solution exr:rsf-torus-height
1. $h \circ \mathbf{x} = (A + R\cos v)\cos u$, con $\partial_u = -(A + R\cos v)\sin u$ e $\partial_v = -R\sin v\cos u$. Per la @prop:rsf-differential, $dh_{\mathbf{p}} = 0$ esattamente quando tutti e due sono $0$. Poiché $A + R\cos v > 0$, vale $\sin u = 0$, quindi $\cos u = \pm 1$ e $\sin v = 0$. I quattro punti hanno $u, v \in \{ 0, \pi \}$. La carta con $u \in (0, 2\pi)$ esclude $u = 0$, ma la stessa formula vale nella carta con $u \in (-\pi, \pi)$.
2. $dh_{\mathbf{p}}(\mathbf{w}) = w_1$ è $0$ su $T_{\mathbf{p}}S$ esattamente quando $T_{\mathbf{p}}S = \mathbf{e}_1^\perp$, cioè quando $\mathbf{N} = \pm\mathbf{e}_1$. I quattro punti sono $(\pm(A + R), 0, 0)$ e $(\pm(A - R), 0, 0)$, con $h = \pm(A + R)$ e $\pm(A - R)$. Il valore massimo è $A + R$ e il valore minimo è $-(A + R)$. In $(A - R, 0, 0)$, $h = (A - R)\cos u$ lungo il parallelo ha un massimo e $h = A + R\cos v$ lungo il meridiano ha un minimo, quindi non si tratta di un estremo. Lo stesso vale in $(-(A - R), 0, 0)$.
:::

::: solution exr:rsf-stereo-diffeo
1. Prendiamo la carta $\mathbf{x}$ dell'@eq:rsf-stereo-inverse su $S^2 \setminus \{\mathbf{n}\}$ e la carta $(u, v) \mapsto (u, v, 0)$ di $P$. In queste carte sia $\pi_{\mathbf{n}}$ sia la sua inversa hanno rappresentazione locale $(u, v) \mapsto (u, v)$, che è liscia. Quindi $\pi_{\mathbf{n}}$ è un diffeomorfismo.
2. $T_{\mathbf{s}}S^2 = \mathbf{s}^\perp$ è il piano $z = 0$. Sia $\boldsymbol{\alpha}$ una curva su $S^2$ con $\boldsymbol{\alpha}(0) = \mathbf{s}$ e $\boldsymbol{\alpha}'(0) = \mathbf{w}$. Allora $\pi_{\mathbf{n}} \circ \boldsymbol{\alpha} = (\alpha_1, \alpha_2)/(1 - \alpha_3)$. Poiché $\alpha_1(0) = \alpha_2(0) = 0$ e $\alpha_3(0) = -1$, la derivata in $0$ è $(w_1, w_2)/2$. Per l'@eq:rsf-stereo-metric, $\mathbf{x}_u = (2, 0, 0)$ e $\mathbf{x}_v = (0, 2, 0)$ in $(0, 0)$. Quindi $d\mathbf{x}_{\mathbf{0}}$ moltiplica per $2$, e la sua inversa $d(\pi_{\mathbf{n}})_{\mathbf{s}}$ divide per $2$.
:::

::: solution exr:rsf-enneper
1. $\mathbf{x}_u = (1 - u^2 + v^2, \ 2uv, \ 2u)$ e $\mathbf{x}_v = (2uv, \ 1 - v^2 + u^2, \ -2v)$. Allora $\mathbf{x}_u \cdot \mathbf{x}_v = 2uv(1 - u^2 + v^2) + 2uv(1 - v^2 + u^2) - 4uv = 0$. Poi $(1 - u^2 + v^2)^2 + 4u^2v^2 = (1 + u^2 + v^2)^2 - 4u^2$, quindi $\lVert \mathbf{x}_u \rVert^2 = (1 + u^2 + v^2)^2$, e per $\mathbf{x}_v$ vale lo stesso con $u$ e $v$ scambiati. L'elemento di area è $\lVert \mathbf{x}_u \rVert\,\lVert \mathbf{x}_v \rVert = (1 + u^2 + v^2)^2$.
2. L'applicazione $(u, v) \mapsto (-u, v)$ cambia il segno della prima coordinata $u(1 - u^2/3 + v^2)$ e lascia invariate le altre due. La prima coordinata è $0$ quando $u^2 = 3(1 + v^2)$ e allora $(u, v) \ne (-u, v)$ hanno la stessa immagine. Questi punti hanno $u^2 + v^2 = 3 + 4v^2$, che è vicino a $3$ per $v$ piccolo. Per $v = 0$ i punti $(\pm\sqrt3, 0)$ vengono tutti e due mandati in $(0, 0, 3)$.
3. I valori sono circa $0.51$, $0.47$, $0.12$, $0.013$ e $0.003$. Il valore crolla tra $s = 1.7$ e $s = 1.75$. Il quadrato contiene la coppia $(\pm\sqrt3, 0)$ appena $s \ge \sqrt3 \approx 1.732$. Per $s = 1.7$ la distanza minima è quella delle immagini di $(\pm 1.7, 0)$, che è $2(1.7 - 1.7^3/3) \approx 0.12$. I valori sopra $\sqrt3$ non sono $0$, poiché la griglia non contiene esattamente le coppie.
:::

::: solution exr:rsf-lean
Il denominatore è positivo, `field_simp` lo elimina e `ring` verifica $(2u)^2 + (2v)^2 + (r^2 - 1)^2 = (r^2 + 1)^2$. Per la seconda parte, il primo membro meno $1$ è $(1 + w^2)(\sin^2 t + \cos^2 t - 1)$, che `linear_combination` verifica con l'identità `Real.sin_sq_add_cos_sq`.

```lean
example (u v : ℝ) :
    (2 * u / (u ^ 2 + v ^ 2 + 1)) ^ 2 + (2 * v / (u ^ 2 + v ^ 2 + 1)) ^ 2
      + ((u ^ 2 + v ^ 2 - 1) / (u ^ 2 + v ^ 2 + 1)) ^ 2 = 1 ∧
    ∀ t w : ℝ, (Real.cos t - w * Real.sin t) ^ 2 + (Real.sin t + w * Real.cos t) ^ 2 - w ^ 2 = 1 := by
  constructor
  · have hd : u ^ 2 + v ^ 2 + 1 ≠ 0 := by positivity
    field_simp
    ring
  · intro t w
    linear_combination (1 + w ^ 2) * Real.sin_sq_add_cos_sq t
```

Il punto è $\boldsymbol{\alpha}(t) + w\,(\boldsymbol{\alpha}'(t) + \mathbf{e}_3)$, quindi la retta con $t$ fisso è la retta della @prop:rsf-hyperboloid-ruled con segno $+$.
:::

::: solution exr:rsf-two-orientations
1. Sia $\mathbf{M}$ un campo di normali unitarie. In ogni punto $\mathbf{M}(\mathbf{p})$ e $\mathbf{N}(\mathbf{p})$ sono versori sulla retta $(T_{\mathbf{p}}S)^\perp$, quindi $\mathbf{M} \cdot \mathbf{N} = \pm 1$. Questa funzione è continua sull'insieme connesso per archi $S$, quindi per la @prop:path-connected-ivt è costante. Quindi $\mathbf{M} = \mathbf{N}$ oppure $\mathbf{M} = -\mathbf{N}$.
2. I due emisferi aperti sono connessi per archi e su ognuno la normale è $\mathbf{p}$ o $-\mathbf{p}$, per la parte 1. Le scelte sono libere, quindi ci sono quattro possibilità.
:::

::: solution exr:rsf-abs-not-regular
Supponiamo che $S$ sia regolare. Per la @prop:rsf-local-graph esiste un insieme aperto $V \ni \mathbf{0}$ tale che $V \cap S$ è un grafico su un insieme aperto $D$ di un piano di coordinate.

- Sopra il piano $xy$: per $(x, y)$ piccoli l'unico punto di $S$ sopra $(x, y)$ è $(x, y, \lvert x \rvert)$, e sta in $V$. Quindi $f(x, y) = \lvert x \rvert$ vicino a $(0, 0)$, che non ha derivata parziale rispetto a $x$ in $(0, 0)$.
- Sopra il piano $xz$: i punti $(0, y, 0)$ con $y$ piccolo stanno in $V \cap S$ e stanno tutti sopra $(0, 0)$.
- Sopra il piano $yz$: i punti $(\varepsilon, 0, \varepsilon)$ e $(-\varepsilon, 0, \varepsilon)$ stanno in $V \cap S$ per $\varepsilon > 0$ piccolo, e tutti e due stanno sopra $(0, \varepsilon)$.

Ogni caso è impossibile, quindi $S$ non è una superficie regolare.
:::

::: solution exr:rsf-compact-normals
La funzione $h(\mathbf{p}) = \mathbf{p} \cdot \mathbf{w}$ è continua sull'insieme compatto $S$, quindi ha un valore massimo in un punto $\mathbf{p}$. Sia $\boldsymbol{\alpha}$ una curva su $S$ con $\boldsymbol{\alpha}(0) = \mathbf{p}$. Allora $h \circ \boldsymbol{\alpha}$ ha un massimo in $0$, quindi $\boldsymbol{\alpha}'(0) \cdot \mathbf{w} = 0$, come nell'@ex:rsf-height. Quindi $T_{\mathbf{p}}S \subseteq \mathbf{w}^\perp$ e, poiché sono tutti e due piani, coincidono. Allora $\mathbf{w}$ è ortogonale a $T_{\mathbf{p}}S$, quindi è una normale di $S$ in $\mathbf{p}$.
:::

::: solution exr:rsf-mobius-surface
1. Poniamo $c = \cos\frac{u}{2}$, $s = \sin\frac{u}{2}$, $\rho = 2 + vc$ e usiamo la base ortonormale $\mathbf{e}_r = (\cos u, \sin u, 0)$, $\mathbf{e}_\theta = (-\sin u, \cos u, 0)$, $\mathbf{e}_3$. Allora $\mathbf{r}_u = -\frac{v}{2}s\,\mathbf{e}_r + \rho\,\mathbf{e}_\theta + \frac{v}{2}c\,\mathbf{e}_3$ e $\mathbf{r}_v = c\,\mathbf{e}_r + s\,\mathbf{e}_3$. Il loro prodotto vettoriale è $\rho s\,\mathbf{e}_r + \frac{v}{2}\,\mathbf{e}_\theta - \rho c\,\mathbf{e}_3$, di lunghezza $\sqrt{\rho^2 + v^2/4} \ge \rho \ge 2 - \frac12$.
2. Un punto di $M$ con $y = 0$ e $x > 0$ ha $\sin u = 0$ e $\cos u = 1$, quindi è $\mathbf{r}(0, v)$. Quindi l'immagine di $\mathbf{x}$ è $M$ privata dei suoi punti nel semipiano chiuso $\{ y = 0, \ x \ge 0 \}$, che è aperto in $M$. Per $\mathbf{q} = \mathbf{r}(u, v)$ vale $(x, y) = \rho\,(\cos u, \sin u)$ con $\rho > 0$, quindi $u \in (0, 2\pi)$ è l'angolo di $(x, y)$. Allora $\rho = \sqrt{x^2 + y^2}$, $\rho - 2 = vc$ e $z = vs$, da cui $v = (\rho - 2)\cos\frac{u}{2} + z\sin\frac{u}{2}$. Tutte e due sono funzioni continue di $\mathbf{q}$. La carta $\mathbf{y}$ è la stessa con il taglio lungo il segmento $\mathbf{r}(\pi, v) = (-2, 0, v)$.
3. Per le parti 1 e 2, $\mathbf{x}$ e $\mathbf{y}$ sono carte. Ogni punto di $M$ è $\mathbf{r}(u, v)$ con $0 \le u < 2\pi$, quindi appartiene all'immagine di $\mathbf{x}$, oppure di $\mathbf{y}$ quando $u = 0$.
:::

::: solution exr:rsf-gauss-tangent
L'Articolo 3 dice che una superficie ha curvatura continua in un punto $A$ quando le rette da $A$ ai punti vicini della superficie tendono tutte a un unico piano, il piano tangente. Gauss esclude i punti in cui questo non avviene, «come accade, per esempio, al vertice di un cono», e osserva che i suoi metodi danno lì soluzioni indeterminate. La @prop:rsf-cone dimostra che il cono non è regolare nel suo vertice, e lì $\nabla F = \mathbf{0}$, quindi i suoi $P$, $Q$, $R$ sono tutti zero.

L'Articolo 4 prende la normale con coseni direttori $X$, $Y$, $Z$, e trova $X\,dx + Y\,dy + Z\,dz = 0$ per ogni direzione sulla superficie. Questo è $T_{\mathbf{p}}S = \mathbf{N}^\perp$. Il suo primo metodo è un'equazione $W = 0$, con la normale $\pm(P, Q, R)/\sqrt{P^2 + Q^2 + R^2}$ per $dW = P\,dx + Q\,dy + R\,dz$. Questo è il @thm:rsf-level-set e il @cor:rsf-level-tangent. Il suo secondo metodo dà $x$, $y$, $z$ come funzioni di $p$ e $q$, con $dx = a\,dp + a'\,dq$ e così via. La normale è proporzionale a $(bc' - cb', \ ca' - ac', \ ab' - ba') = \mathbf{x}_p \times \mathbf{x}_q$, come nell'@eq:rsf-unit-normal. Il suo terzo metodo è un grafico $z(x, y)$ con $dz = t\,dx + u\,dy$, come nel @thm:rsf-graph, con la normale $\pm(-t, -u, 1)/\sqrt{1 + t^2 + u^2}$. È un caso particolare del primo metodo con $W = z - z(x, y)$, e del secondo con $p = x$ e $q = y$. Tutti e due danno il vettore $(-t, -u, 1)$. Gauss non chiede che l'applicazione sia iniettiva, come fa la @def:rsf-regular-surface.
:::

::: solution exr:rsf-gauss-orientation
Nell'Articolo 2 (VII) il determinante $\Delta$ di tre versori $L$, $L'$, $L''$ è positivo quando si susseguono nello stesso ordine degli assi $(1)$, $(2)$, $(3)$, e negativo per l'ordine opposto. Allora $\pm\Delta/6$ è il volume della piramide che determinano con il centro. Nell'Articolo 5 Gauss chiama le due regioni della superficie regione esterna e regione interna, e prende la normale verso l'esterno.

- Primo modo: se $W$ è positiva verso l'esterno, la normale esterna è $+(P, Q, R)/\sqrt{P^2 + Q^2 + R^2}$. La regola non cambia finché $P$, $Q$, $R$ non si annullano insieme, per continuità. Questa è la @prop:rsf-level-orientable per un valore regolare.
- Secondo modo: prendi la prima soluzione quando la retta $p$, la retta $q$ e la normale esterna si dispongono come gli assi $x$, $y$, $z$, cioè quando $\det(\mathbf{x}_p, \mathbf{x}_q, \mathbf{N}) > 0$. Poiché $\det(\mathbf{x}_p, \mathbf{x}_q, \mathbf{N}) = (\mathbf{x}_p \times \mathbf{x}_q) \cdot \mathbf{N}$, questo significa che $\mathbf{N}$ è la normale della carta @eq:rsf-chart-normal.
- Terzo modo: prendi la prima soluzione quando un aumento di $z$ porta all'esterno.

Nell'Articolo 6 la misura di curvatura è positiva quando una piccola figura sulla superficie e la sua immagine sulla sfera stanno nella stessa posizione, e negativa quando stanno in posizioni opposte. Gauss osserva che questo «può valere solo se su ogni superficie scegliamo una faccia definita», la faccia dalla quale si traccia la normale. Con le nostre parole, il segno richiede un'orientazione, almeno vicino al punto. Aggiunge che il segno non cambia quando la figura e la normale si spostano tutte e due sull'altra faccia. Il Capitolo 6 dimostra questo con il determinante dell'operatore di forma.
:::
