---
title: La legge del parallelogramma
source: content/N7-functional-analysis/02-hilbert-spaces/02-hilb-parallelogram.md
source_hash: "b1353b11"
translator: agent
reviewed_by: ""
---

Prendi $x = (2, 0)$ e $y = (1, \frac32)$ nel piano con la sua norma euclidea. Generano il parallelogramma della @fig:hilb-parallelogram, con le diagonali $x + y = (3, \frac32)$ e $x - y = (1, -\frac32)$. I quadrati delle diagonali hanno somma $\frac{45}{4} + \frac{13}{4} = \frac{29}{2}$. Anche i quadrati dei quattro lati hanno somma $2 \cdot 4 + 2 \cdot \frac{13}{4} = \frac{29}{2}$. Questa uguaglianza vale per ogni parallelogramma del piano, e decide quali norme vengono da un prodotto scalare.

::: figure fig:hilb-parallelogram {fig=n7-hilb-parallelogram width=0.6}
Il parallelogramma con i lati $x = (2, 0)$ e $y = (1, \frac32)$, e le sue diagonali $x + y$ e $x - y$ (linee tratteggiate). La somma dei quadrati delle due diagonali, $\frac{29}{2}$, è uguale alla somma dei quadrati dei quattro lati.
:::

::: definition def:hilb-parallelogram-law (Legge del parallelogramma)
Sia $X$ uno spazio normato su $\mathbb{K}$. La sua norma soddisfa la **legge del parallelogramma** se
$$ \lVert x + y \rVert^2 + \lVert x - y \rVert^2 = 2 \lVert x \rVert^2 + 2 \lVert y \rVert^2 \qquad \text{per ogni } x, y \in X . $$
:::

::: lean def:hilb-parallelogram-law
:::

Se la norma viene da un prodotto scalare, allora $\lVert x \pm y \rVert^2 = \lVert x \rVert^2 \pm 2 \operatorname{Re} \langle x, y \rangle + \lVert y \rVert^2$. Somma i due segni, e i termini con $\operatorname{Re} \langle x, y \rangle$ si cancellano. Quindi la norma di ogni spazio con prodotto scalare soddisfa la legge, con scalari reali o complessi. Nel triangolo con vertici $0$, $x$ e $y$, la legge dà la lunghezza della mediana da $0$:
$$ \Big\lVert \frac{x + y}{2} \Big\rVert^2 = \frac12 \lVert x \rVert^2 + \frac12 \lVert y \rVert^2 - \frac14 \lVert x - y \rVert^2 . $$
La dimostrazione del teorema di proiezione in N6 usa la legge in questa forma.

## Il prodotto scalare dalla norma

In uno spazio con prodotto scalare reale, $\langle x, y \rangle = \frac14 \big( \lVert x + y \rVert^2 - \lVert x - y \rVert^2 \big)$, per lo sviluppo qui sopra. In uno spazio con prodotto scalare complesso l'identità di polarizzazione di A2 (@prop:cip-polarization) dà
$$ \langle x, y \rangle = \frac14 \sum_{k=0}^{3} i^k \lVert i^k x + y \rVert^2 . $$
Quindi la norma determina il prodotto scalare. L'esempio successivo usa questo fatto per recuperare un prodotto scalare da una norma.

::: example ex:hilb-polarization-plane (Un prodotto scalare dalla sua norma)
Su $\mathbb{R}^2$ poni $\lVert (a, b) \rVert = (a^2 + a b + b^2)^{1/2}$. La polarizzazione reale dà
$$ \langle e_1, e_2 \rangle = \frac14 \big( \lVert (1, 1) \rVert^2 - \lVert (1, -1) \rVert^2 \big) = \frac14 (3 - 1) = \frac12 , $$
e $\langle e_1, e_1 \rangle = \langle e_2, e_2 \rangle = 1$. Quindi la norma viene da $\langle u, v \rangle = u^{\mathsf T} G v$ con $G = \begin{pmatrix} 1 & 1/2 \\ 1/2 & 1 \end{pmatrix}$, che è definita positiva. La sfera unitaria è l'ellisse $a^2 + a b + b^2 = 1$. I suoi semiassi sono lungo $(1, 1)$ e $(1, -1)$, con lunghezze $\sqrt{2/3} \approx 0.816$ e $\sqrt2 \approx 1.414$.
:::

La legge coinvolge solo due vettori alla volta. Jordan e von Neumann dimostrarono che questo è anche sufficiente [@jordanvonneumann1935].

::: theorem thm:hilb-jordan-von-neumann (Jordan e von Neumann)
Sia $X$ uno spazio normato su $\mathbb{K}$. Esiste un prodotto scalare su $X$ con $\langle x, x \rangle = \lVert x \rVert^2$ per ogni $x$ esattamente quando la norma soddisfa la legge del parallelogramma. Il prodotto scalare è allora dato dalle formule di polarizzazione qui sopra.
:::

::: proof
Abbiamo mostrato sopra che una norma che viene da un prodotto scalare soddisfa la legge. Per il viceversa con $\mathbb{K} = \mathbb{R}$, vedi l'@exr:nsp-parallelogram: la sua soluzione mostra che $s(x, y) = \frac14 \big( \lVert x + y \rVert^2 - \lVert x - y \rVert^2 \big)$ è una forma bilineare simmetrica con $s(x, x) = \lVert x \rVert^2$.

Sia $\mathbb{K} = \mathbb{C}$. Se usiamo solo gli scalari reali, $X$ è uno spazio normato reale la cui norma soddisfa la legge, quindi il caso reale dà la forma $s$. Poiché $\lVert i z \rVert = \lVert z \rVert$, la formula per $s$ dà $s(i x, i y) = s(x, y)$. Allora $s(x, i y) = s(i (-i x), i y) = s(-i x, y) = -s(i x, y)$, e $s(i x, x) = -s(x, i x) = -s(i x, x)$, quindi $s(i x, x) = 0$. Poni
$$ \langle x, y \rangle = s(x, y) + i \, s(i x, y) . $$
È additiva e lineare sui reali in $y$, poiché lo è $s$. Inoltre $\langle x, i y \rangle = -s(i x, y) + i \, s(x, y) = i \langle x, y \rangle$, quindi è lineare sui complessi in $y$. Poi $\langle y, x \rangle = s(x, y) + i \, s(x, i y) = s(x, y) - i \, s(i x, y) = \overline{\langle x, y \rangle}$, quindi è semilineare in $x$. Infine $\langle x, x \rangle = s(x, x) = \lVert x \rVert^2$, ed è positiva per $x \ne 0$.
:::

::: lean thm:hilb-jordan-von-neumann
:::

Il teorema ha una lettura geometrica. Su un piano reale una norma che viene da un prodotto scalare ha una sfera unitaria che è un'ellisse. Quindi uno spazio normato reale è uno spazio con prodotto scalare esattamente quando la sfera unitaria di ogni piano per $0$ è un'ellisse.

## Norme che non soddisfano la legge

Per mostrare che una norma non viene da nessun prodotto scalare, basta una coppia $x, y$ che non soddisfa la legge. La @fig:hilb-law-fails mostra una coppia così per $\ell^1$, accanto all'ellisse dell'@ex:hilb-polarization-plane.

::: figure fig:hilb-law-fails {fig=n7-hilb-law-fails width=0.9}
A sinistra: la sfera unitaria di $\lVert \cdot \rVert_1$ nel piano, un quadrato con le diagonali sugli assi. I lati $e_1$ e $e_2$ hanno norma $1$, e le diagonali $e_1 \pm e_2$ hanno norma $2$, quindi la legge darebbe $8 = 4$, che è falso. A destra: la sfera unitaria $a^2 + a b + b^2 = 1$ della norma dell'@ex:hilb-polarization-plane, un'ellisse con assi lungo $(1, 1)$ e $(1, -1)$.
:::

::: example ex:hilb-law-fails (Spazi di Banach che non sono spazi di Hilbert)
1. In $\ell^p$ con $1 \le p < \infty$, prendi $e_1$ e $e_2$. Allora $\lVert e_1 \pm e_2 \rVert_p = 2^{1/p}$, quindi il primo membro della legge è $2 \cdot 2^{2/p}$ e il secondo è $4$. Sono uguali solo per $p = 2$.
2. In $\ell^\infty$ e in $c_0$, $\lVert e_1 \pm e_2 \rVert_\infty = 1$, e i due membri sono $2$ e $4$.
3. In $C[0, 1]$ con la norma del sup, prendi $f = 1$ e $g(x) = x$. Allora $\lVert f + g \rVert_\infty = 2$, $\lVert f - g \rVert_\infty = 1$ e $\lVert f \rVert_\infty = \lVert g \rVert_\infty = 1$. I due membri sono $5$ e $4$.
:::

Quindi questi spazi completi non sono spazi di Hilbert.

::: check chk:hilb-parallelogram
1. Verifica la legge del parallelogramma per $x = (1, 2)$ e $y = (3, -1)$ nel piano euclideo.
2. In uno spazio con prodotto scalare reale, $\lVert x + y \rVert = 5$ e $\lVert x - y \rVert = 3$. Trova $\langle x, y \rangle$.
3. La norma $\lVert (a, b) \rVert = \max(|a|, |b|)$ su $\mathbb{R}^2$ ha una sfera unitaria che è un'ellisse? Che cosa dice il @thm:hilb-jordan-von-neumann a questo proposito?
:::
