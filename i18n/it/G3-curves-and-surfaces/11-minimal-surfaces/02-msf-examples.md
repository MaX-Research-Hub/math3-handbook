---
title: Gli esempi classici
source: content/G3-curves-and-surfaces/11-minimal-surfaces/02-msf-examples.md
source_hash: "bd865b32"
translator: agent
reviewed_by: ""
---

Questa sezione raccoglie le superfici minime classiche: il piano, il catenoide, l'elicoide, la superficie di Scherk e la superficie di Enneper. Dimostra che il catenoide è l'unica superficie minima di rotazione oltre al piano, ed enuncia il teorema di Catalan sulle superfici rigate minime.

## Il piano

Un piano ha $N$ costante, quindi $dN_p = 0$ e $H = 0$ in ogni punto. Una superficie connessa con $k_1 = k_2 = 0$ in tutti i punti è un pezzo di piano per il @thm:gmap-umbilical. Quindi i pezzi aperti e connessi di un piano sono le uniche superfici minime connesse in cui tutti i punti sono [[planar-point|punti piani]].

## Il catenoide

Il **catenoide** è la superficie di rotazione della catenaria $r = a\cosh(z/a)$ con $a > 0$ attorno all'asse $z$. Nell'@ex:ffm-catenoid abbiamo visto il caso $a = 1$ con la carta isoterma $\mathbf{c}(u, v) = (\cosh v\cos u, \cosh v\sin u, v)$. Per vedere che è minimo, e che è l'unico di questo tipo, calcoliamo $H$ per una superficie di rotazione che ha per profilo un grafico $r = \rho(z)$:
$$ \mathbf{x}(u, z) = \big( \rho(z)\cos u, \ \rho(z)\sin u, \ z \big) , \qquad \rho > 0 . $$ {#eq:msf-revolution}

::: lemma lem:msf-revolution-mean (La curvatura media di una superficie di rotazione)
La carta @eq:msf-revolution ha
$$ H = \frac{\rho\rho'' - 1 - \rho'^2}{2\rho \, (1 + \rho'^2)^{3/2}} $$
per la normale unitaria $N = (\cos u, \sin u, -\rho')/\sqrt{1 + \rho'^2}$.
:::

::: proof
Abbiamo $\mathbf{x}_u = (-\rho\sin u, \rho\cos u, 0)$ e $\mathbf{x}_z = (\rho'\cos u, \rho'\sin u, 1)$. Quindi $E = \rho^2$, $F = 0$, $G = 1 + \rho'^2$, e $\mathbf{x}_u \times \mathbf{x}_z = \rho \, (\cos u, \sin u, -\rho')$ dà $N$. Con $w = \sqrt{1 + \rho'^2}$, le derivate seconde $\mathbf{x}_{uu} = (-\rho\cos u, -\rho\sin u, 0)$, $\mathbf{x}_{uz} = (-\rho'\sin u, \rho'\cos u, 0)$ e $\mathbf{x}_{zz} = (\rho''\cos u, \rho''\sin u, 0)$ danno $e = -\rho/w$, $f = 0$ e $g = \rho''/w$. Per l'@eq:msf-mean,
$$ H = \frac{eG + gE}{2EG} = \frac{-\rho w^2 + \rho''\rho^2}{2 w \rho^2 w^2} = \frac{\rho\rho'' - 1 - \rho'^2}{2\rho w^3} . $$
:::

::: lean lem:msf-revolution-mean
:::

Quindi questa superficie è minima esattamente quando $\rho\rho'' = 1 + \rho'^2$. La catenaria $\rho = a\cosh((z - b)/a)$ risolve questa equazione, poiché
$$ \rho\rho'' = a\cosh\frac{z - b}{a} \cdot \frac1a \cosh\frac{z - b}{a} = \cosh^2\frac{z - b}{a} = 1 + \sinh^2\frac{z - b}{a} = 1 + \rho'^2 . $$
Quindi il catenoide è una superficie minima. Un pezzo è nella @fig:msf-catenoid.

::: figure fig:msf-catenoid {fig=g3-msf-catenoid width=1.0}
A sinistra: il catenoide $r = \cosh z$ per $\lvert z \rvert \le 1.2$, con i suoi meridiani e paralleli. A destra: i catenoidi $r = a\cosh(z/a)$ per due anelli di raggio $1$ alle quote $\pm c$, per tre valori di $c$. Per $c$ minore del valore critico $c^* \approx 0.6627$ ci sono due catenoidi, uno largo e uno stretto; per $c = c^*$ coincidono, e per $c$ maggiore non ce ne sono.
:::

::: theorem thm:msf-catenoid (Il catenoide)
Una superficie minima connessa di rotazione è un pezzo di piano perpendicolare all'asse o un pezzo di catenoide.
:::

::: proof
Sia il profilo una curva $(r(s), z(s))$ di velocità unitaria con $r > 0$, per $s$ in un intervallo aperto $I$. Sia $J$ l'insieme aperto degli $s \in I$ con $z'(s) \ne 0$.

**Passo 1: i pezzi dove $z' \ne 0$.** Sia $(\alpha, \beta)$ un intervallo di $J$. Lì $z$ è strettamente monotona, e il profilo è un grafico $r = \rho(z)$. Per il @lem:msf-revolution-mean, $\rho'' = (1 + \rho'^2)/\rho$. In un punto $z_0$ poniamo $\rho_0 = \rho(z_0)$, $\rho_1 = \rho'(z_0)$, $a = \rho_0 / \sqrt{1 + \rho_1^2}$ e $b = z_0 - a\operatorname{arsinh}\rho_1$. Allora $a\cosh((z - b)/a)$ ha valore $\rho_0$ e pendenza $\rho_1$ in $z_0$, e risolve la stessa equazione del secondo ordine. Per il @thm:scv-picard-lindelof le due soluzioni coincidono sull'intervallo. Quindi lì il profilo è una catenaria, e $\lvert z' \rvert = 1/\cosh((z - b)/a) = a/r$.

**Passo 2: $J$ è chiuso in $I$.** Supponiamo che $\beta \in I$ sia un estremo di un intervallo di $J$. Sull'intervallo $\lvert z' \rvert = a/r$ per il Passo 1, e $r$ è limitato vicino a $\beta$. Quindi $\lvert z'(\beta) \rvert = a/r(\beta) > 0$ per continuità, e $\beta \in J$. Ma un estremo di un intervallo dell'insieme aperto $J$ non sta in $J$: contraddizione.

**Passo 3.** L'intervallo $I$ è connesso, quindi $J = I$ oppure $J = \emptyset$. Se $J = \emptyset$, allora $z$ è costante, e la superficie è un pezzo di piano perpendicolare all'asse. Se $J = I$, allora $z$ è monotona su $I$, il profilo è un grafico su un intervallo, e il Passo 1 in un punto $z_0$ mostra che è una catenaria.
:::

::: lean thm:msf-catenoid
:::

## L'elicoide

L'**elicoide** è la superficie spazzata da una retta orizzontale che ruota attorno all'asse $z$ a velocità costante mentre sale a velocità costante. Nell'@ex:rsf-ruled è la superficie rigata $(v\cos u, v\sin u, cu)$ con $c \ne 0$, e l'@eq:ffm-family usa il caso $c = 1$ nella carta isoterma $\mathbf{h}(u, v) = (\sinh v\sin u, -\sinh v\cos u, u)$. L'elicoide è minimo: l'@exr:msf-helicoid calcola $H = 0$ nella carta rigata, e la @sec:msf-isothermal dà una seconda dimostrazione. Due giri sono nella @fig:msf-helicoid.

::: figure fig:msf-helicoid {fig=g3-msf-helicoid width=0.55}
L'elicoide $(v\cos u, v\sin u, u/4)$ per $0 \le u \le 4\pi$ e $\lvert v \rvert \le 1.2$, con le sue generatrici e due delle sue eliche. Ogni generatrice incontra l'asse ad angolo retto.
:::

L'elicoide è una [[ruled-surface|superficie rigata]], ed è l'unica superficie rigata minima oltre al piano.

::: theorem thm:msf-catalan (Il teorema di Catalan)
Una superficie rigata minima è un pezzo di piano o un pezzo di elicoide.
:::

Non dimostriamo il teorema. Catalan lo dimostrò nel 1842 [@catalan1842]; la dimostrazione scrive $H = 0$ per la carta @eq:rsf-ruled con un versore $\mathbf{w}(t)$ e trova che $\mathbf{w}$ ruota a velocità costante in un piano fisso.

## La superficie di Scherk

Scherk cercò nel 1835 soluzioni dell'@eq:msf-minimal-equation della forma $h(x, y) = f(x) + g(y)$ [@scherk1835]. Allora $h_{xy} = 0$, e l'equazione $(1 + g'^2) f'' + (1 + f'^2) g'' = 0$ si separa: $f''/(1 + f'^2) = -g''/(1 + g'^2)$ è costante. La costante $1$ dà $\arctan f' = x$, quindi $f = -\log\cos x$ e $g = \log\cos y$.

::: definition def:msf-scherk (La superficie di Scherk)
La **superficie di Scherk** è il grafico di
$$ h(x, y) = \log\frac{\cos y}{\cos x} , \qquad \lvert x \rvert < \frac{\pi}{2} , \quad \lvert y \rvert < \frac{\pi}{2} . $$ {#eq:msf-scherk}
:::

::: lean def:msf-scherk
:::

Qui $h_x = \tan x$, $h_y = -\tan y$, $h_{xx} = 1/\cos^2 x$, $h_{yy} = -1/\cos^2 y$ e $h_{xy} = 0$. Quindi il primo membro dell'@eq:msf-minimal-equation è
$$ \frac{1 + \tan^2 y}{\cos^2 x} - \frac{1 + \tan^2 x}{\cos^2 y} = \frac{1}{\cos^2 y\cos^2 x} - \frac{1}{\cos^2 x\cos^2 y} = 0 , $$
e la superficie è minima. L'altezza tende a $+\infty$ sui lati $x = \pm\pi/2$ e a $-\infty$ sui lati $y = \pm\pi/2$. La stessa formula definisce un grafico su ogni casella di una scacchiera in cui $\cos x\cos y > 0$. Questi grafici, insieme con le rette verticali sui vertici delle caselle, formano un'unica superficie minima regolare che si ripete in due direzioni, come nella @fig:msf-scherk.

::: figure fig:msf-scherk {fig=g3-msf-scherk width=1.0}
A sinistra: la superficie di Scherk @eq:msf-scherk sul quadrato, tagliata alle quote $\pm 2$. Le due diagonali a quota $0$ stanno sulla superficie. A destra: i grafici su quattro caselle della scacchiera, che si uniscono lungo rette verticali sui vertici.
:::

## La superficie di Enneper

::: definition def:msf-enneper (La superficie di Enneper)
La **superficie di Enneper** è l'immagine dell'applicazione
$$ \mathbf{x}(u, v) = \Big( u - \frac{u^3}{3} + uv^2, \ v - \frac{v^3}{3} + vu^2, \ u^2 - v^2 \Big) , \qquad (u, v) \in \mathbb{R}^2 , $$
dell'@eq:rsf-enneper.
:::

::: lean def:msf-enneper
:::

Le sue derivate sono $\mathbf{x}_u = (1 - u^2 + v^2, \ 2uv, \ 2u)$ e $\mathbf{x}_v = (2uv, \ 1 - v^2 + u^2, \ -2v)$. Un breve calcolo dà $E = G = (1 + u^2 + v^2)^2$ e $F = 0$, quindi la carta è isoterma. Le derivate seconde sono
$$ \mathbf{x}_{uu} = (-2u, \ 2v, \ 2) , \qquad \mathbf{x}_{vv} = (2u, \ -2v, \ -2) = -\mathbf{x}_{uu} . $$
Quindi $g = -e$, e l'@eq:msf-mean dà $H = (e + g)/(2E) = 0$. La superficie di Enneper è minima, ma non è una superficie regolare nel senso della @def:rsf-regular-surface. L'applicazione è iniettiva sul disco $u^2 + v^2 < 3$, e fuori da questo disco la superficie incontra se stessa. Una parte senza autointersezioni e una parte più grande sono nella @fig:msf-enneper.

::: figure fig:msf-enneper {fig=g3-msf-enneper width=1.0}
A sinistra: la superficie di Enneper per $u^2 + v^2 \le 1.5^2$, che non incontra se stessa. A destra: la parte con $u^2 + v^2 \le 2.4^2$, dove la superficie passa attraverso se stessa lungo le due curve nere.
:::

::: check chk:msf-examples
1. Perché il cilindro $x^2 + y^2 = 1$ non è una superficie minima? Trova il suo $H$.
2. Per quali $a$ il catenoide $r = a\cosh(z/a)$ passa per la circonferenza $r = 2$, $z = 0$? Per $r = 2$, $z = 1$?
3. Trova $h(x, y) + h(y, x)$ per la funzione di Scherk @eq:msf-scherk.
:::
