---
title: Esercizi
source: content/N8-fourier-analysis/05-fourier-transform/exercises.md
source_hash: "e968cf06"
translator: agent
reviewed_by: ""
---

::: exercise exr:ftr-exp-scaled (Esercizio) {level=1}
Sia $a > 0$. Calcola direttamente la trasformata di $e^{-a|x|}$ su $\mathbb{R}$, e poi ottienila dalla parte 2 dell'@ex:ftr-four con la parte 3 della @prop:ftr-rules. Controlla che il suo valore in $\xi = 0$ sia $\int e^{-a|x|} \, dx$.
:::

::: exercise exr:ftr-gaussian-scaled (Esercizio) {level=1}
Sia $a > 0$. Usa il @thm:ftr-gaussian per trovare la trasformata di $e^{-\pi a x^2}$ e di $e^{-x^2/2}$ su $\mathbb{R}$. Per quali valori di $a$ la funzione $e^{-\pi a x^2}$ è la propria trasformata?
:::

::: exercise exr:ftr-interval (Esercizio) {level=1}
Sia $a < b$. Calcola direttamente la trasformata di $\mathbf{1}_{[a, b]}$. Poi ottienila dal rettangolo $\chi$ con le parti 1 e 3 della @prop:ftr-rules. Controlla che è maggiorata in modulo da $b - a$ e tende a $0$, come dice il @thm:ftr-riemann-lebesgue.
:::

::: exercise exr:ftr-modulated (Esercizio) {level=1}
Sia $a > 0$. Trova la trasformata di $e^{-\pi x^2} \cos 2\pi a x$ con la parte 2 della @prop:ftr-rules. Disegnane uno schizzo per $a = 2$ e indica dove si concentra la sua massa.
:::

::: exercise exr:ftr-triangle (Esercizio) {level=2}
1. Calcola $\hat \Lambda$ per $\Lambda(x) = \max(1 - |x|, 0)$ integrando direttamente, e confronta con la Sezione 5.7.
2. Dimostra che $\Lambda * \Lambda$ ha trasformata $\big( \frac{\sin \pi \xi}{\pi \xi} \big)^4$, e deduci $\int_{-\infty}^{\infty} \big( \frac{\sin \pi \xi}{\pi \xi} \big)^4 d\xi = \int \Lambda^2 = \frac23$.
:::

::: exercise exr:ftr-derivative-gaussian (Esercizio) {level=2}
Sia $g(x) = e^{-\pi x^2}$.

1. Dimostra con la parte 2 della @prop:ftr-derivative che $x g$ ha trasformata $-i \xi \, e^{-\pi \xi^2}$.
2. Dimostra che $x^2 g$ ha trasformata $\big( \frac{1}{2\pi} - \xi^2 \big) e^{-\pi \xi^2}$.
3. Deduci che $h(x) = \big( x^2 - \frac{1}{4\pi} \big) g(x)$ soddisfa $\hat h = -h$, e che $x g$ soddisfa $\widehat{xg} = -i \, x g$ come funzioni.
:::

::: exercise exr:ftr-slow-decay (Esercizio) {level=2}
Sia $0 < a \le 1$ e $f_a(x) = x^{a-1} e^{-x}$ per $x > 0$, con $f_a(x) = 0$ per $x \le 0$.

1. Dimostra che $f_a \in L^1(\mathbb{R})$ e $\hat f_a(\xi) = \Gamma(a) (1 + 2\pi i \xi)^{-a}$, con la potenza principale. Dimostra prima la formula $\int_0^\infty x^{a-1} e^{-sx} \, dx = \Gamma(a) s^{-a}$ per $s > 0$ reale, e poi prolungala a $\operatorname{Re} s > 0$ con il teorema d'identità.
2. Deduci che $|\hat f_a(\xi)|$ è dell'ordine di $|\xi|^{-a}$, quindi $\hat f_a \notin L^1$. Dato $p > 0$, trova una funzione integrabile $f$ la cui trasformata non sia $O(|\xi|^{-p})$.
:::

::: exercise exr:ftr-radial-plane (Esercizio) {level=2}
Sia $f(x) = g(|x|)$ una funzione radiale e integrabile su $\mathbb{R}^2$, e sia $J_0(z) = \frac{1}{2\pi} \int_0^{2\pi} e^{-iz\cos\theta} \, d\theta$.

1. Dimostra con le coordinate polari che $\hat f(\xi) = 2\pi \int_0^\infty g(r) J_0(2\pi |\xi| r) \, r \, dr$.
2. Applica la parte 1 a $e^{-\pi |x|^2}$ e a $e^{-|x|}$, e scrivi i due integrali con $J_0$ che ottieni grazie al @thm:ftr-gaussian e all'@eq:ftr-exp-rn.
:::

::: exercise exr:ftr-multiplication-check (Esercizio) {level=2}
Applica il @thm:ftr-multiplication a $f(x) = e^{-|x|}$ e al rettangolo $g = \chi$ per dimostrare che
$$ \int_{-\infty}^{\infty} e^{-|x|} \, \frac{\sin \pi x}{\pi x} \, dx = \frac{2}{\pi} \arctan \pi . $$
:::

::: exercise exr:ftr-heat {level=2}
Sia $f \in \mathcal{S}(\mathbb{R})$. Supponi che $u(t, x)$ risolva $\partial_t u = \partial_x^2 u$ per $t > 0$, con $u(t, \cdot) \in \mathcal{S}(\mathbb{R})$, che si possa derivare sotto il segno di integrale, e $u(t, \cdot) \to f$ in $L^1$ per $t \to 0$.

1. Dimostra che $\hat u(t, \xi) = e^{-4\pi^2 t \xi^2} \hat f(\xi)$.
2. Deduci $u(t, \cdot) = K_t * f$ con $K_t(x) = \frac{1}{\sqrt{4\pi t}} e^{-x^2/(4t)}$, e metti in relazione $K_t$ con il nucleo $G_\delta$ dell'@eq:ftr-gauss-kernel.
:::

::: exercise exr:ftr-lean (Esercizio) {level=2 lean=true}
In Mathlib, `𝓕 f` è la trasformata di `f : ℝ → ℂ` con nucleo `𝐞 (-⟪x, ξ⟫)`, che è $e^{-2\pi i x\xi}$, e `Real.zero_at_infty_fourier` è il lemma di Riemann-Lebesgue. Enuncia in Lean che `𝓕 f` tende a `0` lungo `cocompact ℝ`, dimostralo applicando il lemma, e spiega perché il lemma non richiede l'ipotesi che `f` sia integrabile.
:::

::: exercise exr:ftr-trapezoid (Esercizio) {level=2 compute=true}
Esegui `Transform` di `examples/N8/ftrans` su $e^{-|x|}$ con $A = 40$ e $M = 8000$, quindi $h = 0.01$, in $\xi = 0, 0.25, \dots, 2.25$. Controlla che l'errore sia vicino a $\frac{h^2}{6} = 1.6667 \cdot 10^{-5}$ in ogni punto. Poi dimostra che la somma della formula dei trapezi su tutto $h\mathbb{Z}$ è uguale a $\frac{h(1 - q^2)}{1 - 2q\cos 2\pi h \xi + q^2}$ con $q = e^{-h}$, sommando due serie geometriche. Trova il suo valore $h \coth \frac{h}{2}$ in $\xi = 0$, e sviluppalo in $h$ per spiegare l'errore $\frac{h^2}{6}$.
:::

::: exercise exr:ftr-rl-translation (Esercizio) {level=3}
Dai una seconda dimostrazione del limite nel @thm:ftr-riemann-lebesgue. Per $\xi \ne 0$ poni $h = \frac{\xi}{2|\xi|^2}$.

1. Dimostra che $e^{-2\pi i h \cdot \xi} = -1$, e deduci $\hat f(\xi) = -\int f(x - h) e^{-2\pi i x \cdot \xi} \, dx$.
2. Deduci $|\hat f(\xi)| \le \frac12 \lVert f - f(\cdot - h) \rVert_1$, e concludi con la @prop:lsp-translation.
:::

::: exercise exr:ftr-schwartz-bounds (Esercizio) {level=3}
Sia $n = 1$ e $f \in \mathcal{S}(\mathbb{R})$.

1. Dimostra che $\lVert f \rVert_1 \le \pi \big( \lVert f \rVert_{0,0} + \lVert f \rVert_{2,0} \big)$.
2. Usa l'@eq:ftr-schwartz-rule per dimostrare $\lVert \hat f \rVert_{1,1} \le \pi \big( \lVert f \rVert_{0,0} + \lVert f \rVert_{1,1} + \lVert f \rVert_{2,0} + \lVert f \rVert_{3,1} \big)$.
3. Calcola entrambi i membri per $f(x) = e^{-\pi x^2}$.
:::

::: exercise exr:ftr-abel-inversion (Esercizio) {level=3}
Dimostra la parte 2 del @thm:ftr-inversion per $n = 1$ con $e^{-2\pi t |\xi|}$ al posto del fattore gaussiano. Sia $P_t(x) = \frac{t}{\pi(t^2 + x^2)}$ per $t > 0$.

1. Dimostra che $\hat P_t(\xi) = e^{-2\pi t |\xi|}$ e che le $P_t$ sono buoni nuclei per $t \to 0$.
2. Dimostra che $\int \hat f(\xi) e^{-2\pi t|\xi|} e^{2\pi i x \xi} \, d\xi = (P_t * f)(x)$ e concludi come nella dimostrazione del @thm:ftr-inversion.
:::

::: exercise exr:ftr-gaussian-ode (Esercizio) {level=3}
Dimostra la parte 1 del @thm:ftr-gaussian senza usare integrali nel piano complesso. Sia $g(x) = e^{-\pi x^2}$.

1. Dimostra che $g' = -2\pi x g$, e usa entrambe le parti della @prop:ftr-derivative per ottenere $\hat g\,' = -2\pi \xi \, \hat g$.
2. Deduci $\hat g(\xi) = \hat g(0) e^{-\pi \xi^2}$, e trova $\hat g(0)$ dal @thm:gaussian-integral.
3. Deduci la parte 2 del @thm:ftr-gaussian con il @thm:fub-fubini e la parte 3 della @prop:ftr-rules.
:::

::: exercise exr:ftr-fourier-integral (Esercizio) {level=4 source=fourier1822}
Nel Capitolo IX della *Théorie analytique*, Fourier scrisse una funzione pari $F$ sulla retta come
$$ \frac{\pi}{2} F(x) = \int_0^\infty \cos qx \Big( \int_0^\infty F(\alpha) \cos q\alpha \, d\alpha \Big) dq . $$
Nell'Art. 346 la trovò sostituendo l'integrale esterno con una somma a passo piccolo in $q$, in modo analogo all'@eq:ftr-riemann-sum.

1. Dimostra che per $F$ pari con $F, \hat F \in L^1$ la formula è la parte 2 del @thm:ftr-inversion.
2. Scrivi la forma generale per $F$ né pari né dispari, come fece Fourier dividendo $F$ in parti pari e dispari.
3. Leggi il passaggio di Fourier dalla somma all'integrale, e indica quale scambio di limiti vi usa senza dimostrazione. Dimostra che la formula vale in ogni punto per il rettangolo $\chi$ nel senso improprio della @prop:ftr-dirichlet-integral.
:::

::: exercise exr:ftr-schwartz-book {level=4 source=schwartz1950}
Nel Capitolo VII del secondo volume della sua *Théorie des distributions*, Schwartz definisce $\mathcal{S}$ imponendo che $x^\alpha \partial^\beta f(x) \to 0$ per $|x| \to \infty$ per ogni $\alpha$ e $\beta$.

1. Dimostra che questo dà lo stesso spazio della @def:ftr-schwartz e la stessa convergenza di successioni.
2. Dimostra che se $f_k \to f$ in $\mathcal{S}(\mathbb{R}^n)$, allora $f_k \to f$ in $L^p(\mathbb{R}^n)$ per $1 \le p \le \infty$. Con la @prop:ftr-schwartz-dense, $\mathcal{S}(\mathbb{R}^n)$ è un sottospazio denso di $L^p$ per $p < \infty$, con una convergenza più fine.
3. Schwartz dimostra che la trasformata manda $\mathcal{S}$ in se stesso prima di trasformare le distribuzioni. Spiega perché la trasformata di una distribuzione temperata, $\hat T(\varphi) = T(\hat\varphi)$, richiede sia il @thm:ftr-schwartz-invariant sia il @thm:ftr-multiplication.
:::

## Approfondimenti

- La trasformata di una funzione sulla retta è stata ottenuta qui come limite di coefficienti di Fourier per periodi sempre più lunghi. Spiega a un compagno di classe perché la somma su $n$ diventa un integrale su $\xi$, e quale ruolo gioca $\frac{1}{L}$.
- Una funzione stretta ha una trasformata larga, e una funzione liscia ha una trasformata a decadimento rapido. Usa la @fig:ftr-dilation e la @fig:ftr-smoothness per spiegare a parole entrambi i fatti, senza formule.
- Il teorema della convoluzione trasforma un'operazione difficile in un prodotto. Spiega perché la gaussiana, che è la propria trasformata, sia la scelta naturale come nucleo di regolarizzazione nella dimostrazione dell'inversione.
- La trasformata del rettangolo non è integrabile, eppure il rettangolo si ritrova in ogni punto. Spiega che cosa vuol dire «si ritrova» nel @thm:ftr-inversion e nella @prop:ftr-dirichlet-integral.
- Progetto: scrivi un programma che calcoli la trasformata di una funzione data per campioni, con l'@alg:ftr-quadrature, e che la inverta con l'@alg:ftr-inverse. Fai delle prove con il rettangolo, il triangolo e $e^{-|x|}$, e mostra come l'errore, dopo andata e ritorno, dipende da $h$, $A$ e $R$.
