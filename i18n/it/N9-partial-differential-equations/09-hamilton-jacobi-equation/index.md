---
title: Equazioni non lineari del primo ordine e l'equazione di Hamilton-Jacobi
source: content/N9-partial-differential-equations/09-hamilton-jacobi-equation/index.md
source_hash: "654f241c"
translator: agent
reviewed_by: ""
---

Un campo di erba secca ha la forma di un'ellisse con semiassi $2$ e $1$. Il fuoco parte lungo tutto il bordo nello stesso istante. Non c'è vento e il fronte si muove verso l'interno con velocità $1$ nella direzione della normale. Quando arriva il fuoco nel punto $x$? Sia $u(x)$ questo istante. Dove $u$ è liscia, cresce con tasso $1$ lungo la normale del fronte, quindi $|\nabla u| = 1$. La @fig:phj-opening mostra i fronti.

::: figure fig:phj-opening {fig=n9-phj-opening width=0.85}
Fronti che partono dall'ellisse $\frac{x^2}{4} + y^2 = 1$ e si muovono con velocità $1$. I fronti agli istanti $\frac14, \frac12, \frac34$ all'interno e all'istante $\frac12$ all'esterno sono linee sottili. All'esterno restano lisci. All'interno, un fronte ha due angoli dopo l'istante $\frac12$. Gli angoli percorrono il segmento spesso da $(-\frac32, 0)$ a $(\frac32, 0)$, e l'ultimo punto che brucia è il centro, all'istante $1$.
:::

L'equazione $|\nabla u| = 1$ è del primo ordine, ma non è lineare nelle derivate. Nel Capitolo 2 abbiamo risolto le equazioni quasilineari con curve che trasportano il valore di $u$. Qui le curve devono trasportare anche la pendenza $\nabla u$, perché è la pendenza a dire alle curve dove andare.

Gli stessi angoli compaiono per l'equazione $u_t + H(\nabla u) = 0$, che descrive fronti in movimento, raggi di luce e il moto di sistemi meccanici. Se si ammettono gli angoli, molte funzioni soddisfano l'equazione quasi ovunque, e solo una è l'istante di arrivo del fuoco. Quale? Se $H$ è convessa, una formula con un minimo la dà: il fuoco segue il cammino più breve. I teoremi centrali dimostrano che questa formula risolve l'equazione quasi ovunque e che una maggiorazione delle sue differenze seconde la rende unica.

## Obiettivi

Dopo questo capitolo potrai:

- scrivere il sistema caratteristico di $F(\nabla u, u, x) = 0$ e stabilire se i dati su una superficie determinano una soluzione liscia vicino a un punto;
- costruire nuove soluzioni come inviluppi di soluzioni note;
- calcolare la distanza da una curva liscia e i punti dove le sue normali si incontrano per la prima volta;
- trovare l'istante in cui termina la soluzione liscia di $u_t + H(\nabla u) = 0$;
- calcolare $L$ a partire da $H$ e usare la formula di Hopf-Lax per risolvere il problema di Cauchy a ogni istante;
- spiegare perché «quasi ovunque» non basta per l'unicità e dimostrare l'unicità per le soluzioni semiconcave;
- calcolare la soluzione su una griglia in tempo lineare e una funzione distanza con passate.

## Prerequisiti

Dal Capitolo 2 ti servono il sistema caratteristico e il teorema di esistenza locale (@def:pfo-characteristic-system, @thm:pfo-local) e l'istante di rottura (@thm:pfo-breaking). Da N4 ti serve la dipendenza liscia delle soluzioni dal dato iniziale (@cor:dep-ck). Da N2 ti servono il teorema della funzione implicita e il teorema della funzione inversa (@thm:implicit-function, @thm:inverse-function) e le funzioni convesse di più variabili (@def:convex-function-rn, @prop:ext-convex-tangent).

La @sec:phj-hopf-lax e la @sec:phj-uniqueness usano l'integrale di Lebesgue: il teorema di Fubini, la convergenza dominata e il fatto che una funzione lipschitziana su un intervallo è derivabile quasi ovunque ed è l'integrale della sua derivata (@thm:ldiff-ftc). Usano anche i [[mollifier|mollificatori]].

Come al solito, le funzioni sono reali e $\nabla u$ è il gradiente solo nelle variabili spaziali. $D_pF$ è il gradiente di $F$ nella variabile $p$ e $DH$ è il gradiente di $H$. Una funzione su $\mathbb{R}^n \times [0, T)$ è di classe $C^1$ o $C^2$ se le sue derivate fino a quell'ordine esistono e sono continue, con derivate laterali in $t$ per $t = 0$. Una funzione $f$ è lipschitziana con costante $K$ se $|f(x) - f(y)| \le K|x - y|$ per ogni $x, y$ (@def:mcont-lipschitz).
