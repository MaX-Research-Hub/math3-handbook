---
title: "Spazi $L^p$"
source: content/N6-measure/08-lp-spaces/index.md
source_hash: "3728cd81"
translator: agent
reviewed_by: ""
---

Quanto è grande una funzione? Prendi $f = 2$ su $[0, \frac14]$ e $f = 1$ su $(\frac14, 1]$, disegnata nella @fig:lsp-opening. L'area sotto $|f|$ è $\frac54$. L'area sotto $f^2$ è $\frac74$, una specie di energia, e la sua radice quadrata è $\sqrt{7/4} \approx 1.32$. L'altezza di $f$ è $2$. Ciascun numero misura la grandezza di $f$ a modo suo, e ciascuno definisce una distanza tra due funzioni.

::: figure fig:lsp-opening {fig=n6-lsp-opening width=0.95}
Tre misure della grandezza di una funzione $f$ su $[0, 1]$. A sinistra: l'area sotto $|f|$ è $\lVert f \rVert_1 = 1.25$. Al centro: l'area sotto $f^2$ è $\frac74$, e $\lVert f \rVert_2 = \sqrt{7/4} \approx 1.32$. A destra: l'altezza è $\lVert f \rVert_\infty = 2$.
:::

Questo capitolo studia gli spazi $L^p$ delle funzioni che hanno grandezza finita, un tipo di grandezza per ogni $p$. La grandezza $\lVert f \rVert_p$ è definita per $1 \le p \le \infty$ (@sec:lsp-norms). Le disuguaglianze di Young, Hölder e Minkowski la rendono una norma (@sec:lsp-holder). Con questa norma ogni $L^p$ è completo (@sec:lsp-complete), e per $p < \infty$ le funzioni semplici sono dense, e le funzioni a gradini e le funzioni continue sono dense in $L^p(\mathbb{R}^n)$ (@sec:lsp-dense). Le funzioni possono convergere in modi diversi, e la @sec:lsp-modes li confronta. La convoluzione con una gobba stretta regolarizza una funzione e la cambia poco in $L^p$ (@sec:lsp-convolution). Lo spazio $L^2$ ha un prodotto scalare, e in un insieme convesso chiuso c'è sempre un punto più vicino a un punto dato (@sec:lsp-hilbert). La @sec:lsp-compact dice quali insiemi di $L^p$ sono compatti, e l'ultima sezione legge il capitolo nel linguaggio di P1 (@sec:lsp-link-p1).

## Obiettivi

Dopo questo capitolo potrai:

- calcolare le norme $L^p$ di una funzione, stabilire per quali $p$ appartiene a $L^p$ e confrontare gli spazi $L^p$ per diversi $p$;
- dimostrare le disuguaglianze di Young, Hölder, Minkowski e Jensen e usarle per stimare integrali;
- dimostrare che $L^p$ è completo, che le funzioni semplici sono dense per $p < \infty$ e che le funzioni a gradini e le funzioni continue sono dense in $L^p(\mathbb{R}^n)$;
- distinguere la convergenza quasi ovunque, in misura e in $L^p$, con un controesempio per ogni implicazione mancante;
- regolarizzare una funzione con un mollificatore e trovare il punto più vicino in un insieme convesso chiuso di $L^2$;
- verificare la compattezza di un insieme di $L^p(\mathbb{R}^n)$ con il teorema di Kolmogorov-Riesz.

## Prerequisiti

Dai Capitoli 2, 3 e 4 servono le misure, la regolarità e le scale a gradini (@def:salg-measure, @thm:salg-continuity, @thm:omeas-regularity, @thm:mfn-simple-approx). Dal Capitolo 5 servono l'integrale e le sue regole (@def:lint-integrable, @prop:lint-zero-ae, @prop:lint-finite-ae, @prop:lint-markov, @prop:lint-translation). Dal Capitolo 6 servono i teoremi di convergenza (@thm:mct-monotone, @thm:mct-dominated, @prop:mct-borel-cantelli), e dal Capitolo 7 il teorema di Tonelli e la convoluzione (@thm:fub-tonelli, @def:fub-convolution). Da N3 servono gli spazi normati, la completezza e la compattezza (@def:nsp-normed-space, @def:nsp-banach-space, @cor:cpt-closed-totally-bounded, @thm:asc-arzela-ascoli). Da A1 serve il prodotto scalare (@def:inner-product-space).
