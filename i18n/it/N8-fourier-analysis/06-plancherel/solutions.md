---
title: Soluzioni
source: content/N8-fourier-analysis/06-plancherel/solutions.md
source_hash: "cdaa5b15"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:plch-examples
1. $\int e^{-|x|} \, dx = 2$ e $\int e^{-2|x|} \, dx = 1$, quindi $e^{-|x|}$ appartiene a entrambi gli spazi. La funzione $\frac{1}{1 + |x|}$ non è integrabile, poiché $\int_0^R \frac{dx}{1 + x} = \ln(1 + R)$, ma $\int \frac{dx}{(1 + |x|)^2} = 2$, quindi appartiene a $L^2$.
2. $\hat s_R(0) = \frac{2}{\pi} \operatorname{Si}(\pi R)$, che tende a $\frac{2}{\pi} \cdot \frac{\pi}{2} = 1 = \chi(0)$.
3. Il quadrato della distanza è vicino a $\frac{1}{\pi^2 R}$, come mostra la Sezione 6.3, quindi la distanza decade come $R^{-1/2}$. Moltiplicando $R$ per $4$ la si dimezza.
:::

::: answer chk:plch-schwartz
1. Qui $\hat f = f$, ed entrambi i membri sono uguali a $\int e^{-2\pi x^2} \, dx = \frac{1}{\sqrt 2}$.
2. $\check g(x) = \hat g(-x)$, e la sostituzione $x \mapsto -x$ dà $\lVert \check g \rVert_2 = \lVert \hat g \rVert_2 = \lVert g \rVert_2$.
3. Con $b = 2\pi$, $\lVert f \rVert_2^2 = \frac{\sqrt\pi}{2 (2\pi)^{3/2}} = \frac{1}{4\sqrt2 \, \pi}$. Poiché $\hat f = -i f$, la trasformata ha la stessa norma.
:::

::: answer chk:plch-extension
1. Dato $\varepsilon > 0$, prendi $\delta = \varepsilon$. Allora $\lVert f - g \rVert < \delta$ implica $\lVert T f - T g \rVert < \varepsilon$.
2. $f$ appartiene a $L^1 \cap L^2$, quindi $\mathcal{F} f(\xi) = \int_0^1 e^{-2\pi i x \xi} \, dx = \frac{1 - e^{-2\pi i \xi}}{2\pi i \xi} = e^{-\pi i \xi} \frac{\sin \pi \xi}{\pi \xi}$.
3. La funzione $\frac{\sin 2\pi x}{2\pi x} = s(2x)$ ha trasformata $\frac12 \chi(\frac{\xi}{2}) = \frac12 \mathbf{1}_{[-1, 1]}$. Entrambe le funzioni sono reali, quindi l'integrale è $\langle \chi, \frac12 \mathbf{1}_{[-1, 1]} \rangle = \frac12$.
:::

::: answer chk:plch-hermite
1. $H_2 = 2y \cdot 2y - 2 = 4y^2 - 2$, e $H_3 = 2y (4y^2 - 2) - 4 \cdot 2y = 8y^3 - 12y$.
2. $\lVert h_2 \rVert_2^2 = 2^{3/2} \cdot 2 = 4\sqrt2$.
3. $\mathcal{F} f = -i e_1 + i e_3$. Questo non è un multiplo di $e_1 + e_3$, perché $e_1$ ed $e_3$ sono indipendenti. Quindi $f$ non è un autovettore.
:::

::: answer chk:plch-convolution
1. $|f g| \le \frac12 (|f|^2 + |g|^2)$, che è integrabile.
2. $A_f(x)$ è la lunghezza di $[0, 2] \cap [-x, 2 - x]$, quindi $A_f(x) = \max(2 - |x|, 0)$.
3. Sostituisci $y = z + x$ in $A_f(-x) = \int \overline{f(y)} f(y - x) \, dy$. Ottieni $\int \overline{f(z + x)} f(z) \, dz = \overline{A_f(x)}$.
:::

::: answer chk:plch-hilbert
1. $H(H f) = -f$ e $\lVert H f \rVert_2 = \lVert f \rVert_2$, per il @thm:plch-hilbert-unitary.
2. La riflessione $g \mapsto g(-\cdot)$ commuta con $\mathcal{F}$ e $\mathcal{F}^{-1}$. Quindi $\mathcal{F} f$ è pari, e $m \, \mathcal{F} f$ è dispari poiché $m$ è dispari. Perciò $H f$ è dispari.
3. Il rettangolo è limitato, ma la sua trasformata di Hilbert non è limitata vicino a $\pm 1$ per l'@eq:plch-hilbert-box.
:::

::: answer chk:plch-lp
1. Per $p = 1$, $p' = \infty$, e l'enunciato dice $\lVert \hat f \rVert_\infty \le \lVert f \rVert_1$. Per $p = 2$, dice $\lVert \mathcal{F} f \rVert_2 \le \lVert f \rVert_2$, e il teorema di Plancherel dice che vale l'uguaglianza.
2. Con $q = 2$ e $p = 1$, $\lVert \hat f_\lambda \rVert_2 / \lVert f_\lambda \rVert_1 = \lambda^{1/2} \lVert \hat f \rVert_2 / \lVert f \rVert_1$, che non è limitato per $\lambda \to \infty$ per la gaussiana.
3. Per $p = \frac43$ l'esponente $\frac14 - \frac{1}{2p} = -\frac18$ è negativo. Il rapporto decresce in $|t|$, e il suo valore in $t = 0$ è il rapporto gaussiano $0.936687$.
:::

## Soluzioni

::: solution exr:plch-exp-norms
$\lVert f \rVert_2^2 = 2 \int_0^\infty e^{-2ax} \, dx = \frac1a$. Inoltre, $\hat f(\xi) = 2 \operatorname{Re} \int_0^\infty e^{-(a + 2\pi i \xi) x} \, dx = 2 \operatorname{Re} \frac{1}{a + 2\pi i \xi} = \frac{2a}{a^2 + 4\pi^2 \xi^2}$. Poiché $f \in L^1 \cap L^2$, la parte 2 del @thm:plch-plancherel dà $4a^2 \int \frac{d\xi}{(a^2 + 4\pi^2 \xi^2)^2} = \frac1a$, e l'integrale vale $\frac{1}{4a^3}$.
:::

::: solution exr:plch-sinc-square
$\int_{-a}^{a} e^{-2\pi i x \xi} \, dx = \frac{e^{2\pi i a \xi} - e^{-2\pi i a \xi}}{2\pi i \xi} = \frac{\sin 2\pi a \xi}{\pi \xi}$. L'indicatrice appartiene a $L^1 \cap L^2$ con $\lVert \mathbf{1}_{[-a, a]} \rVert_2^2 = 2a$, e il teorema di Plancherel dà l'integrale.
:::

::: solution exr:plch-h3
Con $y = \sqrt{2\pi} x$, $H_3(y) = 8y^3 - 12y = 4\sqrt{2\pi} \, (4\pi x^3 - 3x)$. Sia $g = e^{-\pi x^2}$, quindi $\hat g = g$. La trasformata di $x^k g$ è $(\frac{i}{2\pi})^k g^{(k)}$. Qui $g' = -2\pi \xi g$ e $g''' = (12\pi^2 \xi - 8\pi^3 \xi^3) g$, quindi $x g$ e $x^3 g$ hanno trasformate $-i \xi g$ e $i (\xi^3 - \frac{3\xi}{2\pi}) g$. Perciò $\mathcal{F} h_3 = 4\sqrt{2\pi} \, i \, (4\pi \xi^3 - 6\xi + 3\xi) g = i h_3$.
:::

::: solution exr:plch-double
Per $f \in \mathcal{S}(\mathbb{R}^n)$, $\mathcal{F}(\hat f)(x) = \int \hat f(\xi) e^{2\pi i (-x) \cdot \xi} \, d\xi = f(-x)$ per il @thm:ftr-inversion. Le applicazioni $f \mapsto \mathcal{F} \mathcal{F} f$ e $f \mapsto f(-\cdot)$ sono isometrie di $L^2(\mathbb{R}^n)$, quindi sono continue. Coincidono sull'insieme denso $\mathcal{S}(\mathbb{R}^n)$ e perciò coincidono su $L^2(\mathbb{R}^n)$.
:::

::: solution exr:plch-oscillator
Nella variabile $y = \sqrt{2\pi} x$, $C = \frac{1}{\sqrt{2\pi}} (y - \frac{d}{dy})$ e $D = \frac{1}{\sqrt{2\pi}} (y + \frac{d}{dy})$. La dimostrazione della @prop:plch-hermite-transform dà $C h_n = \frac{1}{\sqrt{2\pi}} h_{n+1}$, e $D h_n = \frac{1}{\sqrt{2\pi}} H_n'(y) e^{-y^2/2} = \frac{2n}{\sqrt{2\pi}} h_{n-1}$. Quindi $C D h_n = \frac{n}{\pi} h_n$ e $D C h_n = \frac{n + 1}{\pi} h_n$, perciò $(C D + D C) h_n = \frac{2n + 1}{\pi} h_n$. D'altra parte, $\frac{d}{dx}(x g) = x g' + g$ dà $C D + D C = 2x^2 - \frac{1}{2\pi^2} \frac{d^2}{dx^2}$. Moltiplicando per $2\pi^2$ ottieni l'enunciato.
:::

::: solution exr:plch-sinc-cube
$\hat B(x) = \pi \int_{-1/(2\pi)}^{1/(2\pi)} e^{-2\pi i x \xi} \, d\xi = \frac{\sin x}{x}$. La convoluzione $B * B$ è il triangolo $\pi^2 \max(\frac1\pi - |\xi|, 0)$, e la sua trasformata è $(\frac{\sin x}{x})^2$ per il @thm:ftr-convolution. Tutte le funzioni sono reali, quindi il teorema di Plancherel dà
$$ \int \Big( \frac{\sin x}{x} \Big)^3 dx = \langle \mathcal{F}(B * B), \mathcal{F} B \rangle = \langle B * B, B \rangle = \pi^3 \int_{-1/(2\pi)}^{1/(2\pi)} \Big( \frac1\pi - |\xi| \Big) d\xi = \pi^3 \cdot \frac{3}{4\pi^2} = \frac{3\pi}{4} . $$
:::

::: solution exr:plch-hilbert-cos
Sviluppa $\cos(x - y) = \cos x \cos y + \sin x \sin y$. Il termine con $\frac{\cos y}{y}$ è dispari e il suo integrale è $0$ sull'insieme simmetrico. Quindi $H_\varepsilon \cos(x) = \frac{2}{\pi} \sin x \int_\varepsilon^{1/\varepsilon} \frac{\sin y}{y} \, dy$, che tende a $\sin x$ per l'integrale di Dirichlet.
:::

::: solution exr:plch-hilbert-interval
Sia $c = \frac{a + b}{2}$ e $r = \frac{b - a}{2}$, quindi $\mathbf{1}_{[a, b]}(x) = \mathbf{1}_{[-1, 1]}(\frac{x - c}{r})$. Il moltiplicatore $-i \operatorname{sgn}(\xi)$ non cambia con $\xi \mapsto r \xi$, $r > 0$, quindi $H$ commuta con questa dilatazione e con le traslazioni. Per l'@eq:plch-hilbert-box,
$$ H \mathbf{1}_{[a, b]}(x) = \frac{1}{\pi} \ln \Big| \frac{(x - c)/r + 1}{(x - c)/r - 1} \Big| = \frac{1}{\pi} \ln \Big| \frac{x - a}{x - b} \Big| . $$
Questa funzione è reale, e il @thm:plch-hilbert-unitary dà $\lVert H \mathbf{1}_{[a, b]} \rVert_2^2 = b - a$.
:::

::: solution exr:plch-chirp
$\lVert f_t \rVert_p^p = \int e^{-p\pi x^2} \, dx = p^{-1/2}$, quindi $\lVert f_t \rVert_p = p^{-1/(2p)}$. Con $q = p'$,
$$ \lVert \hat f_t \rVert_q^q = (1 + t^2)^{-q/4} \int e^{-q\pi \xi^2 / (1 + t^2)} \, d\xi = (1 + t^2)^{-q/4} \Big( \frac{1 + t^2}{q} \Big)^{1/2} , $$
quindi $\lVert \hat f_t \rVert_q = q^{-1/(2q)} (1 + t^2)^{-1/4 + 1/(2q)}$. Poiché $\frac{1}{2q} = \frac12 - \frac{1}{2p}$, l'esponente è $\frac14 - \frac{1}{2p}$, e $c_p = p^{1/(2p)} p'^{-1/(2p')}$. Per $p = 4$, $c_4 = 4^{1/8} (\frac43)^{-3/8} = 1.0676$, e il rapporto è $c_4 (1 + t^2)^{1/8}$, dell'ordine di $t^{1/4}$.
:::

::: hint exr:plch-schwartz-second
$A_f = f^* * f$ con $f^*(x) = \overline{f(-x)}$, e la convoluzione di due funzioni di Schwartz è una funzione di Schwartz. La trasformata di $f^*$ è $\overline{\hat f}$. L'inversione dà $A_f(0) = \int |\hat f|^2$, e $A_f(0) = \lVert f \rVert_2^2$. La polarizzazione dà i prodotti scalari.
:::

::: hint exr:plch-gauss-proof
$|A_f| \le |f^*| * |f|$ è integrabile, e $A_f$ è continua per la @prop:lsp-translation. La formula di moltiplicazione (@thm:ftr-multiplication) sposta la trasformata sulla gaussiana. I nuclei $\delta^{-n/2} e^{-\pi |x|^2 / \delta}$ formano un'identità approssimata, quindi il secondo membro tende ad $A_f(0) = \lVert f \rVert_2^2$. Il primo membro cresce verso $\int |\hat f|^2$ per la convergenza monotona.
:::

::: hint exr:plch-generating
La formula di Taylor per $t \mapsto e^{-(y - t)^2}$ in $t = 0$ e l'@eq:plch-rodrigues danno la funzione generatrice. Allora $\sum_n h_n(x) \frac{t^n}{n!} = e^{t^2} e^{-\pi (x - a)^2}$ con $a = \sqrt{2/\pi} \, t$. La sua trasformata è $e^{t^2 - \pi \xi^2 - 2\pi i a \xi}$, che è la stessa serie in $\xi$ con $-it$ al posto di $t$. Puoi trasformare la serie termine a termine per la convergenza dominata.
:::

::: hint exr:plch-conjugate
Usa l'identità di Parseval del Capitolo 3 (@thm:ltwo-parseval-fejer). I coefficienti di $\tilde{\tilde f}$ sono $(-i \operatorname{sgn} n)^2 \hat f(n)$. Una funzione reale $f$ soddisfa $\hat f(-n) = \overline{\hat f(n)}$, e questa proprietà è conservata. La funzione nella parte 3 ha coefficienti $r^{|n|}$, e $\tilde f(\theta) = \frac{2r \sin \theta}{1 - 2r \cos \theta + r^2}$.
:::

::: hint exr:plch-projections
La somma $\sum_{k=0}^{3} i^{jk}$ vale $4$ se $4$ divide $j$ e $0$ altrimenti. Questo dà $\sum_k P_k = I$, e con $\mathcal{F}^a \mathcal{F}^b = \mathcal{F}^{a + b}$ e $\mathcal{F}^4 = I$ ottieni $P_j P_k = 0$ per $j \ne k$ e $P_k^2 = P_k$. Poiché $(\mathcal{F}^j)^* = \mathcal{F}^{4 - j}$, $P_k^* = P_k$. Se $\mathcal{F} f = (-i)^k f$, allora $P_k f = f$.
:::

::: hint exr:plch-plancherel-1910
Il nucleo è $\int_0^\xi e^{-2\pi i x \eta} \, d\eta$, la trasformata di $\mathbf{1}_{[0, \xi]}$ per $\xi > 0$ e di $-\mathbf{1}_{[\xi, 0]}$ per $\xi < 0$. Per $u, v \in L^2$, il teorema di Plancherel e l'@eq:plch-rules danno $\int (\mathcal{F} u) v = \int u (\mathcal{F} v)$. Quindi l'integrale è uguale a $\int_0^\xi \mathcal{F} f(\eta) \, d\eta$, la cui derivata è $\mathcal{F} f(\xi)$ quasi ovunque per il teorema di differenziazione di Lebesgue.
:::

::: hint exr:plch-wiener
Per la parte 2, $g = e^{-\pi a^2 / 2} \sum_n h_n \frac{t^n}{n!}$ con $t = \sqrt{\pi/2} \, a$, una serie che converge in $L^2$, e l'indicazione dell'@exr:plch-generating dà $W g = \hat g$. Per la parte 3, la formula di moltiplicazione (@thm:ftr-multiplication) e la @prop:plch-hermite-transform danno $\int \hat f \, h_n = \int f \, \hat h_n = (-i)^n \int f \, h_n$, e questo è $\int (W f) \, h_n$. Quindi $\hat f - W f$ è la somma di una funzione limitata e di una funzione in $L^2$, e il suo integrale contro ogni $h_n$ è $0$. La dimostrazione del @thm:plch-hermite-basis richiede solo $\int |u(x)| e^{-\pi x^2 + 2\pi |x \xi|} \, dx < \infty$, e questo vale per funzioni $u$ di questo tipo. Quindi $\hat f = W f$ quasi ovunque.
:::

::: solution exr:plch-hermite-compute
Il test del pacchetto trova che la matrice differisce dall'identità per meno di $10^{-14}$ in ogni voce, e che $\mathcal{F} e_5$ differisce da $-i e_5$ per meno di $10^{-14}$ in ogni punto. Per la formula di Euler-Maclaurin, l'errore della formula dei trapezi è una somma di termini con derivate dispari della funzione integranda in $\pm 10$. Per le funzioni di Hermite sono molto più piccoli dell'errore di arrotondamento, quindi la formula è esatta a meno dell'arrotondamento.
:::

::: solution exr:plch-lean
Questa è la parte 1 del @thm:plch-plancherel: la trasformata conserva la norma su $L^2$. La notazione `𝓕` viene da `open FourierTransform`.

```lean
import Mathlib.Analysis.Fourier.LpSpace

open MeasureTheory FourierTransform

example (f : Lp (α := ℝ) ℂ 2) : ‖𝓕 f‖ = ‖f‖ :=
  MeasureTheory.Lp.norm_fourier_eq f
```

Il codice è stato verificato con Lean 4.36.0 e Mathlib.
:::
