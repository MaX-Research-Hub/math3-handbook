---
title: Composizione di soluzioni
source: content/T1-elementary-number-theory/08-pell/02-pell-composition.md
source_hash: "cadc5e1f"
translator: agent
reviewed_by: ""
---

La scoperta di Brahmagupta è un'identità. Si verifica sviluppando i due membri.

::: proposition prop:pell-composition (Composizione di Brahmagupta)
Per ogni $x, y, u, v$ e $d$,
$$
(x^2 - d y^2)(u^2 - d v^2) = (xu + dyv)^2 - d(xv + yu)^2 .
$$
Quindi se $(x, y)$ risolve $x^2 - d y^2 = k$ e $(u, v)$ risolve $u^2 - d v^2 = k'$, allora $(xu + dyv, xv + yu)$ risolve l'equazione con secondo membro $kk'$.
:::

Per $d = -1$ questa è l'identità per le somme di due quadrati della @prop:sqs-brahmagupta. Comporre la soluzione $(3, 2)$ di $x^2 - 2y^2 = 1$ con se stessa dà $(9 + 8, 6 + 6) = (17, 12)$, e componendo ancora ottieni $(99, 70)$. Così una soluzione ne genera infinite altre.

## Numeri della forma $x + y\sqrt d$

L'identità appare più chiara nell'anello $\mathbb{Z}[\sqrt d]$ dei numeri $x + y\sqrt d$ con $x$ e $y$ interi. Poiché $\sqrt d$ è irrazionale, $x$ e $y$ sono determinati dal numero. Il coniugato di $\alpha = x + y\sqrt d$ è $\alpha' = x - y\sqrt d$, e la sua norma è
$$
N(\alpha) = \alpha \alpha' = x^2 - d y^2 .
$$
La coniugazione rispetta somme e prodotti, quindi $(\alpha\beta)' = \alpha'\beta'$. Allora $N(\alpha\beta) = \alpha\beta\alpha'\beta' = N(\alpha) N(\beta)$, che è di nuovo la @prop:pell-composition: $(x + y\sqrt d)(u + v\sqrt d) = (xu + dyv) + (xv + yu)\sqrt d$.

Quindi una soluzione dell'equazione di Pell è un numero $\alpha \in \mathbb{Z}[\sqrt d]$ con $N(\alpha) = 1$. Il suo inverso è $\alpha^{-1} = \alpha'$, che appartiene di nuovo a $\mathbb{Z}[\sqrt d]$. Un prodotto di due soluzioni è una soluzione, e $1 = 1 + 0\sqrt d$ è una soluzione. Così le soluzioni formano un gruppo rispetto alla moltiplicazione: i numeri di norma 1 in $\mathbb{Z}[\sqrt d]$.

Per $d = 2$ la soluzione $3 + 2\sqrt 2$ agisce sul piano così:
$$
(x, y) \mapsto (3x + 4y, 2x + 3y),
$$
la matrice della moltiplicazione per $3 + 2\sqrt 2$. Lascia invariante $x^2 - 2y^2$, quindi sposta i punti a coordinate intere dell'iperbole $x^2 - 2y^2 = 1$ lungo di essa. La @fig:pell-composition mostra l'orbita di $(1, 0)$. L'applicazione inversa $(x, y) \mapsto (3x - 4y, -2x + 3y)$ la percorre all'indietro.

::: figure fig:pell-composition {fig=t1-pell-composition width=0.7}
La moltiplicazione per $3 + 2\sqrt 2$ porta ogni punto a coordinate intere di $x^2 - 2y^2 = 1$ al successivo lungo il ramo destro: $(17, -12) \to (3, -2) \to (1, 0) \to (3, 2) \to (17, 12)$.
:::

## Segni e grandezze

I quattro numeri $\pm x \pm y\sqrt d$ sono $\alpha$, $\alpha'$, $-\alpha$ e $-\alpha'$, e tutti hanno la stessa norma. Se $N(\alpha) = 1$, allora $\alpha' = 1/\alpha$. Quindi per $\alpha \ne \pm 1$ esattamente uno dei quattro è almeno 1. Lo schema di segni di $(x, y)$ dipende dalla grandezza di $\alpha$.

::: lemma lem:pell-sizes (Grandezza e segno)
Sia $\alpha = x + y\sqrt d$ con $N(\alpha) = 1$. Allora $\alpha > 1$ se e solo se $x > 0$ e $y > 0$.
:::

::: proof
Se $x, y > 0$, allora $\alpha > x \geq 1$. Viceversa, sia $\alpha > 1$. Allora $0 < \alpha' = 1/\alpha < 1$. Quindi $x = (\alpha + \alpha')/2 > 0$ e $y = (\alpha - \alpha')/(2\sqrt d) > 0$.
:::

Tra le soluzioni positive, $x = \sqrt{1 + d y^2}$ cresce con $y$. Quindi anche $\alpha = x + y\sqrt d$ cresce con $y$, e l'ordine per grandezza di $\alpha$ coincide con l'ordine per $y$.

::: check chk:pell-composition
1. Componi $(2, 1)$ con se stesso per $d = 3$ e verifica il risultato.
2. Calcola $(3 + 2\sqrt 2)^{-1}$ e $(3 + 2\sqrt 2)^3$.
3. Componi la soluzione $(1, 1)$ di $x^2 - 2y^2 = -1$ con se stessa. Quale equazione risolve?
:::
