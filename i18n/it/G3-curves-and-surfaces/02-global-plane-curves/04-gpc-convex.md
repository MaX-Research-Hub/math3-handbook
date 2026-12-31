---
title: Curve convesse e curvatura totale
source: content/G3-curves-and-surfaces/02-global-plane-curves/04-gpc-convex.md
source_hash: "a18f24b9"
translator: agent
reviewed_by: ""
---

Un'ellisse si piega sempre dallo stesso lato. Una curva a forma di fagiolo si piega a sinistra per quasi tutta la sua lunghezza, ma a destra nella rientranza. Questa sezione dimostra che il segno di $\kappa_s$ decide a quale dei due tipi appartiene una curva chiusa semplice. Poi somma il valore assoluto della curvatura lungo una curva chiusa. Nel piano il totale è almeno $2\pi$, e il teorema di Fenchel dimostra lo stesso limite per le curve chiuse nello spazio.

## Curve convesse

::: definition def:gpc-convex-curve (Curva convessa)
Una curva piana chiusa semplice e regolare è una **curva convessa** se, per ogni suo punto, la curva sta in uno dei due semipiani chiusi delimitati dalla retta tangente in quel punto.
:::

::: lean def:gpc-convex-curve
:::

Una circonferenza è convessa, poiché l'intera circonferenza sta, rispetto a ogni retta tangente, dalla parte del centro. Per una curva $\boldsymbol{\beta}$ parametrizzata per lunghezza d'arco e un parametro fisso $s$, la distanza con segno di $\boldsymbol{\beta}(u)$ dalla retta tangente in $\boldsymbol{\beta}(s)$ è la [funzione altezza]{.idx}
$$ h_s(u) = \big( \boldsymbol{\beta}(u) - \boldsymbol{\beta}(s) \big) \cdot J\mathbf{T}(s) . $$ {#eq:gpc-height}
Abbiamo $h_s(s) = 0$ e $h_s'(u) = \mathbf{T}(u) \cdot J\mathbf{T}(s)$, quindi $h_s'(s) = 0$, e $h_s''(s) = \mathbf{T}'(s) \cdot J\mathbf{T}(s) = \kappa_s(s)$. La curva è convessa quando, per ogni $s$, la funzione $h_s$ è ovunque $\ge 0$ oppure ovunque $\le 0$.

::: theorem thm:gpc-convex (Curve convesse e segno della curvatura)
Una curva piana chiusa semplice e regolare di classe $C^2$ è convessa se e solo se $\kappa_s \ge 0$ ovunque oppure $\kappa_s \le 0$ ovunque.
:::

::: proof
Sia $\boldsymbol{\beta}$ di velocità unitaria e di periodo $L$.

Supponiamo prima $\kappa_s \ge 0$; per $\kappa_s \le 0$ basta invertire la curva. Sia $\theta$ una funzione angolo su $\mathbb{R}$. È non decrescente, poiché $\theta' = \kappa_s \ge 0$. Per il @thm:gpc-hopf, $\theta(s + L) - \theta(s) = \pm 2\pi$, e poiché non è negativo, è $2\pi$. Supponiamo che la curva non sia convessa. Allora per un certo $s_0$ la funzione altezza $h_{s_0}$ assume un valore positivo e un valore negativo. Raggiunge il massimo in un punto $s_1$ e il minimo in un punto $s_2$, con $h_{s_0}(s_1) > 0 > h_{s_0}(s_2)$. In questi punti $h_{s_0}' = 0$, quindi $\mathbf{T}(s_1)$ e $\mathbf{T}(s_2)$ sono ortogonali a $J\mathbf{T}(s_0)$, cioè uguali a $\pm\mathbf{T}(s_0)$. Tra i tre vettori $\mathbf{T}(s_0), \mathbf{T}(s_1), \mathbf{T}(s_2)$, due sono uguali. Siano $a < b$ i loro parametri, con $b < a + L$. Allora $\theta(b) - \theta(a)$ è un multiplo di $2\pi$ in $[0, 2\pi]$, poiché $\theta$ è non decrescente e $\theta(a + L) = \theta(a) + 2\pi$. Se è $0$, $\theta$ è costante su $[a, b]$. Se è $2\pi$, $\theta$ è costante su $[b, a + L]$. In tutti e due i casi $\mathbf{T}$ è costante su un arco da uno dei due punti all'altro, quindi la loro differenza è un multiplo di $\mathbf{T}(s_0)$. Allora $h_{s_0}(a) = h_{s_0}(b)$. Ma i tre valori $0$, $h_{s_0}(s_1)$ e $h_{s_0}(s_2)$ sono distinti: contraddizione.

Viceversa, supponiamo che la curva sia convessa. Per ogni $s$ sia $\sigma(s) = 1$ se $h_s \ge 0$ ovunque e $\sigma(s) = -1$ se $h_s \le 0$ ovunque. Le due condizioni non possono valere insieme. Altrimenti l'intera curva starebbe sulla retta tangente in $\boldsymbol{\beta}(s)$, quindi $\mathbf{T} = \pm\mathbf{T}(s)$ ovunque, e per continuità $\mathbf{T}$ è costante. Allora $\boldsymbol{\beta}(u) = \boldsymbol{\beta}(0) + u\mathbf{T}$ non è periodica. L'insieme dove $\sigma = 1$ è chiuso. Se $s_k \to s$ e $h_{s_k}(u) \ge 0$ per ogni $u$ e $k$, allora $h_s(u) \ge 0$ nel limite. Nello stesso modo l'insieme dove $\sigma = -1$ è chiuso. I due insiemi sono disgiunti e coprono $\mathbb{R}$, quindi $\sigma$ è continua e quindi costante. Sia $\sigma = 1$. Allora ogni $h_s$ ha un minimo in $u = s$, quindi $\kappa_s(s) = h_s''(s) \ge 0$. Se $\sigma = -1$, allora $\kappa_s \le 0$ nello stesso modo.
:::

Il teorema richiede che la curva sia semplice. La limaçon $r = \frac12 + \cos t$ ha $\kappa_s > 0$ ovunque, come calcola la @sec:gpc-four-vertex, ma incontra se stessa, e per alcune rette tangenti la curva sta da tutte e due le parti. La @fig:gpc-convex confronta una curva convessa con una curva semplice che non è convessa.

::: figure fig:gpc-convex {fig=g3-gpc-convex width=1.0}
A sinistra: un ovale, con la sua retta tangente in un punto, e l'intera curva da un lato. Al centro: una curva semplice con una rientranza. La retta tangente in $\boldsymbol{\beta}(s_0)$ incontra la curva, e i punti $s_1$ e $s_2$ della dimostrazione del @thm:gpc-convex hanno le tangenti parallele a questa retta. A destra: $\kappa_s$ lungo ogni curva, come funzione di $s/L$. Cambia segno solo per la curva con la rientranza.
:::

## Curvatura totale delle curve piane

::: definition def:gpc-total-curvature (Curvatura totale)
La **curvatura totale** di una curva chiusa regolare $\boldsymbol{\beta}$ di classe $C^2$ e lunghezza $L$, nel piano o nello spazio, è $\int_0^L \kappa(s)\,ds$, dove $\kappa \ge 0$ è la sua curvatura.
:::

::: lean def:gpc-total-curvature
:::

Per una curva piana, $\kappa = \lvert \kappa_s \rvert$, e la curvatura totale è la rotazione totale della tangente, contando ogni rotazione come positiva.

::: corollary cor:gpc-plane-total (Curvatura totale delle curve piane)
Una curva piana chiusa regolare di classe $C^2$ con indice di rotazione $n$ ha curvatura totale almeno $2\pi\lvert n \rvert$. Una curva chiusa semplice ha curvatura totale almeno $2\pi$, con uguaglianza se e solo se è convessa.
:::

::: proof
Per l'@eq:gpc-index-integral, $2\pi\lvert n \rvert = \lvert \int_0^L \kappa_s\,ds \rvert \le \int_0^L \lvert \kappa_s \rvert\,ds$. Per una curva chiusa semplice $\lvert n \rvert = 1$ per il @thm:gpc-hopf. Per una funzione continua $f$, l'uguaglianza $\lvert \int f \rvert = \int \lvert f \rvert$ vale se e solo se $f \ge 0$ ovunque oppure $f \le 0$ ovunque. Con $f = \kappa_s$, il @thm:gpc-convex completa la dimostrazione.
:::

## L'indicatrice tangente e il teorema di Fenchel

Per una curva nello spazio, la curvatura non ha segno e l'indice di rotazione non ha significato. La curvatura totale ha comunque un significato, e il suo limite $2\pi$ vale ancora. La dimostrazione considera il versore tangente come una curva sulla sfera.

::: definition def:gpc-tangent-indicatrix (Indicatrice tangente)
L'**indicatrice tangente** di una curva $\boldsymbol{\beta}$ di velocità unitaria in $\mathbb{R}^3$ è la curva $\mathbf{T} = \boldsymbol{\beta}'$ sulla sfera unitaria $S^2$. La @fig:gpc-indicatrix mostra un esempio.
:::

::: lean def:gpc-tangent-indicatrix
:::

Se $\boldsymbol{\beta}$ è chiusa e di classe $C^2$, l'indicatrice è una curva chiusa di classe $C^1$, e la sua lunghezza è $\int_0^L \lVert \mathbf{T}' \rVert\,ds = \int_0^L \kappa\,ds$, la curvatura totale di $\boldsymbol{\beta}$. Può fermarsi dove $\kappa = 0$, quindi non è detto che sia regolare. La dimostrazione del teorema di Fenchel richiede due fatti sulle curve sulla sfera.

::: lemma lem:gpc-sphere-distance (Una curva sulla sfera è lunga almeno quanto l'arco di circonferenza massima)
Sia $\mathbf{c} : [0, t_1] \to S^2$ di classe $C^1$ con lunghezza $\ell$. Allora $\arccos\big(\mathbf{c}(0) \cdot \mathbf{c}(t_1)\big) \le \ell$.
:::

::: proof
Sia $\mathbf{p} = \mathbf{c}(0)$, $\phi(t) = \mathbf{p} \cdot \mathbf{c}(t)$, $f = \arccos\phi$, e sia $\ell(t)$ la lunghezza di $\mathbf{c}$ su $[0, t]$. Dove $\lvert \phi \rvert < 1$, $f$ è derivabile con $f' = -\phi'/\sqrt{1 - \phi^2}$. Poiché $\mathbf{c} \cdot \mathbf{c} = 1$, il vettore $\mathbf{c}'$ è ortogonale a $\mathbf{c}$. Quindi $\phi' = (\mathbf{p} - \phi\mathbf{c}) \cdot \mathbf{c}'$, e $\lVert \mathbf{p} - \phi\mathbf{c} \rVert^2 = 1 - \phi^2$. Per la disuguaglianza di Cauchy-Schwarz, $\lvert f' \rvert \le \lVert \mathbf{c}' \rVert = \ell'$.

Supponiamo che $f(t_1) > \ell(t_1)$. Sia $t_0$ il più grande $t \le t_1$ con $f(t) \le \ell(t)$; esiste perché $f(0) = 0 = \ell(0)$, e $f(t_0) = \ell(t_0)$ per continuità. Su $(t_0, t_1]$ vale $f > \ell \ge 0$, quindi $\phi < 1$. Sia $t_2$ il primo punto di $(t_0, t_1]$ con $\phi(t_2) = -1$, oppure $t_2 = t_1$ se non ce n'è nessuno. Su $(t_0, t_2)$, $f - \ell$ è derivabile con derivata $\le 0$. Per il teorema del valore medio, $f(t_2) - \ell(t_2) \le f(t_0) - \ell(t_0) = 0$. Questo contraddice $f > \ell$ su $(t_0, t_1]$.
:::

::: lemma lem:gpc-hemisphere (Le curve chiuse corte stanno in un emisfero)
Una curva chiusa di classe $C^1$ su $S^2$ con lunghezza $\ell < 2\pi$ sta in un emisfero aperto $\{ \mathbf{x} \in S^2 : \mathbf{x} \cdot \mathbf{m} > 0 \}$ per un opportuno versore $\mathbf{m}$.
:::

::: proof
Sia $\mathbf{p}$ il punto iniziale. Per il teorema dei valori intermedi esiste un punto $\mathbf{q}$ della curva che la divide in due archi da $\mathbf{p}$ a $\mathbf{q}$, ognuno di lunghezza $\ell/2 < \pi$. Per il @lem:gpc-sphere-distance, $\arccos(\mathbf{p} \cdot \mathbf{q}) < \pi$, quindi $\mathbf{q} \ne -\mathbf{p}$. Sia $\mathbf{m} = (\mathbf{p} + \mathbf{q})/\lVert \mathbf{p} + \mathbf{q} \rVert$, il punto medio dell'arco più corto di circonferenza massima da $\mathbf{p}$ a $\mathbf{q}$. Allora $\mathbf{p} \cdot \mathbf{m} = (1 + \mathbf{p} \cdot \mathbf{q})/\lVert \mathbf{p} + \mathbf{q} \rVert > 0$.

Supponiamo che la curva esca dall'emisfero aperto attorno a $\mathbf{m}$. Per il teorema dei valori intermedi incontra allora la circonferenza massima $\mathbf{x} \cdot \mathbf{m} = 0$, in un punto $\mathbf{r}$ su uno dei due archi. Questo arco abbia lunghezza $a$ da $\mathbf{p}$ a $\mathbf{r}$ e $b$ da $\mathbf{r}$ a $\mathbf{q}$, quindi $a + b = \ell/2$. Sia $R\mathbf{x} = 2(\mathbf{x} \cdot \mathbf{m})\mathbf{m} - \mathbf{x}$ la rotazione di $\pi$ attorno all'asse $\mathbf{m}$. Poiché $\lVert \mathbf{p} + \mathbf{q} \rVert^2 = 2(1 + \mathbf{p} \cdot \mathbf{q})$, otteniamo $R\mathbf{q} = \mathbf{p}$ e $R\mathbf{r} = -\mathbf{r}$. L'immagine secondo $R$ dell'arco da $\mathbf{r}$ a $\mathbf{q}$ va da $-\mathbf{r}$ a $\mathbf{p}$ con lunghezza $b$. Seguiamo l'arco da $\mathbf{r}$ a $\mathbf{p}$, e poi questa immagine all'indietro da $\mathbf{p}$ a $-\mathbf{r}$. Questa curva unisce $\mathbf{r}$ a $-\mathbf{r}$ con lunghezza $a + b < \pi$. Ma $\arccos(\mathbf{r} \cdot (-\mathbf{r})) = \pi$, e questo contraddice il @lem:gpc-sphere-distance.
:::

::: theorem thm:gpc-fenchel (Teorema di Fenchel)
Una curva chiusa regolare di classe $C^2$ in $\mathbb{R}^3$ ha curvatura totale almeno $2\pi$. Una curva piana convessa ha curvatura totale esattamente $2\pi$.
:::

::: proof
Sia $\boldsymbol{\beta}$ di velocità unitaria e lunghezza $L$. Poiché $\boldsymbol{\beta}$ è chiusa, $\int_0^L \mathbf{T}\,ds = \boldsymbol{\beta}(L) - \boldsymbol{\beta}(0) = \mathbf{0}$. Supponiamo che la curvatura totale, la lunghezza dell'indicatrice, sia minore di $2\pi$. Per il @lem:gpc-hemisphere esiste un versore $\mathbf{m}$ con $\mathbf{T} \cdot \mathbf{m} > 0$ ovunque. Allora $\int_0^L \mathbf{T} \cdot \mathbf{m}\,ds > 0$, e questo contraddice $\int_0^L \mathbf{T}\,ds = \mathbf{0}$. La seconda affermazione viene dal @cor:gpc-plane-total.
:::

Fenchel dimostrò di più: la curvatura totale è esattamente $2\pi$ solo per le curve piane convesse [@fenchel1929]. Questa parte non la dimostriamo. Venti anni dopo Fáry e Milnor trovarono il limite successivo, per i nodi. Una curva chiusa nello spazio che non incontra se stessa è un nodo se nessuna deformazione, passando per curve di questo tipo, la trasforma in una circonferenza. Un enunciato preciso richiede il linguaggio della topologia.

::: theorem thm:gpc-fary-milnor (Fáry-Milnor)
Una curva chiusa legata in $\mathbb{R}^3$ ha curvatura totale maggiore di $4\pi$ [@fary1949; @milnor1950].
:::

::: figure fig:gpc-indicatrix {fig=g3-gpc-indicatrix width=1.0}
A sinistra: la curva chiusa $(\cos t, \sin t, 0.6\sin 2t)$ nello spazio. A destra: la sua indicatrice tangente sulla sfera unitaria, tratteggiata dove sta dietro la sfera. L'indicatrice ha lunghezza $8.95 > 2\pi$, e non sta in nessun emisfero aperto.
:::

::: check chk:gpc-convex
1. Dimostra che l'ellisse $(\cos t, 2\sin t)$ è una curva convessa, usando il @thm:gpc-convex.
2. Calcola la curvatura totale del bordo di uno stadio: due semicirconferenze di raggio $1$ unite da due segmenti di lunghezza $3$. La curva è solo di classe $C^1$; calcola $\int \lvert \kappa_s \rvert\,ds$ a pezzi.
3. Una curva chiusa nello spazio ha $\kappa \le 1$ ovunque. Dimostra che la sua lunghezza è almeno $2\pi$.
:::
