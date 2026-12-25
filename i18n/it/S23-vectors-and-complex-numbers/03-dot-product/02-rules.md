---
title: Regole del prodotto scalare
source: content/S23-vectors-and-complex-numbers/03-dot-product/02-rules.md
source_hash: "a8d07f00"
translator: agent
reviewed_by: ""
---

Con somme e multipli si calcola con le regole del Capitolo 1. Il prodotto scalare ha regole proprie. Molte assomigliano alle regole dei prodotti tra numeri, ma non tutte.

::: proposition prop:dot-rules (Regole del prodotto scalare)
Siano $\mathbf{u}$, $\mathbf{v}$ e $\mathbf{w}$ vettori e sia $t$ un numero. Allora

(a) $\mathbf{u} \cdot \mathbf{v} = \mathbf{v} \cdot \mathbf{u}$;

(b) $\mathbf{u} \cdot (\mathbf{v} + \mathbf{w}) = \mathbf{u} \cdot \mathbf{v} + \mathbf{u} \cdot \mathbf{w}$;

(c) $(t\mathbf{u}) \cdot \mathbf{v} = t(\mathbf{u} \cdot \mathbf{v}) = \mathbf{u} \cdot (t\mathbf{v})$;

(d) $\mathbf{v} \cdot \mathbf{v} \ge 0$, e $\mathbf{v} \cdot \mathbf{v} = 0$ solo per $\mathbf{v} = \mathbf{0}$.
:::

::: proof
Ogni regola segue dall'@eq:dot-coordinates e da una regola sui numeri. Per la (a), $u_1 v_1 + u_2 v_2 = v_1 u_1 + v_2 u_2$. Per (b),
$$ u_1(v_1 + w_1) + u_2(v_2 + w_2) = (u_1 v_1 + u_2 v_2) + (u_1 w_1 + u_2 w_2). $$
Per la (c), $(t u_1) v_1 + (t u_2) v_2 = t(u_1 v_1 + u_2 v_2)$, e analogamente per $u_1 (t v_1) + u_2 (t v_2)$. Per la (d), $v_1^2 + v_2^2$ è una somma di due quadrati. È 0 solo quando $v_1 = 0$ e $v_2 = 0$.
:::

::: lean prop:dot-rules
:::

Con la (a) e la (b), il prodotto scalare di due somme si sviluppa come un prodotto di due parentesi di numeri. Ogni termine della prima parentesi si moltiplica per ogni termine della seconda.

::: example ex:dot-expand
Per tutti i vettori $\mathbf{u}$ e $\mathbf{v}$:
$$ \lVert \mathbf{u} + \mathbf{v} \rVert^2 = (\mathbf{u} + \mathbf{v}) \cdot (\mathbf{u} + \mathbf{v}) = \mathbf{u} \cdot \mathbf{u} + \mathbf{u} \cdot \mathbf{v} + \mathbf{v} \cdot \mathbf{u} + \mathbf{v} \cdot \mathbf{v} = \lVert \mathbf{u} \rVert^2 + 2\,\mathbf{u} \cdot \mathbf{v} + \lVert \mathbf{v} \rVert^2. $$ {#eq:dot-square-sum}
Allo stesso modo,
$$ \lVert \mathbf{u} - \mathbf{v} \rVert^2 = \lVert \mathbf{u} \rVert^2 - 2\,\mathbf{u} \cdot \mathbf{v} + \lVert \mathbf{v} \rVert^2, \qquad (\mathbf{u} + \mathbf{v}) \cdot (\mathbf{u} - \mathbf{v}) = \lVert \mathbf{u} \rVert^2 - \lVert \mathbf{v} \rVert^2. $$ {#eq:dot-square-difference}
Sono le formule per $(a + b)^2$, $(a - b)^2$ e $(a + b)(a - b)$ dell'algebra, con prodotti scalari al posto dei prodotti.
:::

Le identità danno fatti di geometria senza nemmeno disegnare gli angoli. Eccone una sul parallelogramma.

::: example ex:dot-diagonals
In un parallelogramma con lati $\mathbf{u}$ e $\mathbf{v}$, le diagonali sono $\mathbf{u} + \mathbf{v}$ e $\mathbf{u} - \mathbf{v}$ (@fig:dot-diagonals). Somma le prime due identità:
$$ \lVert \mathbf{u} + \mathbf{v} \rVert^2 + \lVert \mathbf{u} - \mathbf{v} \rVert^2 = 2\lVert \mathbf{u} \rVert^2 + 2\lVert \mathbf{v} \rVert^2. $$
Quindi la somma dei quadrati delle due diagonali è uguale alla somma dei quadrati dei quattro lati. Per un rettangolo con lati 3 e 4, entrambe le diagonali misurano 5, e $25 + 25 = 2 \cdot 9 + 2 \cdot 16$.
:::

::: figure fig:dot-diagonals {fig=s23-dot-diagonals width=0.6}
Un parallelogramma con lati $\mathbf{u} = (4, 1)$ e $\mathbf{v} = (1, 3)$. Le sue diagonali sono $\mathbf{u} + \mathbf{v} = (5, 4)$ e $\mathbf{u} - \mathbf{v} = (3, -2)$, e $41 + 13 = 2 \cdot 17 + 2 \cdot 10$.
:::

## Regole che non valgono

Due regole dei numeri non hanno un corrispondente per il prodotto scalare.

Per i numeri, $ab = ac$ con $a \ne 0$ dà $b = c$. Per i vettori questo non vale. Sia $\mathbf{u} = (2, 1)$, $\mathbf{v} = (3, 0)$ e $\mathbf{w} = (1, 4)$. Allora $\mathbf{u} \cdot \mathbf{v} = 6$ e $\mathbf{u} \cdot \mathbf{w} = 2 + 4 = 6$, ma $\mathbf{v} \ne \mathbf{w}$. La @fig:dot-no-cancel mostra il perché: il prodotto scalare con $\mathbf{u}$ misura solo quanto un vettore si estende nella direzione di $\mathbf{u}$. La Sezione 4 lo dirà in modo preciso.

::: figure fig:dot-no-cancel {fig=s23-dot-no-cancel width=0.55}
I vettori $\mathbf{v} = (3, 0)$ e $\mathbf{w} = (1, 4)$ hanno lo stesso prodotto scalare 6 con $\mathbf{u} = (2, 1)$. Le loro frecce da $O$ terminano su una retta perpendicolare a $\mathbf{u}$. Ogni vettore che termina su questa retta ha prodotto scalare 6 con $\mathbf{u}$.
:::

::: pitfall pit:dot-no-cancel (Niente cancellazione nel prodotto scalare)
Da $\mathbf{u} \cdot \mathbf{v} = \mathbf{u} \cdot \mathbf{w}$ non puoi concludere $\mathbf{v} = \mathbf{w}$, nemmeno quando $\mathbf{u} \ne \mathbf{0}$. Puoi concludere $\mathbf{u} \cdot (\mathbf{v} - \mathbf{w}) = 0$, per la regola (b). Inoltre non esiste la divisione per un vettore: $\mathbf{u} \cdot \mathbf{v} = 6$ non dà $\mathbf{v} = 6 / \mathbf{u}$.
:::

La seconda regola che non vale è la legge associativa $(ab)c = a(bc)$. Per i vettori, $(\mathbf{u} \cdot \mathbf{v})\,\mathbf{w}$ è un multiplo di $\mathbf{w}$, e $\mathbf{u}\,(\mathbf{v} \cdot \mathbf{w})$ è un multiplo di $\mathbf{u}$. In generale sono vettori diversi. Con $\mathbf{u} = \mathbf{e}_1$, $\mathbf{v} = \mathbf{e}_1$ e $\mathbf{w} = \mathbf{e}_2$, il primo è $\mathbf{e}_2$ e il secondo è $\mathbf{0}$.

::: check chk:dot-rules
1. Sia $\lVert \mathbf{u} \rVert = 2$, $\lVert \mathbf{v} \rVert = 5$ e $\mathbf{u} \cdot \mathbf{v} = 3$. Calcola $\lVert \mathbf{u} + \mathbf{v} \rVert^2$ e $(\mathbf{u} + \mathbf{v}) \cdot (\mathbf{u} - \mathbf{v})$.
2. Sviluppa $(2\mathbf{u} - \mathbf{v}) \cdot \mathbf{w}$.
3. Trova un vettore $\mathbf{w} \ne (0, 5)$ tale che $(1, 1) \cdot \mathbf{w} = (1, 1) \cdot (0, 5)$.
:::
