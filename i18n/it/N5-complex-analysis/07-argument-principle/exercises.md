---
title: Esercizi
source: content/N5-complex-analysis/07-argument-principle/exercises.md
source_hash: "61c7b5d6"
translator: agent
reviewed_by: ""
---

::: exercise exr:argp-rouche-polynomials {level=1}
Trova il numero di zeri nel disco unitario e nella corona circolare $1 < |z| < 2$ per $z^4 - 5z + 1$ e per $z^6 + 4z^2 - 1$.
:::

::: exercise exr:argp-index-picture {level=1}
Sia $f(z) = (z - 1/2)(z + 2i/5)(z - 9/5)$, la funzione della @fig:argp-count. Leggi dalla figura quante soluzioni ha l'equazione $f(z) = w$ nel disco unitario per $w = 2$, $w = -0.3$ e $w = 4$.
:::

::: exercise exr:argp-residues {level=1}
Trova i poli e i residui di $f'/f$ per $f(z) = \frac{(z - 1)^2 (z + i)}{(z^2 + 1)^3}$, per $f(z) = \frac{\sin z}{z^3}$ e per $f(z) = \cos(\pi z)$.
:::

::: exercise exr:argp-quintic {level=2}
Dimostra che $z^5 + 15z + 1$ ha uno zero in $|z| < 1/2$ e quattro zeri in $3/2 < |z| < 2$.
:::

::: exercise exr:argp-exp-power {level=2}
Sia $n \ge 1$. Dimostra che l'equazione $e^{z} = 3 z^n$ ha $n$ soluzioni nel disco unitario e che sono semplici.
:::

::: exercise exr:argp-injective-entire {level=2}
Sia $f$ una funzione intera iniettiva.

1. Usa il @thm:argp-open-mapping per dimostrare che $f(1/z)$ non ha singolarità essenziale in $0$. Suggerimento: confronta le immagini di $\mathbb{D}$ e di $\{ |z| > 1 \}$, e usa il @thm:laur-casorati-weierstrass.
2. Deduci che $f$ è un polinomio e, con la @prop:argp-univalent-derivative, che $f(z) = az + b$ con $a \ne 0$.
:::

::: exercise exr:argp-open-z2 {level=2}
1. Dimostra direttamente che $z \mapsto z^2$ manda il disco $D(0, r)$ su $D(0, r^2)$ e il semidisco $\{ |z| < 1, \operatorname{Re} z > 0 \}$ sul disco unitario privato del segmento $(-1, 0]$.
2. Sia $a \ne 0$ e $0 < r \le |a|$. Dimostra che l'immagine di $D(a, r)$ contiene $D(a^2, r(2|a| - r))$.
3. Dimostra che $x \mapsto x^2$ non è un'applicazione aperta da $\mathbb{R}$ a $\mathbb{R}$. Quale passo della dimostrazione del @thm:argp-open-mapping non ha un analogo reale?
:::

::: exercise exr:argp-stable-cubic {level=2}
Decidi con il @thm:argp-routh-hurwitz quali polinomi sono stabili: $z^3 + 4z^2 + 5z + 2$, $z^3 + z^2 + 4z + 30$ e $z^4 + 2z^3 + 3z^2 + 2z + 1$. Per il secondo, trova $L$ e $R$ della @prop:argp-imaginary-axis dalla variazione dell'argomento di $p(iy)$.
:::

::: exercise exr:argp-one-root {level=2}
Sia $\lambda > 1$. Dimostra che $z e^{\lambda - z} = 1$ ha esattamente una soluzione nel disco unitario e che è reale e positiva.
:::

::: exercise exr:argp-principle-direct {level=3}
Dimostra l'@eq:argp-inside per una circonferenza $\gamma = C(c, r)$ senza il teorema dei residui. Scrivi $f = g \prod_j (z - a_j) / \prod_k (z - b_k)$ con $g$ olomorfa e priva di zeri su un disco $D(c, r')$, $r' > r$, e usa l'@eq:argp-log-rules e il @thm:cint-cauchy-disc.
:::

::: exercise exr:argp-rouche-symmetric {level=3}
Siano $f$, $g$, $U$ e $\Gamma$ come nel @thm:argp-rouche, ma supponi soltanto che
$$ |f(z) - g(z)| < |f(z)| + |g(z)| \qquad \text{per ogni } z \in \Gamma^* . $$
Dimostra che la conclusione del @thm:argp-rouche vale ancora. Suggerimento: mostra che $g/f$ non assume alcun valore in $(-\infty, 0]$ su $\Gamma^*$ e usa il ramo principale del logaritmo.
:::

::: exercise exr:argp-open-minimum {level=3}
Dimostra il @thm:argp-open-mapping senza il principio dell'argomento. Sia $f$ olomorfa e non costante in un intorno di $\bar D(a, r)$, con $f(z) \ne f(a)$ su $C(a, r)$, e sia $\delta = \frac12 \min_{C(a, r)} |f - f(a)|$. Per $|w - f(a)| < \delta$, applica il @cor:cif-minimum-modulus a $f - w$ su $D(a, r)$ per dimostrare che $f - w$ ha uno zero in $D(a, r)$.
:::

::: exercise exr:argp-hurwitz-integral {level=3}
Dimostra il punto 1 del @thm:argp-hurwitz senza il teorema di Rouché. Dimostra che $f_n'/f_n \to f'/f$ uniformemente su $C(a, r)$, con il @thm:cif-weierstrass, e deduci che gli interi $\frac{1}{2\pi i} \oint_{C(a, r)} f_n'/f_n \, dz$ convergono al numero degli zeri di $f$.
:::

::: exercise exr:argp-szego {level=4 source=szego1924}
Sia $s_n(w) = \sum_{k = 0}^{n} w^k/k!$.

1. Sia $|z| > 1$. Dimostra che $\frac{n!}{(nz)^n} s_n(nz) \to \frac{1}{1 - 1/z}$ per $n \to \infty$, uniformemente su compatti di $|z| > 1$. Suggerimento: scrivi la somma dall'ultimo termine e usa la convergenza dominata.
2. Sia $|z| < 1$. Dimostra che $\frac{n!}{(nz)^n} \big( e^{nz} - s_n(nz) \big) \to \frac{z}{1 - z}$, uniformemente su compatti di $|z| < 1$.
3. Usa la formula di Stirling per dimostrare che $\big| (nz)^n / (n! \, e^{nz}) \big|^{1/n} \to |z e^{1 - z}|$.
4. Sia $K$ un insieme compatto che non interseca né la circonferenza $|z| = 1$ né la curva $|z e^{1 - z}| = 1$, $|z| \le 1$. Deduci che $s_n(nz)$ non ha zeri in $K$ per $n$ sufficientemente grande.
:::

::: exercise exr:argp-delves-lyness {level=4 source=delveslyness1967}
Sia $f$ olomorfa su $D(0, R)$ con zeri $a_1, \dots, a_m$ in $D(0, r)$, nessuno zero su $C(0, r)$ e nessun altro zero in $D(0, \rho)$, dove $r < \rho \le R$.

1. Sia $\omega = e^{2\pi i/N}$ e $|a| < r$. Dimostra che $\frac{1}{N} \sum_{k = 0}^{N - 1} \frac{(r\omega^k)^{p + 1}}{r\omega^k - a} = \frac{a^p}{1 - (a/r)^N}$ per $0 \le p < N$.
2. Scrivi $z^{p} f'/f = \sum_j z^p/(z - a_j) + z^p h(z)$ con $h$ olomorfa su $D(0, \rho)$. Usa il punto 1 e la @prop:cif-trapezoid-error per dimostrare che l'errore dell'@eq:argp-trapezoid è al più una costante per $\max_j (|a_j|/r)^{N} + (r/\rho')^{N}$ per ogni $\rho' < \rho$.
3. Spiega perché Delves e Lyness suddividono il disco quando $s_0$ supera qualche unità, e perché tengono la circonferenza lontana da tutti gli zeri.
:::

::: exercise exr:argp-count-compute {level=2 compute=true}
Sia $f(z) = e^{z} - 5z^2$. I suoi zeri di modulo inferiore a $20$ sono $-0.3714$, $0.6053$, $4.7079$, $6.2633 \pm 8.1095 i$ e $7.2119 \pm 14.8012 i$.

1. Usa la funzione Go dell'@alg:argp-count per contare gli zeri di $f$ nei quadrati $|\operatorname{Re} z|, |\operatorname{Im} z| < h$ per $h = 1$, $5$, $8$ e $9$, con $n = 1$ e $n = 4$ passi iniziali per lato.
2. Rimuovi la suddivisione dalla funzione e ripeti con $n = 1$, $2$, $4$ e $8$.
3. Spiega i risultati con l'osservazione sulla regola di suddivisione nella @sec:argp-counting.
:::

::: exercise exr:argp-lean {level=2 lean=true}
Dimostra in Lean con Mathlib che una funzione intera non costante $f \colon \mathbb{C} \to \mathbb{C}$ ha immagine aperta. Usa `AnalyticOnNhd.is_constant_or_isOpen` su `Set.univ`.
:::

::: lean exr:argp-lean
:::
