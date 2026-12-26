---
title: Esercizi
source: content/N8-fourier-analysis/03-l2-theory/exercises.md
source_hash: "3a9bf5ff"
translator: agent
reviewed_by: ""
---

::: exercise exr:ltwo-energy-wave {level=1}
Sia $f(\theta) = \cos \theta + 2 \sin 3\theta$. Trova i coefficienti di $f$ e dimostra che $\lVert f \rVert_2^2 = \frac52$. Controlla il valore integrando direttamente $f^2$.
:::

::: exercise exr:ltwo-abs-sine {level=1}
I coefficienti di $|\sin \theta|$ sono $\frac{2}{\pi(1 - n^2)}$ per $n$ pari e $0$ per $n$ dispari (@exr:fser-abs-sine). Usa l'identità di Parseval per dimostrare che $\sum_{m \ge 1} \frac{1}{(4m^2 - 1)^2} = \frac{\pi^2 - 8}{16}$.
:::

::: exercise exr:ltwo-sobolev-sine {level=1}
Dimostra che $\lVert \sin \rVert_{H^1} = 1$ con la @def:ltwo-sobolev, e di nuovo con l'@eq:ltwo-sobolev-norm.
:::

::: exercise exr:ltwo-lean {level=2 lean=true}
In Mathlib, `tsum_sq_fourierCoeff` è l'identità di Parseval per `f : Lp ℂ 2 haarAddCircle` su `AddCircle T`. Enunciala in Lean per $T = 2\pi$ e dimostrala applicando il lemma. Spiega perché non compare alcun fattore $\frac{1}{2\pi}$.
:::

::: exercise exr:ltwo-polarized {level=2}
Siano $f, g \in L^2(\mathbb{T})$.

1. Ricava l'@eq:ltwo-polarized dall'@eq:ltwo-parseval con l'identità di polarizzazione $4 \langle f, g \rangle = \sum_{k=0}^{3} i^{k} \lVert i^k f + g \rVert_2^2$.
2. Dimostra che $\widehat{f g}(n) = \sum_m \hat f(m) \hat g(n - m)$, con una serie assolutamente convergente.
:::

::: exercise exr:ltwo-dirac-lebesgue {level=2}
Sia $\mu$ una misura positiva finita su $\mathbb{T}$. Dimostra che $\frac{1}{2N+1} \sum_{|n| \le N} |\hat\mu(n)|^2 \to \sum_{a} \mu(\{a\})^2$. Scrivi il primo membro come $\iint D_N(\theta - \varphi) \, d\mu(\theta) \, d\mu(\varphi) / (2N + 1)$ e usa la convergenza dominata. Deduci che una misura i cui coefficienti tendono a $0$ non ha atomi.
:::

::: exercise exr:ltwo-sawtooth-sobolev {level=2}
Sia $f(\theta) = \theta$ su $(-\pi, \pi)$, prolungata con periodo $2\pi$. Dimostra che $f \in H^s(\mathbb{T})$ se e solo se $s < \frac12$, e calcola $\lVert f \rVert_2^2$ in due modi.
:::

::: exercise exr:ltwo-poisson-positive {level=2}
Sia $0 \le r < 1$. Dimostra che $c_n = r^{|n|}$ è una successione definita positiva, che la sua misura è $P_r(\theta) \, d\theta / 2\pi$, e controlla il risultato con il @thm:ltwo-herglotz, cioè $\mu(\mathbb{T}) = c_0$.
:::

::: exercise exr:ltwo-wiener-inverse {level=2}
Sia $f(\theta) = 2 + \cos \theta$ e $q = 2 - \sqrt 3$.

1. Fattorizza $2 + \cos \theta = \frac{1}{2q} (1 + q e^{i\theta})(1 + q e^{-i\theta})$ e sviluppa $1/f$ con due serie geometriche. Dimostra che $\widehat{1/f}(n) = \frac{1}{\sqrt 3} (\sqrt 3 - 2)^{|n|}$.
2. Dimostra che $\sum_n |\widehat{1/f}(n)| = 1$, e spiega questo valore valutando $1/f$ in $\pi$.
:::

::: exercise exr:ltwo-algebra {level=2}
1. Ricava la formula di convoluzione e la disuguaglianza di norma per i coefficienti di un prodotto nella Sezione 3.5 dalla parte 2 dell'@exr:ltwo-polarized.
2. Sia $f = \sum_{k \ge 1} k^{-2} e_{2^k}$. Dimostra che $\sum_n |\hat f(n)| < \infty$ ma $f \notin H^s(\mathbb{T})$ per ogni $s > 0$.
:::

::: exercise exr:ltwo-bernoulli-parseval {level=2}
Applica l'identità di Parseval a $g_k$ della @prop:ltwo-bernoulli per dimostrare che $\int_0^1 B_k(x)^2 \, dx = \frac{2 (k!)^2 \zeta(2k)}{(2\pi)^{2k}}$. Controlla i casi $k = 1$ e $k = 2$ integrando direttamente.
:::

::: exercise exr:ltwo-basel-compute {level=2 compute=true}
Esegui `BaselTail` di `examples/N8/parseval` per $N = 10, 100, 1000$ e $10^6$, e verifica che $N (\frac{\pi^2}{6} - \sum_{n \le N} n^{-2})$ è vicino a $1 - \frac{1}{2N}$. Dimostra le maggiorazioni $\frac{1}{N+1}$ e $\frac{1}{N}$ della Sezione 3.7 con una somma a cancellazione, e spiega perché la somma in virgola mobile perde cifre per $N = 10^6$ a meno che non si sommino prima i termini piccoli.
:::

::: exercise exr:ltwo-abel-proof {level=3}
Dai una seconda dimostrazione del @thm:ltwo-parseval-fejer con le medie di Abel. Usa la parte 2 del @cor:fejr-dirichlet-problem per dimostrare che $\lVert A_r f - f \rVert_2 \to 0$, calcola $\lVert A_r f \rVert_2^2 = \sum r^{2|n|} |\hat f(n)|^2$, e fai tendere $r \to 1$ per convergenza monotona.
:::

::: exercise exr:ltwo-sobolev-holder {level=3}
Sia $\frac12 < s < \frac32$ e $f \in H^s(\mathbb{T})$. Dimostra che $f$ è di Hölder d'ordine $s - \frac12$. Usa $|e^{inh} - 1| \le \min(|n| h, 2)$, spezza la serie in $|n| = 1/h$, e applica la disuguaglianza di Cauchy-Schwarz a ciascuna parte.
:::

::: exercise exr:ltwo-zygmund {level=3}
Sia $f$ a variazione limitata su $[-\pi, \pi]$ e di Hölder d'ordine $\alpha$ per un certo $\alpha > 0$. Dimostra che $\sum |\hat f(n)| < \infty$. Nella dimostrazione del @thm:ltwo-bernstein, maggiora $\lVert g_h \rVert_2^2$ con $\sup |g_h|$ moltiplicato per $\frac{1}{2\pi} \int |g_h|$, e dimostra che $\int_{-\pi}^{\pi} |g_h|$ è al più $2h$ volte la variazione di $f$.
:::

::: exercise exr:ltwo-herglotz-abel {level=3}
Sia $c$ definita positiva e $0 \le r < 1$. Dimostra che
$$ q_r(\theta) = \sum_{n \in \mathbb{Z}} r^{|n|} c_n e^{in\theta} = (1 - r^2) \sum_{j, k \ge 0} c_{j-k} \, r^{j+k} e^{i(j-k)\theta} \ge 0 , $$
e usa $q_r$ al posto di $p_N$ per dare una seconda dimostrazione del @thm:ltwo-herglotz.
:::

::: exercise exr:ltwo-bernstein-modulus {level=4}
La dimostrazione del @thm:ltwo-bernstein funziona con il modulo di continuità $\omega_f$ (@def:mcont-modulus) al posto della maggiorazione di Hölder. Dimostra che $\sum_{j \ge 0} 2^{j/2} \omega_f(2^{-j}) < \infty$ implica $\sum |\hat f(n)| < \infty$. Ricava il @thm:ltwo-bernstein, e mostra che anche $\omega_f(\delta) \le \delta^{1/2} |\log \delta|^{-2}$ per $\delta$ piccolo è sufficiente.
:::

::: exercise exr:ltwo-herglotz-harmonic {level=4 source=herglotz1911}
Herglotz enunciò il suo teorema per serie di potenze. Sia $F$ olomorfa sul disco unitario con $\operatorname{Re} F > 0$.

1. Sia $c_0 = \operatorname{Re} F(0)$, $c_n = F^{(n)}(0) / (2 \cdot n!)$ e $c_{-n} = \overline{c_n}$ per $n \ge 1$. Dimostra che $r^{|n|} c_n$ sono i coefficienti di $\theta \mapsto \operatorname{Re} F(r e^{i\theta})$, e deduci che $c$ è definita positiva.
2. Deduci che $F(z) = i \operatorname{Im} F(0) + \int_{\mathbb{T}} \frac{e^{i\theta} + z}{e^{i\theta} - z} \, d\mu(\theta)$ per una misura positiva finita $\mu$.
3. Deduci che una funzione armonica positiva sul disco è l'integrale di Poisson di una misura positiva.
:::
