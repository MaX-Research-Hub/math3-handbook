---
title: Operatori autoaggiunti e normali
source: content/N7-functional-analysis/08-spectrum/06-sptr-self-adjoint.md
source_hash: "8080392d"
translator: agent
reviewed_by: ""
---

In A2 una matrice autoaggiunta ha autovalori reali (@thm:cip-self-adjoint-real) e una matrice normale è diagonale in una base ortonormale. Su uno spazio di Hilbert il primo fatto vale per lo spettro, e due conseguenze del secondo valgono per gli operatori normali. In questa sezione $H \ne \{0\}$ è uno spazio di Hilbert complesso e $T \in B(H)$. Come in A2, $T$ è [[self-adjoint-operator|autoaggiunto]] se $T^* = T$, e [[normal-operator|normale]] se $T^* T = T T^*$.

## L'insieme numerico

I valori di $\langle x, T x \rangle$ sui vettori unitari localizzano lo spettro, così come localizzano gli autovalori di una matrice in A2.

::: definition def:sptr-numerical-range (Insieme numerico)
L'**insieme numerico dell'operatore** $T$ è l'insieme
$$ W(T) = \{ \langle x, T x \rangle : x \in H, \ \lVert x \rVert = 1 \} . $$
:::

::: lean def:sptr-numerical-range
:::

Per la disuguaglianza di Cauchy-Schwarz, $W(T)$ è contenuto nel disco chiuso di raggio $\lVert T \rVert$. Ogni autovalore $z$ appartiene a $W(T)$: per un autovettore unitario $x$, $\langle x, T x \rangle = z$. Se $T$ è autoaggiunto, allora $\langle x, T x \rangle = \langle T x, x \rangle$, che è il coniugato di $\langle x, T x \rangle$. Quindi $W(T)$ è reale.

Toeplitz e Hausdorff dimostrarono che $W(T)$ è convesso. Per le matrici questo è l'@exr:cip-numerical-range, e l'@exr:sptr-toeplitz-hausdorff lo estende agli operatori limitati. Per una matrice $2 \times 2$, $W(A)$ è un'ellisse piena con gli autovalori come fuochi (@exr:spec-numerical-range-normal). La @fig:sptr-numerical-range la mostra per
$$ A = \begin{pmatrix} i & 2 \\ 0 & 1 \end{pmatrix} , $$
con i fuochi $i$ e $1$. L'elemento $2$ sopra la diagonale è la lunghezza dell'asse minore. Per una matrice normale $2 \times 2$ l'ellisse è degenere e $W(A)$ è il segmento tra gli autovalori. Per una qualsiasi matrice normale, $W(A)$ è l'inviluppo convesso degli autovalori, poiché $\langle x, A x \rangle = \sum_j \lambda_j |y_j|^2$ nelle coordinate $y_j$ di $x$ in una base ortonormale di autovettori.

::: figure fig:sptr-numerical-range {fig=n7-sptr-numerical-range width=0.55}
L'insieme numerico della matrice triangolare superiore $A$ con diagonale $i$, $1$ e l'elemento $2$ sopra di essa: un'ellisse piena con i fuochi $i$ e $1$ (punti) e asse minore $2$. I punti sul bordo (cerchietti) vengono dall'@alg:sptr-numerical-range con $24$ angoli.
:::

Il bordo di $W(A)$ viene da matrici hermitiane. Per un angolo $t$, sia $G_t = \frac12 (e^{-it} A + e^{it} A^*)$, che è autoaggiunta. Allora $\operatorname{Re} (e^{-it} \langle x, A x \rangle) = \langle x, G_t x \rangle$. Per il [[rayleigh-quotient|quoziente di Rayleigh]] di A1, il valore massimo di $\langle x, G_t x \rangle$ sui vettori unitari è il più grande autovalore $\mu_t$ di $G_t$, raggiunto in un autovettore $x_t$. Quindi $W(A)$ è contenuto nel semipiano $\operatorname{Re} (e^{-it} w) \le \mu_t$, e il punto $\langle x_t, A x_t \rangle$ sta sul suo bordo.

::: algorithm alg:sptr-numerical-range (Il bordo dell'insieme numerico)
1. in ingresso una matrice $n \times n$ complessa $A$ e un numero $m$ di angoli
2. per $k = 0, \dots, m - 1$: poni $t = 2 \pi k/m$ e $G_t = \frac12 (e^{-it} A + e^{it} A^*)$
3. trova un autovettore unitario $x$ del più grande autovalore di $G_t$, con il metodo delle potenze su $G_t + c I$, dove $c$ è la norma di Frobenius di $G_t$
4. restituisci $p_k = \langle x, A x \rangle$
:::

```go file=examples/N7/spectrum/spectrum.go region=numerical-range
p := make([]complex128, m)
for k := 0; k < m; k++ {
    t := 2 * math.Pi * float64(k) / float64(m)
    h := rotatedHermitian(a, t)
    x := topVector(h, frobenius(h))
    p[k] = inner(x, apply(a, x))
}
```

La traslazione $c I$ rende $\ge 0$ tutti gli autovalori di $G_t + c I$, e così il metodo delle potenze trova il più grande. Per il blocco di Jordan con le righe $(0, 1)$ e $(0, 0)$, i punti $p_k$ hanno modulo $\frac12$ a meno degli arrotondamenti.

## Operatori autoaggiunti

::: theorem thm:sptr-self-adjoint (Lo spettro di un operatore autoaggiunto)
Sia $T \in B(H)$ autoaggiunto e poni
$$ a = \inf \{ \langle x, T x \rangle : \lVert x \rVert = 1 \} , \qquad b = \sup \{ \langle x, T x \rangle : \lVert x \rVert = 1 \} . $$
Allora $\sigma(T) \subseteq [a, b]$, e sia $a$ che $b$ appartengono a $\sigma(T)$. In particolare, $\sigma(T)$ è reale.
:::

::: lean thm:sptr-self-adjoint
:::

L'@exr:sptr-self-adjoint dà la dimostrazione, con la stima $\lVert (z - T) x \rVert \ge \operatorname{dist}(z, [a, b]) \, \lVert x \rVert$.

Per una matrice simmetrica $2 \times 2$ i numeri $a$ e $b$ sono i due autovalori. La @fig:sptr-self-adjoint mostra la matrice con le righe $(2, 1)$ e $(1, 0)$. Sul vettore unitario $x = (\cos\theta, \sin\theta)$,
$$ \langle x, T x \rangle = 2 \cos^2\theta + 2 \sin\theta \cos\theta = 1 + \cos 2\theta + \sin 2\theta = 1 + \sqrt2 \, \sin \Big( 2\theta + \frac{\pi}{4} \Big) . $$
Quindi $a = 1 - \sqrt2$ e $b = 1 + \sqrt2$, le radici di $\lambda^2 - 2\lambda - 1 = 0$.

::: figure fig:sptr-self-adjoint {fig=n7-sptr-self-adjoint width=0.8}
I valori $\langle x, T x \rangle$ della matrice simmetrica con le righe $(2, 1)$ e $(1, 0)$ sui vettori unitari $x = (\cos\theta, \sin\theta)$, per $0 \le \theta \le \pi$. Le linee tratteggiate sono il valore minimo $a$ e il valore massimo $b$, e i punti segnano gli angoli in cui sono raggiunti.
:::

La moltiplicazione $M$ è autoaggiunta, e $\langle f, M f \rangle = \int_0^1 x |f(x)|^2 \, dx$ appartiene a $[0, 1]$ per $\lVert f \rVert = 1$. Quindi $\sigma(M) \subseteq [0, 1]$ per il @thm:sptr-self-adjoint. Gli autovettori approssimati della @fig:sptr-approximate, spostati a un qualsiasi $z \in [0, 1]$, danno l'altra inclusione. Quindi $\sigma(M) = [0, 1]$ di nuovo, e questa volta senza calcolare inversi.

::: proposition prop:sptr-numerical-norm (La norma dall'insieme numerico)
Sia $T \in B(H)$ autoaggiunto. Allora $\lVert T \rVert = \sup \{ |\langle x, T x \rangle| : \lVert x \rVert = 1 \}$.
:::

::: proof
Sia $c$ l'estremo superiore. Allora $c \le \lVert T \rVert$ per la disuguaglianza di Cauchy-Schwarz, e $|\langle u, T u \rangle| \le c \lVert u \rVert^2$ per ogni $u$. Siano $x$ e $y$ vettori unitari. Poiché $\langle x, T y \rangle = \langle T x, y \rangle$ è il coniugato di $\langle y, T x \rangle$,
$$ \langle x + y, T (x + y) \rangle - \langle x - y, T (x - y) \rangle = 2 \langle y, T x \rangle + 2 \langle x, T y \rangle = 4 \operatorname{Re} \langle y, T x \rangle . $$
Per la legge del parallelogramma il primo membro ha modulo al più $c (\lVert x + y \rVert^2 + \lVert x - y \rVert^2) = 4 c$. Se $T x \ne 0$, poni $y = T x/\lVert T x \rVert$. Allora $\operatorname{Re} \langle y, T x \rangle = \lVert T x \rVert \le c$. Quindi $\lVert T \rVert \le c$.
:::

::: lean prop:sptr-numerical-norm
:::

## Operatori normali

Un operatore autoaggiunto è normale, e lo è anche un operatore unitario, con $U^* U = U U^* = I$. Un operatore normale condivide due fatti con una matrice normale.

::: theorem thm:sptr-normal-radius (Operatori normali)
Sia $T \in B(H)$ normale.

1. $\lVert T x \rVert = \lVert T^* x \rVert$ per ogni $x \in H$, e $\ker (z - T) = \ker (\overline{z} - T^*)$ per ogni $z \in \mathbb{C}$.
2. $T$ non ha spettro residuo.
3. $\lVert T^2 \rVert = \lVert T \rVert^2$, e $r(T) = \lVert T \rVert$.
:::

::: proof
Per la parte 1, $\lVert T x \rVert^2 = \langle T x, T x \rangle = \langle x, T^* T x \rangle = \langle x, T T^* x \rangle = \lVert T^* x \rVert^2$. L'operatore $z - T$ ha aggiunto $\overline{z} - T^*$, ed è normale, poiché i due prodotti di $z - T$ e $\overline{z} - T^*$ danno entrambi $|z|^2 - \overline{z} T - z T^* + T^* T$. Quindi $\lVert (z - T) x \rVert = \lVert (\overline{z} - T^*) x \rVert$, e i due nuclei coincidono.

Per la parte 2, sia $z - T$ iniettivo. Per la parte 1, $\overline{z} - T^*$ è iniettivo, quindi l'immagine di $z - T$ è densa per la @prop:sptr-kernel-range. Dunque $z \notin \sigma_r(T)$.

Per la parte 3, applica la parte 1 al vettore $T x$: $\lVert T^2 x \rVert = \lVert T^* T x \rVert$. Quindi $\lVert T^2 \rVert = \lVert T^* T \rVert = \lVert T \rVert^2$ per il @thm:sptr-adjoint. Ogni potenza di $T$ è normale, quindi per induzione $\lVert T^{2^k} \rVert = \lVert T \rVert^{2^k}$. Lungo le potenze $n = 2^k$, la formula di Gelfand (@thm:sptr-gelfand) dà $r(T) = \lVert T \rVert$.
:::

::: lean thm:sptr-normal-radius
:::

Per l'operatore autoaggiunto $M$, questo dà $r(M) = \lVert M \rVert = 1$. Per $V$ dà un test: $r(V) = 0 < 2/\pi = \lVert V \rVert$, quindi $V$ non è normale. Anche lo shift a destra non è normale, poiché $S^* S = I$ e $S S^* \ne I$, e infatti ha uno spettro residuo.

::: check chk:sptr-self-adjoint
1. Trova $W(T)$ per la matrice diagonale con elementi $1$ e $i$.
2. Sia $T = S + S^*$ su $\ell^2$. Dimostra che $T$ è autoaggiunto e che $\sigma(T) \subseteq [-2, 2]$.
3. Trova $a$ e $b$ del @thm:sptr-self-adjoint per $T = M^2$.
:::
