---
title: Derivate parziali e direzionali
source: content/N2-multivariable-calculus/04-total-derivative/01-tot-partial.md
source_hash: "4eb3166c"
translator: agent
reviewed_by: ""
---

In questo capitolo $U$ è un sottoinsieme aperto di $\mathbb{R}^n$. Per ogni punto $\mathbf{a}$ di $U$ esiste una palla $B(\mathbf{a}, r)$ contenuta in $U$, quindi il punto $\mathbf{a} + t\mathbf{u}$ appartiene a $U$ per ogni vettore $\mathbf{u}$ e per ogni $|t|$ abbastanza piccolo. È questo il motivo per cui lavoriamo su insiemi aperti: da ogni punto di $U$ possiamo spostarci un po' in ogni direzione restando in $U$.

## Derivate parziali

Prendiamo una funzione $f$ di due variabili e fissiamo il valore $b$ della seconda. Allora $x \mapsto f(x, b)$ è una funzione di una variabile, ed essa ha una derivata nel senso di N1. Questa derivata è il tasso di variazione di $f$ quando $x$ si muove e $y$ resta in $b$.

::: definition def:partial-derivative (Derivata parziale)
Sia $f \colon U \to \mathbb{R}$, sia $\mathbf{a} \in U$ e sia $1 \le i \le n$. La **derivata parziale** di $f$ rispetto a $x_i$ in $\mathbf{a}$ è
$$ \partial_i f(\mathbf{a}) = \lim_{t \to 0} \frac{f(\mathbf{a} + t\mathbf{e}_i) - f(\mathbf{a})}{t} , $$ {#eq:tot-partial}
quando il limite esiste. Scriviamo anche $\frac{\partial f}{\partial x_i}(\mathbf{a})$, e per una funzione di $(x, y)$ scriviamo $f_x$ e $f_y$ per $\partial_1 f$ e $\partial_2 f$.
:::

::: lean def:partial-derivative
:::

Poniamo $\varphi(t) = f(\mathbf{a} + t\mathbf{e}_i)$. Questa funzione di una variabile muove la $i$-esima coordinata e mantiene fisse le altre, e l'@eq:tot-partial dice che $\partial_i f(\mathbf{a}) = \varphi'(0)$. Quindi valgono tutte le regole di N1. Per calcolare $\partial f / \partial x$, trattiamo $y$ e le altre variabili come costanti e calcoliamo la derivata rispetto a $x$.

::: example ex:tot-partial-examples (Calcolo delle derivate parziali)
Sia $f(x, y) = x^2 y + \sin(xy)$. Tenendo $y$ costante, la derivata rispetto a $x$ è
$$ f_x(x, y) = 2xy + y\cos(xy) , \qquad \text{e allo stesso modo} \qquad f_y(x, y) = x^2 + x\cos(xy) . $$
Nel punto $(1, \pi)$ si ottiene $f_x = 2\pi - \pi = \pi$ e $f_y = 1 - 1 = 0$.

Sia $g(x, y, z) = x e^{yz}$. Allora $\partial_1 g = e^{yz}$, $\partial_2 g = xz\,e^{yz}$ e $\partial_3 g = xy\,e^{yz}$.
:::

Il piano $y = b$ in $\mathbb{R}^3$ interseca il grafico $z = f(x, y)$ nella curva $z = f(x, b)$. Il numero $f_x(a, b)$ è la pendenza di questa curva in $x = a$. Allo stesso modo il piano $x = a$ interseca il grafico in una curva con pendenza $f_y(a, b)$ in $y = b$, come mostra la @fig:tot-partial-slices.

::: figure fig:tot-partial-slices {fig=n2-partial-slices width=0.8}
Il grafico di $f(x, y) = 1.8 - x^2/2 - 0.4\,y^2$ sul quadrato $[-1, 1]^2$, sezionato dai piani $y = 0.5$ e $x = 0.6$. Le due curve di sezione si incontrano nel punto sopra $(0.6, 0.5)$. Le loro tangenti in quel punto hanno pendenze $f_x(0.6, 0.5) = -0.6$ e $f_y(0.6, 0.5) = -0.4$.
:::

## Derivate direzionali

Gli assi coordinati non sono speciali. Possiamo muoverci da $\mathbf{a}$ lungo un qualsiasi vettore $\mathbf{u}$ e misurare il tasso di variazione di $f$.

::: definition def:directional-derivative (Derivata direzionale)
Sia $f \colon U \to \mathbb{R}$, sia $\mathbf{a} \in U$ e sia $\mathbf{u} \in \mathbb{R}^n$. La **derivata direzionale** di $f$ in $\mathbf{a}$ lungo $\mathbf{u}$ è
$$ D_{\mathbf{u}} f(\mathbf{a}) = \lim_{t \to 0} \frac{f(\mathbf{a} + t\mathbf{u}) - f(\mathbf{a})}{t} , $$ {#eq:tot-directional}
quando il limite esiste.
:::

::: lean def:directional-derivative
:::

Le derivate parziali sono le derivate direzionali lungo i vettori della base standard: $\partial_i f(\mathbf{a}) = D_{\mathbf{e}_i} f(\mathbf{a})$. Quando $\mathbf{u}$ è un vettore unitario, $D_{\mathbf{u}} f(\mathbf{a})$ è il tasso di variazione di $f$ per unità di distanza nella direzione $\mathbf{u}$. Sul grafico di una funzione di due variabili, è la pendenza della curva che il piano verticale passante per $\mathbf{a}$ nella direzione $\mathbf{u}$ taglia sul grafico, come nella @fig:tot-directional.

::: figure fig:tot-directional {fig=n2-directional width=0.8}
Il grafico della funzione $f$ della @fig:tot-partial-slices, sezionato dal piano verticale passante per $\mathbf{a} = (-0.5, -0.4)$ nella direzione del vettore unitario $\mathbf{u} = (0.8, 0.6)$. La curva di sezione è $t \mapsto f(\mathbf{a} + t\mathbf{u})$, e la sua tangente in $t = 0$ ha pendenza $D_{\mathbf{u}} f(\mathbf{a}) = 0.592$.
:::

Un vettore più lungo produce un moto più veloce. Per un numero $c \ne 0$ poniamo $s = ct$ e otteniamo
$$ \frac{f(\mathbf{a} + t c\mathbf{u}) - f(\mathbf{a})}{t} = c \, \frac{f(\mathbf{a} + s\mathbf{u}) - f(\mathbf{a})}{s} . $$
Quindi $D_{c\mathbf{u}} f(\mathbf{a}) = c \, D_{\mathbf{u}} f(\mathbf{a})$ quando il secondo membro esiste, e $D_{\mathbf{0}} f(\mathbf{a}) = 0$. Per un tasso per unità di distanza, dividiamo prima $\mathbf{u}$ per la sua norma.

::: example ex:tot-directional-example (Una derivata direzionale dalla definizione)
Sia $f(x, y) = xy^2$, sia $\mathbf{a} = (1, 2)$ e sia $\mathbf{u} = (3/5, 4/5)$, un vettore unitario. Allora
$$ \varphi(t) = f(\mathbf{a} + t\mathbf{u}) = \big(1 + \tfrac{3}{5}t\big)\big(2 + \tfrac{4}{5}t\big)^2 , \qquad \varphi'(0) = \tfrac{3}{5} \cdot 4 + 1 \cdot 2 \cdot 2 \cdot \tfrac{4}{5} = \tfrac{28}{5} . $$
Quindi $D_{\mathbf{u}} f(\mathbf{a}) = 28/5$. La @sec:tot-gradient fornisce un modo più rapido per ottenere lo stesso numero da $f_x$ e $f_y$.
:::

## Applicazioni a valori in $\mathbb{R}^m$

Un'applicazione $\mathbf{f} \colon U \to \mathbb{R}^m$ ha $m$ funzioni coordinata, $\mathbf{f} = (f_1, \dots, f_m)$. Le sue derivate parziali e direzionali sono definite dagli stessi limiti dell'@eq:tot-partial e dell'@eq:tot-directional, ora presi in $\mathbb{R}^m$. Un limite in $\mathbb{R}^m$ esiste se e solo se esistono i limiti delle componenti, per la @prop:top-sequential-criterion e la @prop:coordinatewise-convergence. Quindi
$$ \partial_i \mathbf{f}(\mathbf{a}) = \big(\partial_i f_1(\mathbf{a}), \dots, \partial_i f_m(\mathbf{a})\big) , $$
e il primo membro esiste esattamente quando esiste ogni componente del secondo membro. Per $n = 1$ questa è la velocità di una curva del Capitolo 3.

::: check chk:tot-partial
Sia $f(x, y) = e^x \cos y$. Calcola $f_x$ e $f_y$, e calcola $D_{\mathbf{u}} f(0, 0)$ dalla definizione per il vettore unitario $\mathbf{u} = (\cos\theta, \sin\theta)$.
:::
