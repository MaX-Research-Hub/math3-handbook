---
title: Il teorema del campionamento
source: content/N8-fourier-analysis/07-poisson-summation/06-psum-sampling.md
source_hash: "83cba95f"
translator: agent
reviewed_by: ""
---

Un microfono produce una funzione del tempo, e un computer memorizza un elenco di numeri. Quando l'elenco determina la funzione? L'orecchio umano non sente le frequenze sopra i $20000$ hertz circa. Questo basta: una funzione le cui frequenze sono limitate è determinata dai suoi valori in punti abbastanza vicini tra loro.

## Funzioni a banda limitata

In questa sezione $f \in L^2(\mathbb{R})$, e $\hat f$ è la sua trasformata $\mathcal{F} f$ (@def:plch-transform-l2). Per il @thm:plch-plancherel $\lVert \hat f \rVert_2 = \lVert f \rVert_2$, e $\hat f$ coincide con l'integrale quando $f \in L^1 \cap L^2$.

::: definition def:psum-band-limited (Funzione a banda limitata)
Sia $W > 0$. Una funzione $f \in L^2(\mathbb{R})$ è **a banda limitata** a $[-\frac W2, \frac W2]$ se $\hat f(\xi) = 0$ per quasi ogni $\xi$ con $|\xi| > \frac W2$. La **frequenza di Nyquist** di $f$ è il più piccolo $W \ge 0$ con questa proprietà.
:::

::: lean def:psum-band-limited
:::

La frequenza di Nyquist è il doppio della frequenza più alta in $f$, e conta i campioni per unità di tempo. Usiamo lo stesso termine per una somma finita di onde $\cos 2\pi\nu x$ e $\sin 2\pi\nu x$. Una somma di questo tipo non sta in $L^2(\mathbb{R})$, ma le sue frequenze si possono leggere, e la sua frequenza di Nyquist è il doppio della più grande.

Una funzione a banda limitata è liscia, a meno di una modifica su un insieme di misura nulla. Per la disuguaglianza di Cauchy-Schwarz $\int |\hat f| \le \sqrt W \, \lVert \hat f \rVert_2$, quindi $\hat f$ è integrabile. Per il @thm:plch-plancherel la trasformata inversa è allora data dall'integrale, e
$$ f(x) = \int_{-W/2}^{W/2} \hat f(\xi) \, e^{2\pi i x\xi} \, d\xi $$ {#eq:psum-band-inverse}
per quasi ogni $x$. Il secondo membro è continuo in $x$, e d'ora in poi $f$ è sempre questa funzione continua. Allora i suoi valori nei singoli punti hanno un significato, e
$$ |f(x)| \le \sqrt W \, \lVert f \rVert_2 \qquad (x \in \mathbb{R}) . $$ {#eq:psum-band-sup}
Nessuna funzione diversa da $0$ è insieme a banda limitata e nulla fuori da un intervallo limitato. L'integrale dell'@eq:psum-band-inverse definisce una funzione intera di $x \in \mathbb{C}$, che non può annullarsi su un intervallo (@thm:cif-identity).

## Il teorema

Scrivi
$$ \operatorname{sinc}(u) = \frac{\sin \pi u}{\pi u}, \qquad \operatorname{sinc}(0) = 1 . $$
Vale $1$ in $0$ e $0$ in ogni altro intero. Per l'@ex:ftr-four e il @thm:plch-plancherel, $\operatorname{sinc}$ ha trasformata $\mathbf{1}_{[-1/2, 1/2]}$ in $L^2(\mathbb{R})$.

::: theorem thm:psum-sampling (Teorema del campionamento) {lean="none: Mathlib has no band-limited functions and no sampling theorem"}
Sia $f \in L^2(\mathbb{R})$ a banda limitata a $[-\frac W2, \frac W2]$ e continua. Allora
$$ f(x) = \sum_{n \in \mathbb{Z}} f\Big( \frac nW \Big) \operatorname{sinc}(Wx - n) \qquad (x \in \mathbb{R}) . $$ {#eq:psum-sampling}
La serie converge assolutamente in ogni $x$, e le sue somme parziali con $|n| \le N$ convergono a $f$ uniformemente su $\mathbb{R}$ e in $L^2(\mathbb{R})$. Inoltre
$$ \sum_{n \in \mathbb{Z}} \Big| f\Big( \frac nW \Big) \Big|^2 = W \int_{-\infty}^{\infty} |f(x)|^2 \, dx . $$ {#eq:psum-sampling-energy}
:::

::: proof
Sia $B = [-\frac W2, \frac W2]$ ed $e_n(\xi) = e^{-2\pi i n\xi/W}$ per $n \in \mathbb{Z}$. Per il @thm:hilb-trig-complete e un cambio di scala, le funzioni $W^{-1/2} e_n$ formano un sistema ortonormale completo in $L^2(B)$. Per l'@eq:psum-band-inverse,
$$ \int_B \hat f(\xi) \, \overline{e_n(\xi)} \, d\xi = \int_B \hat f(\xi) e^{2\pi i n\xi/W} \, d\xi = f\Big( \frac nW \Big) . $$
Quindi la serie di Fourier di $\hat f$ su $B$ è
$$ \hat f = \frac1W \sum_{n \in \mathbb{Z}} f\Big( \frac nW \Big) e_n \quad \text{in } L^2(B) , $$ {#eq:psum-band-series}
e l'identità di Parseval (@thm:hilb-parseval) dà $\lVert \hat f \rVert_2^2 = \frac1W \sum_n |f(\frac nW)|^2$. Con $\lVert \hat f \rVert_2 = \lVert f \rVert_2$ questa è l'@eq:psum-sampling-energy.

La trasformata inversa di $\frac1W e_n \mathbf{1}_B$ è $\frac1W \int_B e^{2\pi i (x - n/W) \xi} \, d\xi = \operatorname{sinc}(Wx - n)$. Sia $f_N$ la somma parziale dell'@eq:psum-sampling con $|n| \le N$. Allora $\hat f_N$ è la somma parziale dell'@eq:psum-band-series su $B$, e $0$ fuori da $B$. Quindi $f - f_N$ è a banda limitata a $B$ e continua, e $\lVert f - f_N \rVert_2 = \lVert \hat f - \hat f_N \rVert_2 \to 0$. Per l'@eq:psum-band-sup, $\sup_x |f(x) - f_N(x)| \le \sqrt W \, \lVert f - f_N \rVert_2 \to 0$.

Per la convergenza assoluta, fissa $x$. Il numero $\operatorname{sinc}(Wx - n)$ è $\frac{1}{W}\int_B e^{2\pi i x\xi} e_n(\xi) \, d\xi$, un coefficiente di una funzione di modulo $1$ su $B$. L'identità di Parseval dà
$$ \sum_{n \in \mathbb{Z}} \operatorname{sinc}(Wx - n)^2 = 1 . $$ {#eq:psum-sinc-squares}
Con l'@eq:psum-sampling-energy e la disuguaglianza di Cauchy-Schwarz, $\sum_n |f(\frac nW) \operatorname{sinc}(Wx - n)| < \infty$.
:::

L'identità nell'@eq:psum-sampling è il **teorema del campionamento**. Dice che $W$ campioni per unità di tempo bastano. Nella @fig:psum-sampling ogni termine è una copia di $\operatorname{sinc}$, riscalata in modo da passare per un campione, ed è $0$ in tutti gli altri punti di campionamento.

::: figure fig:psum-sampling {fig=n8-psum-sampling width=0.9}
Una funzione $f$ (linea continua) a banda limitata a $[-\frac12, \frac12]$, quindi $W = 1$, con i suoi campioni negli interi. Gli unici campioni non nulli sono $f(-1) = 0.5$, $f(0) = 1$, $f(1) = -0.6$ e $f(2) = 0.8$. Le linee tratteggiate sono i termini $f(n) \operatorname{sinc}(x - n)$ per $n = 0, 1, 2$.
:::

## Calcolo con un numero finito di campioni

In pratica fermi la somma a $|n| \le N$. Per l'@eq:psum-sinc-squares e la disuguaglianza di Cauchy-Schwarz, l'errore in ogni $x$ soddisfa
$$ |f(x) - f_N(x)| \le \Big( \sum_{|n| > N} \Big| f\Big( \frac nW \Big) \Big|^2 \Big)^{1/2} . $$ {#eq:psum-truncation}

::: algorithm alg:psum-sampling (Ricostruzione dai campioni)
1. in ingresso $W$, i campioni $a_n = f(\frac nW)$ per $|n| \le N$, e un punto $x$.
2. Calcola $u = Wx$. Se $u$ è un intero con $|u| \le N$, restituisci $a_u$.
3. Somma i numeri $a_n \operatorname{sinc}(u - n)$ per $|n| \le N$.
4. Restituisci la somma, con un errore che è al più quello dell'@eq:psum-truncation.
:::

```go file=examples/N8/poisson/poisson.go region=sampling
N := len(a) / 2
u := W * x
if u == math.Trunc(u) && math.Abs(u) <= float64(N) {
    return a[int(u)+N]
}
s := 0.0
for n := -N; n <= N; n++ {
    s += a[n+N] * Sinc(u-float64(n))
}
return s
```

::: example ex:psum-sampling
Sia $f(x) = \frac12 \operatorname{sinc}(\frac x2)^2$. Il triangolo $\Lambda$ e $\operatorname{sinc}^2$ sono trasformate l'una dell'altra, quindi $\hat f(\xi) = \Lambda(2\xi)$. Quindi $\hat f$ è $0$ per $|\xi| > \frac12$, e $W = 1$. I campioni sono $f(0) = \frac12$, $f(n) = \frac{2}{\pi^2 n^2}$ per $n$ dispari, e $0$ per gli altri $n$ pari. In $x = \frac12$ i termini con $n = 0, 1, -1$ danno $0.318310 + 0.129006 - 0.043002 = 0.404314$, mentre $f(\frac12) = \frac{4}{\pi^2} = 0.405285$. L'errore è $0.00097$, e la maggiorazione dell'@eq:psum-truncation è $0.0347$. Per $N = 9$ l'errore è $1.1 \cdot 10^{-5}$.
:::

La @fig:psum-truncation mostra che l'errore diminuisce lentamente quando i campioni diminuiscono lentamente. Se $W$ è maggiore della frequenza di Nyquist, il vuoto nello spettro permette di usare un nucleo che decade più in fretta di $\operatorname{sinc}$ (@exr:psum-oversampling).

::: figure fig:psum-truncation {fig=n8-psum-truncation width=0.85}
L'errore massimo $|f(x) - f_N(x)|$ su una griglia di passo $0.05$ (punti) e la maggiorazione dell'@eq:psum-truncation (linee) in funzione di $N$, su scale logaritmiche, con $W = 1$. Coppia superiore: $f(x) = \operatorname{sinc}(x - \frac12)$, i cui campioni decrescono come $\frac1n$. Coppia inferiore: $f(x) = \frac12 \operatorname{sinc}(\frac x2)^2$, i cui campioni decrescono come $\frac{1}{n^2}$. Le maggiorazioni decrescono come $N^{-1/2}$ e $N^{-3/2}$.
:::

## Quando i campioni sono troppo pochi

Quando $f$ non è a banda limitata, o $W$ è troppo piccolo, la formula di somma di Poisson dice che cosa contengono i campioni.

::: corollary cor:psum-aliasing (Piegamento delle frequenze) {lean="none: Mathlib has Poisson summation for Schwartz functions but not under the decay hypotheses of the book"}
La funzione $f$ soddisfi le ipotesi del @thm:psum-poisson, e sia $W > 0$. Allora per ogni $\xi$ reale
$$ \sum_{k \in \mathbb{Z}} \hat f(\xi + kW) = \frac1W \sum_{n \in \mathbb{Z}} f\Big( \frac nW \Big) e^{-2\pi i n\xi/W} . $$ {#eq:psum-folding}
La serie di campionamento $Sf(x) = \sum_n f(\frac nW) \operatorname{sinc}(Wx - n)$ soddisfa
$$ |f(x) - Sf(x)| \le 2 \int_{|\xi| > W/2} |\hat f(\xi)| \, d\xi \qquad (x \in \mathbb{R}) . $$ {#eq:psum-aliasing-bound}
:::

::: proof
Fissa $\xi$ e sia $g(x) = \frac1W f(\frac xW) e^{-2\pi i \xi x/W}$. Per la @prop:ftr-rules, $\hat g(\eta) = \hat f(W\eta + \xi)$. Entrambe le funzioni soddisfano maggiorazioni come quelle dell'@eq:psum-decay, quindi l'@eq:psum-poisson-zero vale per $g$. Questa è l'@eq:psum-folding.

Entrambe le serie nell'@eq:psum-folding convergono uniformemente per $\xi \in B = [-\frac W2, \frac W2]$. Moltiplica per $e^{2\pi i x\xi}$ e integra su $B$. Il secondo membro dà $Sf(x)$, per l'integrale di $\operatorname{sinc}$ nell'ultima dimostrazione. Il primo membro dà
$$ Sf(x) = \sum_{k \in \mathbb{Z}} \int_B \hat f(\xi + kW) e^{2\pi i x\xi} \, d\xi . $$
Per il @thm:ftr-inversion, $f(x) = \int \hat f(\eta) e^{2\pi i x\eta} \, d\eta$. Taglia la retta negli intervalli $B + kW$ e poni $\eta = \xi + kW$:
$$ f(x) - Sf(x) = \sum_{k \ne 0} \int_B \hat f(\xi + kW) \big( e^{2\pi i k W x} - 1 \big) e^{2\pi i x\xi} \, d\xi . $$
Il termine $k = 0$ si è cancellato, e il fattore tra parentesi è al più $2$ in modulo.
:::

I campioni alla frequenza $W$ non possono distinguere la frequenza $\xi$ da $\xi + kW$. Determinano solo la somma di $\hat f$ su tutte queste frequenze, e la serie $Sf$ colloca tutta la somma in quella in $[-\frac W2, \frac W2]$. Le frequenze alte vengono ripiegate dentro la banda e sembrano basse. Questo effetto si chiama anche aliasing. La @fig:psum-aliasing mostra due seni.

::: figure fig:psum-aliasing {fig=n8-psum-aliasing width=0.9}
Le onde $\sin 2\pi x$ (linea continua) e $\sin 10\pi x$ (linea tratteggiata), con frequenze $1$ e $5$, campionate $W = 4$ volte per unità. Poiché $5 = 1 + W$, le due onde coincidono in ogni punto di campionamento $\frac n4$.
:::

La frequenza di Nyquist non può essere abbassata. Se $W' < W$, scegli $\varepsilon > 0$ con $W' + 2\varepsilon < W$ e una funzione $g \ne 0$ a banda limitata a $[-\varepsilon, \varepsilon]$. Allora $f(x) = g(x) \sin(\pi W' x)$ è a banda limitata a $[-\frac W2, \frac W2]$. Tutti i suoi campioni $f(\frac{n}{W'})$ sono $0$, e $f \ne 0$.

Il bordo della banda richiede attenzione. L'onda $\sin(\pi W x)$ ha frequenza $\frac W2$, e tutti i suoi campioni nei punti $\frac nW$ sono $0$. Questo non contraddice il @thm:psum-sampling, perché un seno non sta in $L^2(\mathbb{R})$. Per somme di onde la frequenza deve essere strettamente maggiore del doppio della frequenza più alta (@exr:psum-sine-own).

::: check chk:psum-sampling
1. Un segnale non ha frequenze sopra $3400$ hertz. Quanti campioni al secondo richiede il @thm:psum-sampling?
2. Un'onda di frequenza $7$ è campionata $10$ volte al secondo. Quale frequenza in $[-5, 5]$ ha gli stessi campioni?
3. Sia $f(x) = \operatorname{sinc}(x)^2$. Trova la sua frequenza di Nyquist, e usa l'@eq:psum-sampling-energy per calcolare $\int \operatorname{sinc}(x)^4 \, dx$.
:::
