---
title: La forma classica della regola della catena
source: content/N2-multivariable-calculus/05-chain-rule/03-chain-classical.md
source_hash: "184ca6f9"
translator: agent
reviewed_by: ""
---

I libri di fisica e di ingegneria scrivono la regola della catena con i nomi delle quantità al posto dei nomi delle applicazioni. Sia $z = f(x, y)$, dove $x = x(s, t)$ e $y = y(s, t)$ dipendono da altre due variabili. Allora $z$ dipende anche da $s$ e $t$, e l'@eq:chain-entries dice
$$ \frac{\partial z}{\partial s} = \frac{\partial z}{\partial x} \frac{\partial x}{\partial s} + \frac{\partial z}{\partial y} \frac{\partial y}{\partial s}, \qquad \frac{\partial z}{\partial t} = \frac{\partial z}{\partial x} \frac{\partial x}{\partial t} + \frac{\partial z}{\partial y} \frac{\partial y}{\partial t} . $$ {#eq:chain-classical}
Qui $\partial z / \partial x$ significa $\frac{\partial f}{\partial x}$ nel punto $(x(s, t), y(s, t))$, e $\partial z / \partial s$ significa la derivata parziale della funzione $(s, t) \mapsto f(x(s, t), y(s, t))$. L'albero della @fig:chain-tree dà una regola per ricordare l'@eq:chain-classical: per trovare $\partial z / \partial s$ seguiamo ogni cammino da $z$ fino a $s$, moltiplichiamo le derivate lungo il cammino e sommiamo i prodotti sui cammini.

::: figure fig:chain-tree {fig=n2-chain-tree width=0.55}
L'albero delle variabili per $z = f(x, y)$ con $x = x(s, t)$ e $y = y(s, t)$. Ogni arco porta la derivata parziale della variabile superiore rispetto a quella inferiore. I due cammini da $z$ a $s$, disegnati in colore, danno i due termini di $\partial z / \partial s$ nell'@eq:chain-classical.
:::

::: example ex:chain-classical-example (L'albero con i numeri)
Sia $z = x^2 y$ con $x = s + t$ e $y = st$, in $(s, t) = (1, 2)$, dove $x = 3$ e $y = 2$. Allora $\partial z / \partial x = 2xy = 12$, $\partial z / \partial y = x^2 = 9$, $\partial x / \partial s = 1$ e $\partial y / \partial s = t = 2$. I due cammini danno
$$ \frac{\partial z}{\partial s} = 12 \cdot 1 + 9 \cdot 2 = 30 . $$
Come verifica, $z = (s + t)^2 st$, quindi $\partial z / \partial s = 2(s + t) st + (s + t)^2 t = 12 + 18 = 30$.
:::

La notazione classica è breve, ma può trarre in inganno. Sia $w = f(x, t)$ con $x = x(t)$, così che $w$ dipenda da $t$ in due modi: direttamente e attraverso $x$. L'albero ha due cammini da $w$ a $t$, e
$$ \frac{dw}{dt} = \frac{\partial f}{\partial x} \frac{dx}{dt} + \frac{\partial f}{\partial t} . $$
I due simboli $dw/dt$ e $\partial f / \partial t$ significano cose diverse. Per $f(x, t) = xt$ e $x = t$, la funzione $t \mapsto w$ è $t^2$, con $dw/dt = 2t$, mentre $\partial f / \partial t = x = t$. Quando una formula non è chiara, scriviamo le applicazioni con i loro argomenti, come nell'@eq:chain-entries.

## Derivate lungo curve

L'uso più comune della regola della catena è l'@eq:chain-along-curve: il tasso di variazione di $f$ lungo una curva $\boldsymbol{\gamma}$ è il prodotto scalare del gradiente con la velocità.

::: example ex:chain-ellipse-circle (Una funzione sulla circonferenza unitaria)
Sia $f(x, y) = x^2 + 2y^2$ e $\boldsymbol{\gamma}(t) = (\cos t, \sin t)$. Allora $\varphi(t) = f(\boldsymbol{\gamma}(t)) = \cos^2 t + 2 \sin^2 t = 1 + \sin^2 t$, e $\varphi'(t) = 2 \sin t \cos t$. Per $t = \pi/4$ questo vale 1. Con la regola della catena, il punto è $\boldsymbol{\gamma}(\pi/4) = (\tfrac{\sqrt 2}{2}, \tfrac{\sqrt 2}{2})$, il gradiente lì è $\nabla f = (2x, 4y) = (\sqrt 2, 2\sqrt 2)$ e la velocità è $\boldsymbol{\gamma}'(\pi/4) = (-\tfrac{\sqrt 2}{2}, \tfrac{\sqrt 2}{2})$. Il loro prodotto scalare è $-1 + 2 = 1$. La @fig:chain-curve, all'inizio del capitolo, mostra i due punti di vista.
:::

Se la curva resta in un insieme di livello di $f$, allora $f \circ \boldsymbol{\gamma}$ è costante e la sua derivata è 0. Questo dimostra l'affermazione del Capitolo 4 secondo cui il gradiente è ortogonale agli insiemi di livello.

::: proposition prop:chain-gradient-level-set (Il gradiente è ortogonale agli insiemi di livello)
Sia $f \colon U \to \mathbb{R}$ differenziabile e sia $\boldsymbol{\gamma} \colon I \to U$ una curva differenziabile con $f(\boldsymbol{\gamma}(t)) = c$ per ogni $t \in I$. Allora $\nabla f(\boldsymbol{\gamma}(t)) \cdot \boldsymbol{\gamma}'(t) = 0$ per ogni $t \in I$.
:::

::: proof
La funzione $t \mapsto f(\boldsymbol{\gamma}(t))$ è costante, quindi la sua derivata è 0. Per l'@eq:chain-along-curve questa derivata è $\nabla f(\boldsymbol{\gamma}(t)) \cdot \boldsymbol{\gamma}'(t)$.
:::

::: lean prop:chain-gradient-level-set
:::

Nella @fig:chain-curve (a) i gradienti di $f$ puntano attraverso le ellissi, e la velocità di una curva lungo un'ellisse sarebbe ortogonale a essi. Il Capitolo 8 mostra che vicino a un punto dove $\nabla f \ne \mathbf{0}$, un insieme di livello nel piano è una curva, quindi tali curve esistono.

## Derivazione implicita

A scuola si calcola la pendenza della circonferenza $x^2 + y^2 = 1$ derivando l'equazione: $2x + 2y y' = 0$, quindi $y' = -x/y$. La regola della catena spiega questa regola. Sia $F \colon U \to \mathbb{R}$ differenziabile su un insieme aperto $U \subseteq \mathbb{R}^2$ e sia $y = \phi(x)$ una funzione differenziabile su un intervallo con $F(x, \phi(x)) = 0$. La curva $\boldsymbol{\gamma}(x) = (x, \phi(x))$ ha velocità $(1, \phi'(x))$ e la derivata di $F(\boldsymbol{\gamma}(x)) = 0$ è
$$ \frac{\partial F}{\partial x} + \frac{\partial F}{\partial y} \, \phi'(x) = 0, \qquad \text{quindi} \qquad \phi'(x) = -\frac{\partial F / \partial x}{\partial F / \partial y} $$ {#eq:chain-implicit}
in ogni punto dove $\partial F / \partial y \ne 0$, con le derivate parziali valutate in $(x, \phi(x))$. Per $F = x^2 + y^2 - 1$ si ottiene $-2x/(2y) = -x/y$. La regola suppone che $\phi$ esista e sia differenziabile. Il teorema delle funzioni implicite del Capitolo 8 dimostra questa affermazione in un intorno di ogni punto dove $\partial F / \partial y \ne 0$.

::: check chk:chain-classical
1. Sia $z = xy$ con $x = s^2$ e $y = s + t$. Trova $\partial z / \partial s$ con l'albero e verificalo in $(s, t) = (1, 1)$.
2. Trova la pendenza della curva $x^3 + y^3 = 9$ nel punto $(1, 2)$ con l'@eq:chain-implicit.
:::
