---
title: L'applicazione di Gauss
source: content/G3-curves-and-surfaces/05-gauss-map/01-gmap-gauss-map.md
source_hash: "fdebfe75"
translator: agent
reviewed_by: ""
---

Un piano ha la stessa normale unitaria in ogni punto. Su una superficie curva la normale ruota al variare del punto, e la velocità con cui ruota misura quanto la superficie si piega. Gauss ha fatto di questa velocità il punto di partenza della teoria: ha traslato ogni normale nell'origine, in modo che la sua punta stia sulla sfera unitaria.

## La definizione

Sia $S$ una superficie regolare orientata con campo di normali unitarie $\mathbf{N}$ (@def:rsf-unit-normal-field, @def:rsf-orientable). Ogni $\mathbf{N}(\mathbf{p})$ è un versore, quindi è un punto della sfera unitaria $S^2 = \{ \mathbf{y} \in \mathbb{R}^3 : \lVert \mathbf{y} \rVert = 1 \}$.

::: definition def:gmap-gauss-map (Applicazione di Gauss)
L'**applicazione di Gauss** della superficie orientata $S$ è l'applicazione $\mathbf{N} \colon S \to S^2$ che manda ogni punto $\mathbf{p}$ nella sua normale unitaria $\mathbf{N}(\mathbf{p})$.
:::

::: lean def:gmap-gauss-map
:::

L'applicazione di Gauss è liscia. In una carta $\mathbf{x}$ compatibile con l'orientazione, $\mathbf{N} \circ \mathbf{x} = \mathbf{x}_u \times \mathbf{x}_v / \lVert \mathbf{x}_u \times \mathbf{x}_v \rVert$ per l'@eq:rsf-chart-normal. Il numeratore è liscio e il denominatore è liscio e positivo. Una superficie non orientabile ha comunque un'applicazione di Gauss su ogni carta, definita a meno di segno, e tutti i risultati di questo capitolo sono locali. Lavoriamo quindi sull'immagine di una carta, con la normale $\mathbf{N} = \mathbf{x}_u \times \mathbf{x}_v / \lVert \mathbf{x}_u \times \mathbf{x}_v \rVert$, che chiamiamo normale della carta. In una carta scriviamo $\mathbf{N}(u, v)$ per $\mathbf{N}(\mathbf{x}(u, v))$ e $\mathbf{N}_u$, $\mathbf{N}_v$ per le sue derivate parziali.

## Cinque esempi

1. Un piano per $\mathbf{p}_0$ con normale unitaria $\mathbf{a}$ ha $\mathbf{N} = \mathbf{a}$ in ogni punto. L'immagine dell'applicazione di Gauss è un punto.
2. La sfera di raggio $r$ centrata in $\mathbf{0}$ ha normali unitarie $\pm\mathbf{p}/r$. Con la normale esterna $\mathbf{N}(\mathbf{p}) = \mathbf{p}/r$, l'applicazione di Gauss è una dilatazione di fattore $1/r$ su $S^2$. Con la normale interna è questa dilatazione seguita dall'applicazione antipodale.
3. Il cilindro $x^2 + y^2 = 1$ ha normale esterna $\mathbf{N}(x, y, z) = (x, y, 0)$. Tutto il cilindro va sull'equatore di $S^2$, e ogni generatrice va in un punto.
4. Il paraboloide $z = (x^2 + y^2)/2$, con la carta $(x, y) \mapsto (x, y, (x^2 + y^2)/2)$, ha $\mathbf{x}_x \times \mathbf{x}_y = (-x, -y, 1)$. Quindi $\mathbf{N} = (-x, -y, 1)/\sqrt{1 + x^2 + y^2}$ e l'immagine è l'emisfero superiore aperto $z > 0$ di $S^2$.
5. La sella $z = xy$ ha $\mathbf{x}_x \times \mathbf{x}_y = (-y, -x, 1)$, quindi $\mathbf{N} = (-y, -x, 1)/\sqrt{1 + x^2 + y^2}$. L'immagine è di nuovo l'emisfero superiore aperto.

Il paraboloide e la sella hanno la stessa immagine, ma l'applicazione agisce in modo diverso. Prendi un piccolo laccio $t \mapsto (\varepsilon\cos t, \varepsilon\sin t)$ attorno all'origine. Sul paraboloide le prime due coordinate di $\mathbf{N}$ sono un multiplo positivo di $(-\cos t, -\sin t)$. È il laccio ruotato dell'angolo $\pi$, e gira in senso antiorario attorno al polo nord, come il laccio stesso. Sulla sella sono un multiplo positivo di $(-\sin t, -\cos t)$, che gira in senso orario. Quindi l'applicazione di Gauss del paraboloide conserva il verso di rotazione dei lacci piccoli, mentre quella della sella lo inverte. La @fig:gmap-images mostra le tre immagini.

::: figure fig:gmap-images {fig=g3-gmap-images width=1.0}
In alto: un cilindro con un parallelo e una generatrice, un paraboloide e una sella, ognuno con un piccolo laccio attorno all'origine. In basso: le loro immagini di Gauss. Il cilindro va sull'equatore, e la generatrice in un punto. Il disco $x^2 + y^2 \le 1$ del paraboloide e della sella va su una calotta, e il laccio immagine ruota nello stesso senso per il paraboloide e nel senso opposto per la sella.
:::

## Il differenziale dell'applicazione di Gauss

Il differenziale $d\mathbf{N}_{\mathbf{p}}$ della @def:rsf-differential manda $T_{\mathbf{p}}S$ nel piano tangente a $S^2$ in $\mathbf{N}(\mathbf{p})$. Quel piano tangente è il piano per $\mathbf{0}$ ortogonale a $\mathbf{N}(\mathbf{p})$, che è di nuovo $T_{\mathbf{p}}S$. Possiamo vederlo senza usare la sfera. Sia $\boldsymbol{\alpha}$ una curva su $S$ con $\boldsymbol{\alpha}(0) = \mathbf{p}$ e $\boldsymbol{\alpha}'(0) = \mathbf{w}$. Allora $\langle \mathbf{N}(\boldsymbol{\alpha}(t)), \mathbf{N}(\boldsymbol{\alpha}(t)) \rangle = 1$ per ogni $t$, e la derivata in $t = 0$ dà
$$ 2 \, \langle d\mathbf{N}_{\mathbf{p}}(\mathbf{w}), \mathbf{N}(\mathbf{p}) \rangle = 0 . $$
Quindi $d\mathbf{N}_{\mathbf{p}}(\mathbf{w})$ è ortogonale a $\mathbf{N}(\mathbf{p})$, e $d\mathbf{N}_{\mathbf{p}}$ è un'applicazione lineare del piano $T_{\mathbf{p}}S$ in sé. In una carta, $d\mathbf{N}_{\mathbf{p}}(\mathbf{x}_u) = \mathbf{N}_u$ e $d\mathbf{N}_{\mathbf{p}}(\mathbf{x}_v) = \mathbf{N}_v$, per la regola della catena lungo le curve coordinate.

Negli esempi, $d\mathbf{N} = 0$ sul piano, e $d\mathbf{N} = \frac{1}{r}\,\mathrm{id}$ sulla sfera con la normale esterna. Sul cilindro $d\mathbf{N}$ manda la direzione verticale $(0, 0, 1)$ in $\mathbf{0}$, perché $\mathbf{N}$ è costante lungo le generatrici. Manda il versore tangente orizzontale $(-y, x, 0)$ in sé, perché lungo il parallelo $t \mapsto (\cos t, \sin t, z_0)$ la normale è $(\cos t, \sin t, 0)$, con la stessa velocità del punto. Il piano non si piega, la sfera si piega nello stesso modo in ogni direzione, e il cilindro si piega in una sola direzione. L'applicazione lineare $d\mathbf{N}_{\mathbf{p}}$ registra tutto questo.

::: check chk:gmap-gauss-map
1. Trova l'applicazione di Gauss del piano $z = 2x - y + 3$ con la normale che ha coordinata $z$ positiva.
2. Sul paraboloide dell'esempio 4, trova l'immagine della circonferenza $x^2 + y^2 = 3$ secondo l'applicazione di Gauss.
:::
