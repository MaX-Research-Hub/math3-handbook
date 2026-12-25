---
title: Soluzioni
source: content/S23-vectors-and-complex-numbers/04-lines/solutions.md
source_hash: "2f72287f"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:vector-equation
1. $\mathbf{r} = (1, -2) + t(3, 5)$. Il valore $t = -1$ dà $(-2, -7)$.
2. Con la direzione $(2, 0) - (0, 4) = (2, -4)$: $x = 2t$ e $y = 4 - 4t$. Il punto $(1, 2)$ ha $t = \tfrac{1}{2}$.
3. Sì. $(-2, 2) = -2(1, -1)$ e $(3, -1) = (1, 1) + 2(1, -1)$, quindi si applica la @prop:line-same-line.
4. $2\sqrt{5} \approx 4.47$ km, poiché $t$ varia da 0 a 2 e $\lVert \mathbf{d} \rVert = \sqrt{5}$.
:::

::: answer chk:normal-vector
1. Un vettore normale è $(5, -2)$ e un vettore direzione è $(2, 5)$.
2. Un vettore normale è $(3, -1)$ e $c = (3, -1) \cdot (2, -1) = 7$. Quindi la retta è $3x - y = 7$.
3. Parallele. La seconda retta ha vettore normale $(3, -2)$ e quindi direzione $(2, 3)$. Il punto $(0, 0)$ non appartiene alla seconda retta, quindi le rette sono diverse.
4. Direzioni $(1, 1)$ e $(1, 0)$: $\cos\theta = 1 / \sqrt{2}$, quindi $\theta = 45^\circ$.
:::

::: answer chk:intersections
1. $t = 4 - s$ e $t = s$, quindi $t = s = 2$ e il punto è $(2, 2)$.
2. No. Le direzioni sono parallele, poiché $(-4, 2) = -2(2, -1)$. Il punto $(0, 3)$ non appartiene alla prima retta: $x = 0$ richiede $t = -\tfrac{1}{2}$ e allora $y = \tfrac{1}{2}$.
3. Sostituisci $x = t$ e $y = 2 + t$ nell'equazione: $t + 6 + 3t = 10$, quindi $t = 1$ e il punto è $(1, 3)$.
:::

::: answer chk:distance
1. $|4 \cdot 2 - 3 \cdot 3 - 5| / 5 = 6/5$.
2. $t_0 = (1, 2) \cdot (0, 5) / 5 = 2$, quindi $F = (2, 4)$. Verifica: $(0, 5) - (2, 4) = (-2, 1)$ è perpendicolare a $(1, 2)$.
3. $P$ appartiene alla retta.
:::

## Esercizi

::: solution exr:line-points-on
(a) $(2, -1)$, $(5, 1)$ e $(-4, -5)$.

(b) $(8, 3)$: da $2 + 3t = 8$ si ottiene $t = 2$ e poi $-1 + 2 \cdot 2 = 3$. Quindi $(8, 3)$ appartiene a $\ell$. $(5, 2)$: da $2 + 3t = 5$ si ottiene $t = 1$ e poi $y = 1 \ne 2$. Quindi $(5, 2)$ non appartiene a $\ell$.
:::

::: solution exr:line-through-two
$\mathbf{b} - \mathbf{a} = (2, -6)$, quindi $\mathbf{r} = (1, 4) + t(2, -6)$, cioè $x = 1 + 2t$ e $y = 4 - 6t$. Il punto medio ha $t = \tfrac{1}{2}$; è $(2, 1)$. Il valore $t = 2$ dà $(5, -8)$.
:::

::: solution exr:line-normal-read
Un vettore normale è $(2, -5)$. Un vettore direzione è $(5, 2)$, poiché $(2, -5) \cdot (5, 2) = 0$. Il punto $(1, -1)$ appartiene alla retta, poiché $2 + 5 = 7$. Quindi $\mathbf{r} = (1, -1) + t(5, 2)$. Anche altre risposte sono corrette, per la @prop:line-same-line.
:::

::: solution exr:line-to-normal-form
(a) Un vettore normale è $(1, 3)$ e $c = (1, 3) \cdot (1, 2) = 7$: la retta è $x + 3y = 7$.

(b) Un vettore normale è $(4, -1)$ e $c = (4, -1) \cdot (0, -2) = 2$: la retta è $4x - y = 2$.
:::

::: solution exr:line-parallel-perp
Vettori direzione: $\ell_1$ ha $(2, 3)$; $\ell_2$ ha vettore normale $(3, -2)$, quindi direzione $(2, 3)$; $\ell_3$ ha $(-3, 2)$; $\ell_4$ ha vettore normale $(2, 3)$, quindi direzione $(-3, 2)$. Quindi $\ell_1$ e $\ell_2$ sono parallele, e $\ell_3$ e $\ell_4$ sono parallele. Poiché $(2, 3) \cdot (-3, 2) = 0$, ciascuna tra $\ell_1$ e $\ell_2$ è perpendicolare a ciascuna tra $\ell_3$ e $\ell_4$. Nessuna coppia di rette coincide: $(0, 1)$ non appartiene a $\ell_2$ e $(4, 0)$ non appartiene a $\ell_4$.
:::

::: solution exr:line-distance-compute
(a) $|5 - 24 - 6| / \sqrt{25 + 144} = 25 / 13$.

(b) $|0 + 0 - 4| / \sqrt{2} = 4 / \sqrt{2} = 2\sqrt{2}$.
:::

::: solution exr:line-meet-compute
Le equazioni sono $1 + t = s$ e $2t = 5 - s$. Allora $2t = 5 - 1 - t$, quindi $t = \tfrac{4}{3}$ e $s = \tfrac{7}{3}$. Il punto è $(1, 0) + \tfrac{4}{3}(1, 2) = (\tfrac{7}{3}, \tfrac{8}{3})$. Verifica: $(0, 5) + \tfrac{7}{3}(1, -1) = (\tfrac{7}{3}, \tfrac{8}{3})$.
:::

::: solution exr:line-same-or-not
(a) La direzione $(-4, 2) = -2(2, -1)$ è parallela e $(5, -1) = (1, 1) + 2(2, -1)$ appartiene a $\ell$. Per la @prop:line-same-line, questa è $\ell$.

(b) La direzione è parallela. Il punto $(3, 1)$ non appartiene a $\ell$: $x = 3$ richiede $t = 1$ e allora $y = 0$. Quindi la retta è parallela a $\ell$ e distinta.

(c) Le direzioni $(2, -1)$ e $(1, 1)$ non sono parallele, quindi le rette si incontrano in un punto. Da $1 + 2t = 3 + s$ e $1 - t = 1 + s$ si ottiene $s = -t$ e $t = \tfrac{2}{3}$. Il punto è $(\tfrac{7}{3}, \tfrac{1}{3})$.
:::

::: solution exr:line-angle-compute
Siano $\mathbf{n}$ e $\mathbf{m}$ i vettori normali delle due rette. Allora $\mathbf{d} = (-n_2, n_1)$ e $\mathbf{e} = (-m_2, m_1)$ sono vettori direzione, con $\lVert \mathbf{d} \rVert = \lVert \mathbf{n} \rVert$, $\lVert \mathbf{e} \rVert = \lVert \mathbf{m} \rVert$ e $\mathbf{d} \cdot \mathbf{e} = n_2 m_2 + n_1 m_1 = \mathbf{n} \cdot \mathbf{m}$. Quindi l'@eq:line-angle dà lo stesso $\cos\theta$ con i vettori normali e con le direzioni.

Per le due rette, $\mathbf{n} = (1, -2)$ e $\mathbf{m} = (3, 1)$, quindi $\cos\theta = |3 - 2| / (\sqrt{5}\,\sqrt{10}) = 1 / \sqrt{50} \approx 0.141$ e $\theta \approx 81.9^\circ$.
:::

::: solution exr:line-ship-speed
(a) Alle 14:30, $t = 2.5$: $(2, -1) + 2.5(3, 4) = (9.5, 9)$.

(b) $\lVert (3, 4) \rVert = 5$, quindi 5 km/h.

(c) $-1 + 4t = 11$ dà $t = 3$, quindi alle 15:00, nel punto $(11, 11)$.

(d) Il versore $\tfrac{1}{5}(3, 4) = (0.6, 0.8)$ dà $\mathbf{r} = (2, -1) + s(0.6, 0.8)$, dove $s$ è la distanza in km dalla partenza.
:::

::: solution exr:line-foot-compute
Qui $\mathbf{p} - \mathbf{a} = (5, -1)$ e $\mathbf{d} = (1, 1)$, quindi $t_0 = 4 / 2 = 2$ e $F = (2, 3)$. Allora $\overrightarrow{FP} = (3, -3)$, che è perpendicolare a $(1, 1)$, e $PF = \sqrt{18} = 3\sqrt{2}$. Con la formula: un vettore normale è $(1, -1)$ e $c = (1, -1) \cdot (0, 1) = -1$, quindi la retta è $x - y = -1$. La distanza è $|5 - 0 + 1| / \sqrt{2} = 6 / \sqrt{2} = 3\sqrt{2}$.
:::

::: solution exr:line-parallel-distance
(a) Il punto $(2, -1)$ appartiene alla prima retta, poiché $6 - 4 = 2$. La sua distanza dalla seconda retta è $|6 - 4 - 17| / 5 = 3$.

(b) Sia $P$ un punto della prima retta, quindi $\mathbf{n} \cdot \mathbf{p} = c_1$. Per il @thm:distance-point-line, la sua distanza dalla seconda retta è $|\mathbf{n} \cdot \mathbf{p} - c_2| / \lVert \mathbf{n} \rVert = |c_1 - c_2| / \lVert \mathbf{n} \rVert$, la stessa per ogni punto $P$.
:::

::: solution exr:line-reflect
La retta $x - y = -1$ è quella dell'@exr:line-foot-compute, quindi il piede da $P$ è $F = (2, 3)$. Allora $\overrightarrow{FP} = (3, -3)$, e $\mathbf{p}' = \mathbf{f} - (3, -3) = (-1, 6)$. Verifica: $-1 - 6 = -7$, quindi $P'$ si trova a distanza $|-7 + 1| / \sqrt{2} = 3\sqrt{2}$ dall'altro lato.
:::

::: hint exr:line-two-ships
Per il punto (a), usa due parametri diversi per le due rotte. Per il punto (c), considera il vettore dalla nave 1 alla nave 2 al tempo $t$. È $\mathbf{w}_0 + t\mathbf{v}$ per due vettori fissi, quindi il suo estremo descrive una retta, e ti serve il punto di quella retta più vicino all'origine.
:::

::: solution exr:line-two-ships
(a) Risolvi $(3t, t) = (6 + s, -2 + 3s)$. La seconda componente dà $t = -2 + 3s$ e la prima dà $3(-2 + 3s) = 6 + s$, quindi $s = \tfrac{3}{2}$ e $t = \tfrac{5}{2}$. Le rotte si incrociano in $(7.5, 2.5)$.

(b) No. La nave 1 arriva all'incrocio alle 14:30 e la nave 2 alle 13:30.

(c) Il vettore dalla nave 1 alla nave 2 è $(6, -2) + t(-2, 2)$. Per la @prop:line-foot con $\mathbf{a} = (6, -2)$, $\mathbf{d} = (-2, 2)$ e $\mathbf{p} = \mathbf{0}$, il tempo della distanza minima è $t_0 = (-2, 2) \cdot (-6, 2) / 8 = 16/8 = 2$. Alle 14:00 le navi si trovano in $(6, 2)$ e $(8, 4)$, alla distanza $\lVert (2, 2) \rVert = 2\sqrt{2} \approx 2.83$ km.
:::

::: hint exr:line-bisectors
Scrivi l'asse $x$ come $0x + 1y = 0$ e uguaglia le due distanze del @thm:distance-point-line. Un'equazione $|u| = |v|$ significa $u = v$ oppure $u = -v$.
:::

::: solution exr:line-bisectors
Un punto $(x, y)$ ha distanza $|3x + 4y - 12| / 5$ dalla prima retta e $|y|$ dall'asse $x$. Le due distanze sono uguali quando $3x + 4y - 12 = 5y$ oppure $3x + 4y - 12 = -5y$, cioè sulla retta $3x - y = 12$ oppure sulla retta $x + 3y = 4$. I vettori normali $(3, -1)$ e $(1, 3)$ hanno prodotto scalare $3 - 3 = 0$, quindi le due rette sono perpendicolari. Si incontrano in $(4, 0)$, dove si incontrano le due rette date.
:::

::: hint exr:line-triangle-area
Per il punto (b), la retta $AB$ ha vettore normale $(u_2, -u_1)$. Usa l'@eq:distance-point-line nella forma $|\mathbf{n} \cdot (\mathbf{c} - \mathbf{a})| / \lVert \mathbf{n} \rVert$.
:::

::: solution exr:line-triangle-area
(a) $\overrightarrow{AB} = (4, 1)$, quindi $AB = \sqrt{17}$. Un vettore normale della retta $AB$ è $(1, -4)$ e $c = 1 - 4 = -3$, quindi la retta è $x - 4y = -3$. La distanza da $C$ è $|2 - 24 + 3| / \sqrt{17} = 19 / \sqrt{17}$. L'area è $\tfrac{1}{2} \sqrt{17} \cdot 19 / \sqrt{17} = \tfrac{19}{2}$.

(b) Con $\mathbf{n} = (u_2, -u_1)$, che ha $\lVert \mathbf{n} \rVert = \lVert \overrightarrow{AB} \rVert$, l'altezza da $C$ è $|u_2 v_1 - u_1 v_2| / \lVert \overrightarrow{AB} \rVert$. L'area è metà della base per l'altezza, $\tfrac{1}{2}|u_1 v_2 - u_2 v_1|$. Per il punto (a), $u = (4, 1)$ e $v = (1, 5)$ danno $\tfrac{1}{2}|20 - 1| = \tfrac{19}{2}$.
:::

::: hint exr:line-sides
Il segmento $PQ$ è $\mathbf{r} = \mathbf{p} + t(\mathbf{q} - \mathbf{p})$ con $0 \le t \le 1$. Dimostra che $g(t) = \mathbf{n} \cdot \mathbf{r} - c$ è uguale a $(1 - t)g(0) + t\,g(1)$.
:::

::: solution exr:line-sides
Con il suggerimento, $g(t) = \mathbf{n} \cdot \mathbf{p} - c + t\,\mathbf{n} \cdot (\mathbf{q} - \mathbf{p}) = (1 - t)g(0) + t\,g(1)$, dove $g(0) = \mathbf{n} \cdot \mathbf{p} - c$ e $g(1) = \mathbf{n} \cdot \mathbf{q} - c$. Nessuno dei due è 0, poiché $P$ e $Q$ non appartengono a $\ell$. Se hanno lo stesso segno, allora per $0 \le t \le 1$ il numero $g(t)$ è una somma di due termini che sono 0 o di quel segno, non entrambi 0. Quindi $g(t) \ne 0$ e il segmento non incontra $\ell$. Se hanno segni diversi, allora $t = g(0) / (g(0) - g(1))$ è compreso tra 0 e 1 e dà $g(t) = 0$. Quindi il segmento incontra $\ell$.
:::

::: hint exr:line-perp-bisector
$PA = PB$ significa $\lVert \mathbf{r} - \mathbf{a} \rVert^2 = \lVert \mathbf{r} - \mathbf{b} \rVert^2$. Sviluppa entrambi i membri con le proprietà del prodotto scalare.
:::

::: solution exr:line-perp-bisector
Sviluppando, $\mathbf{r} \cdot \mathbf{r} - 2\mathbf{a} \cdot \mathbf{r} + \mathbf{a} \cdot \mathbf{a} = \mathbf{r} \cdot \mathbf{r} - 2\mathbf{b} \cdot \mathbf{r} + \mathbf{b} \cdot \mathbf{b}$, cioè $2(\mathbf{b} - \mathbf{a}) \cdot \mathbf{r} = \lVert \mathbf{b} \rVert^2 - \lVert \mathbf{a} \rVert^2$. Poiché $\mathbf{b} - \mathbf{a} \ne \mathbf{0}$, la @prop:line-normal-equation dice che questa è una retta con vettore normale $\mathbf{b} - \mathbf{a}$, quindi perpendicolare ad $AB$. Il punto medio $\tfrac{1}{2}(\mathbf{a} + \mathbf{b})$ la soddisfa, perché $(\mathbf{b} - \mathbf{a}) \cdot (\mathbf{a} + \mathbf{b}) = \lVert \mathbf{b} \rVert^2 - \lVert \mathbf{a} \rVert^2$. Per $A = (1, 2)$ e $B = (5, 4)$: $2(4x + 2y) = 41 - 5$, cioè $2x + y = 9$. Il punto medio $(3, 3)$ sta su questa retta.
:::

::: hint exr:bisectors-meet
Usa le equazioni dell'@exr:line-perp-bisector per i lati $AB$ e $BC$. Queste due rette non sono parallele, quindi si incontrano in un punto $M$. Somma le due equazioni e confronta la somma con l'equazione del lato $CA$.
:::
