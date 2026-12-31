---
title: Curvatura normale
source: content/G3-curves-and-surfaces/05-gauss-map/03-gmap-normal-curvature.md
source_hash: "1bac6342"
translator: agent
reviewed_by: ""
---

Una curva su una superficie si piega per due motivi. Può piegarsi dentro la superficie, come un parallelo si piega sulla sfera, e può piegarsi perché la superficie stessa si piega nello spazio. Il secondo motivo dà la curvatura normale, e dipende dalla direzione tangente della curva e da nient'altro.

## La curvatura normale di una curva

In questo capitolo $\mathbf{N}$ è la normale della superficie, quindi scriviamo $\mathbf{n}$ per la normale principale di una curva, il vettore chiamato $\mathbf{N}$ nel triedro di Frenet del Capitolo 1. Sia $\boldsymbol{\alpha}$ una curva su $S$, parametrizzata per lunghezza d'arco, con $\boldsymbol{\alpha}(0) = \mathbf{p}$ e il versore tangente $\mathbf{T} = \boldsymbol{\alpha}'(0)$. Dove la sua [[curvature|curvatura]] $\kappa$ non è nulla, $\boldsymbol{\alpha}'' = \kappa\,\mathbf{n}$.

::: definition def:gmap-normal-curvature (Curvatura normale)
La **curvatura normale** di $\boldsymbol{\alpha}$ in $\mathbf{p}$ è la componente della sua accelerazione lungo la normale della superficie,
$$ k_n = \langle \boldsymbol{\alpha}''(0), \mathbf{N}(\mathbf{p}) \rangle = \kappa \cos\theta , $$ {#eq:gmap-kn}
dove $\theta$ è l'angolo tra $\mathbf{n}$ e $\mathbf{N}(\mathbf{p})$. Quando $\kappa = 0$, anche $k_n = 0$.
:::

::: lean def:gmap-normal-curvature
:::

La curvatura normale è la curvatura della curva vista dalla direzione di $\mathbf{T}$: la sua accelerazione è proiettata sulla retta di $\mathbf{N}$. La parte restante di $\boldsymbol{\alpha}''$ sta nel piano tangente, e il Capitolo 8 la studia come curvatura geodetica. Come $\mathbf{N}$, il numero $k_n$ cambia segno con l'orientazione.

## Teorema di Meusnier

Il versore tangente $\boldsymbol{\alpha}'(s)$ è ortogonale a $\mathbf{N}(\boldsymbol{\alpha}(s))$ per ogni $s$. La derivata di $\langle \boldsymbol{\alpha}', \mathbf{N} \circ \boldsymbol{\alpha} \rangle = 0$ in $s = 0$ è $\langle \boldsymbol{\alpha}'', \mathbf{N} \rangle + \langle \mathbf{T}, d\mathbf{N}_{\mathbf{p}}(\mathbf{T}) \rangle = 0$, quindi
$$ k_n = -\langle d\mathbf{N}_{\mathbf{p}}(\mathbf{T}), \mathbf{T} \rangle = II_{\mathbf{p}}(\mathbf{T}) . $$ {#eq:gmap-kn-second}
Il secondo membro dipende solo da $\mathbf{T}$. Questa è la prima metà del teorema successivo, che la @fig:gmap-meusnier mostra.

::: theorem thm:gmap-meusnier (Meusnier)
Tutte le curve su $S$ per $\mathbf{p}$ con lo stesso versore tangente $\mathbf{T}$ hanno la stessa curvatura normale $II_{\mathbf{p}}(\mathbf{T})$. Se $k_n = II_{\mathbf{p}}(\mathbf{T}) \ne 0$, le circonferenze osculatrici in $\mathbf{p}$ di tutte queste curve con $\kappa \ne 0$ stanno sulla sfera di centro $\mathbf{p} + \mathbf{N}(\mathbf{p})/k_n$ e raggio $1/\lvert k_n \rvert$.
:::

::: proof
Il primo enunciato è l'@eq:gmap-kn-second. Per il secondo, sia $\boldsymbol{\alpha}$ una curva di questo tipo con $\kappa \ne 0$, e sia $\mathbf{c} = \mathbf{p} + \mathbf{n}/\kappa$ il centro della sua [[osculating-circle|circonferenza osculatrice]]. La circonferenza ha raggio $\rho = 1/\kappa$ e sta nel piano per $\mathbf{p}$ generato da $\mathbf{T}$ e $\mathbf{n}$. Sia $\mathbf{o} = \mathbf{p} + \mathbf{N}/k_n$ e $R = 1/\lvert k_n \rvert$. Il vettore $\mathbf{o} - \mathbf{c} = \mathbf{N}/k_n - \mathbf{n}/\kappa$ è ortogonale a $\mathbf{T}$, e per l'@eq:gmap-kn,
$$ \langle \mathbf{o} - \mathbf{c}, \mathbf{n} \rangle = \frac{\cos\theta}{k_n} - \frac{1}{\kappa} = 0 . $$
Quindi $\mathbf{o} - \mathbf{c}$ è ortogonale al piano della circonferenza. Ogni punto $\mathbf{q}$ della circonferenza ha $\lVert \mathbf{q} - \mathbf{o} \rVert^2 = \rho^2 + \lVert \mathbf{c} - \mathbf{o} \rVert^2$, e
$$ \lVert \mathbf{c} - \mathbf{o} \rVert^2 = \frac{1}{\kappa^2} - \frac{2\cos\theta}{\kappa k_n} + \frac{1}{k_n^2} = \frac{1}{k_n^2} - \frac{1}{\kappa^2} , $$
sempre per $\cos\theta = k_n/\kappa$. Quindi $\lVert \mathbf{q} - \mathbf{o} \rVert^2 = R^2$.
:::

::: lean thm:gmap-meusnier
:::

La sfera del teorema è la sfera di Meusnier in $\mathbf{p}$ nella direzione $\mathbf{T}$. Tutte e due le parti dell'enunciato sono spesso chiamate **teorema di Meusnier**. Il raggio di curvatura $1/\kappa = \cos\theta / k_n$ di una curva è massimo quando $\theta = 0$, cioè quando il suo piano osculatore contiene $\mathbf{N}$. Un piano inclinato dell'angolo $\theta$ rispetto a $\mathbf{N}$ taglia la superficie in una curva con curvatura maggiore, del fattore $1/\cos\theta$.

::: figure fig:gmap-meusnier {fig=g3-gmap-meusnier width=1.0}
Il teorema di Meusnier sul paraboloide $z = x^2/2 + y^2/5$ nel suo punto più basso $\mathbf{p}$, nella direzione $\mathbf{T} = (1, 0, 0)$, dove $k_n = 1$. A sinistra: le sezioni con i piani per la retta tangente che formano gli angoli $0^\circ$, $35^\circ$ e $60^\circ$ con $\mathbf{N}$, e le loro circonferenze osculatrici (tratteggiate), sulla sfera di raggio $1$ con centro $\mathbf{p} + \mathbf{N}$. A destra: la vista lungo $\mathbf{T}$, dove le circonferenze si vedono come corde di una circonferenza massima della sfera.
:::

## Sezioni normali

La curva con $\theta = 0$ è quella tagliata dal piano che contiene $\mathbf{N}$. Per ogni versore $\mathbf{T} \in T_{\mathbf{p}}S$, il piano per $\mathbf{p}$ generato da $\mathbf{T}$ e $\mathbf{N}(\mathbf{p})$ è il [piano normale]{.idx} nella direzione $\mathbf{T}$, e la sua curva su $S$ è la [sezione normale]{.idx}.

::: proposition prop:gmap-normal-sections (Sezioni normali)
Intorno a $\mathbf{p}$, il piano normale nella direzione $\mathbf{T}$ incontra $S$ in una curva regolare per $\mathbf{p}$ con tangente $\mathbf{T}$. La sua curvatura in $\mathbf{p}$ è $\lvert II_{\mathbf{p}}(\mathbf{T}) \rvert$, e quando $II_{\mathbf{p}}(\mathbf{T}) \ne 0$ la curva si piega verso $\mathbf{N}$ se $II_{\mathbf{p}}(\mathbf{T}) > 0$ e si allontana da $\mathbf{N}$ se $II_{\mathbf{p}}(\mathbf{T}) < 0$.
:::

::: proof
Usiamo le coordinate della @prop:gmap-height, con $S$ grafico di $h$ intorno a $\mathbf{p} = \mathbf{0}$, e scriviamo $\mathbf{T} = (\cos\phi, \sin\phi, 0)$. Il piano normale è l'insieme dei punti $(t\cos\phi, t\sin\phi, z)$. Un punto del grafico sta nel piano esattamente quando è
$$ \boldsymbol{\beta}(t) = \big( t\cos\phi, \ t\sin\phi, \ h(t\cos\phi, t\sin\phi) \big) , $$
per $t$ vicino a $0$, e $\boldsymbol{\beta}$ è una curva regolare. In $t = 0$ vale $\boldsymbol{\beta}'(0) = \mathbf{T}$, un versore, e $\boldsymbol{\beta}''(0) = (0, 0, II_{\mathbf{p}}(\mathbf{T}))$ per l'@eq:gmap-height. Quindi $\boldsymbol{\beta}''(0) \times \boldsymbol{\beta}'(0)$ ha lunghezza $\lvert II_{\mathbf{p}}(\mathbf{T}) \rvert$, che è la curvatura in $t = 0$ (@thm:scv-any-parameter). L'accelerazione punta lungo $+\mathbf{N}$ o $-\mathbf{N}$ secondo il segno di $II_{\mathbf{p}}(\mathbf{T})$.
:::

La @fig:gmap-normal-sections mostra le sezioni normali della sella $z = (x^2 - y^2)/2$ nell'origine. Lì $II(\cos\phi, \sin\phi, 0) = \cos^2\phi - \sin^2\phi = \cos 2\phi$, quindi le sezioni si piegano verso l'alto per $\lvert\phi\rvert < 45^\circ$, sono dritte al secondo ordine a $45^\circ$, e oltre si piegano verso il basso.

::: figure fig:gmap-normal-sections {fig=g3-gmap-normal-sections width=1.0}
A sinistra: le sezioni normali della sella $z = (x^2 - y^2)/2$ nell'origine, nelle direzioni a $0^\circ$, $30^\circ$, $45^\circ$, $60^\circ$ e $90^\circ$ dall'asse $x$. A destra: ogni sezione disegnata nel proprio piano, la parabola $z = \cos(2\phi)\,t^2/2$ con curvatura $\lvert\cos 2\phi\rvert$ nel vertice.
:::

Quindi la seconda forma fondamentale in $\mathbf{p}$ è nota appena si conoscono le curvature delle sezioni normali, con i loro segni. La sezione successiva chiede per quali direzioni siano massime e minime.

::: check chk:gmap-normal-curvature
1. Sul cilindro $x^2 + y^2 = r^2$ con la normale esterna, trova la curvatura normale dell'elica $t \mapsto (r\cos t, r\sin t, ct)$.
2. Una curva sulla sfera unitaria ha $\kappa = 2$ in un punto. Quale angolo forma il suo piano osculatore con la normale della sfera?
:::
