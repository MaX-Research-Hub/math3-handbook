---
title: La trasformata di Hilbert
source: content/N8-fourier-analysis/06-plancherel/06-plch-hilbert.md
source_hash: "0dc55212"
translator: agent
reviewed_by: ""
---

Sulla circonferenza, la funzione coniugata di $f$ moltiplica il coefficiente $\hat f(n)$ per $-i \operatorname{sgn}(n)$, quindi la coniugata di $\cos n\theta$ è $\sin n\theta$. Il teorema di Plancherel dà la stessa operazione sulla retta.

::: definition def:plch-hilbert (Trasformata di Hilbert)
Per $f \in L^2(\mathbb{R})$, la **trasformata di Hilbert** di $f$ è
$$ H f = \mathcal{F}^{-1} \big( m \, \mathcal{F} f \big) , \qquad m(\xi) = -i \operatorname{sgn}(\xi) . $$
:::

::: lean def:plch-hilbert
:::

::: theorem thm:plch-hilbert-unitary (La trasformata di Hilbert su $L^2$) {lean="none: Mathlib has no Hilbert transform"}
La trasformata di Hilbert è un operatore unitario di $L^2(\mathbb{R})$, con $H^2 = -I$ e $\langle H f, g \rangle = -\langle f, H g \rangle$. Se $f$ è reale, allora $H f$ è reale.
:::

::: proof
La moltiplicazione per $m$ è lineare su $L^2(\mathbb{R})$ e conserva le norme, poiché $|m| = 1$ quasi ovunque. Poiché $m^2 = -1$ quasi ovunque, è la propria inversa a meno del segno, quindi è suriettiva. Perciò $H$ è una composizione di tre operatori unitari, e $H^2 = \mathcal{F}^{-1} m^2 \mathcal{F} = -I$. Per il teorema di Plancherel e $\overline{m} = -m$,
$$ \langle H f, g \rangle = \int \overline{m \, \mathcal{F} f} \, \mathcal{F} g = -\int \overline{\mathcal{F} f} \, m \, \mathcal{F} g = -\langle f, H g \rangle . $$
Sia $f$ reale e $u = H f$. Per la regola sul coniugato nell'@eq:plch-rules, $\mathcal{F} f(-\xi) = \overline{\mathcal{F} f(\xi)}$, e $m(-\xi) = \overline{m(\xi)}$. Quindi $\mathcal{F} \overline{u}(\xi) = \overline{m(-\xi) \mathcal{F} f(-\xi)} = m(\xi) \mathcal{F} f(\xi) = \mathcal{F} u(\xi)$, e perciò $\overline{u} = u$.
:::

Per esempio, sia $P(x) = \frac{1}{\pi (1 + x^2)}$. Per la parte 4 dell'@ex:ftr-four, $\hat P(\xi) = e^{-2\pi |\xi|}$. La funzione $m \hat P$ è integrabile, e
$$ H P(x) = -i \int_0^\infty e^{-2\pi \xi (1 - i x)} \, d\xi + i \int_0^\infty e^{-2\pi \xi (1 + i x)} \, d\xi = \frac{-i}{2\pi} \Big( \frac{1}{1 - ix} - \frac{1}{1 + ix} \Big) = \frac{x}{\pi (1 + x^2)} . $$
Qui $P + i H P = \frac{i}{\pi (x + i)}$, che è olomorfa nel semipiano superiore.

## Il valore principale

I troncamenti del nucleo $\frac{1}{\pi y}$ danno una formula per $H f$ nella variabile $x$.

::: proposition prop:plch-principal-value (La trasformata di Hilbert come valore principale) {lean="none: Mathlib has no Hilbert transform and no principal value integrals"}
Per $f \in L^1(\mathbb{R}) \cap L^2(\mathbb{R})$ e $0 < \varepsilon < 1$, sia
$$ H_\varepsilon f(x) = \frac{1}{\pi} \int_{\varepsilon < |y| < 1/\varepsilon} \frac{f(x - y)}{y} \, dy . $$
Allora $\lVert H_\varepsilon f - H f \rVert_2 \to 0$ per $\varepsilon \to 0$. Se inoltre $f$ è di classe $C^1$ a supporto compatto, allora il limite $\lim_{\varepsilon \to 0} H_\varepsilon f(x)$ esiste per ogni $x$, e coincide con $H f(x)$ per quasi ogni $x$.
:::

::: proof
Sia $k(y) = \frac{1}{\pi y}$ per $\varepsilon < |y| < \frac{1}{\varepsilon}$ e $k(y) = 0$ altrimenti. Allora $k \in L^1$, e $H_\varepsilon f = k * f$ appartiene a $L^1 \cap L^2$ per la disuguaglianza di Young (@prop:lsp-young-convolution). La sua trasformata è $\hat k \hat f$ per il teorema della convoluzione (@thm:ftr-convolution), quindi $\mathcal{F}(H_\varepsilon f) = \hat k \, \mathcal{F} f$ per la parte 2 del @thm:plch-plancherel. Poiché $k$ è dispari,
$$ \hat k(\xi) = -\frac{2i}{\pi} \int_\varepsilon^{1/\varepsilon} \frac{\sin 2\pi y \xi}{y} \, dy = -\frac{2i}{\pi} \operatorname{sgn}(\xi) \int_{2\pi |\xi| \varepsilon}^{2\pi |\xi| / \varepsilon} \frac{\sin t}{t} \, dt . $$
Per $1 \le a < b$, l'integrazione per parti dà $\big| \int_a^b \frac{\sin t}{t} dt \big| \le \frac1a + \frac1b + \big( \frac1a - \frac1b \big) \le 2$. Su $[0, 1]$ la funzione integranda è al più $1$. Quindi l'integrale su qualsiasi intervallo di $(0, \infty)$ è al più $3$, e $|\hat k| \le \frac{6}{\pi} < 2$. Per $\xi \ne 0$, $\hat k(\xi) \to m(\xi)$ per l'integrale di Dirichlet (@prop:res-dirichlet-integral). Per il teorema di Plancherel,
$$ \lVert H_\varepsilon f - H f \rVert_2^2 = \int |\hat k(\xi) - m(\xi)|^2 \, |\mathcal{F} f(\xi)|^2 \, d\xi , $$
che tende a $0$ per la convergenza dominata, con la funzione dominante $9 |\mathcal{F} f|^2$.

Ora sia $f$ di classe $C^1$ a supporto compatto. Poiché $\frac{1}{y}$ è dispari,
$$ \pi H_\varepsilon f(x) = \int_{\varepsilon < |y| < 1} \frac{f(x - y) - f(x)}{y} \, dy + \int_{1 \le |y| < 1/\varepsilon} \frac{f(x - y)}{y} \, dy . $$
La prima funzione integranda è maggiorata in modulo da $\sup |f'|$, e il secondo integrale è costante quando $\frac{1}{\varepsilon}$ è grande. Quindi $H_\varepsilon f(x)$ converge per ogni $x$. Una sottosuccessione converge a $H f$ quasi ovunque, per la @prop:lsp-modes e la @prop:lsp-riesz-subsequence, quindi i due limiti coincidono quasi ovunque.
:::

Quindi $H f$ è la convoluzione di $f$ con $\frac{1}{\pi x}$, intesa come [[cauchy-principal-value|valore principale]] in $0$ e all'infinito, come nella @def:res-principal-value. Per il rettangolo $\mathbf{1}_{[-1, 1]}$ e $x \ne \pm 1$, l'insieme dei $y$ con $x - 1 \le y \le x + 1$ e $\varepsilon < |y| < \frac{1}{\varepsilon}$ è formato da uno o due intervalli, e lì gli integrali di $\frac1y$ danno
$$ H \mathbf{1}_{[-1, 1]}(x) = \frac{1}{\pi} \ln \Big| \frac{x + 1}{x - 1} \Big| . $$ {#eq:plch-hilbert-box}
Per la prima parte della @prop:plch-principal-value questa uguaglianza vale quasi ovunque. La @fig:plch-hilbert mostra i picchi logaritmici nei salti.

::: figure fig:plch-hilbert {fig=n8-plch-hilbert width=0.85}
Il rettangolo $\mathbf{1}_{[-1, 1]}$ (linea tratteggiata) e la sua trasformata di Hilbert $\frac{1}{\pi} \ln \big| \frac{x + 1}{x - 1} \big|$. La trasformata è dispari, con picchi logaritmici in $\pm 1$. Assume il valore $\frac{\ln 3}{\pi} = 0.3497$ in $2$ e in $\frac12$, e decade come $\frac{2}{\pi x}$. L'integrale del suo quadrato è $2$, come per il rettangolo.
:::

L'esempio mostra che cosa può fallire fuori da $L^2$. Il rettangolo è una funzione limitata e integrabile, ma la sua trasformata di Hilbert non è limitata vicino a $\pm 1$ e non è integrabile, poiché si comporta come $\frac{2}{\pi |x|}$ all'infinito. Per $1 < p < \infty$ non succede niente di simile. M. Riesz dimostrò nel 1928 che esiste una costante $C_p$ tale che $\lVert H f \rVert_p \le C_p \lVert f \rVert_p$ per $f \in L^2 \cap L^p$, quindi $H$ si estende a un operatore limitato di $L^p$. Lo stesso vale per la funzione coniugata sulla circonferenza [@riesz1928]. Il risultato è enunciato senza dimostrazione.

## Calcolo della trasformata di Hilbert

Su $N$ campioni di un periodo la trasformata discreta di Fourier ha il ruolo di $\mathcal{F}$, e il moltiplicatore diventa $-i \operatorname{sgn}(k)$ per le frequenze $|k| < \frac{N}{2}$.

::: algorithm alg:plch-hilbert (La trasformata di Hilbert con la trasformata discreta)
1. in ingresso campioni $f_j = f(x_j)$ in $x_j = -\frac{L}{2} + \frac{jL}{N}$, $j = 0, \dots, N - 1$, con $N$ potenza di $2$
2. calcola la trasformata discreta $c_k = \sum_j f_j e^{-2\pi i jk/N}$ con la trasformata rapida di Fourier
3. poni $c_0 = c_{N/2} = 0$; moltiplica $c_k$ per $-i$ per $0 < k < \frac{N}{2}$ e per $i$ per $\frac{N}{2} < k < N$
4. restituisci le parti reali di $\frac{1}{N} \sum_k c_k e^{2\pi i jk/N}$
:::

```go file=examples/N8/plancherel/plancherel.go region=hilbert
c := make([]complex128, n)
for j := range f {
    c[j] = complex(f[j], 0)
}
FFT(c, false)
c[0], c[n/2] = 0, 0
for k := 1; k < n/2; k++ {
    c[k] *= -1i
    c[n-k] *= 1i
}
FFT(c, true)
for j := range out {
    out[j] = real(c[j]) / float64(n)
}
```

Come prova, prendi $f = \big( \frac{x}{1 + x^2} \big)' = \frac{1 - x^2}{(1 + x^2)^2}$. L'operatore $H$ commuta con $\frac{d}{dx}$, poiché entrambi agiscono come moltiplicatori, e $H \frac{x}{1 + x^2} = \pi H^2 P = -\pi P$. Quindi $H f = \big( \frac{-1}{1 + x^2} \big)' = \frac{2x}{(1 + x^2)^2}$. Con $L = 400$ e $N = 16384$ l'algoritmo restituisce $H f$ con un errore massimo di $6.5 \cdot 10^{-6}$. Con i campioni di $\cos 3\theta$ su un periodo restituisce $\sin 3\theta$ con un errore minore di $5 \cdot 10^{-15}$.

::: check chk:plch-hilbert
1. Quanto vale $H$ applicata a $H f$, e quanto vale $\lVert H f \rVert_2$?
2. Sia $f \in L^2(\mathbb{R})$ pari. Perché $H f$ è dispari?
3. Perché il rettangolo mostra che $H$ non manda $L^\infty(\mathbb{R})$ in sé?
:::
