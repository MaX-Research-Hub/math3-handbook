---
title: Soluzioni
source: content/N2-multivariable-calculus/01-rn/solutions.md
source_hash: "db0ada45"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:rn-points
1. Il vettore è $(3 - 1, 1 - 0, 0 - 2, 1 + 1) = (2, 1, -2, 2)$ e il punto medio è $\tfrac12\big((1, 0, 2, -1) + (3, 1, 0, 1)\big) = (2, \tfrac12, 1, 0)$.
2. $(4, -1, 2) = 4\mathbf{e}_1 - \mathbf{e}_2 + 2\mathbf{e}_3$.
3. Le componenti sono $f_1(x, y) = x^2 - y^2$ e $f_2(x, y) = 2xy$, e $\mathbf{f}(1, 2) = (1 - 4, 4) = (-3, 4)$.
:::

::: answer chk:rn-norm
1. $\lVert (1, -2, 2, 4) \rVert = \sqrt{1 + 4 + 4 + 16} = 5$. La differenza dei due punti è $(-2, 2, 1)$, quindi la loro distanza è $\sqrt{4 + 4 + 1} = 3$.
2. $\mathbf{x} \cdot \mathbf{y} = 4 + 10 + 18 = 32$, mentre $\lVert \mathbf{x} \rVert \, \lVert \mathbf{y} \rVert = \sqrt{14} \sqrt{77} = \sqrt{1078} \approx 32.83$. L'uguaglianza vale esattamente per i multipli $\mathbf{y} = c\mathbf{x}$.
3. La condizione $x^2 + y^2 = (x - 2)^2 + y^2$ diventa $0 = -4x + 4$, quindi i punti formano la retta $x = 1$.
:::

::: answer chk:rn-other-norms
1. $\lVert \mathbf{x} \rVert_\infty = 2$, $\lVert \mathbf{x} \rVert = \sqrt{4 + 1 + 0 + 4} = 3$ e $\lVert \mathbf{x} \rVert_1 = 5$. Con $n = 4$ la catena è $2 \le 3 \le 5 \le 2 \cdot 3 \le 4 \cdot 2$.
2. No. $\nu(0, 1) = 0$ benché $(0, 1) \ne \mathbf{0}$, quindi la regola 1 non vale. Le regole 2 e 3 valgono.
3. $|x| + |y| = \max(|x|, |y|)$ vale esattamente quando il minore tra $|x|$ e $|y|$ è 0, cioè sugli due assi.
:::

::: answer chk:rn-linear-maps
1. $\lVert A\mathbf{x} \rVert^2 = 9x^2 + 25y^2 \le 25(x^2 + y^2)$, con uguaglianza in $\mathbf{e}_2$, quindi $\lVert A \rVert = 5$. Una rotazione conserva ogni lunghezza, quindi la sua norma è 1.
2. L'elemento di modulo massimo è 2 e la norma di Frobenius è $\sqrt{1 + 4 + 4 + 1} = \sqrt{10} \approx 3.16$, quindi $2 \le \lVert A \rVert \le 3.16$. Il valore esatto 3 è compreso tra i due.
3. Per la @prop:linear-maps-continuous, $\lVert T\mathbf{x} - T\mathbf{y} \rVert \le 2 \cdot 0.01 = 0.02$.
:::

::: answer chk:rn-hyperplanes
1. Un vettore normale è $(2, 0, -1, 1)$ e $(2, 0, 0, 0)$ è un suo punto, poiché $2 \cdot 2 = 4$.
2. L'equazione normale è $x + y + z = 1$, con vettore normale $(1, 1, 1)$. Con due direzioni, il piano è l'insieme dei punti $(1, 0, 0) + s(-1, 1, 0) + t(-1, 0, 1)$.
3. Qui $\mathbf{a} = (1, 2, 2)$ con $\lVert \mathbf{a} \rVert = 3$, e $\mathbf{a} \cdot \mathbf{q} - 6 = -1$. La distanza è $\tfrac13$ e il piede è $(1, 1, 1) + \tfrac19(1, 2, 2) = (\tfrac{10}{9}, \tfrac{11}{9}, \tfrac{11}{9})$.
:::

## Esercizi

::: solution exr:rn-norms-practice
1. $\lVert \mathbf{x} \rVert = \sqrt{1 + 4 + 0 + 4} = 3$, $\lVert \mathbf{x} \rVert_1 = 5$ e $\lVert \mathbf{x} \rVert_\infty = 2$. $\lVert \mathbf{y} \rVert = \sqrt{9 + 0 + 1 + 1} = \sqrt{11}$, $\lVert \mathbf{y} \rVert_1 = 5$ e $\lVert \mathbf{y} \rVert_\infty = 3$.
2. $\mathbf{x} - \mathbf{y} = (-2, -2, 1, 1)$, quindi $d(\mathbf{x}, \mathbf{y}) = \sqrt{10}$. Nella norma 1 la distanza è 6 e nella norma del massimo è 2.
3. $\mathbf{x} \cdot \mathbf{y} = 3 + 0 + 0 + 2 = 5$. L'angolo $\theta$ soddisfa $\cos\theta = 5/(3\sqrt{11}) \approx 0.5025$, quindi $\theta \approx 1.044$, circa $59.8$ gradi.
:::

::: solution exr:rn-cauchy-schwarz-practice
1. $\mathbf{x} \cdot \mathbf{y} = 2 + 3 - 2 = 3$, e $\lVert \mathbf{x} \rVert \, \lVert \mathbf{y} \rVert = 3\sqrt{11} \approx 9.95$, quindi $|3| \le 9.95$.
2. Con $\mathbf{a} = (1, 2, 2)$ la funzione è $\mathbf{a} \cdot \mathbf{x}$, e la disuguaglianza di Cauchy-Schwarz dà $\mathbf{a} \cdot \mathbf{x} \le \lVert \mathbf{a} \rVert \, \lVert \mathbf{x} \rVert = 3$ sulla sfera. L'uguaglianza vale per $\mathbf{x} = \mathbf{a}/3 = (\tfrac13, \tfrac23, \tfrac23)$, dove il valore è $\tfrac13 + \tfrac43 + \tfrac43 = 3$. Quindi il valore massimo è 3.
3. Applichiamo l'@eq:rn-cauchy-schwarz a $(a, b, c)$ e $(1, 1, 1)$: $|a + b + c| \le \sqrt{a^2 + b^2 + c^2} \, \sqrt 3$. Eleviamo al quadrato entrambi i membri.
:::

::: solution exr:rn-lines-planes
1. La direzione è $(2, 0, 4) - (1, 2, 3) = (1, -2, 1)$, quindi la retta è l'insieme dei punti $(1 + t, 2 - 2t, 3 + t)$. Sul primo piano, $(1 + t) + (2 - 2t) + (3 + t) = 6$ per ogni $t$, che non è mai 3. Quindi la retta non incontra il piano: la sua direzione è ortogonale al vettore normale $(1, 1, 1)$ e la retta sta nel piano parallelo $x + y + z = 6$. Sul secondo piano, $2(1 + t) + (2 - 2t) + (3 + t) = 7 + t$, che vale 3 per $t = -4$. Quindi la retta lo incontra in $(-3, 10, -1)$.
2. Due direzioni del piano sono $(0, 1, 1) - (1, 1, 0) = (-1, 0, 1)$ e $(1, 0, 1) - (1, 1, 0) = (0, -1, 1)$. Il loro prodotto vettoriale è $(1, 1, 1)$, e $(1, 1, 0)$ dà $1 + 1 + 0 = 2$. Quindi il piano è $x + y + z = 2$, che i tre punti soddisfano.
3. Qui $\mathbf{a} = (1, -1, 2, -3, 1)$ con $\lVert \mathbf{a} \rVert^2 = 16$. La distanza è $|0 - 8|/4 = 2$ e il piede è $\mathbf{0} + \tfrac{8}{16}\mathbf{a} = (\tfrac12, -\tfrac12, 1, -\tfrac32, \tfrac12)$.
:::

::: solution exr:rn-unit-spheres
1. Il primo insieme è il quadrato con vertici $(\pm 2, 0)$ e $(0, \pm 2)$, il secondo è la circonferenza di raggio 2 centrata nell'origine e il terzo è il quadrato con vertici $(\pm 2, \pm 2)$. Ognuno è contenuto nel successivo e tutti e tre passano per i quattro punti $(\pm 2, 0)$ e $(0, \pm 2)$.
2. La condizione è $|x - 1| \le \tfrac12$ e $|y - 1| \le \tfrac12$: il quadrato $[\tfrac12, \tfrac32] \times [\tfrac12, \tfrac32]$.
3. $\max(|x|, |y|)^2 = x^2 + y^2$ vale esattamente quando il minore tra $|x|$ e $|y|$ è 0: i punti dei due assi.
:::

::: solution exr:rn-operator-practice
1. L'applicazione manda $\mathbf{e}_1$ in $(0, -3)$ e $\mathbf{e}_2$ in $(2, 0)$. Le stime sono $3 \le \lVert A \rVert \le \sqrt{13}$. Poiché $\lVert A\mathbf{x} \rVert^2 = 4y^2 + 9x^2 \le 9(x^2 + y^2)$, con uguaglianza in $\mathbf{e}_1$, la norma è 3.
2. Le stime sono $1 \le \lVert A \rVert \le 2$. Qui $A\mathbf{x} = (x + y, x + y)$, quindi $\lVert A\mathbf{x} \rVert = \sqrt 2 \, |x + y| \le \sqrt 2 \cdot \sqrt 2 \, \lVert \mathbf{x} \rVert$ per la disuguaglianza di Cauchy-Schwarz. L'uguaglianza vale in $(1, 1)/\sqrt 2$, quindi $\lVert A \rVert = 2$, la stima superiore.
3. L'applicazione è $\mathbf{x} \mapsto (1, 2, 2) \cdot \mathbf{x}$, e le stime sono $2 \le \lVert A \rVert \le 3$. Per la disuguaglianza di Cauchy-Schwarz $|(1, 2, 2) \cdot \mathbf{x}| \le 3 \lVert \mathbf{x} \rVert$, con uguaglianza in $\mathbf{x} = (1, 2, 2)/3$. Quindi $\lVert A \rVert = 3$.
:::

::: solution exr:rn-reverse-triangle
1. Per la regola 3, $\nu(\mathbf{x}) = \nu\big((\mathbf{x} - \mathbf{y}) + \mathbf{y}\big) \le \nu(\mathbf{x} - \mathbf{y}) + \nu(\mathbf{y})$, quindi $\nu(\mathbf{x}) - \nu(\mathbf{y}) \le \nu(\mathbf{x} - \mathbf{y})$. Scambiando $\mathbf{x}$ e $\mathbf{y}$ si ottiene $\nu(\mathbf{y}) - \nu(\mathbf{x}) \le \nu(\mathbf{y} - \mathbf{x})$, e $\nu(\mathbf{y} - \mathbf{x}) = \nu(\mathbf{x} - \mathbf{y})$ per la regola 2 con $c = -1$. Le due disuguaglianze insieme danno la tesi.
2. Per il punto 1, $0 \le |\nu(\mathbf{x}_k) - \nu(\mathbf{a})| \le \nu(\mathbf{x}_k - \mathbf{a})$, e il teorema del confronto dà $\nu(\mathbf{x}_k) \to \nu(\mathbf{a})$.
3. Sia $\lVert \mathbf{x} \rVert \ge \lVert \mathbf{y} \rVert$. L'uguaglianza dice $\lVert \mathbf{x} \rVert = \lVert \mathbf{x} - \mathbf{y} \rVert + \lVert \mathbf{y} \rVert$, che è il caso di uguaglianza nella disuguaglianza triangolare per $\mathbf{u} = \mathbf{x} - \mathbf{y}$ e $\mathbf{v} = \mathbf{y}$. Elevando al quadrato, come nella dimostrazione della disuguaglianza triangolare, ciò significa $\mathbf{u} \cdot \mathbf{v} = \lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert$. Per il caso di uguaglianza nella disuguaglianza di Cauchy-Schwarz, uno tra $\mathbf{u}$ e $\mathbf{v}$ è un multiplo dell'altro, con fattore $\ge 0$ perché il prodotto scalare non è negativo. In termini di $\mathbf{x}$ e $\mathbf{y}$: l'uguaglianza vale esattamente quando uno dei due vettori è un multiplo non negativo dell'altro, così che entrambi stanno su un unico raggio uscente dall'origine.
:::

::: solution exr:rn-diagonal-norm
1. Sia $|d_j|$ il maggiore tra i $|d_i|$. Allora $\lVert D\mathbf{x} \rVert^2 = \sum_i d_i^2 x_i^2 \le d_j^2 \sum_i x_i^2$, quindi $\lVert D \rVert \le |d_j|$. Inoltre $\lVert D\mathbf{e}_j \rVert = |d_j|$ con $\lVert \mathbf{e}_j \rVert = 1$, quindi $\lVert D \rVert = |d_j|$.
2. Per una matrice ortogonale $Q$, $\lVert Q\mathbf{x} \rVert^2 = \mathbf{x}^{\mathsf T} Q^{\mathsf T} Q \mathbf{x} = \mathbf{x}^{\mathsf T}\mathbf{x} = \lVert \mathbf{x} \rVert^2$. Quindi $\lVert Q\mathbf{x} \rVert = 1$ per ogni vettore unitario e $\lVert Q \rVert = 1$. Allo stesso modo $\lVert QA\mathbf{x} \rVert = \lVert A\mathbf{x} \rVert$ per ogni $\mathbf{x}$, quindi i due insiemi nella definizione di norma coincidono e $\lVert QA \rVert = \lVert A \rVert$.
3. Per i punti 1 e 2, $\lVert QD \rVert = \lVert D \rVert = \max_i |d_i|$.
:::

::: solution exr:rn-is-it-a-norm
1. Una norma. È 0 solo quando $x = y = 0$, soddisfa la regola 2 e la regola 3 segue da $|x + x'| \le |x| + |x'|$ e $|y + y'| \le |y| + |y'|$.
2. Una norma. $\nu(x, y) = \lVert (x, 2y) \rVert = \lVert B\mathbf{v} \rVert$ con $\mathbf{v} = (x, y)$ e $B = \operatorname{diag}(1, 2)$. Poiché $B$ è invertibile, $B\mathbf{v} = \mathbf{0}$ solo per $\mathbf{v} = \mathbf{0}$. La regola 2 è chiara e $\lVert B(\mathbf{v} + \mathbf{w}) \rVert \le \lVert B\mathbf{v} \rVert + \lVert B\mathbf{w} \rVert$ dà la regola 3.
3. Non è una norma: $\nu(1, 1) = 0$, quindi la regola 1 non vale.
4. Non è una norma: $\nu(1, 0) = \nu(0, 1) = 1$, ma $\nu(1, 1) = 4 > 1 + 1$, quindi la regola 3 non vale.
5. Una norma. Se $\nu(x, y) = 0$, allora $x = 0$ e $x + y = 0$, quindi $y = 0$. La regola 2 è chiara. Per la regola 3, $|x + x'| \le |x| + |x'| \le \nu(\mathbf{v}) + \nu(\mathbf{v}')$ e $|(x + x') + (y + y')| \le |x + y| + |x' + y'| \le \nu(\mathbf{v}) + \nu(\mathbf{v}')$. Quindi il maggiore dei due è al più $\nu(\mathbf{v}) + \nu(\mathbf{v}')$.
:::

::: solution exr:rn-norm-constants
1. Da $x^2 + y^2 \le x^2 + 4y^2 \le 4(x^2 + y^2)$ si ricava $\lVert \mathbf{x} \rVert \le \nu(\mathbf{x}) \le 2 \lVert \mathbf{x} \rVert$. Le costanti $c = 1$ e $C = 2$ sono ottimali, poiché $\mathbf{e}_1$ dà l'uguaglianza a sinistra e $\mathbf{e}_2$ a destra. La palla unitaria di $\nu$ è l'ellisse $x^2 + 4y^2 \le 1$ con semiassi 1 e $\tfrac12$. Essa è contenuta nel disco unitario e lo tocca in $(\pm 1, 0)$.
2. Ciascun $|x_i| \le \lVert \mathbf{x} \rVert_\infty$, e sommando $n$ disuguaglianze di questo tipo si ottiene la tesi. Per $\mathbf{x} = (1, \dots, 1)$ entrambi i membri valgono $n$, quindi nessuna costante minore funziona.
3. La disuguaglianza è l'@eq:rn-cauchy-schwarz per $(|x_1|, \dots, |x_n|)$ e $(1, \dots, 1)$. L'uguaglianza vale esattamente quando $(|x_1|, \dots, |x_n|)$ è un multiplo di $(1, \dots, 1)$, cioè quando $|x_1| = |x_2| = \dots = |x_n|$.
:::

::: solution exr:rn-distance-sets
1. Si eleva al quadrato la condizione: $\lVert \mathbf{x} - \mathbf{p} \rVert^2 = \lVert \mathbf{x} - \mathbf{q} \rVert^2$ diventa $-2\mathbf{p} \cdot \mathbf{x} + \lVert \mathbf{p} \rVert^2 = -2\mathbf{q} \cdot \mathbf{x} + \lVert \mathbf{q} \rVert^2$, cioè
$$ 2(\mathbf{q} - \mathbf{p}) \cdot \mathbf{x} = \lVert \mathbf{q} \rVert^2 - \lVert \mathbf{p} \rVert^2 . $$
Poiché $\mathbf{q} - \mathbf{p} \ne \mathbf{0}$, questa è un iperpiano con vettore normale $\mathbf{q} - \mathbf{p}$. Il punto medio $\tfrac12(\mathbf{p} + \mathbf{q})$ gli appartiene, perché $(\mathbf{q} - \mathbf{p}) \cdot (\mathbf{p} + \mathbf{q}) = \lVert \mathbf{q} \rVert^2 - \lVert \mathbf{p} \rVert^2$.
2. Sia $\mathbf{x}$ un punto del primo iperpiano. Per la @prop:rn-distance-hyperplane la sua distanza dal secondo è $|\mathbf{a} \cdot \mathbf{x} - b_2| / \lVert \mathbf{a} \rVert = |b_1 - b_2| / \lVert \mathbf{a} \rVert$, lo stesso numero per ogni $\mathbf{x}$. Quindi la distanza minima tra i due iperpiani è $|b_1 - b_2| / \lVert \mathbf{a} \rVert$.
:::

::: solution exr:rn-operator-compute
1. Gli autovalori della matrice simmetrica $A$ sono $(5 \pm \sqrt 5)/2$, quindi $\lVert A \rVert = (5 + \sqrt 5)/2 \approx 3.6180339887$. Un programma in `float64` stampa:

| $m$ | stima | errore |
| --- | --- | --- |
| 4 | 3.5355339059 | $8.3 \cdot 10^{-2}$ |
| 16 | 3.6160899109 | $1.9 \cdot 10^{-3}$ |
| 64 | 3.6177476645 | $2.9 \cdot 10^{-4}$ |
| 256 | 3.6180312091 | $2.8 \cdot 10^{-6}$ |

2. $A(-\mathbf{u}) = -A\mathbf{u}$ ha la stessa norma di $A\mathbf{u}$, e gli angoli da $\pi$ a $2\pi$ danno i vettori $-\mathbf{u}$ per gli angoli da 0 a $\pi$.
3. La funzione $g(t) = \lVert A\mathbf{u}(t) \rVert^2$ è una combinazione di $\cos^2 t$, $\sin^2 t$ e $\sin t \cos t$, quindi è liscia, e la sua derivata è 0 nell'angolo ottimale $t^*$, qui $\arctan\big((1 + \sqrt 5)/2\big) \approx 58.3$ gradi. Intorno a $t^*$, $g(t) = g(t^*) - c(t - t^*)^2$ a meno di termini più piccoli, come per il vertice di una parabola. L'angolo della griglia più vicino dista al più $\pi/(2m)$ da $t^*$, quindi l'errore è al più circa $c\pi^2/(4m^2)$. La tabella decresce almeno a questa velocità; i suoi passi esatti dipendono da quanto un angolo della griglia è vicino a $t^*$.
:::

::: solution exr:rn-triangle-lean
Mathlib dimostra entrambe le disuguaglianze per ogni gruppo normato, quindi valgono in `EuclideanSpace ℝ (Fin 3)`:

```lean
example (x y : EuclideanSpace ℝ (Fin 3)) : ‖x + y‖ ≤ ‖x‖ + ‖y‖ :=
  norm_add_le x y

example (x y : EuclideanSpace ℝ (Fin 3)) : |‖x‖ - ‖y‖| ≤ ‖x - y‖ :=
  abs_norm_sub_norm_le x y
```

Le dimostrazioni in Mathlib seguono il testo. La norma di `EuclideanSpace` deriva dal suo prodotto scalare, la disuguaglianza triangolare segue dalla disuguaglianza di Cauchy-Schwarz `real_inner_le_norm`, e la disuguaglianza inversa segue dalla disuguaglianza triangolare come nell'@exr:rn-reverse-triangle. La formula $\lVert \mathbf{x} \rVert = \sqrt{x_1^2 + x_2^2 + x_3^2}$ è il teorema `EuclideanSpace.norm_eq`.
:::

::: hint exr:rn-max-row-sum
1. Per $\lVert \mathbf{x} \rVert_\infty \le 1$, $|(A\mathbf{x})_i| \le \sum_j |a_{ij}| \, |x_j| \le \sum_j |a_{ij}|$. Per l'uguaglianza, prendi la riga $i$ con la somma maggiore e poni $x_j = 1$ dove $a_{ij} \ge 0$ e $x_j = -1$ dove $a_{ij} < 0$.
2. $\lVert A\mathbf{x} \rVert_1 \le \sum_i \sum_j |a_{ij}| \, |x_j| = \sum_j |x_j| \sum_i |a_{ij}|$, che è al più la somma di colonna maggiore moltiplicata per $\lVert \mathbf{x} \rVert_1$. Per l'uguaglianza prendi $\mathbf{x} = \mathbf{e}_j$ per la colonna migliore.
3. Per $S$ entrambi valgono 2, maggiori di $\lVert S \rVert \approx 1.618$.
:::

::: hint exr:rn-two-by-two
La traccia di $A^{\mathsf T} A$ è la somma dei quadrati degli elementi di $A$, che è $s$, e il suo determinante è $\Delta^2$. Quindi i suoi autovalori sono le radici di $\lambda^2 - s\lambda + \Delta^2 = 0$, e $\lVert A \rVert^2$ è la radice maggiore per il @thm:norm-sigma. Per $S$, $s = 3$ e $\Delta = 1$ danno $(3 + \sqrt 5)/2$. Per il punto 3, l'uguaglianza significa $s = 2|\Delta|$, e $s - 2\Delta = (a - d)^2 + (b + c)^2$, $s + 2\Delta = (a + d)^2 + (b - c)^2$.
:::

::: hint exr:rn-norms-compact
Per l'@exr:rn-reverse-triangle e la stima superiore nella sua dimostrazione, $|\nu(\mathbf{x}) - \nu(\mathbf{y})| \le \nu(\mathbf{x} - \mathbf{y}) \le C \lVert \mathbf{x} - \mathbf{y} \rVert$, quindi $\nu$ è continua. La sfera unitaria è chiusa e limitata, quindi $\nu$ ammette un minimo $c = \nu(\mathbf{a})$ su di essa, e $c > 0$ perché $\mathbf{a} \ne \mathbf{0}$. Per $\mathbf{x} \ne \mathbf{0}$, $\nu(\mathbf{x}) = \lVert \mathbf{x} \rVert \, \nu(\mathbf{x} / \lVert \mathbf{x} \rVert) \ge c \lVert \mathbf{x} \rVert$.
:::

::: hint exr:rn-equality-triangle
1. Elevando al quadrato come nella dimostrazione della disuguaglianza triangolare, l'uguaglianza significa $\mathbf{x} \cdot \mathbf{y} = \lVert \mathbf{x} \rVert \, \lVert \mathbf{y} \rVert$. Usa il caso di uguaglianza della disuguaglianza di Cauchy-Schwarz e osserva il segno del fattore.
2. Per la norma del massimo prendi $(1, 0)$ e $(1, 1)$; per la norma 1 prendi $(1, 0)$ e $(0, 1)$.
3. Se un tale $B$ esiste, applica il punto 1 a $B\mathbf{x}$ e $B\mathbf{y}$ con i vettori del punto 2 per la norma del massimo. Poiché $B$ è invertibile, $B\mathbf{x}$ e $B\mathbf{y}$ non sono multipli l'uno dell'altro.
:::

::: hint exr:rn-minkowski
Per una norma, la palla unitaria è limitata e contiene una palla per il @thm:norms-equivalent, è simmetrica per la regola 2, convessa per le regole 2 e 3, e $\nu(t\mathbf{x}) = t\nu(\mathbf{x}) \le 1$ per ogni $t < 1$ dà $\nu(\mathbf{x}) \le 1$. Per il viceversa, il funzionale di Minkowski è finito perché $K$ contiene una palla, ed è 0 solo in $\mathbf{0}$ perché $K$ è limitata. La simmetria dà la regola 2. Per la regola 3, se $\mathbf{x}/s$ e $\mathbf{y}/t$ appartengono a $K$, allora $(\mathbf{x} + \mathbf{y})/(s + t)$ è un punto del segmento che li unisce. Quest'ultima proprietà dà $\{\nu \le 1\} = K$. Minkowski usò questa corrispondenza tra norme e corpi convessi nella sua geometria dei numeri [@minkowski1896].
:::
