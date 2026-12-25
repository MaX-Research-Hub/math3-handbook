---
title: Lunghezza, area e circonferenze
source: content/G2-classical-geometry/11-disc-half-plane/05-pdh-metric.md
source_hash: "ff3eab8e"
translator: agent
reviewed_by: ""
---

La distanza dei modelli viene dall'iperboloide. Ora misuriamo curve e regioni nei modelli stessi, con un integrale euclideo e un peso che cresce vicino al bordo.

## Lunghezza

::: definition def:pdh-length (Lunghezza iperbolica)
Sia $\gamma \colon [a, b] \to \mathbb{U}$ una curva con derivata continua. Il suo **elemento di lunghezza iperbolico** è $|dz| / \operatorname{Im} z$, e la sua lunghezza è
$$L(\gamma) = \int_a^b \frac{|\gamma'(t)|}{\operatorname{Im} \gamma(t)} \, dt.$$
In $\mathbb{D}$ l'elemento di lunghezza è $2 |dz| / (1 - |z|^2)$.
:::

::: lean def:pdh-length
:::

I due elementi coincidono tramite l'applicazione di Cayley. Dalla @prop:pdh-cayley-map, $\psi'(z) = 2i/(1 - z)^2$, quindi
$$\frac{|\psi'(z)|}{\operatorname{Im} \psi(z)} = \frac{2}{|1 - z|^2} \cdot \frac{|1 - z|^2}{1 - |z|^2} = \frac{2}{1 - |z|^2}.$$
Un'isometria $T$ del primo tipo soddisfa $|T'(z)| = (ad - bc)/|cz + d|^2 = \operatorname{Im} T(z) / \operatorname{Im} z$ per la dimostrazione del @thm:pdh-half-plane-isometries, e la riflessione $z \mapsto -\overline{z}$ lascia invariati $|dz|$ e $\operatorname{Im} z$. Quindi le isometrie conservano la lunghezza di ogni curva.

::: theorem thm:pdh-geodesics-shortest (I segmenti sono i più brevi) {lean="none: the proof is long and is left to a later pass"}
Ogni curva da $z$ a $w$ ha lunghezza almeno $d(z, w)$. Il segmento della retta da $z$ a $w$ ha lunghezza $d(z, w)$, ed è l'unica curva con questa lunghezza, a meno di un cambio di parametro.
:::

::: proof
Portiamo la retta per $z$ e $w$ sull'asse immaginario con un'isometria, in modo che $z = i y_1$ e $w = i y_2$ con $y_1 < y_2$. Scriviamo $\gamma = x + i y$. Allora
$$L(\gamma) = \int_a^b \frac{\sqrt{x'^2 + y'^2}}{y} \, dt \ \ge\ \int_a^b \frac{|y'|}{y} \, dt \ \ge\ \int_a^b \frac{y'}{y} \, dt = \ln \frac{y_2}{y_1} = d(z, w).$$
L'uguaglianza nel primo passo richiede $x' = 0$, quindi $\gamma$ resta sull'asse immaginario, e nel secondo richiede $y' \ge 0$, quindi $\gamma$ percorre il segmento una volta in senso crescente.
:::

Quindi le rette del piano iperbolico sono le sue geodetiche, come le circonferenze massime lo sono sulla sfera.

## Area

::: definition def:pdh-area (Area iperbolica)
L'**area iperbolica** di una regione $R$ di $\mathbb{U}$ è
$$\operatorname{area}(R) = \iint_R \frac{dx \, dy}{y^2}.$$
In $\mathbb{D}$ è $\iint 4 \, dx \, dy / (1 - |z|^2)^2$.
:::

::: lean def:pdh-area
:::

Un'applicazione di Möbius $T$ moltiplica le aree piccole per $|T'(z)|^2$, poiché la sua derivata è una rotazione seguita da un ingrandimento di fattore $|T'(z)|$. Con $|T'(z)| = \operatorname{Im} T(z) / \operatorname{Im} z$, le isometrie conservano l'area. L'applicazione di Cayley trasforma il peso di $\mathbb{D}$ in quello di $\mathbb{U}$ con lo stesso calcolo fatto per la lunghezza.

::: theorem thm:pdh-area-defect (Area e difetto) {lean="none: the proof needs the hyperbolic area as an integral, and it is long"}
L'area di un triangolo iperbolico con angoli $\alpha$, $\beta$, $\gamma$ è il suo difetto $\pi - \alpha - \beta - \gamma$ (@def:hyb-defect). Questo vale anche quando alcuni vertici sono punti ideali, con angolo $0$.
:::

::: proof
Supponiamo dapprima che un vertice sia il punto ideale $\infty$. I due lati per $\infty$ sono semirette verticali, e il terzo lato sta su una semicirconferenza. Dopo un'applicazione $z \mapsto kz + t$ con $k > 0$ e $t$ reale, che è un'isometria, la semicirconferenza è la circonferenza unitaria, e i vertici finiti sono $e^{i(\pi - \alpha)}$ e $e^{i\beta}$, dove $\alpha$ e $\beta$ sono i loro angoli. Allora
$$\operatorname{area} = \int_{-\cos \alpha}^{\cos \beta} \int_{\sqrt{1 - x^2}}^{\infty} \frac{dy}{y^2} \, dx = \int_{-\cos \alpha}^{\cos \beta} \frac{dx}{\sqrt{1 - x^2}} = \int_{\beta}^{\pi - \alpha} d\theta = \pi - \alpha - \beta,$$
con $x = \cos \theta$.

Ora sia $ABC$ un triangolo con angoli $\alpha$, $\beta$, $\gamma$. Prolunghiamo il lato $AC$ oltre $C$ fino al suo estremo $P$. Il triangolo $ABP$ è l'unione di $ABC$ e $CBP$, che si toccano solo lungo $BC$. Sia $\delta$ l'angolo di $CBP$ in $B$. L'angolo di $CBP$ in $C$ è $\pi - \gamma$. Per il primo caso,
$$\operatorname{area}(ABC) = (\pi - \alpha - (\beta + \delta)) - (\pi - (\pi - \gamma) - \delta) = \pi - \alpha - \beta - \gamma.$$
Se $C$ è ideale, basta subito il primo caso. Se $A$ è ideale mentre $B$ e $C$ non lo sono, si rinominano i vertici.
:::

Nel primo caso l'angolo in $e^{i\beta}$ è $\beta$. Il raggio per $e^{i\beta}$ è perpendicolare alla circonferenza, e il lato verticale è perpendicolare all'asse reale. Quindi l'angolo tra il lato e la circonferenza è uguale all'angolo tra il raggio e l'asse reale. Il teorema risponde alla domanda del Capitolo 10: il difetto di un triangolo è la sua area, come l'eccesso di un triangolo sferico è la sua area (@thm:sph-girard).

## Circonferenze

::: theorem thm:pdh-circles (Circonferenze iperboliche) {lean="none: this library has not stated it yet"}
In $\mathbb{D}$ e in $\mathbb{U}$, ogni circonferenza iperbolica è una circonferenza euclidea, e ogni circonferenza euclidea interna al modello è una circonferenza iperbolica. La circonferenza con centro $0$ e raggio $r$ in $\mathbb{D}$ è $|z| = \tanh(r/2)$. La circonferenza con centro $x_0 + i y_0$ e raggio $r$ in $\mathbb{U}$ ha centro euclideo $x_0 + i y_0 \cosh r$ e raggio euclideo $y_0 \sinh r$.
:::

::: proof
In $\mathbb{D}$ la circonferenza con centro $0$ è $|z| = \tanh(r/2)$, poiché $d(0, z) = 2 \operatorname{artanh} |z|$. Un'isometria porta ogni punto in $0$, ed è un'applicazione di Möbius o anti-Möbius, quindi trasforma circonferenze euclidee in circonferenze euclidee (@thm:pdh-inversion-circles). Quindi ogni circonferenza iperbolica in $\mathbb{D}$ è una circonferenza euclidea, e l'applicazione di Cayley dà lo stesso risultato in $\mathbb{U}$. In $\mathbb{U}$ la riflessione $z \mapsto 2x_0 - \overline{z}$ fissa il centro, quindi la circonferenza è simmetrica rispetto alla retta $\operatorname{Re} z = x_0$. Incontra questa retta in $x_0 + i y_0 e^{-r}$ e $x_0 + i y_0 e^{r}$, poiché $d(ia, ib) = \ln(b/a)$. Quindi il suo centro euclideo è il punto medio $x_0 + i y_0 \cosh r$ e il suo raggio è $y_0 \sinh r$. Viceversa, una circonferenza euclidea in $\mathbb{U}$ con centro $x_0 + iY$ e raggio $\rho < Y$ è la circonferenza iperbolica con $\tanh r = \rho / Y$ e $y_0 = \sqrt{Y^2 - \rho^2}$, e l'applicazione di Cayley la trasporta in $\mathbb{D}$.
:::

Quindi il centro iperbolico non coincide con il centro euclideo: in $\mathbb{U}$ sta più in basso, più vicino al bordo, come mostra la @fig:pdh-circles.

::: figure fig:pdh-circles {fig=g2-pdh-circles width=0.62}
Circonferenze iperboliche di raggio $1$ in $\mathbb{U}$ con centri $i/2$, $i$ e $2i$ (punti). Sono circonferenze euclidee, e ogni centro sta sotto il centro euclideo. Le tre circonferenze sono congruenti, poiché $z \mapsto 2z$ è un'isometria.
:::

::: proposition prop:pdh-circumference (Lunghezza e area di una circonferenza) {lean="none: the proof is long and is left to a later pass"}
Una circonferenza iperbolica di raggio $r$ ha lunghezza $2 \pi \sinh r$, e il disco che delimita ha area $4 \pi \sinh^2(r/2) = 2\pi (\cosh r - 1)$.
:::

::: proof
Mettiamo il centro in $0$ in $\mathbb{D}$ e sia $s = \tanh(r/2)$. La circonferenza $|z| = s$ ha lunghezza $2 \cdot 2 \pi s / (1 - s^2) = 2\pi \sinh r$, poiché $2 \tanh(r/2)/(1 - \tanh^2(r/2)) = \sinh r$. In coordinate polari l'area è
$$\int_0^{2\pi} \int_0^s \frac{4 t \, dt}{(1 - t^2)^2} \, d\theta = 4 \pi \left( \frac{1}{1 - s^2} - 1 \right) = \frac{4 \pi s^2}{1 - s^2} = 4 \pi \sinh^2 (r/2).$$
:::

Per $r$ piccolo questi valori sono prossimi a $2 \pi r$ e $\pi r^2$, i valori euclidei. Per $r$ grande entrambi crescono come $\pi e^r$: la lunghezza e l'area di una circonferenza iperbolico crescono esponenzialmente, mentre sulla sfera sono limitate e nel piano crescono come $r$ e $r^2$.

::: check chk:pdh-metric
1. Calcola la lunghezza iperbolica del segmento orizzontale da $i$ a $1 + i$ in $\mathbb{U}$, e confrontala con $d(i, 1 + i)$.
2. Calcola l'area di un triangolo con angoli $\pi/2$, $\pi/4$ e $\pi/8$.
3. Trova il centro euclideo e il raggio della circonferenza iperbolica in $\mathbb{U}$ con centro $i$ e raggio $\ln 2$.
:::
