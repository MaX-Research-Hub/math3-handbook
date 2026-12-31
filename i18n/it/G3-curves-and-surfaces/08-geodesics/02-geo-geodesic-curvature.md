---
title: La curvatura geodetica
source: content/G3-curves-and-surfaces/08-geodesics/02-geo-geodesic-curvature.md
source_hash: "e3f5bed6"
translator: agent
reviewed_by: ""
---

Il Capitolo 5 ha preso la parte dell'accelerazione di una curva lungo la normale alla superficie e l'ha chiamata curvatura normale. Qui prendiamo l'altra parte, che sta nel piano tangente. Misura come la curva si piega dentro la superficie ed è la derivata covariante della velocità.

In questa sezione $S$ è orientata da un campo di normali unitarie $\mathbf{N}$, oppure lavoriamo in una parte di $S$ dove abbiamo scelto un campo di questo tipo. Come nel Capitolo 5, scriviamo $\mathbf{n}$ per la normale principale di una curva. Sia $\boldsymbol{\alpha}$ una curva su $S$ con velocità unitaria, e sia $\mathbf{T} = \boldsymbol{\alpha}'$. In ogni punto i tre vettori $\mathbf{T}$, $\mathbf{N} \times \mathbf{T}$, $\mathbf{N}$ formano una base ortonormale di $\mathbb{R}^3$ con orientazione positiva. Il vettore $\mathbf{N} \times \mathbf{T}$ è tangente a $S$. È il vettore $\mathbf{T}$ ruotato di un angolo retto nel piano tangente, nel senso indicato dall'orientazione. Questa base è il [triedro di Darboux]{.idx} della curva.

## Le due parti della curvatura

::: definition def:geo-geodesic-curvature (Curvatura geodetica)
La **curvatura geodetica** della curva $\boldsymbol{\alpha}$ con velocità unitaria sulla superficie orientata $S$ è la funzione
$$ \kappa_g = \langle \boldsymbol{\alpha}'', \mathbf{N} \times \mathbf{T} \rangle . $$ {#eq:geo-kg}
Per una curva regolare con qualsiasi parametro, $\kappa_g$ in un punto è la curvatura geodetica in quel punto della riparametrizzazione per lunghezza d'arco nella stessa direzione.
:::

::: lean def:geo-geodesic-curvature
:::

Su un piano con la normale $\mathbf{N} = (0, 0, 1)$, il vettore $\mathbf{N} \times \mathbf{T}$ è $J\mathbf{T}$, e $\kappa_g$ è la curvatura orientata $\kappa_s$ della @def:gpc-signed-curvature. Quindi la curvatura geodetica ha un segno, come $\kappa_s$. Cambia segno quando cambiamo $\mathbf{N}$ o la direzione della curva.

::: theorem thm:geo-curvature-split (La curvatura si divide in due)
Sia $\boldsymbol{\alpha}$ una curva con velocità unitaria sulla superficie orientata $S$, con curvatura $\kappa$, curvatura normale $k_n$ e curvatura geodetica $\kappa_g$. Allora
$$ \boldsymbol{\alpha}'' = k_n\,\mathbf{N} + \kappa_g\,\mathbf{N} \times \mathbf{T} , \qquad \frac{D\boldsymbol{\alpha}'}{ds} = \kappa_g\,\mathbf{N} \times \mathbf{T} , \qquad \kappa^2 = k_n^2 + \kappa_g^2 . $$ {#eq:geo-split}
La curvatura geodetica dipende solo dalla prima forma fondamentale e dall'orientazione: un'isometria locale che conserva l'orientazione conserva $\kappa_g$.
:::

::: proof
Poiché $\langle \mathbf{T}, \mathbf{T} \rangle = 1$, la derivata dà $\langle \boldsymbol{\alpha}'', \mathbf{T} \rangle = 0$. Quindi $\boldsymbol{\alpha}''$ è una combinazione degli altri due vettori della base ortonormale, con coefficienti $\langle \boldsymbol{\alpha}'', \mathbf{N} \rangle = k_n$ (@eq:gmap-kn) e $\langle \boldsymbol{\alpha}'', \mathbf{N} \times \mathbf{T} \rangle = \kappa_g$. La proiezione sul piano tangente elimina il termine con $\mathbf{N}$, e otteniamo la seconda formula. La terza è il teorema di Pitagora, poiché $\kappa = \lVert \boldsymbol{\alpha}'' \rVert$.

Per l'ultimo enunciato, la seconda formula dà $\kappa_g = \langle D\boldsymbol{\alpha}'/ds, \mathbf{N} \times \mathbf{T} \rangle$. In una carta $\mathbf{x}$ con la stessa orientazione di $\mathbf{N}$, il vettore $\mathbf{N} \times \mathbf{T}$ è il versore tangente $\mathbf{w}$ con $\langle \mathbf{w}, \mathbf{T} \rangle = 0$ per cui $(\mathbf{T}, \mathbf{w})$ ha determinante positivo nella base $\mathbf{x}_u$, $\mathbf{x}_v$. Quindi i suoi coefficienti in questa base dipendono solo da $E$, $F$, $G$ e dai coefficienti di $\mathbf{T}$. I coefficienti di $D\boldsymbol{\alpha}'/ds$ dipendono solo da $E$, $F$, $G$ per il @thm:geo-covariant-intrinsic. Un'isometria locale $\boldsymbol{\varphi}$ che conserva l'orientazione porta $\mathbf{x}$ in una carta $\boldsymbol{\varphi} \circ \mathbf{x}$ con le stesse $E$, $F$, $G$ e con l'orientazione dell'immagine. Quindi i coefficienti non cambiano.
:::

::: lean thm:geo-curvature-split
:::

Quindi il vettore curvatura $\kappa\,\mathbf{n}$ di una curva su $S$ ha una parte perpendicolare alla superficie e una parte lungo la superficie. La prima è la stessa per tutte le curve con la stessa tangente, per il @thm:gmap-meusnier. La seconda dice quanto la curva piega per un insetto sulla superficie, e solo la seconda è intrinseca.

Sulla sfera unitaria con la normale esterna $\mathbf{N}(\mathbf{p}) = \mathbf{p}$, ogni curva ha $k_n = -1$ per l'@eq:gmap-kn-second, poiché $d\mathbf{N}_{\mathbf{p}}$ è l'identità. Un parallelo $v = v_0$ ha raggio $\cos v_0$ e quindi $\kappa = 1/\cos v_0$. Per l'@eq:geo-split, $\kappa_g^2 = \kappa^2 - 1 = \tan^2 v_0$. La curvatura geodetica è $0$ sull'equatore ed è grande vicino al polo, dove la circonferenza è piccola e, vista dalla sfera, curva molto.

## La formula di Liouville

In una carta ortogonale esiste una formula per $\kappa_g$ in cui compare l'angolo della curva con le linee coordinate. È la versione su una superficie della @prop:gpc-angle-derivative, che dice $\theta' = \kappa_s$ per una curva piana.

Sia $\mathbf{x}$ una carta con $F = 0$ che ha l'orientazione di $\mathbf{N}$. I vettori
$$ \mathbf{e}_1 = \frac{\mathbf{x}_u}{\sqrt{E}} , \qquad \mathbf{e}_2 = \frac{\mathbf{x}_v}{\sqrt{G}} $$
formano una base ortonormale del piano tangente, e $\mathbf{N} = \mathbf{e}_1 \times \mathbf{e}_2$. Sia $\boldsymbol{\alpha}(s) = \mathbf{x}(u(s), v(s))$ con velocità unitaria. I coefficienti di $\mathbf{T}$ nella base $\mathbf{e}_1$, $\mathbf{e}_2$ definiscono un'applicazione liscia nella circonferenza unitaria. Per il @thm:gpc-lifting ha una funzione angolo $\theta$, tale che
$$ \mathbf{T} = \cos\theta\,\mathbf{e}_1 + \sin\theta\,\mathbf{e}_2 , $$ {#eq:geo-angle}
e $\theta$ è liscia per il ragionamento della @prop:gpc-angle-derivative. È l'angolo dalla $u$-linea alla curva.

::: theorem thm:geo-liouville (Formula di Liouville)
In questa situazione,
$$ \kappa_g = \theta' + \frac{G_u\,v' - E_v\,u'}{2\sqrt{EG}} . $$ {#eq:geo-liouville}
:::

::: proof
Poiché $\mathbf{N} \times \mathbf{e}_1 = \mathbf{e}_2$ e $\mathbf{N} \times \mathbf{e}_2 = -\mathbf{e}_1$, vale $\mathbf{N} \times \mathbf{T} = -\sin\theta\,\mathbf{e}_1 + \cos\theta\,\mathbf{e}_2$. La derivata dell'@eq:geo-angle è
$$ \mathbf{T}' = \theta'\,(-\sin\theta\,\mathbf{e}_1 + \cos\theta\,\mathbf{e}_2) + \cos\theta\,\mathbf{e}_1' + \sin\theta\,\mathbf{e}_2' , $$
dove $\mathbf{e}_i'$ è la derivata di $\mathbf{e}_i \circ \boldsymbol{\alpha}$. I campi $\mathbf{e}_1$ e $\mathbf{e}_2$ hanno lunghezza $1$ e sono ortogonali, quindi $\langle \mathbf{e}_1', \mathbf{e}_1 \rangle = \langle \mathbf{e}_2', \mathbf{e}_2 \rangle = 0$ e $\langle \mathbf{e}_2', \mathbf{e}_1 \rangle = -\langle \mathbf{e}_1', \mathbf{e}_2 \rangle$. Quindi
$$ \kappa_g = \langle \mathbf{T}', \mathbf{N} \times \mathbf{T} \rangle = \theta' + \cos^2\theta\,\langle \mathbf{e}_1', \mathbf{e}_2 \rangle + \sin^2\theta\,\langle \mathbf{e}_1', \mathbf{e}_2 \rangle = \theta' + \langle \mathbf{e}_1', \mathbf{e}_2 \rangle . $$
La derivata di $\mathbf{e}_1 = \mathbf{x}_u/\sqrt{E}$ è un multiplo di $\mathbf{x}_u$ più $(u'\,\mathbf{x}_{uu} + v'\,\mathbf{x}_{uv})/\sqrt{E}$, e $\mathbf{x}_u$ è ortogonale a $\mathbf{e}_2$. Con $F = 0$, le derivate di $E$ e $F$ danno $\langle \mathbf{x}_{uu}, \mathbf{x}_v \rangle = F_u - \tfrac{1}{2}E_v = -\tfrac{1}{2}E_v$, e la derivata di $G$ dà $\langle \mathbf{x}_{uv}, \mathbf{x}_v \rangle = \tfrac{1}{2}G_u$. Quindi
$$ \langle \mathbf{e}_1', \mathbf{e}_2 \rangle = \frac{-E_v\,u' + G_u\,v'}{2\sqrt{EG}} . $$
:::

Il Capitolo 9 dimostra la stessa formula in ogni carta positiva, anche con $F \ne 0$. Lì il lemma del riferimento (@lem:lgb-frame) dà l'@eq:lgb-kappa-g, con $\mathbf{e}_2 = \mathbf{N} \times \mathbf{e}_1$ al posto di $\mathbf{x}_v/\sqrt{G}$. Per $F = 0$ i due riferimenti coincidono, e il termine $a\,u' + b\,v'$ del Capitolo 9 è la frazione dell'@eq:geo-liouville.

La formula mostra di nuovo che $\kappa_g$ è intrinseca. Lungo le linee della carta la formula è breve. Una $u$-linea, con $v$ costante e la velocità $u' = 1/\sqrt{E}$, ha $\theta = 0$, e una $v$-linea ha $\theta = \pi/2$ e $v' = 1/\sqrt{G}$. Quindi
$$ \kappa_g(u\text{-linea}) = -\frac{E_v}{2E\sqrt{G}} , \qquad \kappa_g(v\text{-linea}) = \frac{G_u}{2G\sqrt{E}} . $$ {#eq:geo-kg-lines}
Su una [[surface-of-revolution|superficie di rotazione]] $\mathbf{x}(u, v) = (\varphi(v)\cos u, \varphi(v)\sin u, \psi(v))$ con $\varphi > 0$, vale $E = \varphi^2$, $F = 0$ e $G = \varphi'^2 + \psi'^2$. I meridiani, le $v$-linee, hanno $\kappa_g = 0$ perché $G_u = 0$. I paralleli, le $u$-linee, hanno $\kappa_g = -\varphi'/(\varphi\sqrt{G})$. Sulla sfera dell'@ex:geo-transport-latitude, $\varphi = \cos v$ e $G = 1$, quindi $\kappa_g = \tan v$ con la normale della carta, che qui è la normale esterna. Un parallelo ha $\kappa_g = 0$ esattamente dove $\varphi' = 0$, nel punto più largo o più stretto della superficie.

::: check chk:geo-geodesic-curvature
1. Trova $k_n$ e $\kappa_g$ per una circonferenza di raggio $r$ nel piano $z = 0$, con la normale $(0, 0, 1)$.
2. Una curva sulla sfera unitaria ha $\kappa = 2$ in un punto. Quanto può valere $\lvert \kappa_g \rvert$ lì?
3. Usa l'@eq:geo-kg-lines per trovare $\kappa_g$ dei raggi $\theta = \text{cost}$ e delle circonferenze $r = \text{cost}$ nella carta polare dell'@ex:egr-polar, con la normale $(0, 0, 1)$.
:::
