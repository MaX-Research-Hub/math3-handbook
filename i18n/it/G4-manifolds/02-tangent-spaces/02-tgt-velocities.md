---
title: Vettori tangenti come velocità
source: content/G4-manifolds/02-tangent-spaces/02-tgt-velocities.md
source_hash: "d521627b"
translator: agent
reviewed_by: ""
---

Prima di definire i vettori tangenti su una varietà, consideriamo un caso in cui già conosciamo la risposta. La sfera $S^2$ è contenuta in $\mathbb{R}^3$, e N2 ha definito il suo spazio tangente con le velocità delle curve. Questa sezione calcola tale spazio e poi si chiede che cosa faccia un vettore tangente che non dipende da $\mathbb{R}^3$.

## Le velocità delle curve sulla sfera

N2 chiama un vettore $\mathbf{v} \in \mathbb{R}^3$ tangente a $S^2$ in $\mathbf{p}$ quando è la velocità $\boldsymbol{\gamma}'(0)$ di una curva $\boldsymbol{\gamma}$ in $S^2$ con $\boldsymbol{\gamma}(0) = \mathbf{p}$. Questi vettori formano lo [[tangent-space-level-set|spazio tangente]] $T_{\mathbf{p}}S^2$ dell'insieme di livello (@def:tangent-space-level-set).

::: example ex:tgt-sphere-velocities (Il piano tangente alla sfera)
Sia $\mathbf{p} \in S^2$. Allora $T_{\mathbf{p}}S^2 = \mathbf{p}^\perp = \{ \mathbf{v} \in \mathbb{R}^3 : \mathbf{p} \cdot \mathbf{v} = 0 \}$.

Prima di tutto, ogni velocità è ortogonale a $\mathbf{p}$. Se $\boldsymbol{\gamma}$ è una curva in $S^2$, allora $\boldsymbol{\gamma}(t) \cdot \boldsymbol{\gamma}(t) = 1$ per ogni $t$. La derivata in $0$ dà $2\boldsymbol{\gamma}(0) \cdot \boldsymbol{\gamma}'(0) = 0$, quindi $\mathbf{p} \cdot \boldsymbol{\gamma}'(0) = 0$.

In secondo luogo, ogni $\mathbf{v} \perp \mathbf{p}$ è una velocità. Per $\mathbf{v} = \mathbf{0}$ si prende la curva costante. Per $\mathbf{v} \ne \mathbf{0}$, la circonferenza massima
$$ \boldsymbol{\gamma}(t) = \cos(t \lVert \mathbf{v} \rVert) \, \mathbf{p} + \sin(t \lVert \mathbf{v} \rVert) \, \frac{\mathbf{v}}{\lVert \mathbf{v} \rVert} $$ {#eq:tgt-great-circle}
sta in $S^2$, poiché $\mathbf{p}$ e $\mathbf{v}/\lVert \mathbf{v} \rVert$ sono ortonormali. Soddisfa $\boldsymbol{\gamma}(0) = \mathbf{p}$ e $\boldsymbol{\gamma}'(0) = \lVert \mathbf{v} \rVert \, \mathbf{v}/\lVert \mathbf{v} \rVert = \mathbf{v}$.
:::

Quindi lo spazio tangente di $S^2$ in $\mathbf{p}$ è un piano per $\mathbf{0}$, e il suo traslato $\mathbf{p} + \mathbf{p}^\perp$ tocca la sfera in $\mathbf{p}$. La @fig:tgt-velocities mostra tre curve per un punto e le loro velocità. Molte curve hanno la stessa velocità: una circonferenza massima, un parallelo e una curva sinuosa possono tutte lasciare $\mathbf{p}$ con la stessa $\mathbf{v}$. Il vettore tangente conserva solo il comportamento del primo ordine della curva.

::: figure fig:tgt-velocities {fig=g4-tgt-velocities width=0.9}
Tre curve per un punto $\mathbf{p}$ di $S^2$: una circonferenza massima, un parallelo e una terza curva che serpeggia. Le loro velocità in $\mathbf{p}$ stanno nel piano $\mathbf{p}^\perp$, disegnato in $\mathbf{p}$. La circonferenza massima e la terza curva lasciano $\mathbf{p}$ con la stessa velocità.
:::

La stessa dimostrazione funziona per $S^n \subseteq \mathbb{R}^{n+1}$. È un caso della @prop:tangent-space-kernel di N2: $S^n$ è l'insieme di livello $g = 1$ di $g(\mathbf{x}) = \lVert \mathbf{x} \rVert^2$, e $\ker Dg(\mathbf{p}) = \ker (2\mathbf{p}^{\mathsf T}) = \mathbf{p}^\perp$.

## Che cosa fa una velocità a una funzione

Una velocità può derivare funzioni. Sia $f$ liscia su un insieme aperto di $\mathbb{R}^3$ che contiene $S^2$, e sia $\boldsymbol{\gamma}$ una curva in $S^2$ con $\boldsymbol{\gamma}(0) = \mathbf{p}$ e $\boldsymbol{\gamma}'(0) = \mathbf{v}$. Per la regola della catena,
$$ \frac{d}{dt} f\big( \boldsymbol{\gamma}(t) \big) \Big|_{t = 0} = \nabla f(\mathbf{p}) \cdot \mathbf{v} = D_{\mathbf{v}} f(\mathbf{p}) , $$ {#eq:tgt-velocity-derivative}
la [[directional-derivative|derivata direzionale]] di $f$ in $\mathbf{p}$ lungo $\mathbf{v}$ (@def:directional-derivative). Il numero dipende solo da $\mathbf{v}$, non dalla curva. Dipende inoltre solo dai valori di $f$ sulla sfera: due funzioni che coincidono su $S^2$ hanno la stessa derivata lungo ogni curva in $S^2$.

::: example ex:tgt-height-velocity (La funzione altezza lungo una curva)
Prendi $f(x, y, z) = z$ e il punto $\mathbf{p} = (1, 0, 0)$ sull'equatore. Per $\mathbf{v} = (0, a, b) \in \mathbf{p}^\perp$, l'@eq:tgt-velocity-derivative dà $D_{\mathbf{v}} f(\mathbf{p}) = b$. La funzione $g(x, y, z) = z + x^2 + y^2 + z^2 - 1$ coincide con $f$ su $S^2$, e $\nabla g(\mathbf{p}) \cdot \mathbf{v} = (2, 0, 1) \cdot (0, a, b) = b$ anche qui. Ma lungo $\mathbf{w} = (1, 0, 0)$, che non è tangente, $f$ e $g$ hanno derivate $0$ e $2$.
:::

Quindi un vettore tangente $\mathbf{v}$ in $\mathbf{p}$ definisce un'applicazione $f \mapsto D_{\mathbf{v}} f(\mathbf{p})$ sulle funzioni lisce su $S^2$. Questa applicazione ha due proprietà. È lineare in $f$. Soddisfa la regola del prodotto
$$ D_{\mathbf{v}}(fg)(\mathbf{p}) = f(\mathbf{p}) \, D_{\mathbf{v}} g(\mathbf{p}) + g(\mathbf{p}) \, D_{\mathbf{v}} f(\mathbf{p}) . $$ {#eq:tgt-product-rule}
E vettori diversi danno applicazioni diverse: la funzione coordinata $x^i$ ristretta a $S^2$ ha derivata $v^i$ lungo $\mathbf{v}$, quindi l'applicazione ricostruisce ogni coordinata di $\mathbf{v}$.

## Il problema del piano proiettivo

Ora prova lo stesso con $\mathbb{R}P^2$. I suoi punti sono rette per $\mathbf{0}$ in $\mathbb{R}^3$, e lo spazio non è dato come sottoinsieme di un $\mathbb{R}^N$. Una curva $\gamma \colon (-\delta, \delta) \to \mathbb{R}P^2$ non ha derivata $\gamma'(0)$ come vettore, poiché non esiste uno spazio vettoriale in cui sottrarre i suoi punti. Potremmo scegliere una carta e usare la velocità di $\varphi \circ \gamma$ in $\mathbb{R}^2$. Ma allora la risposta dipende dalla carta, e dobbiamo spiegare come cambia da carta a carta.

Ci sono tre vie d'uscita, e tutte e tre compaiono nei testi.

1. *Velocità nelle carte.* Un vettore tangente è una classe di curve per $p$ che hanno la stessa velocità in una carta, e quindi in tutte le carte. Questa è la più vicina all'immagine intuitiva.
2. *Vettori nelle carte.* Un vettore tangente è una regola che assegna un vettore $\mathbf{v}_\varphi \in \mathbb{R}^n$ a ogni carta $\varphi$ in $p$, con $\mathbf{v}_\psi = D(\psi \circ \varphi^{-1})(\varphi(p)) \, \mathbf{v}_\varphi$. Questa è la definizione dei testi di fisica.
3. *Derivazioni.* Un vettore tangente è un'applicazione lineare sulle funzioni lisce che soddisfa la regola del prodotto @eq:tgt-product-rule in $p$. Usa solo $C^\infty(M)$, senza carte e senza curve.

Noi seguiamo la terza via, come fece Chevalley [@chevalley1946], perché non richiede scelte. La @sec:tgt-derivations definisce le derivazioni e dimostra che formano uno spazio vettoriale di dimensione $n$. La @sec:tgt-differential mostra poi che le altre due vie danno lo stesso spazio. Ogni velocità di una curva è una derivazione, e ogni derivazione ha un vettore in ogni carta che cambia secondo la regola della seconda via. Per $S^2$ si ritrova il piano $\mathbf{p}^\perp$.

::: check chk:tgt-velocities
1. Trova lo spazio tangente della circonferenza $x^2 + y^2 = 1$ in $(0, 1)$, e una curva con velocità $(3, 0)$ in quel punto.
2. Calcola $D_{\mathbf{v}} f(\mathbf{p})$ per $f(x, y, z) = xy$, $\mathbf{p} = (0, 0, 1)$ e $\mathbf{v} = (1, 2, 0)$. La risposta è la stessa per $f(x, y, z) = xyz$?
3. Sia $\mathbf{p} \in S^2$ e sia $\mathbf{v} \in \mathbf{p}^\perp$ un versore. Qual è la derivata seconda dell'@eq:tgt-great-circle in $t = 0$?
:::
