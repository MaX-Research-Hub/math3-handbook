---
title: Le geodetiche e le loro equazioni
source: content/G3-curves-and-surfaces/08-geodesics/03-geo-geodesics.md
source_hash: "e1c17aa0"
translator: agent
reviewed_by: ""
---

Una retta nel piano, percorsa a velocità costante, ha accelerazione nulla. Su una superficie chiediamo soltanto che l'accelerazione non abbia parte tangente, così che la curva non pieghi dal punto di vista della superficie. Queste curve sono le geodetiche. Scriviamo le loro equazioni in una carta, dimostriamo che per ogni punto e in ogni direzione passa esattamente una geodetica e troviamo le geodetiche delle superfici più semplici.

## Definizione ed equazioni

::: definition def:geo-geodesic (Geodetica)
Una curva $\boldsymbol{\gamma} \colon I \to S$ su un intervallo aperto $I$ è una **geodetica** se la sua velocità è un campo parallelo lungo la curva, cioè se
$$ \frac{D\boldsymbol{\gamma}'}{dt} = \mathbf{0} \quad \text{per ogni } t \in I . $$ {#eq:geo-geodesic}
Su una superficie astratta con metrica $E$, $F$, $G$ su un insieme aperto $U$ (@def:egr-abstract-metric), una curva $(u(t), v(t))$ in $U$ è una geodetica se soddisfa l'@eq:geo-equations qui sotto.
:::

::: lean def:geo-geodesic
:::

Per la @def:geo-covariant-derivative, una curva su $S \subseteq \mathbb{R}^3$ è una geodetica esattamente quando la sua accelerazione $\boldsymbol{\gamma}''$ è normale a $S$ per ogni $t$. Le curve costanti sono geodetiche con velocità $\mathbf{0}$. Su un piano, $D\boldsymbol{\gamma}'/dt = \boldsymbol{\gamma}''$, quindi le geodetiche sono le curve $\mathbf{p} + t\mathbf{w}$, rette a velocità costante. L'equatore $(\cos t, \sin t, 0)$ della sfera unitaria è una geodetica, poiché la sua accelerazione $-\boldsymbol{\gamma}$ è normale.

::: proposition prop:geo-constant-speed (Le geodetiche hanno velocità costante)
Una geodetica ha velocità costante. Una curva regolare su una superficie orientata è una geodetica se e solo se ha velocità costante e $\kappa_g = 0$ in tutti i punti.
:::

::: proof
Per l'@eq:geo-covariant-rules, $\langle \boldsymbol{\gamma}', \boldsymbol{\gamma}' \rangle' = 2\langle D\boldsymbol{\gamma}'/dt, \boldsymbol{\gamma}' \rangle = 0$ per una geodetica. Per la seconda parte, sia $\boldsymbol{\gamma}$ a velocità costante $c > 0$ e sia $\boldsymbol{\alpha}(s) = \boldsymbol{\gamma}(s/c)$ la sua parametrizzazione per lunghezza d'arco. Allora $D\boldsymbol{\gamma}'/dt = c^2\,D\boldsymbol{\alpha}'/ds$ nei punti corrispondenti, e per l'@eq:geo-split questo vale $c^2 \kappa_g\,\mathbf{N} \times \mathbf{T}$. È nullo esattamente quando $\kappa_g = 0$.
:::

::: lean prop:geo-constant-speed
:::

La condizione sulla velocità è necessaria. La curva $(\cos t^3, \sin t^3, 0)$ percorre l'equatore, che ha $\kappa_g = 0$, ma la sua velocità $3t^2$ non è costante, quindi non è una geodetica. Una geodetica è una curva con $\kappa_g = 0$ insieme a un parametro proporzionale alla lunghezza d'arco.

Una curva con $\kappa \ne 0$ in un punto ha $\kappa_g = 0$ in quel punto esattamente quando $\kappa\,\mathbf{n}$ è normale a $S$, per l'@eq:geo-split. Questo dà un criterio che spesso evita i calcoli.

::: proposition prop:geo-principal-normal (Il criterio della normale principale)
Una curva $\boldsymbol{\gamma}$ su $S$ a velocità costante è una geodetica se e solo se, in ogni $t$ dove la sua curvatura non è nulla, la normale principale è $\pm\mathbf{N}$.
:::

::: proof
Una curva a velocità costante $c > 0$ ha $\boldsymbol{\gamma}'' = c^2\kappa\,\mathbf{n}$, perché la sua parametrizzazione per lunghezza d'arco ha accelerazione $\kappa\,\mathbf{n}$. Quindi $\boldsymbol{\gamma}''$ è normale a $S$ esattamente quando $\kappa = 0$ oppure $\mathbf{n} = \pm\mathbf{N}$. Per $c = 0$ la curva è costante e tutte e due le condizioni valgono.
:::

::: lean prop:geo-principal-normal
:::

Ogni meridiano di una [[surface-of-revolution|superficie di rotazione]], con un parametro proporzionale alla lunghezza d'arco, è una geodetica. Sta in un piano $P$ per l'asse, e la riflessione rispetto a $P$ manda la superficie in se stessa e fissa il meridiano. Quindi $\mathbf{N}$ e la normale principale stanno tutti e due in $P$ e sono ortogonali a $\mathbf{T}$, e $\mathbf{n} = \pm\mathbf{N}$. Ogni circonferenza massima di una sfera ha la normale principale diretta verso il centro, lungo $\mathbf{N}$.

::: proposition prop:geo-equations (Le equazioni delle geodetiche)
Sia $\mathbf{x}$ una carta e sia $\boldsymbol{\gamma}(t) = \mathbf{x}(u(t), v(t))$. Allora $\boldsymbol{\gamma}$ è una geodetica se e solo se
$$ \begin{aligned} u'' + \Gamma^1_{11}\,u'^2 + 2\Gamma^1_{12}\,u'v' + \Gamma^1_{22}\,v'^2 &= 0 , \\ v'' + \Gamma^2_{11}\,u'^2 + 2\Gamma^2_{12}\,u'v' + \Gamma^2_{22}\,v'^2 &= 0 , \end{aligned} $$ {#eq:geo-equations}
con i simboli valutati in $(u(t), v(t))$. Queste sono le **equazioni delle geodetiche**. Con la notazione a indici, $(x^k)'' + \sum_{i, j} \Gamma^k_{ij}\,(x^i)'(x^j)' = 0$ per $k = 1, 2$.
:::

::: proof
La velocità è $\boldsymbol{\gamma}' = u'\,\mathbf{x}_u + v'\,\mathbf{x}_v$. Poniamo $a = u'$ e $b = v'$ nell'@eq:geo-covariant-chart.
:::

::: lean prop:geo-equations
:::

Il sistema dell'@eq:geo-equations è del secondo ordine e non lineare. Su una superficie astratta è la definizione di geodetica. Quindi le parti del capitolo che usano soltanto l'@eq:geo-equations valgono anche per le superfici astratte.

Nelle equazioni entrano solo $E$, $F$, $G$, e l'@eq:geo-covariant-isometry dà subito il risultato seguente.

::: proposition prop:geo-isometry (Le isometrie mandano geodetiche in geodetiche)
Sia $\boldsymbol{\varphi} \colon S \to \bar{S}$ un'isometria locale e sia $\boldsymbol{\gamma}$ una geodetica di $S$. Allora $\boldsymbol{\varphi} \circ \boldsymbol{\gamma}$ è una geodetica di $\bar{S}$.
:::

::: proof
La velocità di $\boldsymbol{\varphi} \circ \boldsymbol{\gamma}$ è $d\boldsymbol{\varphi}(\boldsymbol{\gamma}')$, e per l'@eq:geo-covariant-isometry la sua derivata covariante è $d\boldsymbol{\varphi}(D\boldsymbol{\gamma}'/dt) = \mathbf{0}$.
:::

## Esistenza e unicità

Sia $\mathbf{p} \in S$ e $\mathbf{w} \in T_{\mathbf{p}}S$. Cerchiamo una geodetica $\boldsymbol{\gamma}$ con $\boldsymbol{\gamma}(0) = \mathbf{p}$ e $\boldsymbol{\gamma}'(0) = \mathbf{w}$.

::: theorem thm:geo-existence (Le geodetiche esistono e sono uniche)
Sia $S$ una superficie regolare o astratta.

1. Per ogni $\mathbf{p} \in S$ e $\mathbf{w} \in T_{\mathbf{p}}S$ esistono $\varepsilon > 0$ e una geodetica $\boldsymbol{\gamma} \colon (-\varepsilon, \varepsilon) \to S$ con $\boldsymbol{\gamma}(0) = \mathbf{p}$ e $\boldsymbol{\gamma}'(0) = \mathbf{w}$.
2. Due geodetiche con lo stesso punto e la stessa velocità in $t = 0$ coincidono sull'intersezione dei loro intervalli. Quindi tra gli intervalli aperti $I_{\mathbf{w}} \ni 0$ su cui è definita una geodetica $\boldsymbol{\gamma}_{\mathbf{w}}$ di questo tipo ce n'è uno più grande di tutti.
3. Ogni $\mathbf{p}$ ha un intorno $V$ ed esistono $\delta > 0$ e $\varepsilon > 0$ tali che $\boldsymbol{\gamma}_{\mathbf{w}}(t)$ è definita per ogni $\mathbf{q} \in V$, $\mathbf{w} \in T_{\mathbf{q}}S$ con $\lVert \mathbf{w} \rVert < \delta$, e $\lvert t \rvert < \varepsilon$. In una carta è una funzione liscia in $t$, nel punto $\mathbf{q}$ e in $\mathbf{w}$ insieme.
4. Per ogni numero $\lambda$, $\boldsymbol{\gamma}_{\lambda\mathbf{w}}(t) = \boldsymbol{\gamma}_{\mathbf{w}}(\lambda t)$, quando tutti e due i membri sono definiti.
:::

::: proof
Sia $\mathbf{x} \colon U \to S$ una carta in $\mathbf{p}$. Con $X = (u, v, u', v')$, il sistema dell'@eq:geo-equations è $X' = \mathbf{f}(X)$, dove $\mathbf{f} \colon U \times \mathbb{R}^2 \to \mathbb{R}^4$ è liscia. Su una palla chiusa $B$ in $U \times \mathbb{R}^2$ la derivata di $\mathbf{f}$ è limitata, quindi $\mathbf{f}$ soddisfa una condizione di Lipschitz su $B$ per la disuguaglianza del valore medio. Il teorema di Picard-Lindelöf (@thm:scv-picard-lindelof) dà una soluzione unica su un intorno di $0$ per ogni dato iniziale in $B$. Un unico intervallo vale per tutti i dati iniziali in una palla più piccola. Sia $r$ il raggio di $B$, sia $M > 0$ una maggiorazione di $\lVert \mathbf{f} \rVert$ su $B$, e sia $B'$ la palla aperta con lo stesso centro e raggio $r/2$. Per $X_0 \in B'$ la palla chiusa di centro $X_0$ e raggio $r/2$ è contenuta in $B$. Il sistema non dipende da $t$, quindi la dimostrazione del @thm:picard-lindelof, con le lunghezze dei vettori come nel Capitolo 1, funziona su questa palla con $a = r/(2M)$ e $b = r/2$. Dà la soluzione su $[-h, h]$ con $h = \min(a, b/M) = r/(2M)$, lo stesso per ogni $X_0 \in B'$. La soluzione è una funzione liscia in $t$ e nel dato iniziale. Questo dimostra la parte 1 e la parte 3, con l'insieme aperto $B'$ dei dati iniziali.

Per la parte 2, siano $\boldsymbol{\gamma}_1$ e $\boldsymbol{\gamma}_2$ geodetiche sugli intervalli $I_1$ e $I_2$ con gli stessi dati iniziali. Sia $J$ l'insieme dei $t \in I_1 \cap I_2$ tali che $\boldsymbol{\gamma}_1(t) = \boldsymbol{\gamma}_2(t)$ e $\boldsymbol{\gamma}_1'(t) = \boldsymbol{\gamma}_2'(t)$. Contiene $0$ ed è chiuso in $I_1 \cap I_2$. È aperto per la parte di unicità del @thm:scv-picard-lindelof, applicata in una carta in $\boldsymbol{\gamma}_1(t_0)$ per ogni $t_0 \in J$. L'intervallo $I_1 \cap I_2$ è connesso, quindi $J = I_1 \cap I_2$. L'unione degli intervalli di tutte queste geodetiche è $I_{\mathbf{w}}$, e le geodetiche si incollano in una sola.

Per la parte 4, sia $\boldsymbol{\beta}(t) = \boldsymbol{\gamma}_{\mathbf{w}}(\lambda t)$. In una carta le sue coordinate sono $u(\lambda t)$ e $v(\lambda t)$, con derivate prime $\lambda u'$, $\lambda v'$ e derivate seconde $\lambda^2 u''$, $\lambda^2 v''$. Ogni termine dell'@eq:geo-equations viene moltiplicato per $\lambda^2$, quindi $\boldsymbol{\beta}$ è una geodetica. Ha $\boldsymbol{\beta}(0) = \mathbf{p}$ e $\boldsymbol{\beta}'(0) = \lambda\mathbf{w}$, quindi è $\boldsymbol{\gamma}_{\lambda\mathbf{w}}$ per la parte 2.
:::

La parte 4 scambia la velocità con il tempo. Una geodetica che parte con il doppio della velocità percorre la stessa traccia in metà del tempo. Useremo questo fatto nella @sec:geo-exponential per definire l'applicazione esponenziale su una palla intera.

## La sfera e il cilindro

::: proposition prop:geo-sphere (Geodetiche della sfera)
Sia $\mathbf{p}$ un punto della sfera unitaria e sia $\mathbf{w} \in T_{\mathbf{p}}S^2$ con $\mathbf{w} \ne \mathbf{0}$. La geodetica con $\boldsymbol{\gamma}(0) = \mathbf{p}$ e $\boldsymbol{\gamma}'(0) = \mathbf{w}$ è
$$ \boldsymbol{\gamma}_{\mathbf{w}}(t) = \cos(\lVert \mathbf{w} \rVert t)\,\mathbf{p} + \sin(\lVert \mathbf{w} \rVert t)\,\frac{\mathbf{w}}{\lVert \mathbf{w} \rVert} , \qquad t \in \mathbb{R} . $$ {#eq:geo-sphere}
Quindi le geodetiche della sfera sono le circonferenze massime, percorse a velocità costante, e le curve costanti.
:::

::: proof
I vettori $\mathbf{p}$ e $\mathbf{w}/\lVert \mathbf{w} \rVert$ sono ortonormali, quindi la curva sta sulla sfera. Ha il punto giusto e la velocità giusta in $t = 0$, e $\boldsymbol{\gamma}'' = -\lVert \mathbf{w} \rVert^2\,\boldsymbol{\gamma}$ è normale alla sfera in $\boldsymbol{\gamma}(t)$. Quindi è una geodetica, e per il @thm:geo-existence è l'unica. La sua traccia è la circonferenza massima nel piano generato da $\mathbf{p}$ e $\mathbf{w}$.
:::

::: lean prop:geo-sphere
:::

Per due punti della sfera non antipodali passa una sola circonferenza massima. I due punti la dividono in due archi, uno breve e uno lungo, e tutti e due sono geodetiche. Quindi una geodetica può non essere la curva più breve tra i suoi estremi. Per due punti antipodali passano infinite circonferenze massime.

::: proposition prop:geo-cylinder (Geodetiche del cilindro)
Le geodetiche del cilindro $x^2 + y^2 = 1$ sono le curve
$$ \boldsymbol{\gamma}(t) = \big(\cos(u_0 + at), \sin(u_0 + at), z_0 + bt\big) $$
con costanti $u_0$, $z_0$, $a$, $b$. Per $a \ne 0 \ne b$ è un'elica, per $b = 0$ una circonferenza, e per $a = 0$ una retta.
:::

::: proof
L'applicazione $\boldsymbol{\varphi}(u, z) = (\cos u, \sin u, z)$ dal piano al cilindro ha $E = G = 1$ e $F = 0$ nelle coordinate $(u, z)$, quindi è un'isometria locale per il @thm:ffm-isometry-criterion. Le geodetiche del piano sono le rette $(u_0 + at, z_0 + bt)$, e per la @prop:geo-isometry le loro immagini sono geodetiche. Ogni punto del cilindro è $\boldsymbol{\varphi}(u_0, z_0)$ per qualche $(u_0, z_0)$, e $d\boldsymbol{\varphi}$ manda $\mathbb{R}^2$ sul piano tangente in quel punto. Quindi per ogni punto e velocità iniziale, una delle curve ha questi dati iniziali, e per il @thm:geo-existence è la geodetica.
:::

Il cilindro mostra quanto possono essere diverse dalle rette le geodetiche. Per due punti del cilindro che non stanno sulla stessa circonferenza orizzontale passano infinite geodetiche. Sono le immagini dei segmenti da $(u_0, z_0)$ a $(u_1 + 2\pi k, z_1)$ per $k \in \mathbb{Z}$, che avvolgono il cilindro $k$ volte.

::: check chk:geo-geodesics
1. La curva $\boldsymbol{\gamma}(t) = (\cos t^2, \sin t^2, 0)$ sulla sfera unitaria è una geodetica? La sua traccia è la traccia di una geodetica?
2. Scrivi l'@eq:geo-equations per il piano nella carta polare dell'@ex:egr-polar. La retta $y = 1$, percorsa come $(t, 1)$, è $r = \sqrt{1 + t^2}$, $\theta = \operatorname{arccot} t$ in questa carta. Verifica che soddisfa la prima equazione.
3. Quali circonferenze $x^2 + y^2 = 1$, $z = c$ del cilindro sono geodetiche?
:::
