---
title: Il piano iperbolico
source: content/G3-curves-and-surfaces/12-constant-curvature/03-ccs-hyperbolic-plane.md
source_hash: "aed77945"
translator: agent
reviewed_by: ""
---

Per il teorema di Minding tutte le superfici con $K = -1$ sono uguali tra loro vicino a ogni punto. Questa sezione dà un modello per tutte. È una superficie astratta nel senso della @def:egr-abstract-metric: un insieme del piano con una prima forma fondamentale, ma senza un'applicazione nello spazio.

## Il modello del semipiano

::: definition def:ccs-hyperbolic-plane (Piano iperbolico)
Il **piano iperbolico** $\mathbb{H}$ è la superficie astratta sul semipiano aperto $\{ (u, v) : v > 0 \}$ con
$$ E = G = \frac{1}{v^2} , \qquad F = 0 , \qquad ds^2 = \frac{du^2 + dv^2}{v^2} . $$ {#eq:ccs-hyperbolic-metric}
:::

::: lean def:ccs-hyperbolic-plane
:::

Una curva $\boldsymbol{\alpha}(t) = (u(t), v(t))$, $a \le t \le b$, ha lunghezza $\int_a^b \sqrt{u'^2 + v'^2}\,/\,v\;dt$. La sua lunghezza è la lunghezza euclidea pesata con il fattore $1/v$, quindi le lunghezze crescono senza limite vicino all'asse $u$. Una regione $R$ ha area $\iint_R du\,dv/v^2$. La metrica è un multiplo di quella euclidea in ogni punto, quindi l'angolo tra due curve in $\mathbb{H}$ è il loro angolo euclideo. Scriviamo un punto come $z = u + iv$ quando i numeri complessi rendono una formula più breve.

::: theorem thm:ccs-hyperbolic-curvature (Curvatura e isometrie del piano iperbolico)
Il piano iperbolico ha curvatura gaussiana $K = -1$ in ogni punto. Le seguenti applicazioni di $\mathbb{H}$ in sé sono isometrie: le traslazioni $z \mapsto z + b$ con $b \in \mathbb{R}$, le dilatazioni $z \mapsto cz$ con $c > 0$, la riflessione $u + iv \mapsto -u + iv$ e l'inversione $z \mapsto z/\lvert z \rvert^2$ rispetto alla circonferenza unitaria.
:::

::: proof
Le coordinate sono isoterme con $\lambda = 1/v^2$. Per il @thm:egr-isothermal,
$$ K = -\frac{\Delta \log\lambda}{2\lambda} = -\frac{v^2}{2}\,\frac{\partial^2}{\partial v^2}(-2\log v) = -\frac{v^2}{2} \cdot \frac{2}{v^2} = -1 . $$
Ognuna di queste applicazioni è un diffeomorfismo di $\mathbb{H}$ in sé, quindi per il @thm:ffm-isometry-criterion basta mostrare che conserva $\lvert dz \rvert / v$. Una traslazione e la riflessione conservano $\lvert dz \rvert$ e $v$. Una dilatazione li moltiplica tutti e due per $c$. L'inversione è $w = z/\lvert z \rvert^2 = 1/\bar z$, quindi $\lvert dw \rvert = \lvert dz \rvert/\lvert z \rvert^2$ e $\operatorname{Im} w = v/\lvert z \rvert^2$, e il rapporto è $\lvert dz \rvert/v$.
:::

::: lean thm:ccs-hyperbolic-curvature
:::

## Geodetiche

I simboli di Christoffel per $E = G = \lambda$, $F = 0$ sono $\Gamma^1_{11} = -\Gamma^1_{22} = \Gamma^2_{12} = \lambda_u/2\lambda$ e $\Gamma^2_{22} = -\Gamma^2_{11} = \Gamma^1_{12} = \lambda_v/2\lambda$. Per $\lambda = v^{-2}$ otteniamo $\Gamma^2_{11} = 1/v$, $\Gamma^1_{12} = \Gamma^2_{22} = -1/v$, e gli altri sono $0$. Le equazioni delle geodetiche sono quindi
$$ u'' - \frac{2u'v'}{v} = 0 , \qquad v'' + \frac{u'^2 - v'^2}{v} = 0 . $$ {#eq:ccs-hyperbolic-geodesics}

::: theorem thm:ccs-hyperbolic-geodesics (Geodetiche del piano iperbolico)
Le geodetiche di $\mathbb{H}$ di velocità unitaria seguono le semirette verticali $u = a$ e le semicirconferenze $(u - a)^2 + v^2 = r^2$, $v > 0$. Per ogni punto passa, in ogni direzione, esattamente una di queste curve, e la geodetica di velocità unitaria su questa curva è definita per ogni $t \in \mathbb{R}$.
:::

::: proof
Sia $(u, v)$ una geodetica di velocità unitaria, quindi $u'^2 + v'^2 = v^2$. La prima equazione dell'@eq:ccs-hyperbolic-geodesics dice che $(u'/v^2)' = (u'' - 2u'v'/v)/v^2 = 0$. Quindi $u' = cv^2$ con una costante $c$.

Se $c = 0$, allora $u$ è costante, $v' = \pm v$ e $v = v_0 e^{\pm t}$. La geodetica segue una semiretta verticale ed è definita per ogni $t$.

Se $c \ne 0$, poniamo $a = u + v'/(cv)$. Dalla seconda equazione, $vv'' - v'^2 = -u'^2 = -c^2v^4$, quindi
$$ a' = u' + \frac{vv'' - v'^2}{cv^2} = cv^2 - \frac{c^2v^4}{cv^2} = 0 . $$
Quindi $a$ è una costante, $u - a = -v'/(cv)$, e
$$ (u - a)^2 + v^2 = \frac{v'^2 + c^2v^4}{c^2v^2} = \frac{v'^2 + u'^2}{c^2v^2} = \frac{1}{c^2} . $$
La geodetica segue la semicirconferenza di centro $(a, 0)$ e raggio $r = 1/\lvert c \rvert$, e $u$ è monotona poiché $u' \ne 0$.

Per un punto $q$ passa in direzione verticale una semiretta verticale. In qualsiasi altra direzione, la retta per $q$ ortogonale alla direzione incontra l'asse $u$ in un punto $(a, 0)$. La semicirconferenza per $q$ con questo centro è l'unica tra le curve ad avere questa tangente in $q$. La geodetica con questi valori iniziali (@thm:geo-existence) segue una delle curve, quindi segue proprio questa. Nell'angolo $\phi$ di $u = a + r\cos\phi$, $v = r\sin\phi$, l'elemento di lunghezza è $d\phi/\sin\phi$, il cui integrale diverge per $\phi = 0$ e per $\phi = \pi$. Quindi una geodetica su una semicirconferenza impiega un tempo infinito per raggiungere uno degli estremi, ed è definita per ogni $t$.
:::

::: lean thm:ccs-hyperbolic-geodesics
:::

La @fig:ccs-half-plane mostra le geodetiche per un punto. Due punti qualsiasi di $\mathbb{H}$ stanno su esattamente una geodetica. Per un punto fuori da una geodetica $\gamma$ passano infinite geodetiche che non incontrano $\gamma$. Quindi l'assioma delle parallele di Euclide non vale in $\mathbb{H}$, mentre valgono gli altri assiomi della geometria del piano. Questo è il modello di una geometria non euclidea trovato da Beltrami nel 1868 [@beltrami1868]. La distanza dei punti $(0, v_1)$ e $(0, v_2)$ è $\lvert \log(v_2/v_1) \rvert$ (@exr:ccs-distance).

## Triangoli

Un [triangolo geodetico]{.idx} in $\mathbb{H}$ è una regione semplice che ha per bordo tre archi di geodetiche, con tre angoli interni $\alpha$, $\beta$, $\gamma$ nei vertici.

::: proposition prop:ccs-hyperbolic-area (Area di un triangolo iperbolico)
Un triangolo geodetico $T$ in $\mathbb{H}$ con angoli $\alpha$, $\beta$, $\gamma$ ha area $\pi - (\alpha + \beta + \gamma)$. In particolare $\alpha + \beta + \gamma < \pi$, e l'area di ogni triangolo è minore di $\pi$.
:::

::: proof
Il semipiano è una carta, e $T$ è una regione semplice contenuta nella carta. Per il @thm:lgb-angle-sum, $\alpha + \beta + \gamma = \pi + \iint_T K\,dA = \pi - \operatorname{area}(T)$.
:::

::: lean prop:ccs-hyperbolic-area
:::

::: figure fig:ccs-half-plane {fig=g3-ccs-half-plane width=1.0}
A sinistra: geodetiche di $\mathbb{H}$ per il punto $(0, 1)$, in direzioni separate di $15^\circ$. A destra: un triangolo geodetico con angoli $\alpha$, $\beta$, $\gamma$, e la regione sopra la semicirconferenza $u^2 + v^2 = 1$ tra le rette $u = \pm 1$, la cui area è $\pi$.
:::

L'area tende a $\pi$ quando i tre vertici si avvicinano all'asse $u$, dove gli angoli tendono a $0$. Per la regione $\lvert u \rvert < 1$, $v > \sqrt{1 - u^2}$ della @fig:ccs-half-plane, i cui lati si incontrano solo sull'asse $u$ e all'infinito,
$$ \int_{-1}^{1} \int_{\sqrt{1 - u^2}}^{\infty} \frac{dv}{v^2}\, du = \int_{-1}^{1} \frac{du}{\sqrt{1 - u^2}} = \pi . $$
Quindi un triangolo del piano iperbolico può avere lati lunghi quanto si vuole, ma mai un'area grande.

## La pseudosfera nel semipiano

Sia $\mathbf{x}(s, \theta)$ la carta della pseudosfera della @prop:ccs-pseudosphere, con $ds^2 + e^{-2s}d\theta^2$, e poniamo $v = e^s$ e $u = \theta$. Allora $ds = dv/v$ e $e^{-2s}d\theta^2 = du^2/v^2$, quindi la metrica diventa l'@eq:ccs-hyperbolic-metric.

::: example ex:ccs-pseudosphere-map (La pseudosfera come quoziente di una parte del piano iperbolico)
L'applicazione $\Phi(u, v) = \mathbf{x}(\log v, u)$ dalla regione $v > 1$ di $\mathbb{H}$ sulla pseudosfera è un'isometria locale, e $\Phi(u + 2\pi, v) = \Phi(u, v)$. Manda la striscia $0 \le u < 2\pi$, $v > 1$ in modo biunivoco sulla pseudosfera. Le rette verticali vanno ai meridiani, le rette orizzontali $v = \text{cost}$ ai paralleli, e la retta $v = 1$ al bordo.
:::

Quindi le geodetiche della pseudosfera sono le immagini delle parti di geodetiche di $\mathbb{H}$ in $v > 1$. Una semicirconferenza di raggio $r > 1$ dà una geodetica che lascia il bordo, sale al parallelo $s = \log r$ e ritorna al bordo. La @fig:ccs-pseudosphere-map mostra la striscia, un triangolo e le loro immagini. Solo i meridiani salgono all'infinito.

::: figure fig:ccs-pseudosphere-map {fig=g3-ccs-pseudosphere-map width=1.0}
A sinistra: la striscia $0 \le u \le 2\pi$, $1 \le v \le 5$ del semipiano con le sue linee coordinate e un triangolo geodetico. A destra: le loro immagini sulla pseudosfera con $\Phi$. Il triangolo ha gli stessi angoli e la stessa area in tutte e due le figure.
:::

::: check chk:ccs-hyperbolic-plane
1. Calcola la lunghezza iperbolica del segmento orizzontale da $(0, 1)$ a $(a, 1)$.
2. Trova la geodetica per $(0, 1)$ e $(2, 1)$.
3. Un triangolo geodetico in $\mathbb{H}$ ha angoli $\pi/2$, $\pi/4$ e $\pi/6$. Calcola la sua area.
:::
