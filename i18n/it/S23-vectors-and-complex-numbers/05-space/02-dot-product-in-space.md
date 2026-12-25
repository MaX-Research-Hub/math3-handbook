---
title: Il prodotto scalare nello spazio
source: content/S23-vectors-and-complex-numbers/05-space/02-dot-product-in-space.md
source_hash: "61c133fc"
translator: agent
reviewed_by: ""
---

Il filo di luci della @fig:space-opening sale di 2 m mentre attraversa la stanza. È ripido o quasi orizzontale? Per rispondere, abbiamo bisogno dell'angolo tra due vettori nello spazio. Nel piano, nel Capitolo 3 abbiamo trovato gli angoli con il prodotto scalare. Nello spazio lo stesso metodo funziona con un termine in più.

## Il prodotto scalare con tre componenti

Per $\mathbf{u} = (u_1, u_2, u_3)$ e $\mathbf{v} = (v_1, v_2, v_3)$, il [[dot-product>|prodotto scalare]] è
$$ \mathbf{u} \cdot \mathbf{v} = u_1 v_1 + u_2 v_2 + u_3 v_3. $$ {#eq:space-dot}
Per esempio, $(1, 2, 3) \cdot (4, -5, 6) = 4 - 10 + 18 = 12$. Le regole del Capitolo 3 valgono con le stesse dimostrazioni: $\mathbf{u} \cdot \mathbf{v} = \mathbf{v} \cdot \mathbf{u}$, $\mathbf{u} \cdot (\mathbf{v} + \mathbf{w}) = \mathbf{u} \cdot \mathbf{v} + \mathbf{u} \cdot \mathbf{w}$, $(t\mathbf{u}) \cdot \mathbf{v} = t(\mathbf{u} \cdot \mathbf{v})$, e
$$ \mathbf{v} \cdot \mathbf{v} = v_1^2 + v_2^2 + v_3^2 = \lVert \mathbf{v} \rVert^2 $$
per il @thm:space-length.

## L'angolo tra due vettori

L'[[angle>|angolo]] tra due vettori non nulli nello spazio è l'angolo tra le loro frecce disegnate da uno stesso punto, da $0^\circ$ a $180^\circ$. Due frecce che partono da uno stesso punto stanno in un piano, quindi si tratta di un angolo della geometria piana.

::: proposition prop:space-angle (Angolo nello spazio)
Siano $\mathbf{u}$ e $\mathbf{v}$ vettori non nulli nello spazio, e sia $\theta$ l'angolo tra di loro. Allora
$$ \cos\theta = \frac{\mathbf{u} \cdot \mathbf{v}}{\lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert}. $$ {#eq:space-angle}
In particolare, $\mathbf{u}$ e $\mathbf{v}$ sono perpendicolari se e solo se $\mathbf{u} \cdot \mathbf{v} = 0$.
:::

::: proof
Sia $\overrightarrow{OU} = \mathbf{u}$ e $\overrightarrow{OV} = \mathbf{v}$. Se $O$, $U$ e $V$ non stanno su una stessa retta, stanno in un piano e formano un triangolo con l'angolo $\theta$ in $O$. Il teorema del coseno della geometria dà
$$ UV^2 = OU^2 + OV^2 - 2 \cdot OU \cdot OV \cos\theta. $$
Per le proprietà del prodotto scalare, $UV^2 = \lVert \mathbf{v} - \mathbf{u} \rVert^2 = (\mathbf{v} - \mathbf{u}) \cdot (\mathbf{v} - \mathbf{u}) = \lVert \mathbf{u} \rVert^2 + \lVert \mathbf{v} \rVert^2 - 2\,\mathbf{u} \cdot \mathbf{v}$. Confrontiamo le due uguaglianze: $\mathbf{u} \cdot \mathbf{v} = \lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert \cos\theta$. Se $O$, $U$ e $V$ stanno su una stessa retta, allora $\mathbf{v} = k\mathbf{u}$ con $k \ne 0$, e $\theta$ vale $0^\circ$ per $k > 0$ e $180^\circ$ per $k < 0$. Allora entrambi i membri dell'@eq:space-angle valgono $k / |k| = \pm 1$. Infine, $\theta = 90^\circ$ esattamente quando $\cos\theta = 0$, cioè quando $\mathbf{u} \cdot \mathbf{v} = 0$.
:::

::: lean prop:space-angle
:::

Quindi il criterio per vettori perpendicolari è lo stesso che nel piano. Per esempio, $(1, 2, 2) \cdot (2, 1, -2) = 2 + 2 - 4 = 0$, quindi questi due vettori sono perpendicolari, benché nessuna componente sia $0$. Un disegno delle due frecce può nascondere questo fatto, perché un disegno su un foglio altera gli angoli.

::: example ex:space-cube-diagonal
Che angolo forma la diagonale di un cubo con uno spigolo? Considera il cubo unitario con vertici $(0, 0, 0)$ e $(1, 1, 1)$. Nel vertice $V = (1, 0, 0)$, lo spigolo segue la direzione $\mathbf{e}_2 = (0, 1, 0)$, mentre la diagonale va verso $(0, 1, 1)$, lungo $\mathbf{w} = (-1, 1, 1)$ (@fig:space-cube-angle). Per l'@eq:space-angle,
$$ \cos\theta = \frac{(0, 1, 0) \cdot (-1, 1, 1)}{1 \cdot \sqrt{3}} = \frac{1}{\sqrt{3}}, $$
quindi $\theta \approx 54.7^\circ$. Ogni cubo dà lo stesso angolo, perché un cubo più grande è una copia ingrandita di questo.
:::

::: figure fig:space-cube-angle {fig=s23-space-cube-angle width=0.5}
Una diagonale e uno spigolo di un cubo si incontrano nel vertice $V$ e formano un angolo di circa $54.7^\circ$, con $\cos\theta = 1 / \sqrt{3}$.
:::

## L'angolo del filo

L'angolo tra una retta e il pavimento è l'angolo tra la retta e la sua ombra sul pavimento, quando la luce cade verticalmente. L'ombra di un vettore $(x, y, z)$ sul pavimento è $(x, y, 0)$.

::: example ex:space-string-angle
Il filo dell'@ex:space-string ha direzione $\mathbf{v} = (-3, 6, 2)$, di lunghezza 7. La sua ombra è $\mathbf{s} = (-3, 6, 0)$, di lunghezza $\sqrt{45}$. Per l'@eq:space-angle,
$$ \cos\varphi = \frac{9 + 36 + 0}{7\sqrt{45}} = \frac{\sqrt{45}}{7} \approx 0.958, $$
quindi il filo forma un angolo $\varphi \approx 16.6^\circ$ con il pavimento. È quasi orizzontale. L'angolo con la verticale $\mathbf{e}_3$ ha $\cos = 2/7$, cioè circa $73.4^\circ = 90^\circ - 16.6^\circ$, come deve essere.
:::

La [[vector-projection|proiezione]] del Capitolo 3 funziona nello spazio con la stessa formula, $\operatorname{proj}_{\mathbf{v}} \mathbf{u} = \frac{\mathbf{u} \cdot \mathbf{v}}{\mathbf{v} \cdot \mathbf{v}}\mathbf{v}$. L'ombra $\mathbf{s}$ qui sopra è una proiezione di un tipo diverso, su un piano, e l'@exr:space-shadow mette in relazione le due.

::: pitfall pit:space-many-perpendicular (Nello spazio, molte direzioni sono perpendicolari a un vettore)
Nel piano, tutti i vettori perpendicolari a un vettore non nullo $\mathbf{n}$ sono multipli di un singolo vettore; il Capitolo 4 ha usato questo fatto. Nello spazio è falso. I vettori $(1, 0, 0)$ e $(0, 1, 0)$ sono entrambi perpendicolari a $\mathbf{e}_3$, e non sono paralleli. Tutti i vettori perpendicolari a $\mathbf{e}_3$ stanno lungo il pavimento. Quindi una retta nello spazio non ha una sola direzione normale, e un vettore normale appartiene a un piano, come mostra la @sec:planes.
:::

::: check chk:dot-product-in-space
1. Calcola $(2, -1, 3) \cdot (1, 4, 1)$. I due vettori sono perpendicolari?
2. Trova un numero $k$ tale che $(1, k, 2) \cdot (3, 1, -1) = 0$.
3. Trova l'angolo tra $(1, 1, 0)$ e $(1, 0, 1)$.
:::
