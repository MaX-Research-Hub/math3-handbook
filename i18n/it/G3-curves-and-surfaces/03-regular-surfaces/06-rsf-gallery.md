---
title: Superfici di rotazione, superfici rigate e tubi
source: content/G3-curves-and-surfaces/03-regular-surfaces/06-rsf-gallery.md
source_hash: "a84f6e6f"
translator: agent
reviewed_by: ""
---

Tre costruzioni danno quasi tutte le superfici dei prossimi capitoli. Una curva piana ruota attorno a un asse, una retta si muove lungo una curva, oppure una piccola circonferenza si muove lungo una curva nello spazio. Di ognuna troviamo dove è regolare.

## Superfici di rotazione

Sia $\boldsymbol{\beta}(v) = (f(v), g(v))$, $v \in I$, una curva nel semipiano $f > 0$ del piano $xz$. Ruotando attorno all'asse $z$ genera la [[surface-of-revolution|superficie di rotazione]]
$$ \mathbf{x}(u, v) = \big( f(v) \cos u, \ f(v) \sin u, \ g(v) \big) . $$ {#eq:rsf-revolution}
Le curve $u = \text{cost}$ sono i [meridiani]{.idx}, e le curve $v = \text{cost}$ sono i [paralleli]{.idx}.

::: proposition prop:rsf-revolution (Le superfici di rotazione sono regolari)
Sia $\boldsymbol{\beta}$ regolare e iniettiva su un intervallo aperto $I$, con inversa continua sulla sua immagine. Allora l'immagine $S$ dell'@eq:rsf-revolution è una superficie regolare, e $\lVert \mathbf{x}_u \times \mathbf{x}_v \rVert = f\sqrt{f'^2 + g'^2}$.
:::

::: proof
La norma è quella dell'@eq:surf-revolution-normal, ed è positiva, poiché $f > 0$ e $\boldsymbol{\beta}' \ne \mathbf{0}$. Consideriamo le restrizioni di $\mathbf{x}$ a $(0, 2\pi) \times I$ e a $(-\pi, \pi) \times I$. Coprono $S$. Sulla prima, un punto $(x, y, z)$ dell'immagine determina $u$ come suo angolo polare in $(0, 2\pi)$, che è continuo fuori dal semipiano $\{y = 0, x \ge 0\}$, e $v = \boldsymbol{\beta}^{-1}\big( \sqrt{x^2 + y^2}, z \big)$, che è continua. Quindi la restrizione è iniettiva con inversa continua, e la sua immagine, $S$ privata di un meridiano, è aperta in $S$. La seconda carta è uguale.
:::

Il [[torus|toro]] con $f = A + R\cos v$, $g = R\sin v$ e $A > R > 0$ ha come profilo una circonferenza. Restringiamo $v$ a due intervalli aperti di lunghezza minore di $2\pi$ che coprono la circonferenza: la stessa dimostrazione funziona con quattro carte. Il suo elemento d'area è $R(A + R\cos v)$. Il [catenoide]{.idx} ha $f = \cosh v$ e $g = v$ su $I = \mathbb{R}$. È la superficie di rotazione di una catenaria, e il Capitolo 11 dimostra che è una superficie minima.

## Superfici rigate

::: definition def:rsf-ruled-surface (Superficie rigata)
Siano $\boldsymbol{\alpha}$ e $\mathbf{w}$ applicazioni lisce di un intervallo aperto $J$ in $\mathbb{R}^3$ con $\mathbf{w}(t) \ne \mathbf{0}$. Una **superficie rigata** è una superficie regolare data in ogni punto da una carta della forma
$$ \mathbf{x}(t, v) = \boldsymbol{\alpha}(t) + v\,\mathbf{w}(t) . $$ {#eq:rsf-ruled}
Le rette $v \mapsto \boldsymbol{\alpha}(t) + v\,\mathbf{w}(t)$ sono le [generatrici]{.idx}, e $\boldsymbol{\alpha}$ è una [direttrice]{.idx}.
:::

::: lean def:rsf-ruled-surface
:::

Dall'@eq:rsf-ruled, $\mathbf{x}_t = \boldsymbol{\alpha}' + v\,\mathbf{w}'$ e $\mathbf{x}_v = \mathbf{w}$, quindi l'applicazione è regolare dove
$$ \mathbf{x}_t \times \mathbf{x}_v = \boldsymbol{\alpha}' \times \mathbf{w} + v\,\mathbf{w}' \times \mathbf{w} \ne \mathbf{0} . $$ {#eq:rsf-ruled-normal}

::: example ex:rsf-ruled (Cilindri, coni ed elicoide)
1. Un [cilindro generale]{.idx} ha $\mathbf{w}$ costante. Per una curva piana regolare $\boldsymbol{\alpha}$ in $z = 0$ e $\mathbf{w} = \mathbf{e}_3$, il prodotto dell'@eq:rsf-ruled-normal è $\boldsymbol{\alpha}' \times \mathbf{e}_3 \ne \mathbf{0}$.
2. Un [cono generale]{.idx} ha $\boldsymbol{\alpha}$ costante, il vertice. Per una curva regolare $\mathbf{w}$ sulla sfera unitaria e $v > 0$, il prodotto dell'@eq:rsf-ruled-normal è $v\,\mathbf{w}' \times \mathbf{w} \ne \mathbf{0}$, poiché $\mathbf{w}' \perp \mathbf{w}$. Il vertice $v = 0$ non appartiene alla superficie, come richiede la @prop:rsf-cone.
3. L'[elicoide]{.idx} $\mathbf{x}(t, v) = (v\cos t, v\sin t, ct)$ con $c \ne 0$ ha $\boldsymbol{\alpha} = (0, 0, ct)$ e $\mathbf{w} = (\cos t, \sin t, 0)$. Qui $\mathbf{x}_t \times \mathbf{x}_v = (-c\sin t, c\cos t, -v)$, di lunghezza $\sqrt{c^2 + v^2} > 0$. Un punto $(x, y, z)$ dell'immagine restituisce $t = z/c$ e $v = x\cos t + y\sin t$, tutti e due continui. Quindi $\mathbf{x}$ è un'unica carta su tutto $\mathbb{R}^2$.
:::

Una superficie può contenere più di una famiglia di rette.

::: definition def:rsf-doubly-ruled (Superficie doppiamente rigata)
Una superficie regolare è una **superficie doppiamente rigata** quando per ogni suo punto passano due rette diverse di cui un segmento aperto attorno al punto sta nella superficie.
:::

::: lean def:rsf-doubly-ruled
:::

::: proposition prop:rsf-hyperboloid-ruled (L'iperboloide è doppiamente rigato)
Per ogni punto $\mathbf{p}$ dell'iperboloide $S \colon x^2 + y^2 - z^2 = 1$ passano esattamente due rette che stanno in $S$. Con $\boldsymbol{\alpha}(t) = (\cos t, \sin t, 0)$ sono le rette $\boldsymbol{\alpha}(t) + v\,\big( \boldsymbol{\alpha}'(t) \pm \mathbf{e}_3 \big)$.
:::

::: proof
Sia $\mathbf{d} \ne \mathbf{0}$. Poiché $\mathbf{p} \in S$, il punto $\mathbf{p} + s\mathbf{d}$ appartiene a $S$ se e solo se
$$ 2s\,(p_1d_1 + p_2d_2 - p_3d_3) + s^2\,(d_1^2 + d_2^2 - d_3^2) = 0 . $$
Questo vale per ogni $s$ se e solo se tutte e due le parentesi sono nulle. Se $d_3 = 0$ la seconda dà $\mathbf{d} = \mathbf{0}$, quindi possiamo normalizzare $\mathbf{d}$ con $d_3 = 1$. Allora $(d_1, d_2)$ appartiene alla circonferenza unitaria e alla retta $p_1x + p_2y = p_3$. La distanza di questa retta dall'origine è $|p_3|/\sqrt{p_1^2 + p_2^2} = |p_3|/\sqrt{1 + p_3^2} < 1$, quindi incontra la circonferenza in esattamente due punti.

Per la seconda affermazione, il punto $\boldsymbol{\alpha}(t) + v\,(\boldsymbol{\alpha}' \pm \mathbf{e}_3) = (\cos t - v\sin t, \ \sin t + v\cos t, \ \pm v)$ ha $x^2 + y^2 = 1 + v^2 = 1 + z^2$, quindi queste rette stanno in $S$. Le sue prime due coordinate sono il vettore $(1, v)$ ruotato dell'angolo $t$. Sia $\mathbf{p} \in S$ e $v = \pm p_3$. I vettori $(1, v)$ e $(p_1, p_2)$ hanno la stessa lunghezza $\sqrt{1 + p_3^2}$, quindi una rotazione di un opportuno angolo $t$ porta uno nell'altro. Allora $\mathbf{p}$ appartiene alla retta con questo $t$, per ogni segno. Le due rette hanno direzioni $\boldsymbol{\alpha}' \pm \mathbf{e}_3$, quindi sono diverse.
:::

::: lean prop:rsf-hyperboloid-ruled
:::

La @fig:rsf-ruled mostra le due famiglie sull'iperboloide, insieme all'elicoide e a un tubo. Anche il paraboloide iperbolico $z = xy$ è doppiamente rigato (@exr:rsf-saddle-ruled), e un piano contiene, per ogni suo punto, le rette di tutte le sue direzioni.

## Tubi

Sia $\boldsymbol{\beta}$ una curva parametrizzata per lunghezza d'arco con curvatura $\kappa > 0$, in modo che abbia un [[frenet-frame|triedro di Frenet]] $\mathbf{T}, \mathbf{N}, \mathbf{B}$, e sia $r > 0$.

::: definition def:rsf-tube (Tubo)
Il **tubo** di raggio $r$ attorno a $\boldsymbol{\beta}$ è l'immagine di
$$ \mathbf{x}(s, \theta) = \boldsymbol{\beta}(s) + r\,\big( \cos\theta\,\mathbf{N}(s) + \sin\theta\,\mathbf{B}(s) \big) . $$ {#eq:rsf-tube}
:::

::: lean def:rsf-tube
:::

Sia $\mathbf{n} = \cos\theta\,\mathbf{N} + \sin\theta\,\mathbf{B}$ e $\mathbf{e} = -\sin\theta\,\mathbf{N} + \cos\theta\,\mathbf{B}$. Le equazioni di Frenet dell'@eq:cur-frenet danno
$$ \mathbf{x}_s = (1 - r\kappa\cos\theta)\,\mathbf{T} + r\tau\,\mathbf{e} , \qquad \mathbf{x}_\theta = r\,\mathbf{e} , \qquad \mathbf{x}_s \times \mathbf{x}_\theta = -r\,(1 - r\kappa\cos\theta)\,\mathbf{n} . $$ {#eq:rsf-tube-normal}
Quindi il tubo è regolare dove $r\kappa\cos\theta \ne 1$, e in ogni punto quando $r\kappa < 1$. La normale unitaria è $\pm\mathbf{n}$, la direzione dal centro della circonferenza al punto. Il tubo può comunque incontrare se stesso, se due archi lontani di $\boldsymbol{\beta}$ si avvicinano. Per una curva chiusa semplice e un $r$ abbastanza piccolo il tubo è una superficie regolare, un toro annodato se $\boldsymbol{\beta}$ è annodata. Qui non lo dimostriamo.

::: figure fig:rsf-ruled {fig=g3-rsf-ruled width=1.0}
A sinistra: l'elicoide, con le sue generatrici. Al centro: l'iperboloide $x^2 + y^2 - z^2 = 1$ con le due famiglie di rette della @prop:rsf-hyperboloid-ruled. A destra: il tubo di raggio $r = 0.3$ attorno all'elica $(\cos t, \sin t, 0.4t)$, $0 \le t \le 4\pi$, dove $r\kappa = 0.26$.
:::

::: check chk:rsf-gallery
1. Trova i meridiani e i paralleli della sfera come superficie di rotazione con $f = \cos v$, $g = \sin v$.
2. Dove è regolare la superficie rigata $\mathbf{x}(t, v) = (t, 0, 0) + v\,(0, \cos t, \sin t)$?
3. Dimostra che il tubo attorno a una circonferenza di raggio $A > r$ è il toro dell'@eq:surf-torus con $a = r$ e $R = A$, dopo il cambio $\theta \mapsto \pi - \theta$.
:::
