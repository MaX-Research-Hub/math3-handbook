---
title: Il teorema di Riesz-Fischer
source: content/N8-fourier-analysis/03-l2-theory/03-ltwo-riesz-fischer.md
source_hash: "52ce1d8c"
translator: agent
reviewed_by: ""
---

Sia $\ell^2(\mathbb{Z})$ lo spazio delle successioni complesse $c = (c_n)_{n \in \mathbb{Z}}$ con $\sum_n |c_n|^2 < \infty$. È uno spazio di Hilbert con $\langle a, c \rangle = \sum_n \overline{a_n} c_n$, lo spazio $L^2$ rispetto alla misura di conteggio su $\mathbb{Z}$, che è completo per il @thm:lsp-riesz-fischer. Per la disuguaglianza di Bessel, i coefficienti di $f \in L^2(\mathbb{T})$ formano una successione $\hat f \in \ell^2(\mathbb{Z})$. Ogni successione di $\ell^2(\mathbb{Z})$ si ottiene in questo modo?

::: theorem thm:ltwo-riesz-fischer (Il teorema di Riesz-Fischer per la circonferenza)
Sia $c \in \ell^2(\mathbb{Z})$. Esiste una $f \in L^2(\mathbb{T})$ con $\hat f(n) = c_n$ per ogni $n$, ed è unica a meno di uguaglianza quasi ovunque. Le somme parziali $\sum_{|n| \le N} c_n e_n$ convergono a $f$ in $L^2(\mathbb{T})$. L'applicazione $f \mapsto \hat f$ è un isomorfismo unitario di $L^2(\mathbb{T})$ su $\ell^2(\mathbb{Z})$.
:::

::: proof
Sia $P_N = \sum_{|n| \le N} c_n e_n$. Per $M > N$, l'ortonormalità dà $\lVert P_M - P_N \rVert_2^2 = \sum_{N < |n| \le M} |c_n|^2$, che tende a $0$ al crescere di $N$, poiché $\sum |c_n|^2$ converge. Quindi $(P_N)$ è una successione di Cauchy. Lo spazio $L^2(\mathbb{T})$ è completo (@thm:lsp-riesz-fischer), quindi $P_N \to f$ per una certa $f \in L^2(\mathbb{T})$. Per $m$ fisso e $N \ge |m|$, $\langle e_m, P_N \rangle = c_m$, e $|\langle e_m, f - P_N \rangle| \le \lVert f - P_N \rVert_2 \to 0$. Quindi $\hat f(m) = c_m$. L'unicità è la parte 3 del @thm:ltwo-parseval-fejer.

L'applicazione $f \mapsto \hat f$ è lineare. Conserva le norme per il @thm:ltwo-parseval-fejer e i prodotti scalari per la @prop:ltwo-polarized, ed è suriettiva per la prima parte. Quindi è unitaria.
:::

::: lean thm:ltwo-riesz-fischer
:::

Questo è il **teorema di Riesz-Fischer per la circonferenza** [@riesz1907a; @fischer1907]. Il nome del @thm:lsp-riesz-fischer viene da qui: la completezza di $L^2$ è il passo che produce $f$. Con il @thm:hilb-parseval, dice che $L^2(\mathbb{T})$ e $\ell^2(\mathbb{Z})$ sono due forme di uno stesso spazio di Hilbert. Un calcolo in uno spazio si può fare nell'altro, come mostra la @fig:ltwo-isometry.

::: figure fig:ltwo-isometry {fig=n8-ltwo-isometry width=0.95}
(a) L'onda quadra $f$ in $L^2(\mathbb{T})$, con energia $\lVert f \rVert_2^2 = 1$. (b) La sua successione $|\hat f(n)|$ in $\ell^2(\mathbb{Z})$ per $|n| \le 15$, con $|\hat f(n)| = \frac{2}{\pi |n|}$ per $n$ dispari. I quadrati di questi numeri hanno somma $1$. La somma dei numeri stessi diverge.
:::

L'onda quadra mostra che cosa aggiunge il teorema al Capitolo 1. I suoi coefficienti $\frac{2}{\pi i n}$, per $n$ dispari, hanno $\sum |\hat f(n)| = \infty$, quindi il @thm:fser-absolute-convergence non si applica. Sono a quadrato sommabile, con $\sum |\hat f(n)|^2 = 1$ per l'@eq:ltwo-slope. Quindi la serie converge all'onda quadra in $L^2(\mathbb{T})$, con errore $\lVert f - S_N f \rVert_2$ come nella @fig:ltwo-fejer. La convergenza nei punti richiede il Capitolo 2.

L'isometria permette anche di sommare serie. La funzione $f(\theta) = \theta^2$ su $(-\pi, \pi)$ è continua su $\mathbb{T}$ e di classe $C^1$ a tratti. La sua derivata $f'(\theta) = 2\theta$ su $(-\pi, \pi)$ ha coefficienti $2 (-1)^n i / n$ per $n \ne 0$ (@ex:fser-jumps). Per la @prop:fser-derivative, $\hat f(n) = 2 (-1)^n / n^2$ per $n \ne 0$, senza integrazione per parti, e $\hat f(0) = \frac{\pi^2}{3}$.

::: corollary cor:ltwo-zeta-four (La somma dei reciproci delle quarte potenze)
$$ \zeta(4) = \sum_{n \ge 1} \frac{1}{n^4} = \frac{\pi^4}{90} \approx 1.0823232 . $$
:::

::: proof
Con questi coefficienti, l'@eq:ltwo-parseval per $\theta^2$ è il calcolo dell'@exr:hilb-basel-four: $\frac{\pi^4}{5} = \frac{\pi^4}{9} + 8 \zeta(4)$.
:::

::: lean cor:ltwo-zeta-four
:::

La Sezione 3.7 determina tutti i valori $\zeta(2k)$ in una volta sola.

::: check chk:ltwo-riesz-fischer
1. Esiste una $f \in L^2(\mathbb{T})$ con $\hat f(n) = 1$ per ogni $n$?
2. Dimostra che esiste una $f \in L^2(\mathbb{T})$ con $\hat f(n) = \frac{1}{|n|}$ per $n \ne 0$ e $\hat f(0) = 0$, e che è reale e pari.
3. Perché la dimostrazione del @thm:ltwo-riesz-fischer richiede la completezza di $L^2(\mathbb{T})$?
:::
