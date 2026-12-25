---
title: Soluzioni
source: content/A1-linear-algebra/01-vectors/solutions.md
source_hash: "9a173021"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:arrows-and-lists
1. $(5 - 2, 3 - (-1)) = (3, 4)$.
2. $(1 + 4, 1 - 2) = (5, -1)$.
3. No. Il primo sta in $\mathbb{R}^2$ e il secondo in $\mathbb{R}^3$, e vettori con un numero diverso di componenti non sono mai uguali.
:::

::: answer chk:sums-and-multiples
1. $(3, -3, 6) - (0, 2, 2) = (3, -5, 4)$.
2. $2\mathbf{x} = (5, 0) - (1, 4) = (4, -4)$, quindi $\mathbf{x} = (2, -2)$.
3. $(-3, -\tfrac32) = -\tfrac32 (2, 1)$, il multiplo con $c = -\tfrac32$.
:::

::: answer chk:linear-combinations
1. $a(2, 1) + b(1, 3) = (5, 5)$ dà $2a + b = 5$ e $a + 3b = 5$, quindi $a = 2$ e $b = 1$: $(5, 5) = 2(2, 1) + (1, 3)$.
2. No. $a(1, 0, 1) + b(0, 1, 1) = (a, b, a + b)$, e con $a = 1$, $b = 1$ si ottiene $(1, 1, 2) \neq (1, 1, 1)$.
3. $(-3, 3) = -3(1, -1)$, quindi il sottospazio generato è quello di $(1, -1)$: la retta $y = -x$.
:::

::: answer chk:dot-product
1. $3 + 0 + 8 = 11$. Le lunghezze sono $\sqrt{1 + 4 + 4} = 3$ e $\sqrt{9 + 0 + 16} = 5$.
2. $\tfrac13 (1, -2, 2) = (\tfrac13, -\tfrac23, \tfrac23)$.
3. $\cos\theta = -1 / (1 \cdot \sqrt2)$, quindi $\theta = 135^\circ$, oppure $3\pi/4$.
4. $3h - 12 = 0$, quindi $h = 4$.
:::

::: answer chk:lines-and-planes
1. La direzione è $(3, 1, 0) - (1, 0, 2) = (2, 1, -2)$, quindi $\mathbf{x} = (1, 0, 2) + t(2, 1, -2)$.
2. Sì, $1 - 2 + 1 = 0$. Un vettore normale è $(1, -2, 1)$.
3. $|0 - 9| / \lVert (1, 2, 2) \rVert = 9 / 3 = 3$.
:::

::: answer chk:cross-product
1. $(0 \cdot 1 - 0 \cdot 0,\; 0 \cdot 0 - 1 \cdot 1,\; 1 \cdot 0 - 0 \cdot 0) = (0, -1, 0)$. Le dita lungo l'asse $x$, piegate verso l'asse $z$: il pollice indica l'asse $y$ negativo.
2. $(1, 2, 0) \times (3, 1, 0) = (0, 0, -5)$. Il parallelogramma ha area 5, quindi il triangolo ha area $\tfrac52$.
3. Sì. $(0, 1, 1) \times (1, 0, -1) = (-1, 1, -1)$ e $(1, 1, 0) \cdot (-1, 1, -1) = 0$. Infatti $(1, 1, 0) = (0, 1, 1) + (1, 0, -1)$.
:::

::: answer chk:r-n
1. $\sqrt{1 + 1 + 1 + 1 + 4} = \sqrt8 = 2\sqrt2$.
2. Sì: $2 + 0 - 2 + 0 = 0$.
3. 18 mele oppure 2 formaggi danno 9.00; pane e latte non possono, perché $9 / 2.00$ e $9 / 1.25$ non sono numeri interi. Il minor numero di articoli: $(0, 0, 2, 0)$.
:::

## Esercizi

::: solution exr:vector-arithmetic
$\mathbf{u} + \mathbf{v} = (4, 2, 1)$ e $2\mathbf{u} - 3\mathbf{v} = (2, 4, -2) - (9, 0, 6) = (-7, 4, -8)$. Inoltre $\mathbf{u} \cdot \mathbf{v} = 3 + 0 - 2 = 1$, $\lVert \mathbf{u} \rVert = \sqrt{1 + 4 + 1} = \sqrt6$ e $\lVert \mathbf{v} \rVert = \sqrt{9 + 0 + 4} = \sqrt{13}$.
:::

::: solution exr:angles-given
1. Il prodotto scalare è 1 ed entrambe le lunghezze sono $\sqrt2$, quindi $\cos\theta = \tfrac12$ e $\theta = 60^\circ$.
2. Il prodotto scalare è $-2 + 2 = 0$, quindi $\theta = 90^\circ$.
3. $(-4, 2) = -2(2, -1)$. Il prodotto scalare è $-10$ e le lunghezze sono $\sqrt5$ e $2\sqrt5$, quindi $\cos\theta = -1$ e $\theta = 180^\circ$: le frecce hanno versi opposti.
:::

::: solution exr:unit-vectors
1. $\lVert (3, 4, 12) \rVert = \sqrt{9 + 16 + 144} = 13$, quindi il versore è $(\tfrac{3}{13}, \tfrac{4}{13}, \tfrac{12}{13})$.
2. $\lVert (1, -2, 2) \rVert = 3$. Il versore con verso opposto è $-\tfrac13 (1, -2, 2)$, e il suo doppio è $(-\tfrac23, \tfrac43, -\tfrac43)$.
:::

::: solution exr:combination-2d
$a(1, 2) + b(3, -1) = (5, 3)$ dà $a + 3b = 5$ e $2a - b = 3$. Dalla prima, $a = 5 - 3b$; quindi $10 - 7b = 3$, cioè $b = 1$ e $a = 2$: $(5, 3) = 2(1, 2) + (3, -1)$. Allo stesso modo $a + 3b = 0$ e $2a - b = 7$ danno $b = -1$ e $a = 3$: $(0, 7) = 3(1, 2) - (3, -1)$. Il secondo percorso va all'indietro lungo $(3, -1)$.
:::

::: solution exr:line-plane-equations
1. La direzione è $(4, 0, 1) - (2, -1, 3) = (2, 1, -2)$, quindi $\mathbf{x} = (2, -1, 3) + t(2, 1, -2)$.
2. $c = (3, -1, 4) \cdot (1, 0, 2) = 11$, quindi il piano è $3x - y + 4z = 11$.
:::

::: solution exr:cross-compute
$(1, 2, 3) \times (4, 5, 6) = (12 - 15,\; 12 - 6,\; 5 - 8) = (-3, 6, -3)$. Inoltre $(-3, 6, -3) \cdot (1, 2, 3) = -3 + 12 - 9 = 0$ e $(-3, 6, -3) \cdot (4, 5, 6) = -12 + 30 - 18 = 0$. L'area è $\lVert (-3, 6, -3) \rVert = \sqrt{54} = 3\sqrt6$.
:::

::: solution exr:plane-through-points
Con $P = (1, 0, 0)$, le frecce verso gli altri punti sono $(-1, 1, 0)$ e $(0, 1, 1)$. Un vettore normale è $(-1, 1, 0) \times (0, 1, 1) = (1, 1, -1)$, e $c = (1, 1, -1) \cdot P = 1$. Il piano è $x + y - z = 1$. Verifica: $(0, 1, 0)$ dà 1 e $(1, 1, 1)$ dà 1. Il punto $(2, 3, 4)$ dà $2 + 3 - 4 = 1$, quindi appartiene al piano.
:::

::: solution exr:distances
1. Per la @prop:point-plane-distance con $\mathbf{n} = (1, 1, -1)$, $c = 1$ e $\mathbf{q} = (2, 1, 3)$: $\mathbf{n} \cdot \mathbf{q} - c = 2 + 1 - 3 - 1 = -1$, quindi la distanza è $1 / \sqrt3$.
2. Il punto $(3, 0, 0)$ appartiene al primo piano. La sua distanza dal secondo piano è $|3 - 12| / \lVert (1, 2, 2) \rVert = 9 / 3 = 3$. Ogni punto del primo piano ha questa distanza, perché la freccia tra i due piani lungo $\mathbf{n}$ è la stessa per ogni punto.
:::

::: solution exr:span-a-plane
$(0, 1, 1) \times (2, h, 1) = (1 - h, 2, -2)$, e il prodotto misto è $(1, 2, 0) \cdot (1 - h, 2, -2) = 5 - h$. È 0 esattamente quando $h = 5$. Allora $a(1, 2, 0) + b(0, 1, 1) = (2, 5, 1)$ dà $a = 2$ dalla prima componente e $b = 1$ dalla terza, e la seconda componente torna: $4 + 1 = 5$. Quindi $(2, 5, 1) = 2(1, 2, 0) + (0, 1, 1)$. Per $h \neq 5$ il prodotto misto non è 0, e i tre vettori sono gli spigoli di un parallelepipedo di volume $|5 - h|$.
:::

::: solution exr:point-line-distance
Il punto più vicino è l'ombra di $\mathbf{q} = (4, 1)$ su $\mathbf{d} = (1, 2)$, come nella @sec:dot-length-angle: $t = (\mathbf{q} \cdot \mathbf{d}) / (\mathbf{d} \cdot \mathbf{d}) = 6 / 5$, quindi il punto è $(\tfrac65, \tfrac{12}{5})$. La differenza $\mathbf{q} - t\mathbf{d} = (\tfrac{14}{5}, -\tfrac75)$ è ortogonale a $\mathbf{d}$, e la sua lunghezza è $\tfrac75 \sqrt{4 + 1} = 7 / \sqrt5$. Questa è la distanza. Qualsiasi altro punto $s\mathbf{d}$ della retta è più lontano per la @prop:pythagoras, come nella dimostrazione della @prop:point-plane-distance.
:::

::: solution exr:triangle-equality-case
Per l'@eq:expand-square, $\lVert \mathbf{u} + \mathbf{v} \rVert^2 = \lVert \mathbf{u} \rVert^2 + 2\mathbf{u} \cdot \mathbf{v} + \lVert \mathbf{v} \rVert^2$, e $(\lVert \mathbf{u} \rVert + \lVert \mathbf{v} \rVert)^2 = \lVert \mathbf{u} \rVert^2 + 2\lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert + \lVert \mathbf{v} \rVert^2$. Entrambe le lunghezze sono $\geq 0$, quindi sono uguali esattamente quando lo sono i loro quadrati, cioè quando $\mathbf{u} \cdot \mathbf{v} = \lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert$.

Sia $\mathbf{v} = c\mathbf{u}$ con $c \geq 0$. Allora $\mathbf{u} \cdot \mathbf{v} = c\lVert \mathbf{u} \rVert^2$ e $\lVert \mathbf{v} \rVert = c\lVert \mathbf{u} \rVert$ per la @prop:length-rules, quindi i due membri coincidono. Il caso $\mathbf{u} = c\mathbf{v}$ è identico con i nomi scambiati.

Viceversa, sia $\mathbf{u} \cdot \mathbf{v} = \lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert$. Se $\mathbf{u} = \mathbf{0}$, allora $\mathbf{u} = 0\mathbf{v}$. Sia $\mathbf{u} \neq \mathbf{0}$. Vale l'uguaglianza nel @thm:cauchy-schwarz, quindi un vettore è multiplo dell'altro, e poiché $\mathbf{u} \neq \mathbf{0}$ possiamo scrivere $\mathbf{v} = t\mathbf{u}$. Allora $t\lVert \mathbf{u} \rVert^2 = \mathbf{u} \cdot \mathbf{v} = \lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert = |t| \, \lVert \mathbf{u} \rVert^2$, quindi $t = |t| \geq 0$.

Chi corregge si aspetta entrambe le direzioni, il caso $\mathbf{u} = \mathbf{0}$ e il passo dall'uguaglianza dei quadrati a quella delle lunghezze, che richiede entrambi i membri $\geq 0$.
:::

::: solution exr:rhombus-diagonals
Per la @prop:dot-product-rules, $(\mathbf{u} + \mathbf{v}) \cdot (\mathbf{u} - \mathbf{v}) = \mathbf{u} \cdot \mathbf{u} - \mathbf{u} \cdot \mathbf{v} + \mathbf{v} \cdot \mathbf{u} - \mathbf{v} \cdot \mathbf{v} = \lVert \mathbf{u} \rVert^2 - \lVert \mathbf{v} \rVert^2$. Quindi le diagonali sono ortogonali esattamente quando $\lVert \mathbf{u} \rVert^2 = \lVert \mathbf{v} \rVert^2$. Le lunghezze sono $\geq 0$, quindi ciò vale esattamente quando $\lVert \mathbf{u} \rVert = \lVert \mathbf{v} \rVert$.
:::

::: hint exr:cs-discriminant
$f(t) = \lVert \mathbf{v} \rVert^2 t^2 + 2(\mathbf{u} \cdot \mathbf{v}) t + \lVert \mathbf{u} \rVert^2$. Un polinomio di secondo grado $at^2 + bt + c$ con $a > 0$ che non è mai negativo ha $b^2 - 4ac \leq 0$: il suo valore in $t = -b / (2a)$ è $c - b^2 / (4a)$. Per il caso di uguaglianza, $b^2 = 4ac$ significa che $f$ ha una radice $t_0$, e $f(t_0) = 0$ significa $\mathbf{u} + t_0 \mathbf{v} = \mathbf{0}$. Non dimenticare il caso $\mathbf{v} = \mathbf{0}$. L'enunciato in Lean si trova nella libreria `Exercises` di math3-lean.
:::

::: hint exr:parallelogram-norms
1. Sviluppa entrambi i quadrati con l'@eq:expand-square e sottrai.
2. Prova con $\mathbf{u} = (1, 0)$ e $\mathbf{v} = (0, 1)$. Per $N_1$ il primo membro della legge è $4 + 4 = 8$ e il secondo è $2 + 2 = 4$. Fai lo stesso per $N_\infty$.
3. Poni $\mathbf{u} = \mathbf{v} = \mathbf{0}$ per ottenere $N(\mathbf{0}) = 0$. Poni $\mathbf{u} = \mathbf{0}$ per ottenere $N(-\mathbf{v}) = N(\mathbf{v})$, e $\mathbf{u} = \mathbf{v}$ per ottenere $N(2\mathbf{u}) = 2N(\mathbf{u})$. Per l'ultima regola, scrivi la legge per la coppia $\mathbf{u} + \mathbf{v}$, $\mathbf{w}$ e per la coppia $\mathbf{u} - \mathbf{v}$, $\mathbf{w}$, e sottrai. Con qualche passo in più, e con la condizione che $N$ sia continua, si può dimostrare che $\langle \cdot, \cdot \rangle$ soddisfa tutte le proprietà della @prop:dot-product-rules. Il Capitolo 10 tornerà su questo.
:::

::: hint exr:lagrange-cs
L'identità di Lagrange dà $\lVert \mathbf{u} \rVert^2 \lVert \mathbf{v} \rVert^2 - (\mathbf{u} \cdot \mathbf{v})^2 = \lVert \mathbf{u} \times \mathbf{v} \rVert^2 \geq 0$. L'uguaglianza vale esattamente quando $\mathbf{u} \times \mathbf{v} = \mathbf{0}$. Per concludere, dimostra che $\mathbf{u} \times \mathbf{v} = \mathbf{0}$ con $\mathbf{u} \neq \mathbf{0}$ rende $\mathbf{v}$ multiplo di $\mathbf{u}$. Se $u_1 \neq 0$, le componenti 3 e 2 di $\mathbf{u} \times \mathbf{v}$ danno $v_2 = (v_1 / u_1) u_2$ e $v_3 = (v_1 / u_1) u_3$.
:::

::: hint exr:double-cross
1. Confronta la componente 1 di entrambi i membri. A sinistra è $u_2 (v_1 w_2 - v_2 w_1) - u_3 (v_3 w_1 - v_1 w_3)$. Aggiungi e sottrai $u_1 v_1 w_1$ per ottenere il secondo membro. Le componenti 2 e 3 seguono allo stesso modo, oppure con la rinumerazione ciclica delle posizioni.
2. Scrivi ciascuno dei tre termini usando la parte 1. I sei termini si annullano a coppie.
3. $\mathbf{e}_1 \times (\mathbf{e}_1 \times \mathbf{e}_2) = (\mathbf{e}_1 \cdot \mathbf{e}_2)\mathbf{e}_1 - (\mathbf{e}_1 \cdot \mathbf{e}_1)\mathbf{e}_2 = -\mathbf{e}_2$.
:::

::: hint exr:cube-diagonals
Due diagonali principali hanno direzioni $\mathbf{c}$ e $\mathbf{c}'$ con componenti $\pm 1$. Se differiscono in $k$ posizioni, allora $\mathbf{c} \cdot \mathbf{c}' = n - 2k$ e $\cos\theta = 1 - 2k/n$, con $1 \leq k \leq n - 1$. Un angolo retto richiede $n = 2k$. L'angolo non nullo più piccolo ha $k = 1$, e $\arccos(1 - 2/n)$ tende a 0. L'angolo con uno spigolo è $\arccos(1/\sqrt{n})$ dalla @sec:r-n, e tende a $90^\circ$. [@hefferon2020, One.II] chiede l'angolo tra una diagonale e un asse.
:::

::: hint exr:heron
L'area del triangolo è la metà dell'area del parallelogramma, quindi $4A^2 = \lVert \mathbf{u} \times \mathbf{v} \rVert^2 = a^2 b^2 - (\mathbf{u} \cdot \mathbf{v})^2$. Sviluppa $c^2 = \lVert \mathbf{u} - \mathbf{v} \rVert^2$ per ottenere $2\mathbf{u} \cdot \mathbf{v} = a^2 + b^2 - c^2$. Allora $16A^2 = (2ab)^2 - (a^2 + b^2 - c^2)^2$, e due applicazioni di $x^2 - y^2 = (x - y)(x + y)$ danno la formula. La dimostrazione originale di Erone si trova in [@heath1921].
:::
