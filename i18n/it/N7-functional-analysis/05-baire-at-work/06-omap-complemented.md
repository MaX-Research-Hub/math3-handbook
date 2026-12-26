---
title: Sottospazi complementati
source: content/N7-functional-analysis/05-baire-at-work/06-omap-complemented.md
source_hash: "b3c7c598"
translator: agent
reviewed_by: ""
---

Il Capitolo 1 ha mostrato che l'immagine di una proiezione limitata è un sottospazio complementato (@def:bsp-complemented), e ha promesso il viceversa. Il teorema del grafico chiuso lo dimostra.

::: theorem thm:omap-complemented (Sottospazi complementati e proiezioni)
Sia $X$ uno spazio di Banach.

1. Sia $P \colon X \to X$ lineare con $P^2 = P$. Se l'immagine e il nucleo di $P$ sono chiusi, allora $P$ è limitata.
2. Un sottospazio chiuso $M$ di $X$ è complementato esattamente quando è l'immagine di una proiezione limitata.
:::

::: proof
1. Sia $M$ l'immagine e $N$ il nucleo di $P$. Ogni $x$ si scrive come $P x + (x - P x)$ con $P x \in M$ e $x - P x \in N$. Siano $x_k \to x$ e $P x_k \to y$. Allora $y \in M$, poiché $M$ è chiuso, e $x_k - P x_k \to x - y$ sta in $N$, poiché $N$ è chiuso. Dunque $P x = P y + P(x - y) = y$. Il grafico di $P$ è chiuso, e il @thm:omap-closed-graph mostra che $P$ è limitata.
2. Il Capitolo 1 ha dimostrato che l'immagine di una proiezione limitata è complementata. Viceversa, sia $X = M + N$ con $N$ chiuso e $M \cap N = \{0\}$. Ogni $x$ si scrive come $m + n$ in un solo modo, e $P(m + n) = m$ è una proiezione lineare con immagine $M$ e nucleo $N$. Per la parte 1 è limitata.
:::

::: lean thm:omap-complemented
:::

Nella parte 1 serve che il nucleo sia chiuso. Sia $X$ uno spazio di Banach di dimensione infinita, sia $\varphi$ un funzionale lineare non limitato su $X$ come nell'@exr:bop-unbounded-functional, e scegli $x_0$ con $\varphi(x_0) = 1$. Allora $P x = \varphi(x) x_0$ soddisfa $P^2 x = \varphi(x) \varphi(x_0) x_0 = P x$, e la sua immagine è la retta chiusa per $x_0$. Il suo nucleo è il nucleo di $\varphi$, che non è chiuso. Inoltre $P$ non è limitata, poiché $\lVert P x \rVert = |\varphi(x)| \, \lVert x_0 \rVert$.

La norma della proiezione dipende dall'angolo tra $M$ e $N$. Sia $M$ il primo asse di $\mathbb{R}^2$ con la norma euclidea, e $N$ la retta che forma con $M$ un angolo di $30^\circ$. La proiezione su $M$ lungo $N$ è $P(x, y) = (x - \sqrt{3} \, y, 0)$. Per la disuguaglianza di Cauchy-Schwarz, $|x - \sqrt3 \, y| \le 2 \lVert (x, y) \rVert$, con uguaglianza per $v = (\frac12, -\frac{\sqrt3}{2})$. Dunque $\lVert P \rVert = 2$, come mostra la @fig:omap-projection. Un angolo minore dà una norma maggiore, e quando l'angolo tende a $0$ la norma tende a infinito.

::: figure fig:omap-projection {fig=n7-omap-projection width=0.55}
La proiezione $P$ di $\mathbb{R}^2$ sulla retta $M$ lungo la retta $N$ che forma con $M$ un angolo di $30^\circ$. Il vettore unitario $v$ va in $P v = (2, 0)$, quindi $\lVert P \rVert = 2$.
:::

Per un esempio in uno spazio di Banach, siano $M$ e $N$ le funzioni pari e le funzioni dispari in $C[-1, 1]$. Entrambi sono chiusi, $M \cap N = \{0\}$, e $f(x) = \frac12 \big( f(x) + f(-x) \big) + \frac12 \big( f(x) - f(-x) \big)$. La proiezione su $M$ lungo $N$ ha norma $1$, poiché $\frac12 |f(x) + f(-x)| \le \lVert f \rVert_\infty$, con uguaglianza per $f = 1$.

In uno spazio di Hilbert ogni sottospazio chiuso $M$ è complementato, tramite la proiezione ortogonale $P_M$ della @prop:hilb-projection-operator, con complementare $M^\perp$ e $\lVert P_M \rVert = 1$. Viceversa, una proiezione $P$ su uno spazio di Hilbert con $\lVert P \rVert \le 1$ è ortogonale. Sia $m$ nella sua immagine e $n$ nel suo nucleo. Per ogni reale $t$, $P(m + t n) = m$, quindi
$$ \lVert m \rVert^2 \le \lVert m + t n \rVert^2 = \lVert m \rVert^2 + 2 t \langle m, n \rangle + t^2 \lVert n \rVert^2 . $$
Questo polinomio di secondo grado in $t$ ha il minimo in $t = 0$, quindi la sua derivata $2 \langle m, n \rangle$ in $0$ è uguale a $0$.

In uno spazio di Banach ogni sottospazio di dimensione finita è complementato (@prop:hahn-finite-complemented), e lo è anche ogni sottospazio chiuso di codimensione finita (@prop:bsp-finite-codim). Il Capitolo 1 ha proiettato $c$ su $c_0$. Nello spazio più grande $\ell^\infty$ nessuna proiezione su $c_0$ è limitata. Phillips dimostrò questo risultato nel 1940: $c_0$ non è complementato in $\ell^\infty$ [@phillips1940]. Omettiamo la dimostrazione, che si trova in [@albiackalton2016, Capitolo 2].

## Tutti i complementari sono isomorfi

Un sottospazio chiuso può avere molti complementari chiusi, ma il teorema dell'inverso limitato mostra che sono tutti isomorfi. Sia $X = M + N$ con $M$ e $N$ chiusi e $M \cap N = \{0\}$. L'applicazione $J n = [n]$ da $N$ al quoziente $X / M$ è lineare e limitata, con $\lVert [n] \rVert \le \lVert n \rVert$. È iniettiva, poiché $[n] = 0$ significa $n \in M \cap N$. È suriettiva, poiché $[m + n] = [n]$. Sia $N$ sia $X / M$ sono spazi di Banach (@thm:bsp-quotient-banach), quindi $J$ è un isomorfismo per il @thm:omap-bounded-inverse. Dunque ogni complementare chiuso di $M$ è isomorfo a $X / M$. Nell'esempio della @fig:omap-projection, la norma di $[n]$ è la distanza da $n$ a $M$, e $\lVert J^{-1} \rVert = 2$, la norma di $P$.

::: check chk:omap-complemented
1. In $\mathbb{R}^2$ con la norma $\lVert \cdot \rVert_\infty$, trova la norma della proiezione sul primo asse lungo la retta $y = 2 x$.
2. Sia $P$ una proiezione limitata. Dimostra che $I - P$ è una proiezione limitata la cui immagine è il nucleo di $P$.
3. Dove si usa, nella dimostrazione della parte 1 del @thm:omap-complemented, che $X$ è completo?
:::
