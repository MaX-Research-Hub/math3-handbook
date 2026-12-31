---
title: L'applicazione esponenziale
source: content/G3-curves-and-surfaces/08-geodesics/05-geo-exponential.md
source_hash: "c126121a"
translator: agent
reviewed_by: ""
---

Da un punto $\mathbf{p}$ le geodetiche partono in tutte le direzioni. Se le seguiamo ognuna per il tempo $1$, otteniamo un'applicazione dal piano tangente in $\mathbf{p}$ alla superficie. Intorno a $\mathbf{0}$ è un diffeomorfismo e dà coordinate centrate in $\mathbf{p}$ nelle quali le geodetiche radiali sono le linee coordinate. In queste coordinate la prima forma fondamentale è la più semplice possibile.

## Definizione

::: definition def:geo-exponential-map (Applicazione esponenziale)
Sia $\mathbf{p} \in S$. Per $\mathbf{w} \in T_{\mathbf{p}}S$ tale che la geodetica $\boldsymbol{\gamma}_{\mathbf{w}}$ con $\boldsymbol{\gamma}_{\mathbf{w}}(0) = \mathbf{p}$ e $\boldsymbol{\gamma}_{\mathbf{w}}'(0) = \mathbf{w}$ sia definita su $[0, 1]$, l'**applicazione esponenziale** in $\mathbf{p}$ è
$$ \exp_{\mathbf{p}}(\mathbf{w}) = \boldsymbol{\gamma}_{\mathbf{w}}(1) . $$ {#eq:geo-exp}
:::

::: lean def:geo-exponential-map
:::

Per la parte 4 del @thm:geo-existence, $\exp_{\mathbf{p}}(t\mathbf{w}) = \boldsymbol{\gamma}_{t\mathbf{w}}(1) = \boldsymbol{\gamma}_{\mathbf{w}}(t)$. Quindi l'immagine del segmento da $\mathbf{0}$ a $\mathbf{w}$ è la geodetica da $\mathbf{p}$ con velocità iniziale $\mathbf{w}$, fino al tempo $1$. La sua lunghezza è $\lVert \mathbf{w} \rVert$, poiché la geodetica ha velocità costante $\lVert \mathbf{w} \rVert$. L'applicazione avvolge il piano tangente sulla superficie senza allungare le rette radiali.

L'applicazione è definita su una palla intorno a $\mathbf{0}$. Siano $V$, $\delta$ e $\varepsilon$ come nella parte 3 del @thm:geo-existence, per il punto $\mathbf{p}$. Se $\lVert \mathbf{w} \rVert < \delta\varepsilon/2$, allora $\mathbf{w} = (\varepsilon/2)\,\mathbf{w}_1$ con $\lVert \mathbf{w}_1 \rVert < \delta$, e $\boldsymbol{\gamma}_{\mathbf{w}}(t) = \boldsymbol{\gamma}_{\mathbf{w}_1}(\varepsilon t/2)$ è definita per $\lvert t \rvert < 2$. Quindi $\exp_{\mathbf{p}}$ è definita sulla palla $B_{\delta\varepsilon/2}(\mathbf{0})$ di $T_{\mathbf{p}}S$ e lì, per la parte 3, è liscia. Sul piano $\exp_{\mathbf{p}}(\mathbf{w}) = \mathbf{p} + \mathbf{w}$ su tutto $T_{\mathbf{p}}S$. Sulla sfera unitaria la @prop:geo-sphere dà, per $\mathbf{w} \ne \mathbf{0}$,
$$ \exp_{\mathbf{p}}(\mathbf{w}) = \cos\lVert \mathbf{w} \rVert\,\mathbf{p} + \sin\lVert \mathbf{w} \rVert\,\frac{\mathbf{w}}{\lVert \mathbf{w} \rVert} . $$ {#eq:geo-exp-sphere}
L'applicazione è definita su tutto $T_{\mathbf{p}}S^2$. Manda la palla aperta di raggio $\pi$ biunivocamente sulla sfera privata del punto $-\mathbf{p}$, e manda tutta la circonferenza $\lVert \mathbf{w} \rVert = \pi$ in $-\mathbf{p}$.

::: theorem thm:geo-exp-diffeo (L'applicazione esponenziale è un diffeomorfismo locale)
Il differenziale di $\exp_{\mathbf{p}}$ in $\mathbf{0}$ è l'identità di $T_{\mathbf{p}}S$. Esiste $\varepsilon > 0$ tale che $\exp_{\mathbf{p}}$ manda la palla $B_\varepsilon(\mathbf{0})$ di $T_{\mathbf{p}}S$ diffeomorficamente su un insieme aperto di $S$.
:::

::: proof
Per $\mathbf{w} \in T_{\mathbf{p}}S$, la curva $t \mapsto t\mathbf{w}$ ha velocità $\mathbf{w}$ in $t = 0$, e la sua immagine $\exp_{\mathbf{p}}(t\mathbf{w}) = \boldsymbol{\gamma}_{\mathbf{w}}(t)$ ha velocità $\mathbf{w}$. Quindi $d(\exp_{\mathbf{p}})_{\mathbf{0}}(\mathbf{w}) = \mathbf{w}$. Il piano $T_{\mathbf{p}}S$ è una superficie regolare e l'identità è un isomorfismo. Per il teorema della funzione inversa sulle superfici (@thm:rsf-inverse-function), $\exp_{\mathbf{p}}$ manda un insieme aperto $W \ni \mathbf{0}$ diffeomorficamente su un insieme aperto di $S$. Scegliamo $\varepsilon$ con $B_\varepsilon(\mathbf{0}) \subseteq W$. Per una superficie astratta, usiamo il teorema della funzione inversa di N2 nella carta.
:::

## Intorni normali e coordinate polari

::: definition def:geo-normal-neighbourhood (Intorno normale e circonferenza geodetica)
Se $\exp_{\mathbf{p}}$ manda $B_\varepsilon(\mathbf{0})$ diffeomorficamente su un insieme aperto $V$, allora $V$ è un **intorno normale** di $\mathbf{p}$, di raggio $\varepsilon$. Per $0 < r < \varepsilon$, l'immagine della circonferenza $\lVert \mathbf{w} \rVert = r$ è la **circonferenza geodetica** di raggio $r$ e centro $\mathbf{p}$, e le curve $t \mapsto \exp_{\mathbf{p}}(t\mathbf{v})$ con $\lVert \mathbf{v} \rVert = 1$ e $0 \le t < \varepsilon$ sono le **geodetiche radiali**.
:::

Sulla sfera ogni $\varepsilon \le \pi$ dà un intorno normale, e le circonferenze geodetiche centrate nel polo nord sono i paralleli. Sul cilindro della @prop:geo-cylinder, $\exp_{\mathbf{p}}$ è una traslazione del piano seguita dall'applicazione che avvolge il piano sul cilindro. È biiettiva su $B_\varepsilon(\mathbf{0})$ esattamente quando non ci sono due punti della palla che differiscono di $(2\pi, 0)$, cioè quando $\varepsilon \le \pi$. Una circonferenza geodetica di raggio $r > \pi$ e centro $\mathbf{p}$ sul cilindro incontrerebbe se stessa.

Le coordinate polari nel piano tangente danno coordinate sull'intorno normale. Siano $\mathbf{e}_1$, $\mathbf{e}_2$ una base ortonormale di $T_{\mathbf{p}}S$.

::: definition def:geo-polar-coordinates (Coordinate polari geodetiche)
Sia $V$ un intorno normale di $\mathbf{p}$ di raggio $\varepsilon$. Le **coordinate polari geodetiche** centrate in $\mathbf{p}$ sono date da
$$ \mathbf{x}(\rho, \theta) = \exp_{\mathbf{p}}(\rho\cos\theta\,\mathbf{e}_1 + \rho\sin\theta\,\mathbf{e}_2) , \qquad 0 < \rho < \varepsilon . $$ {#eq:geo-polar}
Su ogni insieme $0 < \rho < \varepsilon$, $\theta_0 < \theta < \theta_0 + 2\pi$, l'applicazione $\mathbf{x}$ è una carta. La sua immagine è $V$ privato di $\mathbf{p}$ e della geodetica radiale nella direzione $\theta_0$.
:::

È una carta perché $\mathbf{x}$ è la composizione delle coordinate polari del piano, un diffeomorfismo di questo insieme sulla palla $B_\varepsilon(\mathbf{0})$ privato di un raggio, con il diffeomorfismo $\exp_{\mathbf{p}}$. Le $\rho$-linee sono le geodetiche radiali di velocità unitaria, e le $\theta$-linee sono le circonferenze geodetiche. Il punto $\mathbf{p}$ stesso non appartiene all'immagine, poiché le coordinate polari del piano non sono definite in $\mathbf{0}$.

Il teorema seguente è il **lemma di Gauss**. Dice che le geodetiche radiali incontrano le circonferenze geodetiche ad angolo retto. La @fig:geo-gauss-lemma lo mostra su una sella, dove le circonferenze non sono tonde nello spazio.

::: theorem thm:geo-gauss-lemma (Il lemma di Gauss)
In coordinate polari geodetiche $E = 1$ e $F = 0$, quindi la prima forma fondamentale è
$$ ds^2 = d\rho^2 + G(\rho, \theta)\,d\theta^2 . $$ {#eq:geo-polar-metric}
:::

::: proof
Fissato $\theta$, la curva $\rho \mapsto \mathbf{x}(\rho, \theta)$ è la geodetica con velocità iniziale unitaria $\cos\theta\,\mathbf{e}_1 + \sin\theta\,\mathbf{e}_2$. Quindi $E = \langle \mathbf{x}_\rho, \mathbf{x}_\rho \rangle = 1$, e $\mathbf{x}_{\rho\rho}$ è normale a $S$. Allora
$$ F_\rho = \langle \mathbf{x}_{\rho\rho}, \mathbf{x}_\theta \rangle + \langle \mathbf{x}_\rho, \mathbf{x}_{\theta\rho} \rangle = 0 + \tfrac12\,\frac{\partial}{\partial\theta}\langle \mathbf{x}_\rho, \mathbf{x}_\rho \rangle = \tfrac12\,E_\theta = 0 . $$
Quindi $F$ non dipende da $\rho$. Ora facciamo tendere $\rho$ a $0$ con $\theta$ fisso. Per la regola della catena, $\mathbf{x}_\theta = d(\exp_{\mathbf{p}})_{\mathbf{w}}\big(\rho(-\sin\theta\,\mathbf{e}_1 + \cos\theta\,\mathbf{e}_2)\big)$ con $\mathbf{w} = \rho\cos\theta\,\mathbf{e}_1 + \rho\sin\theta\,\mathbf{e}_2$. Il differenziale è continuo in $\mathbf{w}$, quindi è limitato intorno a $\mathbf{0}$, e $\mathbf{x}_\theta \to \mathbf{0}$. Poiché $\lVert \mathbf{x}_\rho \rVert = 1$, vale $F = \langle \mathbf{x}_\rho, \mathbf{x}_\theta \rangle \to 0$. Una funzione che dipende solo da $\theta$ e ha limite $0$ è sempre $0$.
:::

Su una superficie astratta la stessa dimostrazione funziona con le derivate covarianti, per l'@eq:geo-covariant-rules e per la simmetria $\Gamma^k_{ij} = \Gamma^k_{ji}$.

::: figure fig:geo-gauss-lemma {fig=g3-geo-gauss-lemma width=0.75}
Coordinate polari geodetiche sulla sella $z = 0.4(x^2 - y^2)$ centrate nell'origine: sedici geodetiche radiali di lunghezza $1.5$, e le circonferenze geodetiche di raggio $0.5$, $1.0$ e $1.5$. Si incontrano ad angolo retto, come dice il @thm:geo-gauss-lemma, anche se le circonferenze salgono e scendono nello spazio. Il computer ha trovato le geodetiche con l'@alg:geo-integrate e ha verificato gli angoli retti con un errore di $10^{-6}$.
:::

La funzione $G$ contiene tutta l'informazione sulla superficie intorno a $\mathbf{p}$. La circonferenza geodetica di raggio $r$ ha lunghezza
$$ C(r) = \int_0^{2\pi} \sqrt{G(r, \theta)}\,d\theta , $$ {#eq:geo-circle-length}
e la @sec:geo-polar-curvature mostra che $\sqrt{G}$ soddisfa un'equazione differenziale in $\rho$ con la curvatura gaussiana come coefficiente. Sulla sfera, rispetto al polo nord, $\rho$ è la distanza $\pi/2 - v$ dal polo lungo un meridiano e $\theta$ è la longitudine, quindi $\sqrt{G} = \sin\rho$ e $C(r) = 2\pi\sin r$.

::: check chk:geo-exponential
1. Quanto vale $\exp_{\mathbf{p}}$ per il piano, e quali sono le coordinate polari geodetiche?
2. Sulla sfera unitaria, calcola $\exp_{\mathbf{p}}(\mathbf{w})$ per $\mathbf{p} = (0, 0, 1)$ e $\mathbf{w} = (\pi/2, 0, 0)$, e per $\mathbf{w} = (2\pi, 0, 0)$.
3. Sul cilindro, il punto $\mathbf{p}$ e un punto $\mathbf{q}$ sul lato opposto alla stessa altezza distano $\pi$ lungo la circonferenza. Per quante geodetiche radiali da $\mathbf{p}$ di lunghezza $\pi$ si raggiunge $\mathbf{q}$?
:::
