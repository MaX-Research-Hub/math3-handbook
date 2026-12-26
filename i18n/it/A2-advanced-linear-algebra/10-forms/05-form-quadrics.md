---
title: Quadriche e criterio della derivata seconda
source: content/A2-advanced-linear-algebra/10-forms/05-form-quadrics.md
source_hash: "3fed2d3f"
translator: agent
reviewed_by: ""
---

## Coniche e superfici quadriche

Una quadrica in $\mathbb{R}^n$ è l'insieme delle soluzioni di $x^{\mathsf T}Ax + 2b^{\mathsf T}x + c = 0$, con $A$ simmetrica e non nulla. Se $Ax_0 = -b$ ammette soluzione, la traslazione $x = x_0 + y$ elimina la parte lineare e lascia $y^{\mathsf T}Ay = k$ con $k = -c - b^{\mathsf T}x_0$. Una quadrica di questo tipo ha centro $x_0$. Un cambio lineare di $y$ porta poi la forma a $y_1^2 + \dots + y_p^2 - y_{p+1}^2 - \dots - y_{p+q}^2$. Quindi la segnatura $(p, q)$ e il segno di $k$ determinano la forma a meno di un'applicazione lineare.

| Segnatura | $Q = 1$ | $Q = 0$ | $Q = -1$ |
| --- | --- | --- | --- |
| $(2, 0)$ | ellisse | un punto | vuota |
| $(1, 1)$ | iperbole | due rette incidenti | iperbole |
| $(1, 0)$ | due rette parallele | una retta | vuota |
| $(3, 0)$ | ellissoide | un punto | vuota |
| $(2, 1)$ | iperboloide a una falda | cono | iperboloide a due falde |

La segnatura $(0, 2)$ dà le stesse forme di $(2, 0)$ con $k$ sostituito da $-k$, e lo stesso vale per $(1, 2)$ e $(2, 1)$. Quando $Ax_0 = -b$ non ha soluzioni, $A$ è singolare e la quadrica è una parabola o un paraboloide (@exr:form-parabola). La @fig:form-quadrics mostra le tre superfici di segnatura $(2, 1)$.

::: figure fig:form-quadrics {fig=a2-form-quadrics width=0.95}
Le quadriche $x^2 + y^2 - z^2 = k$ di segnatura $(2, 1)$. A sinistra: $k = 1$, l'iperboloide a una falda. Al centro: $k = 0$, il cono dei vettori isotropi. A destra: $k = -1$, l'iperboloide a due falde. Ogni superficie è disegnata mediante le sue circonferenze orizzontali (a colori) e mediante le sue curve nel piano $y = 0$ (in nero).
:::

Il cono al centro separa le altre due superfici. Al suo interno $Q < 0$, e all'esterno $Q > 0$. In fisica, con la forma $x^2 + y^2 - t^2$, questo è il cono luce, e i vettori al suo interno sono quelli di tipo tempo.

## Il criterio della derivata seconda

Sia $f : \mathbb{R}^n \to \mathbb{R}$ con derivate parziali seconde continue, e sia $a$ un punto critico, con $\nabla f(a) = 0$. L'hessiana $H$ è la matrice simmetrica delle derivate parziali $\partial^2f/\partial x_i\partial x_j$ in $a$. Il teorema di Taylor dà
$$ f(a + h) = f(a) + \tfrac12h^{\mathsf T}Hh + r(h), \qquad r(h)/\lVert h \rVert^2 \to 0 \text{ per } h \to 0 . $$ {#eq:form-taylor}
Quindi in un intorno di $a$ la funzione si comporta come la sua forma quadratica, e la segnatura di $H$ determina il tipo di punto.

- Se la segnatura è $(n, 0)$, allora $a$ è un minimo locale stretto.
- Se è $(0, n)$, allora $a$ è un massimo locale stretto.
- Se $n_+ > 0$ e $n_- > 0$, allora $a$ è un punto di sella: $f$ assume valori sia maggiori sia minori di $f(a)$ in ogni intorno di $a$.
- Se $H$ è degenere e gli altri casi non si applicano, il criterio non dà risposta.

Per il primo caso, sia $\lambda > 0$ il più piccolo autovalore di $H$. Allora $h^{\mathsf T}Hh \ge \lambda\lVert h \rVert^2$, e $|r(h)| < \frac{\lambda}{4}\lVert h \rVert^2$ per $h \neq 0$ sufficientemente piccolo, quindi $f(a + h) > f(a)$. Per un punto di sella, prendiamo $u$ con $u^{\mathsf T}Hu > 0$ e $w$ con $w^{\mathsf T}Hw < 0$. Lungo le rette $a + tu$ e $a + tw$ i valori della funzione sono rispettivamente maggiori e minori di $f(a)$ per $t \neq 0$ sufficientemente piccolo. Nell'ultimo caso sia $x^4 + y^2$ sia $-x^4 + y^2$ hanno hessiana $\operatorname{diag}(0, 2)$ nell'origine, ma la prima ha lì un minimo e la seconda no.

::: example ex:form-double-well (Un doppio pozzo)
Sia $f(x, y) = x^4 - 2x^2 + y^2$. Allora $\nabla f = (4x^3 - 4x, 2y)$, che è nullo in $(0, 0)$ e $(\pm1, 0)$, e $H = \operatorname{diag}(12x^2 - 4, 2)$. In $(\pm1, 0)$ l'hessiana è $\operatorname{diag}(8, 2)$, di segnatura $(2, 0)$, quindi entrambi i punti sono minimi con $f = -1$. Nell'origine è $\operatorname{diag}(-4, 2)$, di segnatura $(1, 1)$, un punto di sella. La @fig:form-hessian mostra le curve di livello.
:::

::: figure fig:form-hessian {fig=a2-form-hessian width=0.8}
Curve di livello di $f(x, y) = x^4 - 2x^2 + y^2$ dell'@ex:form-double-well. Le curve vicino ai due minimi (punti colorati) sono vicine a ellissi, curve di livello di una forma definita positiva. Vicino alla sella (punto nero) sono vicine alle iperboli di una forma di segnatura $(1, 1)$, e la curva di livello $f = 0$ lì incrocia sé stessa.
:::

In $n$ variabili il criterio richiede la segnatura di una matrice $n \times n$, e l'@alg:form-inertia la fornisce con i pivot esatti e senza autovalori. Le derivate parziali miste danno gli elementi fuori diagonale, e allora i segni degli elementi diagonali da soli non decidono nulla (@exr:form-mixed-hessian).

::: check chk:form-quadrics
Di' il nome della conica $3x^2 + 2xy + 3y^2 = 1$ e della superficie quadrica $x^2 - y^2 - z^2 = 1$.
:::
