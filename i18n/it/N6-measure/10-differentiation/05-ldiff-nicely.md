---
title: Insiemi che si restringono bene
source: content/N6-measure/10-differentiation/05-ldiff-nicely.md
source_hash: "206efd2e"
translator: agent
reviewed_by: ""
---

Le palle del @thm:ldiff-lebesgue-differentiation possono essere sostituite da altri insiemi. Non è necessario che contengano $x$, né che siano centrati in $x$. Devono soltanto occupare una frazione fissata di una palla intorno a $x$.

::: definition def:ldiff-shrink-nicely (Insiemi che si restringono bene)
Una successione di insiemi misurabili $E_1, E_2, \dots$ in $\mathbb{R}^n$ **si restringe bene** a $x$ se esistono raggi $r_k \to 0$ e una costante $\kappa > 0$ tali che
$$ E_k \subseteq B(x, r_k) \qquad \text{e} \qquad m(E_k) \ge \kappa \, m(B(x, r_k)) \qquad \text{per ogni } k . $$
:::

::: proposition prop:ldiff-nicely (Medie su insiemi che si restringono bene)
Sia $x$ un punto di Lebesgue di $f \in L^1_{\mathrm{loc}}(\mathbb{R}^n)$ e siano $E_k$ insiemi che si restringono bene a $x$. Allora
$$ \lim_{k \to \infty} \frac{1}{m(E_k)} \int_{E_k} f \, dm = f(x) . $$
:::

::: proof
Come nell'@eq:ldiff-average-error, con $B_k = B(x, r_k)$,
$$ \Big| \frac{1}{m(E_k)} \int_{E_k} f \, dm - f(x) \Big| \le \frac{1}{\kappa \, m(B_k)} \int_{B_k} |f(y) - f(x)| \, dy , $$
che tende a $0$ per l'@eq:ldiff-lebesgue-point.
:::

Su $\mathbb{R}$ gli intervalli $(x, x + h_k]$ e $(x - h_k, x]$ con $h_k \to 0$ si restringono bene a $x$, con $r_k = 2h_k$ e $\kappa = \frac14$. Lo stesso vale per gli intervalli diadici: per ogni $k$, $x$ appartiene a un intervallo $I_k = (j 2^{-k}, (j + 1) 2^{-k}]$, e $I_k \subseteq B(x, 2^{1-k})$ con $m(I_k) = \frac14 m(B(x, 2^{1-k}))$. Per $\nu = g \cdot m$ con $g$ integrabile su $[0, 1]$, i rapporti diadici $\nu(I_k) / m(I_k)$ della @fig:radn-ratios tendono quindi a $g(x)$ in ogni punto di Lebesgue di $g$, e dunque quasi ovunque. Questa è la promessa della @sec:radn-theorem.

In $\mathbb{R}^2$ i quadrati $[0, h]^2$ si restringono bene all'angolo $0$ per $h \to 0$. I rettangoli sottili no, come mostra la @fig:ldiff-nicely. La condizione $m(E_k) \ge \kappa \, m(B(x, r_k))$ impedisce agli insiemi di essere molto più sottili della palla.

::: figure fig:ldiff-nicely {fig=n6-ldiff-nicely width=0.95}
A sinistra: gli intervalli diadici $I_k$ che contengono $x = 0.3$ per $k = 1, \dots, 5$ (a colori), ciascuno dentro la finestra $B(x, 2^{1-k})$ (grigio). A destra: i rettangoli $[0, h] \times [0, h^2]$ per $h = 1$, $0.7$ e $0.45$, e i quarti di circonferenza centrati in $0$ e passanti per i loro angoli opposti (tratteggiati). Un disco $B(0, r)$ che contiene uno di questi rettangoli ha $r \ge h$, quindi il rettangolo occupa al più la frazione $\frac{h}{\pi}$ del disco. Questa frazione tende a $0$, e i rettangoli non si restringono bene.
:::

Anche le medie con un peso sono medie locali. Questo comprende i mollificatori della @def:lsp-mollifier.

::: proposition prop:ldiff-approximate-identity (Identità approssimate)
Sia $\varphi$ una funzione misurabile limitata su $\mathbb{R}^n$ che è $0$ fuori da $B(0, 1)$, con $\int \varphi = 1$, e sia $\varphi_\varepsilon(x) = \varepsilon^{-n} \varphi(x / \varepsilon)$. Per $f \in L^1_{\mathrm{loc}}(\mathbb{R}^n)$, $f * \varphi_\varepsilon(x) \to f(x)$ per $\varepsilon \to 0$ in ogni punto di Lebesgue $x$ di $f$, quindi quasi ovunque.
:::

::: proof
Sia $|\varphi| \le L$. Allora $\varphi_\varepsilon$ è $0$ fuori da $B(0, \varepsilon)$, $|\varphi_\varepsilon| \le L \varepsilon^{-n}$ e $\int \varphi_\varepsilon = 1$ per la @prop:lint-translation. Quindi
$$ |f * \varphi_\varepsilon(x) - f(x)| = \Big| \int (f(x - y) - f(x)) \, \varphi_\varepsilon(y) \, dy \Big| \le \frac{L}{\varepsilon^n} \int_{B(0, \varepsilon)} |f(x - y) - f(x)| \, dy . $$
L'applicazione $y \mapsto x - y$ manda $B(0, \varepsilon)$ su $B(x, \varepsilon)$ e conserva la misura di Lebesgue (@prop:omeas-dilation). Quindi il secondo membro è $L \, m(B(0, 1))$ volte la media di $|f(z) - f(x)|$ su $B(x, \varepsilon)$, che tende a $0$.
:::

Per un mollificatore $\varphi$ e $f \in L^p(\mathbb{R}^n)$ con $1 \le p < \infty$, $f * \varphi_\varepsilon \to f$ in $L^p$ (@prop:lsp-mollify), e ora anche quasi ovunque.

::: check chk:ldiff-nicely
1. Gli intervalli $(x + h, x + 2h)$ si restringono bene a $x$ per $h \to 0$? Con quali $r$ e $\kappa$?
2. I dischi $B(x, h^2)$ si restringono bene a $x$ in $\mathbb{R}^2$ per $h \to 0$? E i dischi $B(x + (h, 0), h)$?
:::
