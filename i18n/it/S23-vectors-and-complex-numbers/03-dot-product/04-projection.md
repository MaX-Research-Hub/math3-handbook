---
title: Proiezione
source: content/S23-vectors-and-complex-numbers/03-dot-product/04-projection.md
source_hash: "0d49c636"
translator: agent
reviewed_by: ""
---

Con il sole a picco, un bastone inclinato su un terreno piano proietta la sua ombra esattamente sotto di sé. L'ombra è la parte del bastone lungo il terreno. Allo stesso modo, ogni vettore $\mathbf{u}$ ha una parte lungo un dato vettore $\mathbf{v}$: si cala la perpendicolare dall'estremo di $\mathbf{u}$ alla retta di $\mathbf{v}$ (@fig:dot-projection).

::: figure fig:dot-projection {fig=s23-dot-projection width=0.95}
La proiezione in tre passi. (a) I vettori $\mathbf{u} = (2, 4)$ e $\mathbf{v} = (3, 1)$ da $O$. (b) Si cala la perpendicolare dall'estremo di $\mathbf{u}$ alla retta di $\mathbf{v}$. (c) La proiezione $\mathbf{p} = (3, 1)$ è lungo $\mathbf{v}$, e $\mathbf{u} - \mathbf{p} = (-1, 3)$ è perpendicolare a $\mathbf{v}$.
:::

Cerchiamo la parte $\mathbf{p}$ di $\mathbf{u}$ lungo $\mathbf{v}$. Deve essere un multiplo $\mathbf{p} = t\mathbf{v}$, e il resto $\mathbf{u} - \mathbf{p}$ deve essere perpendicolare a $\mathbf{v}$. Quindi $(\mathbf{u} - t\mathbf{v}) \cdot \mathbf{v} = 0$, cioè $\mathbf{u} \cdot \mathbf{v} - t\,\mathbf{v} \cdot \mathbf{v} = 0$. Da qui si ricava $t$.

::: definition def:dot-projection (Proiezione)
Sia $\mathbf{v} \ne \mathbf{0}$. La **proiezione** di $\mathbf{u}$ su $\mathbf{v}$ è il vettore
$$ \operatorname{proj}_{\mathbf{v}} \mathbf{u} = \frac{\mathbf{u} \cdot \mathbf{v}}{\mathbf{v} \cdot \mathbf{v}}\,\mathbf{v}. $$ {#eq:dot-projection}
:::

::: lean def:dot-projection
:::

La frazione è un numero, un prodotto scalare diviso un prodotto scalare, e moltiplica il vettore $\mathbf{v}$. Quindi la proiezione è un vettore lungo $\mathbf{v}$.

::: theorem thm:dot-projection (Scomposizione di un vettore lungo una direzione)
Sia $\mathbf{v} \ne \mathbf{0}$ e sia $\mathbf{u}$ un vettore. Allora $\mathbf{p} = \operatorname{proj}_{\mathbf{v}} \mathbf{u}$ è un multiplo di $\mathbf{v}$, e $\mathbf{u} - \mathbf{p}$ è perpendicolare a $\mathbf{v}$. Questa scomposizione è l'unica: se $\mathbf{u} = t\mathbf{v} + \mathbf{q}$ con $\mathbf{q} \cdot \mathbf{v} = 0$, allora $t\mathbf{v} = \mathbf{p}$.
:::

::: proof
Il vettore $\mathbf{p}$ è un multiplo di $\mathbf{v}$ per l'@eq:dot-projection. Per le regole della @prop:dot-rules,
$$ (\mathbf{u} - \mathbf{p}) \cdot \mathbf{v} = \mathbf{u} \cdot \mathbf{v} - \frac{\mathbf{u} \cdot \mathbf{v}}{\mathbf{v} \cdot \mathbf{v}}\,(\mathbf{v} \cdot \mathbf{v}) = 0. $$
Per la seconda affermazione, facciamo il prodotto scalare di $\mathbf{u} = t\mathbf{v} + \mathbf{q}$ con $\mathbf{v}$: $\mathbf{u} \cdot \mathbf{v} = t\,\mathbf{v} \cdot \mathbf{v} + 0$. Quindi $t = \frac{\mathbf{u} \cdot \mathbf{v}}{\mathbf{v} \cdot \mathbf{v}}$, e $t\mathbf{v} = \mathbf{p}$.
:::

::: lean thm:dot-projection
:::

::: example ex:dot-projection
Siano $\mathbf{u} = (2, 4)$ e $\mathbf{v} = (3, 1)$, come nella @fig:dot-projection. Allora $\mathbf{u} \cdot \mathbf{v} = 10$ e $\mathbf{v} \cdot \mathbf{v} = 10$, quindi $\operatorname{proj}_{\mathbf{v}} \mathbf{u} = \mathbf{v} = (3, 1)$. Il resto è $\mathbf{u} - \mathbf{p} = (-1, 3)$, e infatti $(-1, 3) \cdot (3, 1) = 0$.
:::

## Il prodotto scalare come proiezione

Quando $\mathbf{v}$ è un [[unit-vector>|versore]], $\mathbf{v} \cdot \mathbf{v} = 1$ e la formula si accorcia: $\operatorname{proj}_{\mathbf{v}} \mathbf{u} = (\mathbf{u} \cdot \mathbf{v})\,\mathbf{v}$. Allora il numero $\mathbf{u} \cdot \mathbf{v}$ è la lunghezza con segno dell'ombra di $\mathbf{u}$ sulla retta di $\mathbf{v}$. È positivo quando l'ombra punta nella direzione di $\mathbf{v}$ e negativo quando punta nel verso opposto (@fig:dot-projection-obtuse).

Per un vettore $\mathbf{v}$ di lunghezza qualsiasi, la stessa lettura dà
$$ \mathbf{u} \cdot \mathbf{v} = \left(\lVert \mathbf{u} \rVert \cos\theta\right) \lVert \mathbf{v} \rVert. $$
La parentesi è la lunghezza con segno della proiezione di $\mathbf{u}$ su $\mathbf{v}$. Quindi il prodotto scalare è questa lunghezza con segno moltiplicata per la lunghezza di $\mathbf{v}$. Ecco l'immagine da tenere a mente: il prodotto scalare misura quanto un vettore si estende lungo l'altro.

::: figure fig:dot-projection-obtuse {fig=s23-dot-projection-obtuse width=0.6}
Quando l'angolo è ottuso, la proiezione ha verso opposto a $\mathbf{v}$. Qui $\mathbf{u} = (-3, 2)$, $\mathbf{v} = (3, 1)$, $\mathbf{u} \cdot \mathbf{v} = -7$, e $\operatorname{proj}_{\mathbf{v}} \mathbf{u} = -0.7\,\mathbf{v} = (-2.1, -0.7)$.
:::

Questo spiega anche la @fig:dot-no-cancel. Tutti i vettori con la stessa proiezione su $\mathbf{u}$ hanno lo stesso prodotto scalare con $\mathbf{u}$. Le loro frecce da $O$ terminano su una retta perpendicolare a $\mathbf{u}$.

::: example ex:dot-ramp
Una cassa di peso 50 N si trova su un piano inclinato che sale di $30^\circ$. Con quanta forza la gravità la trascina lungo il piano e con quanta forza preme sul piano?

Sia $\mathbf{e}_1$ lungo il terreno e $\mathbf{e}_2$ verso l'alto. La gravità è $\mathbf{g} = (0, -50)$, e il versore che sale lungo il piano inclinato è $\mathbf{s} = (\cos 30^\circ, \sin 30^\circ)$. Allora $\mathbf{g} \cdot \mathbf{s} = -50 \sin 30^\circ = -25$, quindi
$$ \operatorname{proj}_{\mathbf{s}} \mathbf{g} = -25\,\mathbf{s}. $$
La gravità trascina la cassa lungo il piano inclinato con 25 N. Il resto, $\mathbf{g} + 25\,\mathbf{s}$, è perpendicolare al piano inclinato. Per il teorema di Pitagora il suo modulo è $\sqrt{50^2 - 25^2} \approx 43.3$ N, e con questa forza la cassa preme sul piano inclinato (@fig:dot-ramp).
:::

::: figure fig:dot-ramp {fig=s23-dot-ramp width=0.6}
La gravità $\mathbf{g}$ su una cassa su un piano inclinato a $30^\circ$, scomposta nella proiezione $-25\,\mathbf{s}$ lungo il piano e in una parte perpendicolare al piano.
:::

## Il punto più vicino su una retta

Il resto $\mathbf{u} - \operatorname{proj}_{\mathbf{v}} \mathbf{u}$ dà la distanza da un punto a una retta per l'origine. Il Capitolo 4 estende questo risultato a tutte le rette.

::: example ex:dot-closest
Trova il punto della retta per $O$ nella direzione $\mathbf{v} = (2, 1)$ più vicino a $P = (1, 5)$, e la distanza da $P$ alla retta.

Sia $\mathbf{u} = \overrightarrow{OP} = (1, 5)$. Allora $\mathbf{u} \cdot \mathbf{v} = 7$ e $\mathbf{v} \cdot \mathbf{v} = 5$, quindi la proiezione è $\tfrac{7}{5}(2, 1) = (2.8, 1.4)$. Questo è il piede $F$ della perpendicolare da $P$ (@fig:dot-closest). Il resto è $\overrightarrow{FP} = (1, 5) - (2.8, 1.4) = (-1.8, 3.6)$, e la distanza è $\sqrt{1.8^2 + 3.6^2} = \sqrt{16.2} \approx 4.02$.

Per ogni altro punto $X$ della retta, $\overrightarrow{XP} = \overrightarrow{XF} + \overrightarrow{FP}$, e le due parti sono perpendicolari. Per l'@eq:dot-square-sum, $XP^2 = XF^2 + FP^2 > FP^2$. Quindi $F$ è il punto più vicino.
:::

::: figure fig:dot-closest {fig=s23-dot-closest width=0.55}
Il piede $F$ della perpendicolare da $P = (1, 5)$ alla retta per $O$ nella direzione $(2, 1)$. Il vettore $\overrightarrow{OF}$ è la proiezione di $\overrightarrow{OP}$, e $F$ è il punto della retta più vicino a $P$.
:::

::: pitfall pit:dot-projection-divide (Dividere per il quadrato della lunghezza)
La proiezione divide per $\mathbf{v} \cdot \mathbf{v} = \lVert \mathbf{v} \rVert^2$, non per $\lVert \mathbf{v} \rVert$. La forma breve $(\mathbf{u} \cdot \mathbf{v})\,\mathbf{v}$ è corretta solo per un versore $\mathbf{v}$. Prova la tua formula con $\mathbf{u} = \mathbf{v}$: la proiezione di $\mathbf{v}$ su sé stesso deve essere $\mathbf{v}$, e $\frac{\mathbf{v} \cdot \mathbf{v}}{\mathbf{v} \cdot \mathbf{v}}\mathbf{v} = \mathbf{v}$ supera la verifica.
:::

::: check chk:dot-projection
1. Calcola $\operatorname{proj}_{\mathbf{v}} \mathbf{u}$ per $\mathbf{u} = (4, 2)$ e $\mathbf{v} = (1, 1)$.
2. Calcola $\operatorname{proj}_{\mathbf{e}_1} (5, -3)$ e $\operatorname{proj}_{\mathbf{e}_2} (5, -3)$.
3. Se $\mathbf{u} \cdot \mathbf{v} < 0$, in che verso punta $\operatorname{proj}_{\mathbf{v}} \mathbf{u}$?
:::
