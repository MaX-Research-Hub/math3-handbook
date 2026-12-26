---
title: Il gradiente e il piano tangente
source: content/N2-multivariable-calculus/04-total-derivative/06-tot-gradient.md
source_hash: "6b09fb89"
translator: agent
reviewed_by: ""
---

Per una funzione $f \colon U \to \mathbb{R}$ a valori in $\mathbb{R}$, la matrice jacobiana è una riga di $n$ numeri. Spesso è meglio leggere questa riga come un vettore di $\mathbb{R}^n$, perché così la derivata diventa un prodotto scalare e la geometria del prodotto scalare di A1 si applica.

## Il gradiente

::: definition def:gradient (Gradiente)
Sia $f \colon U \to \mathbb{R}$ dotata di tutte le derivate parziali in $\mathbf{a} \in U$. Il **gradiente** di $f$ in $\mathbf{a}$ è il vettore
$$ \nabla f(\mathbf{a}) = \big( \partial_1 f(\mathbf{a}), \dots, \partial_n f(\mathbf{a}) \big) \in \mathbb{R}^n . $$ {#eq:tot-gradient}
:::

::: lean def:gradient
:::

Il simbolo $\nabla$ si legge «nabla» o «del». Quando $f$ è differenziabile in $\mathbf{a}$, il @thm:jacobian-represents-derivative dà $Df(\mathbf{a})\mathbf{h} = \nabla f(\mathbf{a}) \cdot \mathbf{h}$, e l'@eq:tot-remainder diventa
$$ f(\mathbf{a} + \mathbf{h}) = f(\mathbf{a}) + \nabla f(\mathbf{a}) \cdot \mathbf{h} + \lVert \mathbf{h} \rVert \, \varepsilon(\mathbf{h}) , \qquad \varepsilon(\mathbf{h}) \to 0 . $$

::: proposition prop:directional-from-gradient (Derivate direzionali dal gradiente)
Sia $f \colon U \to \mathbb{R}$ differenziabile in $\mathbf{a}$. Allora per ogni $\mathbf{u} \in \mathbb{R}^n$
$$ D_{\mathbf{u}} f(\mathbf{a}) = \nabla f(\mathbf{a}) \cdot \mathbf{u} = \sum_{i=1}^n \partial_i f(\mathbf{a}) \, u_i . $$ {#eq:tot-directional-gradient}
:::

::: proof
Per la @prop:tot-directional-linear e il @thm:jacobian-represents-derivative, $D_{\mathbf{u}} f(\mathbf{a}) = Df(\mathbf{a})\mathbf{u} = J_f(\mathbf{a})\mathbf{u}$. Il prodotto della riga $J_f(\mathbf{a})$ con la colonna $\mathbf{u}$ è la somma a secondo membro.
:::

::: lean prop:directional-from-gradient
:::

Per $f(x, y) = xy^2$ dell'@ex:tot-directional-example, il gradiente è $(y^2, 2xy)$, che vale $(4, 4)$ in $(1, 2)$. La funzione è un polinomio, quindi è differenziabile per il @thm:c1-implies-differentiable. Allora l'@eq:tot-directional-gradient dà $D_{\mathbf{u}} f(1, 2) = 4 \cdot \tfrac{3}{5} + 4 \cdot \tfrac{4}{5} = \tfrac{28}{5}$, il numero che avevamo trovato dalla definizione. La proposizione richiede la differenziabilità di $f$. Per la funzione $g$ dell'@ex:tot-all-directions il gradiente nell'origine è $(0, 0)$, mentre $D_{(1, 1)} g(0, 0) = 1$.

## La direzione di massima crescita

::: theorem thm:gradient-steepest (Il gradiente indica la massima pendenza)
Sia $f \colon U \to \mathbb{R}$ differenziabile in $\mathbf{a}$ con $\nabla f(\mathbf{a}) \ne \mathbf{0}$, e poniamo $\mathbf{w} = \nabla f(\mathbf{a}) / \lVert \nabla f(\mathbf{a}) \rVert$. Per ogni vettore unitario $\mathbf{u}$,
$$ -\lVert \nabla f(\mathbf{a}) \rVert \le D_{\mathbf{u}} f(\mathbf{a}) \le \lVert \nabla f(\mathbf{a}) \rVert . $$
La maggiorazione vale con uguaglianza solo per $\mathbf{u} = \mathbf{w}$, e la minorazione solo per $\mathbf{u} = -\mathbf{w}$. Inoltre $D_{\mathbf{u}} f(\mathbf{a}) = 0$ se e solo se $\mathbf{u}$ è ortogonale a $\nabla f(\mathbf{a})$.
:::

::: proof
Per la @prop:directional-from-gradient, $D_{\mathbf{u}} f(\mathbf{a}) = \nabla f(\mathbf{a}) \cdot \mathbf{u} = \lVert \nabla f(\mathbf{a}) \rVert \, (\mathbf{w} \cdot \mathbf{u})$. Per i vettori unitari $\mathbf{u}$ e $\mathbf{w}$,
$$ \lVert \mathbf{u} - \mathbf{w} \rVert^2 = 2 - 2\,\mathbf{u} \cdot \mathbf{w} , \qquad \lVert \mathbf{u} + \mathbf{w} \rVert^2 = 2 + 2\,\mathbf{u} \cdot \mathbf{w} . $$
Entrambi i primi membri sono almeno 0, quindi $-1 \le \mathbf{u} \cdot \mathbf{w} \le 1$. L'uguaglianza a destra vale solo quando $\mathbf{u} - \mathbf{w} = \mathbf{0}$, e quella a sinistra solo quando $\mathbf{u} + \mathbf{w} = \mathbf{0}$. L'ultimo enunciato vale perché $\lVert \nabla f(\mathbf{a}) \rVert \ne 0$.
:::

::: lean thm:gradient-steepest
:::

Quindi il gradiente indica la direzione in cui $f$ cresce più rapidamente, e la sua lunghezza è proprio questa velocità di crescita massima. La funzione decresce più rapidamente nella direzione opposta, e non varia al primo ordine in direzione perpendicolare al gradiente. Chi cammina su una collina e vuole salire in fretta segue il gradiente. Chi vuole mantenere la stessa quota cammina in direzione perpendicolare al gradiente. La @fig:tot-steepest-ascent mostra i tassi $D_{\mathbf{u}} f(\mathbf{a})$ per molte direzioni.

::: figure fig:tot-steepest-ascent {fig=n2-steepest-ascent width=0.6}
La funzione $f(x, y) = x^2 + 2y^2$ in $\mathbf{a} = (1, 0.5)$, con $\nabla f(\mathbf{a}) = (2, 2)$, e la sua curva di livello per $\mathbf{a}$. Da $\mathbf{a}$ una freccia di lunghezza $D_{\mathbf{u}} f(\mathbf{a})$ va nella direzione $\mathbf{u}$, per 15 vettori unitari $\mathbf{u}$ con $D_{\mathbf{u}} f(\mathbf{a}) > 0$. La freccia più lunga è il gradiente. Le punte stanno sulla circonferenza tratteggiata di diametro da $\mathbf{a}$ a $\mathbf{a} + \nabla f(\mathbf{a})$, perché $\nabla f(\mathbf{a}) \cdot \mathbf{u}$ è la lunghezza della proiezione del gradiente su $\mathbf{u}$.
:::

## Gradienti e insiemi di livello

Un insieme di livello $\{f = c\}$ di una funzione di due variabili è una curva, come su una carta topografica. Sia $\boldsymbol{\gamma}$ una curva nell'insieme di livello con $\boldsymbol{\gamma}(0) = \mathbf{a}$. Allora $f(\boldsymbol{\gamma}(t)) = c$ per ogni $t$, quindi il tasso di variazione di $f$ lungo $\boldsymbol{\gamma}$ è nullo. La regola della catena del Capitolo 5 lo traduce in
$$ \nabla f(\mathbf{a}) \cdot \boldsymbol{\gamma}'(0) = 0 , $$
e l'@exr:tot-gradient-level lo dimostra ora. Quindi il gradiente è ortogonale all'insieme di livello: è ortogonale al vettore tangente di ogni curva dell'insieme di livello. La @fig:tot-gradient-field lo mostra per un'intera famiglia di curve di livello.

::: figure fig:tot-gradient-field {fig=n2-gradient-field width=0.75}
Le curve di livello $x^2 + 2y^2 = c$ per $c = 0.25, 0.5, 1, 1.5, 2$, e il gradiente $\nabla f = (2x, 4y)$ disegnato nei punti di una griglia, moltiplicato per 0.12. Ogni freccia attraversa le curve di livello perpendicolarmente e punta verso valori maggiori. Le frecce sono lunghe dove le curve di livello sono ravvicinate.
:::

## Il piano tangente

In N1 la retta tangente al grafico di $f$ in $a$ è il grafico dell'approssimazione lineare $x \mapsto f(a) + f'(a)(x - a)$. Per una funzione di due variabili il grafico è una superficie in $\mathbb{R}^3$, e la sua approssimazione lineare ha come grafico un piano.

::: definition def:tangent-plane (Piano tangente)
Sia $f \colon U \to \mathbb{R}$, con $U \subseteq \mathbb{R}^2$, differenziabile in $(a, b)$. Il **piano tangente** al grafico $z = f(x, y)$ nel punto $(a, b, f(a, b))$ è il piano
$$ z = f(a, b) + f_x(a, b)(x - a) + f_y(a, b)(y - b) . $$ {#eq:tot-tangent-plane}
:::

::: lean def:tangent-plane
:::

Il piano contiene il punto $(a, b, f(a, b))$ del grafico e ha vettore normale $(f_x(a, b), \, f_y(a, b), \, -1)$. Contiene le rette tangenti alle due curve di sezione della @fig:tot-partial-slices, poiché le sue pendenze nelle direzioni $x$ e $y$ sono $f_x$ e $f_y$. Più in generale la sua pendenza in ogni direzione $\mathbf{u}$ è $D_{\mathbf{u}} f(a, b)$, per la @prop:directional-from-gradient. Per la @def:total-derivative, la distanza verticale dal grafico al piano è piccola rispetto alla distanza $\lVert (x - a, y - b) \rVert$. Per il @thm:total-derivative-unique, nessun altro piano per quel punto ha questa proprietà. La @fig:tot-tangent-plane mostra un piano tangente.

Per $f \colon U \to \mathbb{R}$ con $U \subseteq \mathbb{R}^n$, il grafico di $\mathbf{x} \mapsto f(\mathbf{a}) + \nabla f(\mathbf{a}) \cdot (\mathbf{x} - \mathbf{a})$ è un iperpiano in $\mathbb{R}^{n+1}$ nel senso della @def:hyperplane. È l'iperpiano tangente al grafico di $f$.

::: example ex:tot-tangent-plane-sphere (Il piano tangente a una sfera)
Sia $f(x, y) = \sqrt{9 - x^2 - y^2}$ sul disco aperto $x^2 + y^2 < 9$. Il suo grafico è la semisfera superiore di raggio 3 centrata nell'origine. In $(1, 2)$ si ottiene $f = 2$, $f_x = -x/f = -1/2$ e $f_y = -y/f = -1$. Il piano tangente è
$$ z = 2 - \tfrac{1}{2}(x - 1) - (y - 2) , \qquad \text{cioè} \qquad x + 2y + 2z = 9 . $$
Il suo vettore normale $(1, 2, 2)$ è diretto lungo il raggio verso il punto $(1, 2, 2)$. Dunque il piano tangente alla sfera è ortogonale al raggio, come nella geometria elementare.
:::

::: check chk:tot-gradient
Sia $f(x, y) = x^2 + 2y^2$. Nel punto $(1, 0.5)$, trova la direzione di massima crescita e il massimo tasso di variazione. Poi trova il piano tangente al grafico di $f$ nel punto sopra $(1, 0.5)$.
:::
