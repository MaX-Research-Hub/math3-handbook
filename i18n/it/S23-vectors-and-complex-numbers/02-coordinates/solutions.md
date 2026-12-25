---
title: Soluzioni
source: content/S23-vectors-and-complex-numbers/02-coordinates/solutions.md
source_hash: "c072bbc1"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:coord-components
1. $(4 - 1, 2 - 5) = (3, -3)$: 3 passi a destra e 3 passi in basso.
2. $\mathbf{u} + 2\mathbf{v} = (3 - 2, -2 + 10) = (1, 8)$ e $3\mathbf{u} - \mathbf{v} = (9 + 1, -6 - 5) = (10, -11)$.
3. $x + 1 = 3$ e $4 = 2y$, quindi $x = 2$ e $y = 2$.
:::

::: answer chk:coord-position
1. $\overrightarrow{PQ} = (-3 - 2, 4 - (-1)) = (-5, 5)$.
2. In $(1 + 2, -1 + 5) = (3, 4)$.
3. Sì: $4 \cdot 9 - (-6)(-6) = 36 - 36 = 0$. Infatti $(-6, 9) = -\tfrac{3}{2}(4, -6)$.
:::

::: answer chk:coord-length
1. $\sqrt{25 + 144} = 13$, e $\sqrt{3^2 + 4^2} = 5$.
2. $\left(\tfrac{1}{\sqrt{2}}, -\tfrac{1}{\sqrt{2}}\right)$.
3. $6(\cos 60^\circ, \sin 60^\circ) = (3, 3\sqrt{3})$.
:::

::: answer chk:coord-dividing
1. $(1, 2)$.
2. $\mathbf{p} = \tfrac{1}{4}\mathbf{a} + \tfrac{3}{4}\mathbf{b} = (6, 0)$.
3. $\left(1, 3\right)$, poiché $\tfrac{1 + 5 - 3}{3} = 1$ e $\tfrac{2 - 1 + 8}{3} = 3$.
4. $t = \tfrac{1}{2}$.
:::

## Esercizi

::: solution exr:coord-triangle-arrows
(a) $\overrightarrow{AB} = (3, 4)$, $\overrightarrow{BC} = (-6, -2)$ e $\overrightarrow{CA} = (3, -2)$.

(b) La somma è $(3 - 6 + 3, 4 - 2 - 2) = (0, 0)$. La regola del triangolo lo prevede: $\overrightarrow{AB} + \overrightarrow{BC} = \overrightarrow{AC}$, e $\overrightarrow{AC} + \overrightarrow{CA} = \overrightarrow{AA} = \mathbf{0}$.
:::

::: solution exr:coord-compute
(a) $(1 + 3 + 2, -2 + 0 - 5) = (6, -7)$.

(b) $(3 - 6, -6 - 0) = (-3, -6)$.

(c) $\tfrac{1}{2}(1, 5) = (0.5, 2.5)$.

(d) $2\mathbf{u} - 2\mathbf{w} + 2\mathbf{w} = 2\mathbf{u} = (2, -4)$. Le regole del Capitolo 1 semplificano il lavoro.
:::

::: solution exr:coord-point-or-vector
(a) Il punto finale ha vettore posizione $(4, 1) + (2, -3) = (6, -2)$.

(b) Sam ha usato la freccia di $\mathbf{v}$ che parte da $O$, ma la freccia nel problema parte da $P$.

(c) Il punto $(2, -3)$. La sua freccia da $O$ e la freccia da $P$ a $(6, -2)$ sono parallele, hanno la stessa lunghezza e puntano nella stessa direzione.
:::

::: solution exr:coord-lengths
(a) $\sqrt{36 + 64} = 10$, $\sqrt{4 + 4} = 2\sqrt{2}$, $\sqrt{25 + 144} = 13$ e $7$.

(b) Il vettore tra i punti è $(4, -3)$, quindi la distanza è 5. Il secondo vettore è $(0, 8)$, e la distanza è 8.
:::

::: solution exr:coord-unit-vectors
(a) $\lVert (-8, 6) \rVert = 10$, quindi il versore è $(-0.8, 0.6)$. $\lVert (2, 2) \rVert = 2\sqrt{2}$, quindi il versore è $\left(\tfrac{1}{\sqrt{2}}, \tfrac{1}{\sqrt{2}}\right)$.

(b) $\lVert (3, -4) \rVert = 5$, quindi il vettore è $\tfrac{15}{5}(3, -4) = (9, -12)$.
:::

::: solution exr:coord-solve-combination
Serve $2a - b = 4$ e $a + 3b = 9$. La prima equazione dà $b = 2a - 4$. Allora $a + 6a - 12 = 9$, quindi $a = 3$ e $b = 2$. Verifica: $3(2, 1) + 2(-1, 3) = (6 - 2, 3 + 6) = (4, 9)$.
:::

::: solution exr:coord-no-combination
(a) $\mathbf{v} = -2\mathbf{u}$.

(b) Le equazioni sono $a - 2b = 1$ e $2a - 4b = 0$. Il primo membro della seconda equazione è il doppio del primo membro della prima, quindi dovrebbe valere 2, non 0. Nessun valore soddisfa entrambe.

(c) Ogni combinazione è $a\mathbf{u} + b\mathbf{v} = (a - 2b)\mathbf{u}$, un multiplo di $\mathbf{u}$. Sono i vettori le cui frecce da $O$ terminano sulla retta per $O$ e $(1, 2)$.
:::

::: solution exr:coord-three-parallelograms
Il quarto vertice $D$ è opposto a uno dei tre punti dati. Opposto a $B$: $\mathbf{d} = \mathbf{a} + \mathbf{c} - \mathbf{b} = (-1, 2)$. Opposto a $C$: $\mathbf{d} = \mathbf{a} + \mathbf{b} - \mathbf{c} = (3, -2)$. Opposto ad $A$: $\mathbf{d} = \mathbf{b} + \mathbf{c} - \mathbf{a} = (5, 4)$. I tre punti formano un triangolo, e i suoi lati sono le linee medie del triangolo formato dalle tre risposte.
:::

::: solution exr:coord-collinear-k
Con $A = (1, 2)$, si ha $\overrightarrow{AB} = (2, k - 2)$ e $\overrightarrow{AC} = (6, 9)$. Per l'@eq:coord-parallel, $2 \cdot 9 - (k - 2) \cdot 6 = 0$, quindi $k - 2 = 3$ e $k = 5$.
:::

::: solution exr:coord-ratio
(a) $\mathbf{p} = \tfrac{3\mathbf{a} + 2\mathbf{b}}{5} = \left(\tfrac{-3 + 18}{5}, \tfrac{12 - 2}{5}\right) = (3, 2)$.

(b) $\mathbf{q} = \tfrac{2\mathbf{a} + 3\mathbf{b}}{5} = \left(\tfrac{-2 + 27}{5}, \tfrac{8 - 3}{5}\right) = (5, 1)$.

(c) Entrambi i punti medi sono $(4, 1.5)$. In generale $\mathbf{p} + \mathbf{q} = \tfrac{5\mathbf{a} + 5\mathbf{b}}{5} = \mathbf{a} + \mathbf{b}$, quindi i punti medi $\tfrac{1}{2}(\mathbf{p} + \mathbf{q})$ e $\tfrac{1}{2}(\mathbf{a} + \mathbf{b})$ sono uguali.
:::

::: solution exr:coord-isosceles
$\overrightarrow{AB} = (4, 2)$, $\overrightarrow{AC} = (1, 3)$ e $\overrightarrow{CB} = (3, -1)$. Quindi $AB = \sqrt{20}$, $AC = \sqrt{10}$ e $CB = \sqrt{10}$. Il triangolo è isoscele con $AC = CB$. Inoltre $AC^2 + CB^2 = 20 = AB^2$, quindi per il viceversa del teorema di Pitagora l'angolo retto è in $C$.
:::

::: solution exr:coord-balance
$\mathbf{F}_3 = -(\mathbf{F}_1 + \mathbf{F}_2) = -(-2, 6) = (2, -6)$. Il suo modulo è $\sqrt{4 + 36} = 2\sqrt{10} \approx 6.3$ N.
:::

::: hint exr:coord-midpoint-triangle
Scrivi $\mathbf{d}$, $\mathbf{e}$ e $\mathbf{f}$ con la formula del punto medio, e sommali.
:::

::: solution exr:coord-midpoint-triangle
Si ha $\mathbf{d} = \tfrac{1}{2}(\mathbf{b} + \mathbf{c})$, $\mathbf{e} = \tfrac{1}{2}(\mathbf{c} + \mathbf{a})$ e $\mathbf{f} = \tfrac{1}{2}(\mathbf{a} + \mathbf{b})$. Quindi $\mathbf{d} + \mathbf{e} + \mathbf{f} = \mathbf{a} + \mathbf{b} + \mathbf{c}$. Dividi per 3: i baricentri $\tfrac{1}{3}(\mathbf{d} + \mathbf{e} + \mathbf{f})$ e $\tfrac{1}{3}(\mathbf{a} + \mathbf{b} + \mathbf{c})$ sono uguali.
:::

::: hint exr:coord-equidistant
Scrivi $PA^2 = PB^2$ con l'@eq:coord-distance. I quadrati $x^2$ e $y^2$ si cancellano.
:::

::: solution exr:coord-equidistant
(a) Per $P = (0, y)$: $4 + (y - 1)^2 = 36 + (y - 5)^2$. Sviluppa: $y^2 - 2y + 5 = y^2 - 10y + 61$, quindi $8y = 56$ e $y = 7$. Il punto è $(0, 7)$.

(b) $PA = PB$ equivale a $PA^2 = PB^2$, cioè $(x - 2)^2 + (y - 1)^2 = (x - 6)^2 + (y - 5)^2$. Sviluppa e cancella $x^2$ e $y^2$: $-4x + 4 - 2y + 1 = -12x + 36 - 10y + 25$. Quindi $8x + 8y = 56$, cioè $x + y = 7$. Ogni passo si può percorrere all'indietro, quindi le due condizioni sono equivalenti.

(c) Il punto medio è $(4, 3)$, e $4 + 3 = 7$. Deve soddisfare l'equazione perché si trova alla stessa distanza da $A$ e da $B$.
:::

::: hint exr:coord-area
Il rettangolo ha area $a_1 b_2$. Sottrai i tre triangoli rettangoli della @fig:coord-area.
:::

::: solution exr:coord-area
I tre triangoli rettangoli hanno cateti $a_1$ e $a_2$, cateti $b_1$ e $b_2$, e cateti $a_1 - b_1$ e $b_2 - a_2$. Quindi l'area di $OAB$ è
$$ a_1 b_2 - \tfrac{1}{2}a_1 a_2 - \tfrac{1}{2}b_1 b_2 - \tfrac{1}{2}(a_1 - b_1)(b_2 - a_2). $$
L'ultimo prodotto è $a_1 b_2 - a_1 a_2 - b_1 b_2 + a_2 b_1$. Sostituendolo, i termini $a_1 a_2$ e $b_1 b_2$ si cancellano, e l'area è $\tfrac{1}{2}a_1 b_2 - \tfrac{1}{2}a_2 b_1$.
:::

::: hint exr:coord-parallelogram-cut
Metti $A$ nell'origine e scrivi $\mathbf{b}$ e $\mathbf{d}$ per i vettori posizione di $B$ e $D$. Allora $\mathbf{c} = \mathbf{b} + \mathbf{d}$. Scrivi i punti di $AM$ come $s\mathbf{m}$ e i punti di $BD$ come $(1 - u)\mathbf{b} + u\mathbf{d}$, e usa il @thm:two-directions.
:::

::: solution exr:coord-parallelogram-cut
Con $A$ nell'origine, $\mathbf{m} = \tfrac{1}{2}(\mathbf{c} + \mathbf{d}) = \tfrac{1}{2}\mathbf{b} + \mathbf{d}$. Il punto $P$ appartiene a entrambi i segmenti, quindi $s(\tfrac{1}{2}\mathbf{b} + \mathbf{d}) = (1 - u)\mathbf{b} + u\mathbf{d}$ per certi numeri $s$ e $u$. I vettori $\mathbf{b}$ e $\mathbf{d}$ non sono paralleli, quindi per il @thm:two-directions possiamo confrontare i coefficienti: $\tfrac{s}{2} = 1 - u$ e $s = u$. Quindi $\tfrac{u}{2} = 1 - u$ e $u = \tfrac{2}{3}$. Per la @prop:coord-segment, $BP = \tfrac{2}{3} BD$, quindi $BP : PD = 2 : 1$.
:::

::: hint exr:coord-plane-wind
La rotta $060^\circ$ forma un angolo di $30^\circ$ con la direzione est, verso nord, quindi usa l'@eq:coord-polar con $\theta = 30^\circ$. Alla fine, trasforma l'angolo con la direzione est in una rotta.
:::

::: solution exr:coord-plane-wind
(a) L'aereo nell'aria: $500(\cos 30^\circ, \sin 30^\circ) \approx (433.0, 250)$. Il vento: $(80, 0)$.

(b) Rispetto al suolo la velocità è circa $(513.0, 250)$. Il modulo è $\sqrt{513.0^2 + 250^2} \approx 571$ km/h. L'angolo con la direzione est ha $\tan\theta = 250 / 513.0$, quindi $\theta \approx 26^\circ$, e la rotta è $90^\circ - 26^\circ = 064^\circ$.
:::

::: hint exr:coord-stewart
Prendi $A$ come origine, e siano $\mathbf{p} = (p_1, p_2)$ e $\mathbf{q} = (q_1, q_2)$ i vettori posizione di $B$ e $C$, quindi $\lVert \mathbf{p} \rVert = c$ e $\lVert \mathbf{q} \rVert = b$. Per l'@eq:coord-section, $D$ ha vettore posizione $\frac{n\mathbf{p} + m\mathbf{q}}{a}$. Calcola $d^2$ in coordinate. Il termine misto $p_1 q_1 + p_2 q_2$ compare anche in $a^2 = (q_1 - p_1)^2 + (q_2 - p_2)^2$, quindi puoi sostituirlo. Per la mediana, $m = n = 3$, e la risposta è $2\sqrt{7}$.
:::
