---
title: Esercizi
source: content/N6-measure/10-differentiation/exercises.md
source_hash: "a38efe11"
translator: agent
reviewed_by: ""
---

::: exercise exr:ldiff-indicator-maximal {level=1}
Sia $f = \mathbf{1}_{[0, 1]}$ su $\mathbb{R}$. Trova $Mf(x)$ per ogni $x$. Verifica che $Mf$ è semicontinua inferiormente e che $Mf$ non è integrabile.
:::

::: exercise exr:ldiff-step-points {level=1}
Sia $f = \sum_{i=1}^{k} c_i \mathbf{1}_{[t_{i-1}, t_i)}$ una funzione a gradini con $t_0 < t_1 < \dots < t_k$. Trova tutti i punti di Lebesgue di $f$.
:::

::: exercise exr:ldiff-square-corner {level=1}
Sia $E = [0, 1]^2$ in $\mathbb{R}^2$. Trova il limite di $m(E \cap B(x, r)) / m(B(x, r))$ per $r \to 0$ nell'angolo $x = (0, 0)$ e nel punto $x = (\frac12, 0)$ di un lato.
:::

::: exercise exr:ldiff-sqrt {level=1}
Dimostra che $F(x) = \sqrt{x}$ è assolutamente continua su $[0, 1]$, ma non è di Lipschitz su questo intervallo.
:::

::: exercise exr:ldiff-maximal-log {level=2}
Sia $f(x) = \frac{1}{x \log^2 x}$ per $0 < x < \frac12$ e $f = 0$ altrove. Dimostra che $f \in L^1(\mathbb{R})$ e che $Mf(x) \ge \frac{1}{2x \lvert \log x \rvert}$ per $0 < x < \frac14$. Deduci che $Mf$ non è localmente integrabile.
:::

::: exercise exr:ldiff-two-indicators {level=2}
Sia $f = \mathbf{1}_{[0, 1]} + \mathbf{1}_{[2, 3]}$. Trova $Mf(\frac32)$ e $Mf(x)$ per $x \ge 3$. Per $0 < \alpha \le \frac14$, trova $m\{Mf > \alpha\}$ e confrontalo con la stima del @thm:ldiff-maximal-inequality.
:::

::: exercise exr:ldiff-window-average {level=2}
Sia $\varphi = \frac12 \mathbf{1}_{[-1, 1]}$ su $\mathbb{R}$ e $\varphi_\varepsilon(x) = \varepsilon^{-1} \varphi(x / \varepsilon)$. Dimostra che $f * \varphi_\varepsilon(x) = A_\varepsilon f(x)$. Per $f = \mathbf{1}_{[0, 1]}$, trova il limite di $f * \varphi_\varepsilon(0)$ per $\varepsilon \to 0$.
:::

::: exercise exr:ldiff-ac-bv {level=2}
Dimostra che una funzione assolutamente continua su $[a, b]$ ha variazione limitata. Poi trova una funzione a variazione limitata su $[0, 1]$ che non è assolutamente continua.
:::

::: exercise exr:ldiff-half-density {level=2}
Sia $E \subseteq \mathbb{R}$ misurabile e supponi che $\frac{m(E \cap I)}{m(I)} \le \frac12$ per ogni intervallo aperto limitato $I$. Dimostra che $m(E) = 0$.
:::

::: exercise exr:ldiff-jump-derivative {level=2}
Sia $J(x) = \sum_{k} d_k \mathbf{1}_{[x_k, \infty)}(x)$ con $d_k > 0$, $\sum_k d_k < \infty$ e punti distinti $x_k$. Usa la @prop:ldiff-measure-derivative per dimostrare che $J' = 0$ quasi ovunque.
:::

::: exercise exr:ldiff-vitali-proof {level=3}
Dimostra la parte 2 del @thm:ldiff-vitali-lemma. Sia $R < \infty$ l'estremo superiore dei raggi. Dividi le palle in classi con raggi in $(2^{-j-1} R, 2^{-j} R]$. Scegli in ogni classe, una dopo l'altra, una sottofamiglia disgiunta massimale, e dimostra che ogni palla $B$ incontra una palla scelta $B'$ con $B \subseteq 5B'$.
:::

::: exercise exr:ldiff-dyadic-maximal {level=3}
Per $f \in L^1(\mathbb{R})$, sia $M_d f(x)$ l'estremo superiore delle medie di $\lvert f \rvert$ sugli intervalli diadici $[j 2^{-k}, (j + 1) 2^{-k})$ che contengono $x$, con $k \in \mathbb{Z}$. Dimostra che $m\{M_d f > \alpha\} \le \frac{1}{\alpha} \lVert f \rVert_1$. Usa gli intervalli diadici massimali con media maggiore di $\alpha$.
:::

::: exercise exr:ldiff-lp-points {level=3}
Sia $1 \le p < \infty$ e sia $f$ misurabile con $\lvert f \rvert^p \in L^1_{\mathrm{loc}}(\mathbb{R}^n)$. Dimostra che per quasi ogni $x$ si ha $A_r(\lvert f - f(x) \rvert^p)(x) \to 0$ per $r \to 0$. Applica il @thm:ldiff-lebesgue-differentiation a $\lvert f - q \rvert^p$ per ogni $q$ razionale.
:::

::: exercise exr:ldiff-ftc-proof {level=3}
Sia $F$ assolutamente continua su $[a, b]$. Dimostra che $V_a^b(F) = \int_a^b \lvert F' \rvert$, una generalizzazione dell'@eq:bv-variation-integral. Usa la funzione di variazione $v$ della dimostrazione del @thm:ldiff-ftc.
:::

::: exercise exr:ldiff-hardylittlewood1930 {level=4 source=hardylittlewood1930}
Hardy e Littlewood [@hardylittlewood1930] presero medie sugli intervalli con un estremo in $x$. Sia $M^+ f(x) = \sup_{h > 0} \frac1h \int_x^{x + h} \lvert f \rvert$. Per $f \in L^1(\mathbb{R})$ e $\alpha > 0$, dimostra che $m\{M^+ f > \alpha\} \le \frac{1}{\alpha} \lVert f \rVert_1$, con costante $1$. Applica il lemma del sole nascente di F. Riesz a $G(x) = \int_0^x \lvert f \rvert - \alpha x$.
:::

::: exercise exr:ldiff-vitali1908 {level=4 source=vitali1908}
Vitali [@vitali1908] dimostrò un teorema di ricoprimento per un ricoprimento di Vitali: una famiglia $\mathcal{V}$ di intervalli chiusi di lunghezza positiva tale che ogni $x \in E$ appartiene a intervalli di $\mathcal{V}$ di lunghezza piccola quanto si vuole. Sia $E \subseteq \mathbb{R}$ limitato. Dimostra che esistono intervalli disgiunti $I_1, I_2, \dots$ in $\mathcal{V}$ con $m(E \setminus \bigcup_k I_k) = 0$. Scegli $I_{k+1}$ con lunghezza maggiore della metà della massima lunghezza ancora possibile, e usa $5 I_k$.
:::

::: exercise exr:ldiff-compute {level=2 compute=true}
Con il pacchetto Go `maximal`, che implementa l'@alg:ldiff-maximal, prendi la successione `Sparse(1000, 0.01, 1)` di zeri e uni. Conta i punti con $Ma > \alpha$ per $\alpha = 0.05$, $0.1$, $0.25$ e $0.5$. Confronta i conteggi con la stima discreta $\frac{3}{\alpha} \sum_j \lvert a_j \rvert$.
:::

::: exercise exr:ldiff-lean {level=2 lean=true}
In Lean con Mathlib, dimostra che la media di una costante su una palla $B(x, r)$ in $\mathbb{R}$ con $r > 0$ è la costante stessa. Poi trova l'enunciato del @thm:ldiff-lebesgue-differentiation per una famiglia di Vitali.
:::
