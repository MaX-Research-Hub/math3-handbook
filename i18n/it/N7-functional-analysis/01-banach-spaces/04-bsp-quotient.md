---
title: Quozienti e complementi
source: content/N7-functional-analysis/01-banach-spaces/04-bsp-quotient.md
source_hash: "d5a0b913"
translator: agent
reviewed_by: ""
---

Nel piano con la norma $\lVert (a, b) \rVert_\infty = \max(|a|, |b|)$, sia $M$ la retta per $(1, 1)$. Le classi dello [[quotient-space|spazio quoziente]] $\mathbb{R}^2 / M$ sono le rette $a - b = c$ parallele a $M$. Quanto è «lunga» una di queste rette? Una risposta naturale è la sua distanza da $M$. La distanza da $(a, b)$ al punto $(t, t)$ è $\max(|a - t|, |b - t|)$, ed è minima per $t = (a + b)/2$, dove vale $|a - b|/2$. Quindi alla retta $a - b = c$ si assegna la lunghezza $|c|/2$. La @fig:bsp-quotient mostra queste rette. La classe di $(2, 0)$ è la retta $a - b = 2$, di lunghezza $1$. Il punto di questa retta più vicino a $0$, cioè di norma minima, è $(2, 0) - (1, 1) = (1, -1)$, un vertice della palla unitaria.

::: figure fig:bsp-quotient {fig=n7-bsp-quotient width=0.5}
La retta $M$ per $(1, 1)$ e il quadrato unitario della norma del massimo. Le rette $a - b = c$ per $c = \pm 1, \pm 2$ sono classi di $\mathbb{R}^2/M$, segnate con le loro norme quoziente $\frac12$ e $1$. La classe di $(2, 0)$ tocca il quadrato unitario nel vertice $(1, -1)$, quindi la sua norma è $1$.
:::

## La norma quoziente

::: definition def:bsp-quotient-norm (Norma quoziente)
Sia $M$ un sottospazio chiuso di uno spazio normato $X$, e sia $[x] = x + M$ la classe di $x$ nello spazio quoziente $X/M$ (@def:quo-quotient-space). La **norma quoziente** di $[x]$ è
$$ \lVert [x] \rVert = \inf_{m \in M} \lVert x - m \rVert , $$
cioè la distanza di $x$ da $M$. L'applicazione quoziente è $\pi \colon X \to X/M$, $\pi x = [x]$.
:::

::: lean def:bsp-quotient-norm
:::

L'estremo inferiore non dipende dalla scelta di $x$ nella sua classe, poiché $x + M = x' + M$ dà lo stesso insieme di differenze. È una norma. Per $\lambda \ne 0$, $\lVert \lambda x - m \rVert = |\lambda| \, \lVert x - m/\lambda \rVert$, e $m/\lambda$ percorre $M$ al variare di $m$. Per la disuguaglianza triangolare, $\lVert x + y - (m + m') \rVert \le \lVert x - m \rVert + \lVert y - m' \rVert$; prendi l'estremo inferiore rispetto a $m$ e poi rispetto a $m'$. Se $\lVert [x] \rVert = 0$, allora $x$ è limite di punti di $M$, quindi $x \in M$ perché $M$ è chiuso, e $[x] = 0$. È questo il passaggio che ha bisogno di $M$ chiuso. Ponendo $m = 0$ si ottiene $\lVert \pi x \rVert \le \lVert x \rVert$, quindi $\pi$ è limitata con $\lVert \pi \rVert \le 1$.

::: theorem thm:bsp-quotient-banach (Quozienti di spazi di Banach)
Sia $X$ uno spazio di Banach e sia $M$ un suo sottospazio chiuso. Allora $X/M$ con la norma quoziente è uno spazio di Banach.
:::

::: lean thm:bsp-quotient-banach
:::

La dimostrazione usa il criterio del @thm:nsp-absolute-series. Sia $\sum \lVert \xi_k \rVert$ convergente in $X/M$. Per la definizione di estremo inferiore, ogni classe $\xi_k$ ha un elemento $x_k$ con $\lVert x_k \rVert < \lVert \xi_k \rVert + 2^{-k}$. Allora $\sum x_k$ converge assolutamente in $X$, quindi ha una somma $x$. Poiché $\pi$ è lineare e limitata, $\sum \xi_k = \pi x$. L'@exr:bsp-quotient-proof chiede i dettagli.

::: example ex:bsp-quotient-c01 (Le funzioni modulo quelle nulle in $0$)
In $X = C[0, 1]$ sia $M = \{ f : f(0) = 0 \}$. È chiuso, poiché $|f(0)| \le \lVert f \rVert_\infty$. Per $g \in M$, $\lVert f - g \rVert_\infty \ge |f(0) - g(0)| = |f(0)|$, e $g = f - f(0)$ dà l'uguaglianza. Quindi $\lVert [f] \rVert = |f(0)|$, e l'applicazione $[f] \mapsto f(0)$ è una biiezione lineare da $X/M$ su $\mathbb{R}$ che conserva la norma.
:::

Per una retta $M$ per $0$ e un vettore $v$ in $\mathbb{R}^n$, la norma quoziente di $[x]$ è il valore minimo della funzione convessa $t \mapsto \lVert x - t v \rVert_p$. Se $|t| \, \lVert v \rVert > 2 \lVert x \rVert$, allora $\lVert x - t v \rVert > \lVert x \rVert$, il valore in $t = 0$. Quindi il valore minimo appartiene a $[-T, T]$ con $T = 2 \lVert x \rVert / \lVert v \rVert$, e una ricerca con la sezione aurea lo trova.

::: algorithm alg:bsp-quotient (La norma quoziente modulo una retta)
1. dati $x$, $v \ne 0$ in $\mathbb{R}^n$ e $p$; sia $g(t) = \lVert x - t v \rVert_p$
2. sia $T = 2 \lVert x \rVert_p / \lVert v \rVert_p$, $a = -T$, $b = T$ e $r = (\sqrt5 - 1)/2$
3. finché $b - a$ non è piccolo
4. | sia $c = b - r(b - a)$ e $d = a + r(b - a)$
5. | se $g(c) \le g(d)$, poni $b = d$; altrimenti poni $a = c$
6. restituisci $g((a + b)/2)$
:::

```go file=examples/N7/normspace/normspace.go region=quotient
T := 2 * PNorm(x, p) / PNorm(v, p)
a, b := -T, T
r := (math.Sqrt(5) - 1) / 2
for b-a > 1e-12*(1+T) {
    c, d := b-r*(b-a), a+r*(b-a)
    if g(c) <= g(d) {
        b = d
    } else {
        a = c
    }
}
return g((a + b) / 2)
```

Per $g$ convessa, se $g(c) \le g(d)$ allora un punto di minimo appartiene a $[a, d]$, quindi ogni passo ne conserva uno. I test trovano $1$, $\sqrt2$ e $2$ per la classe di $(2, 0)$ modulo la retta per $(1, 1)$, con $p = \infty$, $2$ e $1$.

## Sottospazi complementari

Nell'algebra lineare, ogni sottospazio $M$ ha un complemento $N$, con $M \cap N = \{0\}$ e $M + N = X$. In uno spazio di Banach vogliamo che anche $N$ sia chiuso.

::: definition def:bsp-complemented (Sottospazio complementato)
Un sottospazio chiuso $M$ di uno spazio di Banach $X$ è **complementato** se esiste un sottospazio chiuso $N$ con $M \cap N = \{0\}$ e $M + N = X$.
:::

::: lean def:bsp-complemented
:::

Un'applicazione lineare limitata $P \colon X \to X$ con $P^2 = P$ è una [[projection-operator|proiezione]] limitata. Se la sua immagine è $M$, allora $M$ è complementato. Infatti il nucleo $N$ di $P$ è chiuso, $x = Px + (x - Px)$ con $x - Px \in N$, e $x \in M \cap N$ dà $x = Px = 0$. La Sezione 5.6 dimostra il viceversa con il teorema del grafico chiuso.

L'applicazione $P f = f - f(0)$ è una proiezione limitata di $C[0, 1]$ sul sottospazio $M$ dell'@ex:bsp-quotient-c01, con le costanti come nucleo. Allo stesso modo $P x = x - (\lim x_n) \mathbf{1}$, con $\mathbf{1} = (1, 1, \ldots)$, proietta $c$ su $c_0$. In entrambi i casi $X/M$ ha dimensione $1$, e il caso generale va allo stesso modo.

::: proposition prop:bsp-finite-codim (Codimensione finita)
Sia $M$ un sottospazio chiuso di uno spazio di Banach $X$ con $X/M$ di dimensione finita $n$. Allora $M$ è complementato.
:::

::: proof
Scegli una base $\xi_1, \dots, \xi_n$ di $X/M$ e punti $x_k \in X$ con $\pi x_k = \xi_k$. Scrivi ogni $\xi \in X/M$ come $\xi = \sum_k c_k(\xi) \xi_k$. Le applicazioni coordinate $c_k$ sono lineari su uno spazio di dimensione finita, quindi sono limitate (@cor:nsp-finite-dim). Allora $Q x = \sum_k c_k(\pi x) \, x_k$ è un'applicazione lineare limitata con $\pi Q x = \pi x$. Poni $P = I - Q$. Allora $\pi P x = 0$, quindi $P x \in M$. Per $m \in M$, $\pi m = 0$ dà $Q m = 0$ e $P m = m$. Quindi $P$ è una proiezione limitata con immagine $M$.
:::

::: lean prop:bsp-finite-codim
:::

::: example ex:bsp-codim-two (Funzioni che si annullano a entrambi gli estremi)
In $X = C[0, 1]$ sia $M = \{ f : f(0) = f(1) = 0 \}$. L'applicazione $f \mapsto (f(0), f(1))$ è lineare da $X$ su $\mathbb{R}^2$ con nucleo $M$, quindi $X/M$ ha dimensione $2$. La dimostrazione precedente, con $x_1(t) = 1 - t$ e $x_2(t) = t$, dà $Q f(t) = f(0) (1 - t) + f(1) t$, la funzione affine con gli stessi estremi del grafico di $f$, e la proiezione $P f = f - Q f$ su $M$. Ogni valore $Q f(t)$ sta tra $f(0)$ e $f(1)$, quindi
$$ \lVert Q f \rVert_\infty = \max(|f(0)|, |f(1)|) \le \lVert f \rVert_\infty , \qquad \lVert P \rVert \le 2 . $$
Per $q(x) = 1 - 8x(1 - x)$ dell'@ex:bsp-quadratics, $Q q = 1$ e $P q(\frac12) = -2$, mentre $\lVert q \rVert_\infty = 1$. Quindi $\lVert P \rVert = 2$. Ogni $g \in M$ ha $\lVert f - g \rVert_\infty \ge |f(0)|$ e $\lVert f - g \rVert_\infty \ge |f(1)|$, e $g = P f$ dà $f - g = Q f$. Quindi la norma quoziente è $\lVert [f] \rVert = \max(|f(0)|, |f(1)|)$.
:::

Il Capitolo 4 dimostra che anche un sottospazio di dimensione finita è complementato. Non tutti i sottospazi chiusi lo sono: la Sezione 5.6 enuncia il teorema di Phillips, secondo cui $c_0$ non è complementato in $\ell^\infty$.

::: check chk:bsp-quotient
1. Nel piano con $\lVert \cdot \rVert_1$, trova la norma della classe di $(2, 0)$ modulo la retta per $(1, 1)$.
2. Dimostra che $P x = x - (\lim x_n) \mathbf{1}$ ha $\lVert P \rVert = 2$ su $c$.
3. Perché $M$ deve essere chiuso nella @def:bsp-quotient-norm?
:::
