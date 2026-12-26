---
title: La completezza
source: content/N6-measure/08-lp-spaces/03-lsp-complete.md
source_hash: "904bbe8f"
translator: agent
reviewed_by: ""
---

N3 ha mostrato che le funzioni continue su $[0, 1]$ non sono complete rispetto alla distanza $\int |f - g|$ (@prop:cmpl-l1-incomplete). Le loro successioni di Cauchy hanno bisogno di limiti che non sono funzioni continue, e l'integrale di Lebesgue li dà. L'idea della dimostrazione è passare a una sottosuccessione che converge rapidamente e maggiorare tutti i suoi termini con una sola funzione.

## Una successione di Cauchy rapida

Siano $h_1, h_2, \dots$ funzioni di $L^1$ con $\lVert h_{k+1} - h_k \rVert_1 \le 2^{-k}$. Allora $h_k = h_1 + \sum_{j < k} (h_{j+1} - h_j)$, e ogni $|h_k|$ è sotto l'inviluppo
$$ G = |h_1| + \sum_{j=1}^{\infty} |h_{j+1} - h_j| . $$ {#eq:lsp-envelope}
Per la @prop:mct-series, $\int G \le \int |h_1| + \sum_j 2^{-j} < \infty$. Quindi $G$ è finita quasi ovunque, e dove è finita la serie converge assolutamente. La @fig:lsp-fast-cauchy mostra una successione di questo tipo.

::: figure fig:lsp-fast-cauchy {fig=n6-lsp-fast-cauchy width=0.95}
A sinistra: le funzioni a gradini $h_1, \dots, h_4$, dove $h_{k+1} - h_k = \pm \mathbf{1}_{I_k}$ con intervalli di lunghezza $|I_k| = 2^{-k-1}$ e segni alterni. Ogni gradino modifica $h_k$ di $1$ su un intervallo più corto. A destra: l'inviluppo $G_4 = |h_1| + \sum_{j < 4} |h_{j+1} - h_j|$ (tratteggiato) sta sopra $|h_4|$.
:::

## Il teorema di Riesz-Fischer

::: theorem thm:lsp-riesz-fischer (Teorema di Riesz-Fischer)
Sia $1 \le p \le \infty$. Allora $L^p(\mu)$ è completo, quindi è uno spazio di Banach (@def:nsp-banach-space). Se $\lVert f_n - f \rVert_p \to 0$, allora una sottosuccessione di $(f_n)$ converge a $f$ quasi ovunque.
:::

::: proof
Sia $p < \infty$ e sia $(f_n)$ una successione di Cauchy in $L^p$. Scegli $n_1 < n_2 < \cdots$ con $\lVert f_m - f_n \rVert_p \le 2^{-k}$ per $m, n \ge n_k$, e poni $h_k = f_{n_k}$. Sia $G$ come nell'@eq:lsp-envelope, e sia $G_K = |h_1| + \sum_{j < K} |h_{j+1} - h_j|$ la sua somma parziale, come nella @fig:lsp-fast-cauchy. Per la disuguaglianza di Minkowski, $\lVert G_K \rVert_p \le \lVert h_1 \rVert_p + 1$. Poiché $G_K^p \uparrow G^p$, il teorema della convergenza monotona dà $\lVert G \rVert_p \le \lVert h_1 \rVert_p + 1 < \infty$. Quindi $G < \infty$ quasi ovunque.

Dove $G$ è finita, la serie $h_1 + \sum_j (h_{j+1} - h_j)$ converge assolutamente, quindi $h_k(x)$ ha un limite $f(x)$. Poni $f = 0$ sull'insieme di misura nulla dove $G = \infty$. Allora $f$ è misurabile (@thm:mfn-limits), e $|f| \le G$ perché ogni $|h_k| \le G$. Quindi $f \in L^p$, e $|h_k - f|^p \le (2G)^p$, che è integrabile. Per il teorema della convergenza dominata, $\lVert h_k - f \rVert_p \to 0$. Infine, per $n \ge n_k$,
$$ \lVert f_n - f \rVert_p \le \lVert f_n - h_k \rVert_p + \lVert h_k - f \rVert_p \le 2^{-k} + \lVert h_k - f \rVert_p , $$
quindi $f_n \to f$ in $L^p$. Se già $f_n \to f$ in $L^p$, allora $(f_n)$ è una successione di Cauchy, e la sottosuccessione $(h_k)$ qui sopra converge quasi ovunque a un limite che coincide con $f$ in $L^p$, cioè quasi ovunque.

Sia $p = \infty$. Gli insiemi $\{|f_n| > \lVert f_n \rVert_\infty\}$ e $\{|f_m - f_n| > \lVert f_m - f_n \rVert_\infty\}$ hanno misura nulla, e così anche la loro unione $N$. Fuori da $N$ la successione è uniformemente di Cauchy, quindi converge uniformemente a una funzione limitata $f$. Poni $f = 0$ su $N$. Allora $f$ è misurabile (@thm:mfn-limits), e $\lVert f_n - f \rVert_\infty \le \sup_{x \notin N} |f_n(x) - f(x)| \to 0$. Se già $f_n \to f$ in $L^\infty$, allora $|f_n - f| \le \lVert f_n - f \rVert_\infty$ quasi ovunque per ogni $n$, quindi l'intera successione converge a $f$ quasi ovunque.
:::

La sottosuccessione è necessaria. La @sec:lsp-modes dà una successione con $\lVert f_n \rVert_p \to 0$ che non converge in alcun punto. Per la misura di conteggio su $\mathbb{N}$ il teorema afferma che ogni $\ell^p$ è completo, come N3 ha dimostrato per $\ell^2$ (@prop:cmpl-l2-complete).

Nella @sec:lsp-dense usiamo il teorema con la densità delle funzioni a gradini per dimostrare il @thm:leb-l1-complete.

::: check chk:lsp-complete
1. Sia $h_k = \sum_{j < k} 2^{-j} \mathbf{1}_{[0, 2^{-j}]}$ su $[0, 1]$, con $h_1 = 0$. Calcola $\lVert h_{k+1} - h_k \rVert_1$ e l'inviluppo $G$.
2. Nella dimostrazione, perché vale $\lVert G_K \rVert_p \le \lVert h_1 \rVert_p + 1$?
3. Una successione uniformemente di Cauchy di funzioni limitate è una successione di Cauchy in $L^\infty$?
:::
