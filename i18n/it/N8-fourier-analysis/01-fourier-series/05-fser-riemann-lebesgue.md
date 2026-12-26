---
title: Il lemma di Riemann-Lebesgue
source: content/N8-fourier-analysis/01-fourier-series/05-fser-riemann-lebesgue.md
source_hash: "80ea20a9"
translator: agent
reviewed_by: ""
---

La regolarità dà un decadimento con una velocità precisa. Senza alcuna regolarità i coefficienti tendono comunque a $0$, ma nessuna velocità è garantita. Questo è il **lemma di Riemann-Lebesgue**. Riemann lo dimostrò per il suo integrale nel 1854 [@riemann1867], e Lebesgue per il suo [@lebesgue1906].

::: theorem thm:fser-riemann-lebesgue (Lemma di Riemann-Lebesgue)
Per ogni $f \in L^1(\mathbb{T})$,
$$ \hat f(n) \to 0 \qquad \text{per } |n| \to \infty . $$
:::

::: proof
Supponi dapprima $f = \mathbf{1}_{[a, b]}$ su $[-\pi, \pi]$, con $-\pi \le a < b \le \pi$. Per $n \ne 0$,
$$ \hat f(n) = \frac{1}{2\pi} \int_a^b e^{-i n \theta} \, d\theta = \frac{e^{-i n a} - e^{-i n b}}{2\pi i n} , \qquad |\hat f(n)| \le \frac{1}{\pi |n|} . $$
Quindi $\hat s(n) \to 0$ per ogni funzione a gradini $s = \sum_i c_i \mathbf{1}_{[a_i, b_i]}$ su $[-\pi, \pi]$, per linearità.

Ora sia $f \in L^1(\mathbb{T})$ e $\varepsilon > 0$. Estendi $f|_{[-\pi, \pi]}$ per $0$ a una funzione di $L^1(\mathbb{R})$. Per il @thm:lsp-dense esiste una funzione a gradini $s$ su $\mathbb{R}$ con $\int_{\mathbb{R}} |f - s| < \varepsilon$. La sua restrizione a $[-\pi, \pi]$ è ancora una funzione a gradini, e $\lVert f - s \rVert_1 < \varepsilon / 2\pi$ in $L^1(\mathbb{T})$. Per l'@eq:fser-coefficient-bound,
$$ |\hat f(n)| \le |\widehat{(f - s)}(n)| + |\hat s(n)| \le \lVert f - s \rVert_1 + |\hat s(n)| < \varepsilon $$
per ogni $|n|$ abbastanza grande.
:::

::: lean thm:fser-riemann-lebesgue
:::

N1 ha dimostrato lo stesso enunciato per l'integrale $\int_a^b f(x) \sin \lambda x \, dx$ di una funzione $f$ integrabile secondo Riemann, con $\lambda$ reale che tende a $\infty$ (@exr:ftc-riemann-lebesgue). L'@exr:fser-riemann-lebesgue-translation dà una seconda dimostrazione, dalla continuità della traslazione.

La @fig:fser-riemann-lebesgue mostra il meccanismo. La media di $f(\theta) \cos n\theta$ è la parte reale di $\hat f(n)$ per una funzione reale $f$. Al crescere di $n$, $f$ varia poco su un periodo di $\cos n\theta$, e i archi positivi e negativi si cancellano.

::: figure fig:fser-riemann-lebesgue {fig=n8-fser-riemann-lebesgue width=0.95}
La funzione $e^{\theta/2} \cos n\theta$ su $(-\pi, \pi)$ per $n = 1$, $5$ e $20$, tra le curve tratteggiate $\pm e^{\theta/2}$. Le medie sono $-0.2930$, $-0.01451$ e $0.000915$, i valori di $(-1)^n \sinh(\pi/2) / (2\pi (\frac14 + n^2))$.
:::

## L'applicazione di Fourier

Per l'@eq:fser-coefficient-bound e per il lemma, l'applicazione $f \mapsto \hat f$ è un'applicazione lineare limitata
$$ L^1(\mathbb{T}) \to c_0(\mathbb{Z}) , \qquad \sup_n |\hat f(n)| \le \lVert f \rVert_1 , $$
nello spazio delle successioni su $\mathbb{Z}$ che tendono a $0$ a entrambe le estremità, con la norma del sup. N7 ha studiato questa applicazione nella forma reale, con i coefficienti $a_k$ e $b_k$ (@prop:omap-fourier-not-onto). Lì ha dimostrato che l'applicazione va in $c_0$, con il ragionamento qui sopra, che è iniettiva e, per il teorema dell'inverso limitato, che non è suriettiva. La Sezione 1.7 dà una seconda dimostrazione dell'iniettività.

## Nessuna velocità garantita

::: example ex:fser-slow-decay (Coefficienti che decadono lentamente quanto si vuole)
Sia $\varepsilon_n > 0$ con $\varepsilon_n \to 0$. Scegli $n_1 < n_2 < \dots$ con $\varepsilon_{n_k} \le 2^{-k}$, e sia
$$ f(\theta) = \sum_{k = 1}^{\infty} 2^{-k} e^{i n_k \theta} . $$
Il criterio di Weierstrass, con le maggiorazioni $2^{-k}$, mostra che la serie converge uniformemente, quindi $f$ è continua su $\mathbb{T}$. Integrando termine a termine, come nella @prop:fser-poisson-coefficients, ottieni $\hat f(n_k) = 2^{-k} \ge \varepsilon_{n_k}$ per ogni $k$. Quindi $|\hat f(n)| \ge \varepsilon_n$ per infiniti $n$: nessuna successione che tende a $0$ maggiora i coefficienti di ogni funzione continua.
:::

::: check chk:fser-riemann-lebesgue
1. Trova i coefficienti di $\mathbf{1}_{[0, \pi/2]}$ e verifica che tendono a $0$.
2. $|\theta|^{-1/2}$ appartiene a $L^1(\mathbb{T})$? Che cosa dice il lemma sui suoi coefficienti?
3. Esiste una $f \in L^1(\mathbb{T})$ con $\hat f(n) = 1$ per ogni $n$?
:::
