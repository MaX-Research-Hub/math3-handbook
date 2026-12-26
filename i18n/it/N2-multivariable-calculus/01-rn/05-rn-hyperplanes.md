---
title: Rette, piani e iperpiani
source: content/N2-multivariable-calculus/01-rn/05-rn-hyperplanes.md
source_hash: "9ee3012f"
translator: agent
reviewed_by: ""
---

In N1 la retta tangente al grafico di $f(x) = x^2$ in $(1, 1)$ è $y = 1 + 2(x - 1)$. Letta nel piano, questa retta ha due descrizioni. È l'insieme dei punti $(1, 1) + t(1, 2)$ per $t$ reale: un punto e una direzione. È anche l'insieme delle soluzioni di $2x - y = 1$: un'equazione lineare. Il vettore $(2, -1)$ dei suoi coefficienti è ortogonale alla direzione $(1, 2)$. Nei capitoli successivi incontreremo rette tangenti a curve, piani tangenti a superfici e insiemi di livello di funzioni di molte variabili, e ognuno è un oggetto piatto di questo tipo. Questa sezione li raccoglie tutti.

## Rette e piani dati da direzioni

A1 definisce la retta per $\mathbf{p}$ nella direzione $\mathbf{d} \ne \mathbf{0}$ come l'insieme dei punti $\mathbf{p} + t\mathbf{d}$ (@def:line). L'applicazione $t \mapsto \mathbf{p} + t\mathbf{d}$ è il primo esempio di curva nel senso del Capitolo 3: si muove lungo la retta con velocità costante $\mathbf{d}$. Allo stesso modo, per due vettori $\mathbf{u}$ e $\mathbf{v}$ non proporzionali, i punti
$$ \mathbf{p} + s\mathbf{u} + t\mathbf{v} , \qquad s, t \in \mathbb{R} , $$
formano un piano per $\mathbf{p}$ in ogni $\mathbb{R}^n$ con $n \ge 2$. Il Capitolo 14 scrive una superficie in questo modo, con $s$ e $t$ come parametri. Un insieme $\mathbf{p} + V$ con $V$ sottospazio di dimensione $k$ è un [sottospazio affine]{.idx} di dimensione $k$: un punto per $k = 0$, una retta per $k = 1$, un piano per $k = 2$.

## Iperpiani

In $\mathbb{R}^3$ un'equazione lineare $ax + by + cz = d$ dà un piano (@def:plane). In $\mathbb{R}^n$ un'equazione dà un insieme di dimensione $n - 1$.

::: definition def:hyperplane (Iperpiano)
Sia $\mathbf{a}$ un vettore non nullo di $\mathbb{R}^n$ e sia $b$ un numero. L'insieme
$$ H = \{ \mathbf{x} \in \mathbb{R}^n : \mathbf{a} \cdot \mathbf{x} = b \} $$
è un **iperpiano** di $\mathbb{R}^n$, con vettore normale $\mathbf{a}$.
:::

::: lean def:hyperplane
:::

Un iperpiano di $\mathbb{R}^2$ è una retta, e un iperpiano di $\mathbb{R}^3$ è un piano. Se $\mathbf{p}$ è un punto di $H$, allora $\mathbf{a} \cdot \mathbf{p} = b$, e l'equazione di $H$ diventa
$$ \mathbf{a} \cdot (\mathbf{x} - \mathbf{p}) = 0 . $$ {#eq:rn-hyperplane-point}
Quindi $H$ è l'insieme dei punti $\mathbf{x}$ per i quali il vettore $\mathbf{x} - \mathbf{p}$ è ortogonale a $\mathbf{a}$, come nella @fig:rn-hyperplane-normal. Questi vettori formano il nucleo della matrice $1 \times n$ $\mathbf{a}^{\mathsf T}$, un sottospazio di dimensione $n - 1$ per il teorema del rango e nullità di A1 (@thm:rank-nullity-maps). Anche A1 chiama iperpiano un sottospazio di questo tipo (@exr:hyperplanes); in questo volume un iperpiano non deve passare per l'origine. Lo fa quando $b = 0$.

::: figure fig:rn-hyperplane-normal {fig=n2-hyperplane-normal width=0.65}
Il piano $x + 2y + 2z = 6$ in $\mathbb{R}^3$, un iperpiano con vettore normale $\mathbf{a} = (1, 2, 2)$, disegnato nel suo punto $\mathbf{p} = (2, 1, 1)$. Per ogni punto $\mathbf{x}$ del piano il vettore $\mathbf{x} - \mathbf{p}$ sta nel piano ed è ortogonale a $\mathbf{a}$.
:::

I due insiemi $\{\mathbf{a} \cdot \mathbf{x} < b\}$ e $\{\mathbf{a} \cdot \mathbf{x} > b\}$ sono i [semispazi]{.idx} aperti sui due lati di $H$. Il vettore normale punta verso il secondo: per $\mathbf{x} = \mathbf{p} + t\mathbf{a}$ si ottiene $\mathbf{a} \cdot \mathbf{x} = b + t \lVert \mathbf{a} \rVert^2$, che è maggiore di $b$ per $t > 0$. Il segno di $\mathbf{a} \cdot \mathbf{q} - b$ indica su quale lato di $H$ si trova il punto $\mathbf{q}$.

::: example ex:rn-graph-hyperplane (Il grafico di una funzione affine)
Sia $\ell(\mathbf{x}) = c + \mathbf{m} \cdot \mathbf{x}$ una [funzione affine]{.idx} su $\mathbb{R}^n$, con un vettore $\mathbf{m}$ e un numero $c$. Il suo grafico è l'insieme dei punti $(\mathbf{x}, z)$ di $\mathbb{R}^{n + 1}$ con $z = c + \mathbf{m} \cdot \mathbf{x}$, cioè
$$ m_1 x_1 + \dots + m_n x_n - z = -c . $$
Questo è un iperpiano di $\mathbb{R}^{n + 1}$ con vettore normale $(m_1, \dots, m_n, -1)$. Per $n = 1$ è una retta di pendenza $m_1$ nel piano, con vettore normale $(m_1, -1)$, come per la retta tangente qui sopra. Per $n = 2$ è un piano nello spazio. Il Capitolo 4 definisce il piano tangente al grafico di $f(x, y)$ come il grafico della funzione affine che approssima meglio $f$ vicino a un punto.
:::

## La distanza da un punto a un iperpiano

A1 ha trovato la distanza da un punto a un piano in $\mathbb{R}^3$ con una proiezione (@prop:point-plane-distance). In $\mathbb{R}^n$ la disuguaglianza di Cauchy-Schwarz dà la stessa formula in una riga.

::: proposition prop:rn-distance-hyperplane (Distanza da un punto a un iperpiano)
Sia $H$ l'iperpiano $\mathbf{a} \cdot \mathbf{x} = b$ di $\mathbb{R}^n$ e sia $\mathbf{q}$ un punto di $\mathbb{R}^n$. Poniamo
$$ \mathbf{f} = \mathbf{q} - \frac{\mathbf{a} \cdot \mathbf{q} - b}{\lVert \mathbf{a} \rVert^2} \, \mathbf{a} . $$
Allora $\mathbf{f}$ appartiene a $H$, e per ogni punto $\mathbf{x}$ di $H$
$$ \lVert \mathbf{q} - \mathbf{x} \rVert \ge \frac{|\mathbf{a} \cdot \mathbf{q} - b|}{\lVert \mathbf{a} \rVert} = \lVert \mathbf{q} - \mathbf{f} \rVert . $$ {#eq:rn-distance-hyperplane}
L'uguaglianza vale solo per $\mathbf{x} = \mathbf{f}$.
:::

::: proof
Poniamo $s = (\mathbf{a} \cdot \mathbf{q} - b) / \lVert \mathbf{a} \rVert^2$. Allora $\mathbf{a} \cdot \mathbf{f} = \mathbf{a} \cdot \mathbf{q} - s \lVert \mathbf{a} \rVert^2 = b$, quindi $\mathbf{f}$ appartiene a $H$, e $\lVert \mathbf{q} - \mathbf{f} \rVert = |s| \, \lVert \mathbf{a} \rVert$, che è il termine centrale dell'@eq:rn-distance-hyperplane. Sia $\mathbf{x}$ un punto di $H$. Allora $\mathbf{a} \cdot \mathbf{q} - b = \mathbf{a} \cdot (\mathbf{q} - \mathbf{x})$, e la disuguaglianza di Cauchy-Schwarz dà
$$ |\mathbf{a} \cdot \mathbf{q} - b| = |\mathbf{a} \cdot (\mathbf{q} - \mathbf{x})| \le \lVert \mathbf{a} \rVert \, \lVert \mathbf{q} - \mathbf{x} \rVert . $$
Dividendo per $\lVert \mathbf{a} \rVert$ si ottiene la disuguaglianza. Se vale l'uguaglianza e $\mathbf{q} \notin H$, allora per il caso di uguaglianza $\mathbf{q} - \mathbf{x}$ è un multiplo $t\mathbf{a}$, e $\mathbf{a} \cdot (\mathbf{q} - t\mathbf{a}) = b$ impone $t = s$, quindi $\mathbf{x} = \mathbf{f}$. Se $\mathbf{q} \in H$, allora entrambi i membri sono 0 solo per $\mathbf{x} = \mathbf{q} = \mathbf{f}$.
:::

::: lean prop:rn-distance-hyperplane
:::

Il punto $\mathbf{f}$ è il [piede]{.idx} della perpendicolare da $\mathbf{q}$ a $H$, e il numero $|\mathbf{a} \cdot \mathbf{q} - b| / \lVert \mathbf{a} \rVert$ è la distanza da $\mathbf{q}$ a $H$. La @fig:rn-distance-point-plane mostra la figura nel piano. Se $\mathbf{a}$ è un vettore unitario, la distanza è proprio $|\mathbf{a} \cdot \mathbf{q} - b|$.

::: figure fig:rn-distance-point-plane {fig=n2-distance-point-plane width=0.7}
La retta $H \colon 3x + 4y = 12$ con vettore normale $\mathbf{a} = (3, 4)$, e il punto $\mathbf{q} = (4, 3)$. Il piede della perpendicolare è $\mathbf{f} = (2.56, 1.08)$, e la distanza è $|12 + 12 - 12| / 5 = 2.4$. Ogni altro punto $\mathbf{x}$ di $H$ è più lontano da $\mathbf{q}$.
:::

::: example ex:rn-distance-r4 (Una distanza in $\mathbb{R}^4$)
Sia $H$ l'iperpiano $x_1 + x_2 + x_3 + x_4 = 2$ di $\mathbb{R}^4$, con $\mathbf{a} = (1, 1, 1, 1)$ e $\lVert \mathbf{a} \rVert = 2$. Per l'origine, la distanza da $H$ è $|0 - 2| / 2 = 1$, e il piede è $\mathbf{0} + \tfrac24 \mathbf{a} = (\tfrac12, \tfrac12, \tfrac12, \tfrac12)$. Per $\mathbf{q} = (1, 2, 3, 4)$, $\mathbf{a} \cdot \mathbf{q} - 2 = 8$, quindi la distanza è $8/2 = 4$ e il piede è $\mathbf{q} - 2\mathbf{a} = (-1, 0, 1, 2)$. I due punti stanno su lati opposti di $H$, poiché $-2 < 0 < 8$.
:::

::: check chk:rn-hyperplanes
1. Dai un vettore normale e un punto dell'iperpiano $2x_1 - x_3 + x_4 = 4$ di $\mathbb{R}^4$.
2. Scrivi il piano per $(1, 0, 0)$, $(0, 1, 0)$ e $(0, 0, 1)$ con un'equazione normale e con due direzioni.
3. Trova la distanza da $(1, 1, 1)$ al piano $x + 2y + 2z = 6$, e il piede della perpendicolare.
:::
