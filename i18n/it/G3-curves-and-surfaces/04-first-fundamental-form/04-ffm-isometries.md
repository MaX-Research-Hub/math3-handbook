---
title: Isometrie
source: content/G3-curves-and-surfaces/04-first-fundamental-form/04-ffm-isometries.md
source_hash: "981a3e09"
translator: agent
reviewed_by: ""
---

Un foglio di carta si può arrotolare in un cilindro senza allungarlo né strapparlo. Le lunghezze delle curve disegnate sul foglio non cambiano, ma il foglio si piega nello spazio. Le applicazioni di questo tipo conservano la prima forma fondamentale e due superfici collegate da un'applicazione di questo tipo non si distinguono con misure fatte sulle superfici.

## Isometrie e isometrie locali

::: definition def:ffm-isometry (Isometria)
Siano $S$ e $\bar S$ superfici regolari. Un diffeomorfismo $\boldsymbol{\varphi} \colon S \to \bar S$ è un'**isometria** se
$$ \langle d\boldsymbol{\varphi}_{\mathbf{p}}(\mathbf{w}_1), \, d\boldsymbol{\varphi}_{\mathbf{p}}(\mathbf{w}_2) \rangle = \langle \mathbf{w}_1, \mathbf{w}_2 \rangle $$ {#eq:ffm-isometry}
per ogni $\mathbf{p} \in S$ e ogni $\mathbf{w}_1, \mathbf{w}_2 \in T_{\mathbf{p}}S$. Allora $S$ e $\bar S$ sono [isometriche]{.idx}.
:::

::: lean def:ffm-isometry
:::

Per l'identità di polarizzazione della @sec:ffm-definition, l'@eq:ffm-isometry vale esattamente quando $\lVert d\boldsymbol{\varphi}_{\mathbf{p}}(\mathbf{w}) \rVert = \lVert \mathbf{w} \rVert$ per ogni $\mathbf{w}$. La restrizione di un moto rigido di $\mathbb{R}^3$ a $S$ è un'isometria sulla sua immagine, poiché il suo differenziale è la restrizione di una [[orthogonal-matrix|matrice ortogonale]]. Il cilindro mostra che esistono altre isometrie e che serve una versione locale.

::: definition def:ffm-local-isometry (Isometria locale)
Un'applicazione liscia $\boldsymbol{\varphi} \colon V \to \bar S$ di un insieme aperto $V \subseteq S$ è un'**isometria locale** se l'@eq:ffm-isometry vale per ogni $\mathbf{p} \in V$. La superficie $S$ è **localmente isometrica** a $\bar S$ se ogni punto di $S$ ha un intorno aperto $V$ con un'isometria locale $\boldsymbol{\varphi} \colon V \to \bar S$.
:::

::: lean def:ffm-local-isometry
:::

Un'applicazione lineare che conserva le lunghezze è iniettiva. Quindi il differenziale di un'isometria locale è un isomorfismo in ogni punto e, per il @thm:rsf-inverse-function, ogni punto ha un intorno aperto su cui l'applicazione è un diffeomorfismo su un insieme aperto di $\bar S$. Su questo intorno è un'isometria. Un'isometria locale conserva la lunghezza di ogni curva, poiché $\lVert (\boldsymbol{\varphi} \circ \boldsymbol{\alpha})' \rVert = \lVert d\boldsymbol{\varphi}(\boldsymbol{\alpha}') \rVert = \lVert \boldsymbol{\alpha}' \rVert$ nella @def:ffm-length. Conserva anche gli angoli tra le curve, per l'@eq:ffm-angle.

## Il criterio in carte

::: theorem thm:ffm-isometry-criterion (Isometrie locali in carte)
Siano $\mathbf{x} \colon U \to S$ e $\bar{\mathbf{x}} \colon U \to \bar S$ parametrizzazioni con lo stesso dominio $U$.

1. Se $E = \bar E$, $F = \bar F$ e $G = \bar G$ su $U$, allora $\boldsymbol{\varphi} = \bar{\mathbf{x}} \circ \mathbf{x}^{-1}$ è un'isometria di $\mathbf{x}(U)$ su $\bar{\mathbf{x}}(U)$.
2. Viceversa, se $\boldsymbol{\varphi} \colon \mathbf{x}(U) \to \bar S$ è un'isometria locale e $\bar{\mathbf{x}} = \boldsymbol{\varphi} \circ \mathbf{x}$, allora $E = \bar E$, $F = \bar F$ e $G = \bar G$ su $U$.
:::

::: proof
In tutte e due le parti vale $\bar{\mathbf{x}} = \boldsymbol{\varphi} \circ \mathbf{x}$, quindi la regola della catena dà
$$ \bar{\mathbf{x}}_u = d\boldsymbol{\varphi}(\mathbf{x}_u) , \qquad \bar{\mathbf{x}}_v = d\boldsymbol{\varphi}(\mathbf{x}_v) . $$ {#eq:ffm-push}

1. L'applicazione $\boldsymbol{\varphi}$ è una biiezione di $\mathbf{x}(U)$ su $\bar{\mathbf{x}}(U)$ ed è liscia con inversa liscia $\mathbf{x} \circ \bar{\mathbf{x}}^{-1}$, poiché la sua rappresentazione locale nelle due carte è l'identità. Sia $\mathbf{w} = a\,\mathbf{x}_u + b\,\mathbf{x}_v$. Per l'@eq:ffm-push, $d\boldsymbol{\varphi}(\mathbf{w}) = a\,\bar{\mathbf{x}}_u + b\,\bar{\mathbf{x}}_v$, e per l'@eq:ffm-efg
$$ \lVert d\boldsymbol{\varphi}(\mathbf{w}) \rVert^2 = \bar E a^2 + 2\bar F ab + \bar G b^2 = E a^2 + 2F ab + G b^2 = \lVert \mathbf{w} \rVert^2 . $$
2. Per l'@eq:ffm-push e l'@eq:ffm-isometry, $\bar E = \langle d\boldsymbol{\varphi}(\mathbf{x}_u), d\boldsymbol{\varphi}(\mathbf{x}_u) \rangle = \langle \mathbf{x}_u, \mathbf{x}_u \rangle = E$, e lo stesso vale per $F$ e $G$.
:::

Quindi due superfici sono localmente isometriche quando, vicino a ogni coppia di punti corrispondenti, hanno carte con gli stessi coefficienti. Un'isometria conserva anche le aree, poiché la funzione integranda dell'@eq:ffm-area è la stessa nelle due carte.

## Il piano e il cilindro

La carta $(u, v, 0)$ del piano e la carta $(\cos u, \sin u, v)$ del cilindro hanno $E = G = 1$ e $F = 0$ (@ex:ffm-plane). Quindi l'applicazione
$$ \boldsymbol{\varphi}(u, v, 0) = (\cos u, \ \sin u, \ v) $$
è un'isometria locale del piano sul cilindro. È un'isometria di ogni striscia $a < u < a + 2\pi$ sul cilindro privato di una retta. Non è un'isometria di tutto il piano, poiché non è iniettiva. La @fig:ffm-cylinder-unroll mostra un triangolo e una retta nel piano insieme alle loro immagini. La retta diventa un'elica, e il triangolo conserva i suoi angoli e le lunghezze dei lati, misurate lungo la superficie.

::: figure fig:ffm-cylinder-unroll {fig=g3-ffm-cylinder-unroll width=1.0}
A sinistra: una striscia del piano con un triangolo e una retta. A destra: la striscia arrotolata su un cilindro con $(u, v) \mapsto (\cos u, \sin u, v)$. La retta diventa un'elica, e le misure dei lati e degli angoli del triangolo non cambiano.
:::

Un cono privato del vertice è localmente isometrico al piano nello stesso modo (@exr:ffm-cone). La sfera non è localmente isometrica al piano. Il Capitolo 7 dimostra questo fatto con la curvatura gaussiana, che dipende solo da $E$, $F$, $G$ e dalle loro derivate.

## Dal catenoide all'elicoide

Il catenoide e l'elicoide dell'@ex:ffm-catenoid hanno gli stessi coefficienti $E = G = \cosh^2 v$ e $F = 0$. Appartengono a una famiglia di superfici con questi coefficienti. Sia $\mathbf{c}(u, v) = (\cosh v\cos u, \cosh v\sin u, v)$ il catenoide e $\mathbf{h}(u, v) = (\sinh v\sin u, -\sinh v\cos u, u)$. L'applicazione $\mathbf{h}$ è l'elicoide $\mathbf{y}$ dell'@ex:ffm-catenoid ruotata di un quarto di giro attorno all'asse $z$ e traslata lungo l'asse, poiché $\mathbf{h}(u, v) = \mathbf{y}(u - \pi/2, v) + (0, 0, \pi/2)$.

::: proposition prop:ffm-helicoid-catenoid (L'elicoide e il catenoide)
Per ogni $t \in [0, \pi/2]$ l'applicazione
$$ \mathbf{x}_t(u, v) = \cos t \, \mathbf{c}(u, v) + \sin t \, \mathbf{h}(u, v) $$ {#eq:ffm-family}
ha $E = G = \cosh^2 v$ e $F = 0$. Quindi è regolare e, su ogni insieme aperto in cui è una parametrizzazione, è localmente isometrica al catenoide $\mathbf{x}_0$ per il @thm:ffm-isometry-criterion. La superficie $\mathbf{x}_{\pi/2}$ è l'elicoide.
:::

::: proof
Le derivate soddisfano
$$ \mathbf{h}_u = (\sinh v\cos u, \ \sinh v\sin u, \ 1) = \mathbf{c}_v , \qquad \mathbf{h}_v = (\cosh v\sin u, \ -\cosh v\cos u, \ 0) = -\mathbf{c}_u . $$
Sia $a = \cos t$ e $b = \sin t$. Allora $\mathbf{x}_u = a\,\mathbf{c}_u + b\,\mathbf{c}_v$ e $\mathbf{x}_v = a\,\mathbf{c}_v - b\,\mathbf{c}_u$. Il catenoide ha $\lVert \mathbf{c}_u \rVert^2 = \lVert \mathbf{c}_v \rVert^2 = \cosh^2 v$ e $\langle \mathbf{c}_u, \mathbf{c}_v \rangle = 0$. Quindi
$$ E = (a^2 + b^2)\cosh^2 v , \qquad F = (ab - ab) \cosh^2 v = 0 , \qquad G = (a^2 + b^2)\cosh^2 v , $$
e $a^2 + b^2 = 1$. Allora $EG - F^2 = \cosh^4 v > 0$, quindi $\mathbf{x}_t$ è regolare per l'@eq:ffm-gram.
:::

::: lean prop:ffm-helicoid-catenoid
:::

La @fig:ffm-helicoid-catenoid mostra cinque superfici della famiglia. Il punto $\mathbf{x}_t(u, v)$ si muove su un'ellisse da $\mathbf{c}(u, v)$ a $\mathbf{h}(u, v)$ al variare di $t$ da $0$ a $\pi/2$. I parametri $0 < u < 2\pi$ danno il catenoide privato di un meridiano e un giro dell'elicoide. In mezzo, i paralleli chiusi del catenoide si aprono, e i meridiani si raddrizzano nelle rette dell'elicoide. Il Capitolo 11 mostra che tutte le superfici della famiglia sono superfici minime.

::: figure fig:ffm-helicoid-catenoid {fig=g3-ffm-helicoid-catenoid width=1.0}
Le superfici $\mathbf{x}_t$ dell'@eq:ffm-family con $0 \le u \le 2\pi$, $\lvert v \rvert \le 1.2$ per $t = 0$, $\pi/8$, $\pi/4$, $3\pi/8$ e $\pi/2$ in (a), (b), (c), (d) ed (e), dal catenoide all'elicoide. Tutte hanno la stessa prima forma fondamentale.
:::

::: check chk:ffm-isometries
1. L'applicazione $(x, y, z) \mapsto (x, y, -z)$ della sfera unitaria su se stessa è un'isometria?
2. Trova un segmento del piano la cui immagine sul cilindro secondo $\boldsymbol{\varphi}$ sia una curva chiusa. Quanto è lunga?
:::
