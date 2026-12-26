---
title: Il vettore normale e il piano tangente
source: content/N2-multivariable-calculus/14-surfaces/02-surf-normal.md
source_hash: "724d75c8"
translator: agent
reviewed_by: ""
---

In un punto di una curva la velocità $\boldsymbol{\gamma}'(t)$ dà la direzione della retta tangente. In un punto di una superficie ci sono due velocità, $\mathbf{r}_u$ e $\mathbf{r}_v$, una lungo ciascuna curva coordinata. Quando non sono parallele, generano un piano e il loro prodotto vettoriale è ortogonale a tale piano.

::: definition def:normal-vector (Vettore normale di una parametrizzazione)
Sia $\mathbf{r}$ una superficie parametrizzata con dominio dei parametri $D$. Il **vettore normale della parametrizzazione** in $(u, v) \in D$ è
$$ \mathbf{N}(u, v) = \mathbf{r}_u(u, v) \times \mathbf{r}_v(u, v) . $$
:::

::: lean def:normal-vector
:::

Per la @prop:cross-orthogonal il vettore $\mathbf{N}$ è ortogonale a $\mathbf{r}_u$ e a $\mathbf{r}_v$, e la sua lunghezza è l'area del parallelogramma su $\mathbf{r}_u$ e $\mathbf{r}_v$. La stessa proposizione dice che $\mathbf{N} = \mathbf{0}$ esattamente quando $\mathbf{r}_u$ e $\mathbf{r}_v$ sono parallele, cioè quando una è un multiplo dell'altra. In coordinate,
$$ \mathbf{N} = \big( y_u z_v - z_u y_v, \ z_u x_v - x_u z_v, \ x_u y_v - y_u x_v \big) . $$ {#eq:surf-normal-coordinates}
Ciascuna coordinata è un determinante $2 \times 2$ di due righe della matrice jacobiana di $\mathbf{r}$, quindi $\mathbf{N} \ne \mathbf{0}$ esattamente quando questa matrice $3 \times 2$ ha rango 2.

## Parametrizzazioni regolari

Una parametrizzazione può avere $\mathbf{N} = \mathbf{0}$ in alcuni punti e può coprire un punto due volte. Permettiamo entrambe le cose sul bordo di $D$, dove accadono per la sfera e per il toro, ma non all'interno di $D$.

::: definition def:regular-surface-patch (Parametrizzazione regolare)
Una superficie parametrizzata $\mathbf{r}$ con dominio dei parametri $D$ è una **parametrizzazione regolare** se $\mathbf{r}$ è iniettiva sull'interno di $D$ e $\mathbf{N}(u, v) \ne \mathbf{0}$ per ogni $(u, v)$ nell'interno di $D$.
:::

::: lean def:regular-surface-patch
:::

Il bordo di $D$ ha contenuto nullo, quindi non altera gli integrali delle sezioni successive. È per questo che ammettiamo lì i punti problematici.

::: definition def:surf-tangent-plane (Piano tangente a una parametrizzazione)
Sia $\mathbf{r}$ una parametrizzazione regolare, sia $(u_0, v_0)$ un punto interno di $D$, e siano $\mathbf{p} = \mathbf{r}(u_0, v_0)$ e $\mathbf{N} = \mathbf{N}(u_0, v_0)$. Il [piano tangente della parametrizzazione]{.idx} in $\mathbf{p}$ è il piano per $\mathbf{p}$ generato da $\mathbf{r}_u(u_0, v_0)$ e $\mathbf{r}_v(u_0, v_0)$. La sua equazione è
$$ \mathbf{N} \cdot (\mathbf{x} - \mathbf{p}) = 0 . $$
:::

::: lean def:surf-tangent-plane
:::

Le due descrizioni danno lo stesso piano. Entrambi i vettori $\mathbf{r}_u$ e $\mathbf{r}_v$ sono ortogonali a $\mathbf{N}$, quindi i punti $\mathbf{p} + s\mathbf{r}_u + t\mathbf{r}_v$ soddisfano l'equazione. Viceversa, il piano $\mathbf{N} \cdot (\mathbf{x} - \mathbf{p}) = 0$ è bidimensionale e contiene il piano generato da $\mathbf{r}_u$ e $\mathbf{r}_v$, che è bidimensionale poiché $\mathbf{N} \ne \mathbf{0}$.

Il piano tangente contiene la velocità di ogni curva sulla superficie per $\mathbf{p}$. Sia $t \mapsto (u(t), v(t))$ una curva di classe $C^1$ in $D$ con $(u(0), v(0)) = (u_0, v_0)$. Per la regola della catena (@thm:chain-rule-rn) la curva $\boldsymbol{\gamma}(t) = \mathbf{r}(u(t), v(t))$ sulla superficie ha velocità
$$ \boldsymbol{\gamma}'(0) = u'(0) \, \mathbf{r}_u(u_0, v_0) + v'(0) \, \mathbf{r}_v(u_0, v_0) , $$ {#eq:surf-curve-velocity}
una combinazione di $\mathbf{r}_u$ e $\mathbf{r}_v$. La @fig:surf-tangent-vectors mostra le due velocità, il parallelogramma che generano e il vettore normale.

::: figure fig:surf-tangent-vectors {fig=n2-tangent-vectors width=0.65}
Il paraboloide $z = 2 - (x^2 + y^2)/2$ come grafico. Nel punto $\mathbf{p} = \mathbf{r}(0.6, 0.4)$ le velocità $\mathbf{r}_x = (1, 0, -0.6)$ e $\mathbf{r}_y = (0, 1, -0.4)$ delle due curve coordinate generano un pezzo del piano tangente. Il loro prodotto vettoriale $\mathbf{N} = (0.6, 0.4, 1)$ è ortogonale a entrambe.
:::

## Esempi

::: example ex:surf-graph-normal (La normale di un grafico)
Per il grafico $\mathbf{r}(x, y) = (x, y, f(x, y))$ abbiamo $\mathbf{r}_x = (1, 0, f_x)$ e $\mathbf{r}_y = (0, 1, f_y)$, e (@eq:surf-normal-coordinates) dà
$$ \mathbf{N} = \mathbf{r}_x \times \mathbf{r}_y = \big( -f_x, \ -f_y, \ 1 \big) . $$ {#eq:surf-graph-normal}
La terza coordinata è 1, quindi $\mathbf{N} \ne \mathbf{0}$ ovunque, e l'applicazione è iniettiva poiché conserva $x$ e $y$. Quindi ogni grafico di una funzione di classe $C^1$ è una parametrizzazione regolare. Il vettore $\mathbf{N}$ punta verso l'alto ed è $-1$ volte la normale $(f_x, f_y, -1)$ della @def:tangent-plane, quindi il piano tangente della parametrizzazione è il piano tangente del Capitolo 4.
:::

::: example ex:surf-sphere-normal (La normale della sfera)
Per la sfera dell'@ex:surf-sphere,
$$ \mathbf{r}_\varphi = (a \cos\varphi \cos\theta, \ a \cos\varphi \sin\theta, \ -a \sin\varphi) , \qquad \mathbf{r}_\theta = (-a \sin\varphi \sin\theta, \ a \sin\varphi \cos\theta, \ 0) . $$
Per (@eq:surf-normal-coordinates),
$$ \mathbf{N} = \big( a^2 \sin^2\varphi \cos\theta, \ a^2 \sin^2\varphi \sin\theta, \ a^2 \sin\varphi \cos\varphi \big) = a \sin\varphi \, \mathbf{r}(\varphi, \theta) . $$ {#eq:surf-sphere-normal}
Quindi $\mathbf{N}$ è un multiplo del vettore posizione, e $\lVert \mathbf{N} \rVert = a \sin\varphi \cdot a = a^2 \sin\varphi$. Per $0 < \varphi < \pi$ si ha $\sin\varphi > 0$: la normale non è $\mathbf{0}$ e punta verso l'esterno della sfera. Ai poli $\varphi = 0$ e $\varphi = \pi$ è $\mathbf{0}$, perché lì tutto il lato del rettangolo va in un solo punto e $\mathbf{r}_\theta = \mathbf{0}$. Questi punti sono sul bordo del dominio, quindi la sfera è una parametrizzazione regolare.
:::

::: example ex:surf-torus-normal (La normale del toro)
Per il toro (@eq:surf-torus), sia $w = R + a \cos v$. Allora
$$ \mathbf{r}_u = (-w \sin u, \ w \cos u, \ 0) , \qquad \mathbf{r}_v = (-a \sin v \cos u, \ -a \sin v \sin u, \ a \cos v) , $$
e
$$ \mathbf{N} = a w \, \big( \cos u \cos v, \ \sin u \cos v, \ \sin v \big) . $$
Il vettore tra parentesi ha lunghezza 1, quindi $\lVert \mathbf{N} \rVert = a (R + a \cos v)$, che è almeno $a(R - a) > 0$. Il toro è una parametrizzazione regolare e la sua normale non è mai $\mathbf{0}$, nemmeno sul bordo del quadrato.
:::

::: example ex:surf-revolution-normal (La normale di una superficie di rotazione)
Per la superficie di rotazione (@eq:surf-revolution), $\mathbf{r}_t = (g' \cos\theta, \ g' \sin\theta, \ h')$ e $\mathbf{r}_\theta = (-g \sin\theta, \ g \cos\theta, \ 0)$, quindi
$$ \mathbf{N} = g \, \big( -h' \cos\theta, \ -h' \sin\theta, \ g' \big) , \qquad \lVert \mathbf{N} \rVert = g \sqrt{g'^2 + h'^2} . $$ {#eq:surf-revolution-normal}
La normale è $\mathbf{0}$ dove la curva generatrice incontra l'asse ($g = 0$) o si ferma ($g' = h' = 0$). Il cono dell'@ex:surf-cylinder-cone ha $g(s) = h(s) = s$, quindi $\mathbf{N} = (-s \cos\theta, -s \sin\theta, s)$. È $\mathbf{0}$ al vertice, dove il cono non ha piano tangente.
:::

::: pitfall pit:surf-bad-parameters (La normale appartiene all'applicazione)
Una normale nulla può derivare da una cattiva scelta dei parametri e non dalla superficie. L'applicazione $\mathbf{r}(u, v) = (u^3, v, 0)$ su $[-1, 1]^2$ parametrizza un quadrato nel piano $xy$, ma $\mathbf{r}_u = (3u^2, 0, 0)$ è $\mathbf{0}$ per $u = 0$, quindi $\mathbf{N} = \mathbf{0}$ su un intero segmento all'interno del dominio. L'applicazione $\mathbf{r}(u, v) = (u, v, 0)$ parametrizza lo stesso quadrato con $\mathbf{N} = (0, 0, 1)$. Al vertice di un cono, invece, nessuna parametrizzazione aiuta, perché lì il cono non ha piano tangente.
:::

## Punti lisci di una superficie

Una superficie $S$ nel senso della @sec:surf-parametrized può essere coperta da più parametrizzazioni, e un punto può trovarsi sul bordo di un dominio e all'interno di un altro. Per la sfera, i punti della mezza circonferenza $\theta = 0$ stanno sul bordo del dominio dell'@ex:surf-sphere, ma stanno all'interno del dominio della stessa applicazione con $\theta$ in $[-\pi, \pi]$.

Chiamiamo un punto $\mathbf{p}$ di $S$ un [punto liscio]{.idx} se qualche parametrizzazione regolare $\mathbf{r}$ copre tutti i punti di $S$ vicini a $\mathbf{p}$ e $\mathbf{p} = \mathbf{r}(u_0, v_0)$ per un punto interno $(u_0, v_0)$ del suo dominio. Allora $S$ ha il piano tangente della @def:surf-tangent-plane in $\mathbf{p}$. Due parametrizzazioni di questo tipo danno lo stesso piano tangente, come mostriamo nella @sec:surf-reparametrization, quindi il piano tangente appartiene a $S$. Ogni punto di una sfera o di un toro è un punto liscio. Il vertice di un cono e i punti sugli spigoli di un cubo non lo sono.

::: check chk:surf-normal
1. Calcola $\mathbf{N}$ per $\mathbf{r}(u, v) = (u, \ v, \ u^2 - v^2)$ in $(1, 1)$ e scrivi l'equazione del piano tangente in quel punto.
2. Dimostra che il cilindro dell'@ex:surf-cylinder-cone ha $\mathbf{N} = (a \cos\theta, a \sin\theta, 0)$. Punta verso l'interno o l'esterno del cilindro?
:::
