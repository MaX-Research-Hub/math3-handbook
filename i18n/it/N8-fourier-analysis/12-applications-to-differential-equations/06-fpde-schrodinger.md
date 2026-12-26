---
title: L'equazione di Schrödinger libera
source: content/N8-fourier-analysis/12-applications-to-differential-equations/06-fpde-schrodinger.md
source_hash: "3329f589"
translator: agent
reviewed_by: ""
---

In meccanica quantistica una particella al tempo $t$ è descritta da una funzione complessa $u(\cdot, t)$. A meno di un fattore costante, $|u(x, t)|^2$ è la densità di probabilità di trovarla in $x$. In assenza di forze, e in unità opportune, soddisfa l'**equazione di Schrödinger libera**
$$ i u_t + \Delta u = 0 . $$ {#eq:fpde-schrodinger}
Per la tabella della @sec:fpde-examples il moltiplicatore è $h_t(\xi) = e^{-4\pi^2 i t |\xi|^2}$. È il fattore dell'equazione del calore al tempo immaginario $it$. Ora $|h_t| = 1$, e $t$ può essere negativo.

::: theorem thm:fpde-schrodinger (L'equazione di Schrödinger libera) {lean="none: Mathlib has no Schrödinger equation for tempered distributions"}
Sia $f \in \mathcal{S}'(\mathbb{R}^n)$.

1. Esiste una e una sola famiglia $u(t) \in \mathcal{S}'(\mathbb{R}^n)$, $t \in \mathbb{R}$, limitata su ogni intervallo $[-T, T]$, con $u'(t) = i \Delta u(t)$ e $u(0) = f$. È $u(t) = T_{h_t} f$.
2. Se $f \in \mathcal{S}(\mathbb{R}^n)$, allora $u(t) \in \mathcal{S}(\mathbb{R}^n)$, e $u$ è una soluzione dell'@eq:fpde-schrodinger con derivate di ogni ordine su $\mathbb{R}^n \times \mathbb{R}$.
3. Se $f \in H^s(\mathbb{R}^n)$, allora $\lVert u(t) \rVert_{H^s} = \lVert f \rVert_{H^s}$ per ogni $t$. In particolare $\lVert u(t) \rVert_2 = \lVert f \rVert_2$ per $f \in L^2(\mathbb{R}^n)$.
:::

::: proof
Ogni derivata di $h_t$ rispetto a $\xi$ è $h_t$ moltiplicata per un polinomio in $t$ e $\xi$. Quindi $h_t$ ha crescita temperata, con le stesse costanti per ogni $|t| \le T$, e $h_t \psi$ ha derivata $-4\pi^2 i |\xi|^2 h_t \psi$ in $\mathcal{S}(\mathbb{R}^n)$ rispetto a $t$. Come nella dimostrazione del @thm:fpde-wave questo dà l'esistenza e la parte 2.

Per l'unicità sia $u$ una famiglia di questo tipo, $\chi \in \mathcal{S}(\mathbb{R}^n)$ e $\varphi_t = h_{-t} \chi$, quindi $\varphi_t' = 4\pi^2 i |\xi|^2 \varphi_t$. Per il @lem:fpde-product la derivata di $\hat u(t)(\varphi_t)$ è $\hat u(t)(-4\pi^2 i |\xi|^2 \varphi_t + \varphi_t') = 0$. Quindi $\hat u(t)(h_{-t} \chi) = \hat f(\chi)$, e ponendo $\chi = h_t \psi$ ottieni $\hat u(t)(\psi) = \hat f(h_t \psi)$.

La parte 3 vale perché $|h_t \hat f| = |\hat f|$ nell'@eq:tdis-sobolev, e $H^0 = L^2$ con la stessa norma.
:::

L'operatore $T_{h_{-t}}$ annulla l'effetto di $T_{h_t}$. L'equazione del calore non può essere invertita in questo modo, come mostra l'@exr:fpde-backward.

## Il nucleo e il decadimento

Per l'equazione del calore a tempo complesso $z$ con $\operatorname{Re} z > 0$ sia
$$ g_z(x) = \frac{1}{(4\pi z)^{n/2}} \, e^{-|x|^2/(4z)} , \qquad (4\pi z)^{-n/2} = |4\pi z|^{-n/2} e^{-i n \arg(z)/2} , \quad |\arg z| < \frac\pi2 . $$

::: proposition prop:fpde-dispersion (Il nucleo e la stima dispersiva) {lean="none: Mathlib has no Schrödinger kernel and no dispersive bound"}
Sia $f \in L^1(\mathbb{R}^n)$ e $t \ne 0$. La soluzione $u(t)$ del @thm:fpde-schrodinger è la funzione
$$ u(x, t) = \frac{1}{(4\pi i t)^{n/2}} \int_{\mathbb{R}^n} e^{i|x - y|^2/(4t)} \, f(y) \, dy , \qquad \frac{1}{(4\pi i t)^{n/2}} = \frac{e^{-i\pi n \operatorname{sgn}(t)/4}}{(4\pi|t|)^{n/2}} , $$ {#eq:fpde-schrodinger-kernel}
e $|u(x, t)| \le (4\pi|t|)^{-n/2} \, \lVert f \rVert_1$ per ogni $x$.
:::

::: proof
Troviamo la trasformata di $g_z$ per $z$ complesso, e poi facciamo tendere $z = \varepsilon + it$ a $it$.

Per $z > 0$ vale $\hat g_z(\xi) = e^{-4\pi^2 z|\xi|^2}$, per l'@eq:fpde-heat-kernel. Per $\xi$ fissato entrambi i membri sono olomorfi in $z$ per $\operatorname{Re} z > 0$, il primo per derivazione sotto il segno di integrale. Quindi lì coincidono (@thm:cif-identity).

Sia $z = \varepsilon + it$ con $\varepsilon > 0$. La funzione $g_z * f$ ha trasformata $e^{-4\pi^2 (\varepsilon + it)|\xi|^2} \hat f(\xi)$. Per $\varepsilon \to 0$ questa tende a $h_t \hat f$ in ogni $\xi$, ed è in modulo al più $\lVert f \rVert_1$. Quindi tende a $h_t \hat f$ in $\mathcal{S}'(\mathbb{R}^n)$ per convergenza dominata, e $g_z * f \to u(t)$ in $\mathcal{S}'(\mathbb{R}^n)$.

Ora $|e^{-|x|^2/(4z)}| = e^{-\varepsilon|x|^2/(4|z|^2)} \le 1$, quindi $|g_z| \le (4\pi|z|)^{-n/2} \le (4\pi|t|)^{-n/2}$. Per $\varepsilon \to 0$ vale $\arg z \to \frac\pi2 \operatorname{sgn}(t)$. Per convergenza dominata $(g_z * f)(x)$ tende al secondo membro dell'@eq:fpde-schrodinger-kernel per ogni $x$, e tutte queste funzioni sono in modulo al più $(4\pi|t|)^{-n/2} \lVert f \rVert_1$. Quindi anche il limite in $\mathcal{S}'(\mathbb{R}^n)$ è questa funzione.
:::

Il nucleo ha valore assoluto costante, quindi non appartiene a $L^1(\mathbb{R}^n)$, e il @thm:ftr-convolution non vale per lui. Per $f \in L^1 \cap L^2$ l'integrale $\int |u|^2$ è costante, e $\sup |u|$ decade come $|t|^{-n/2}$. Quindi la soluzione deve allargarsi. Frequenze diverse si propagano a velocità diverse, e questo si chiama *dispersione*.

## Un pacchetto d'onda

::: example ex:fpde-packet (Un pacchetto d'onda gaussiano)
Sia $n = 1$ e $f(x) = e^{2\pi i k x} e^{-\pi x^2}$ con $k \in \mathbb{R}$, quindi $\hat f(\xi) = e^{-\pi(\xi - k)^2}$. Nella trasformata inversa di $h_t \hat f$ poni $\xi = k + \eta$ e $w = 1 + 4\pi i t$:
$$ u(x, t) = e^{2\pi i k x - 4\pi^2 i k^2 t} \int e^{-\pi w \eta^2 + 2\pi i \eta (x - 4\pi k t)} \, d\eta = e^{2\pi i k x - 4\pi^2 i k^2 t} \, \frac{1}{\sqrt w} \, e^{-\pi(x - 4\pi k t)^2 / w} . $$
Qui $\sqrt w$ ha parte reale positiva, e abbiamo usato la trasformata di $g_z$ con $z = \frac{w}{4\pi}$. Poiché $|w|^2 = 1 + 16\pi^2 t^2$ e $\operatorname{Re} \frac1w = |w|^{-2}$,
$$ |u(x, t)|^2 = \frac{1}{\sqrt{1 + 16\pi^2 t^2}} \, \exp\Big( -\frac{2\pi (x - 4\pi k t)^2}{1 + 16\pi^2 t^2} \Big) . $$
Il centro si muove con velocità $4\pi k$, e la larghezza cresce di un fattore $\sqrt{1 + 16\pi^2 t^2}$. L'area sotto $|u|^2$ è $\frac{1}{\sqrt2}$ a ogni istante (@fig:fpde-schrodinger).
:::

::: figure fig:fpde-schrodinger {fig=n8-fpde-schrodinger width=0.9}
La densità $|u(x, t)|^2$ del pacchetto d'onda con $k = 1$ per $t = 0$, $0.1$ e $0.25$. I centri sono $0$, $1.257$ e $3.142$, e le altezze $1$, $0.623$ e $0.303$. La curva tratteggiata è la parte reale di $u(x, 0)$.
:::

::: algorithm alg:fpde-schrodinger (L'equazione di Schrödinger libera su un intervallo grande)
1. in ingresso campioni complessi $f_j$ su $[-\frac L2, \frac L2)$ come nell'@alg:fpde-heat, e un tempo $t$
2. $c \leftarrow$ la trasformata rapida di $f$
3. Per ogni $k$ con la sua frequenza $\xi$: $c_k \leftarrow e^{-4\pi^2 i t \xi^2} c_k$
4. Restituisci la trasformata rapida inversa di $c$, e confrontane la norma $L^2$ con quella di $f$
:::

```go file=examples/N8/pde/pde.go region=schrodinger
c := Forward(f)
for k := range c {
    xi := Freq(k, len(c), length)
    c[k] *= cmplx.Exp(complex(0, -4*math.Pi*math.Pi*t*xi*xi))
}
u := Backward(c)
```

Nei nostri test la norma $\big( \frac LN \sum_j |u_j|^2 \big)^{1/2} = 2^{-1/4}$ del pacchetto resta costante per $12$ cifre.

::: check chk:fpde-schrodinger
1. Sia $f(x) = e^{2\pi i k x}$ sulla retta, una funzione in $\mathcal{S}'(\mathbb{R})$. Trova $u(x, t)$ e la sua velocità. Confrontala con la velocità del pacchetto.
2. Sia $u$ una soluzione dell'@eq:fpde-schrodinger. Quale equazione soddisfa $\overline{u(x, -t)}$?
3. La soluzione per un dato $f \in \mathcal{S}(\mathbb{R}^n)$, $f \ne 0$, può tendere a $0$ in $L^2$ per $t \to \infty$?
:::
