---
title: "Il teorema di Plancherel"
source: content/N8-fourier-analysis/06-plancherel/index.md
source_hash: "44bd4be7"
translator: agent
reviewed_by: ""
---

La funzione indicatrice $\chi = \mathbf{1}_{[-1/2, 1/2]}$ ha trasformata $\hat \chi(\xi) = \frac{\sin \pi \xi}{\pi \xi}$. Nel Capitolo 5 abbiamo visto che il quadrato di questa trasformata ha integrale $1$ sulla retta (@eq:ftr-sinc-square). Anche il quadrato di $\chi$ ha integrale $1$ (@fig:plch-opening). Questo capitolo dimostra che una funzione e la sua trasformata hanno sempre lo stesso integrale del quadrato, e usa questo fatto per definire la trasformata di ogni funzione a quadrato integrabile.

::: figure fig:plch-opening {fig=n8-plch-opening width=0.95}
A sinistra: $\chi^2$, il quadrato della funzione indicatrice, con area $1$. A destra: $\big(\frac{\sin \pi \xi}{\pi \xi}\big)^2$ su $[-4, 4]$. L'area in ombra su $[-4, 4]$ è $0.9747$, mentre su tutta la retta è $1$.
:::

La funzione $\frac{\sin \pi x}{\pi x}$ è a quadrato integrabile, ma non è integrabile, quindi l'integrale della @def:ftr-fourier-transform non ne definisce la trasformata. La sua trasformata dovrebbe essere la funzione indicatrice. Il teorema di Plancherel rende preciso questo fatto: la trasformata si estende a un'applicazione di $L^2(\mathbb{R}^n)$ in sé che conserva lunghezze e angoli.

## Obiettivi

Dopo questo capitolo potrai:

- dimostrare $\lVert \hat f \rVert_2 = \lVert f \rVert_2$ per le funzioni di Schwartz con la formula di moltiplicazione;
- estendere la trasformata a un operatore unitario di $L^2(\mathbb{R}^n)$ e calcolarla come limite di integrali su palle;
- valutare integrali come $\int (\sin x / x)^4 \, dx$ a partire dalla norma di una funzione o della sua autocorrelazione;
- determinare gli autovalori della trasformata con le funzioni di Hermite e dimostrare che queste formano un sistema ortonormale completo;
- definire la trasformata di Hilbert con il suo moltiplicatore e scriverla come valore principale;
- enunciare la disuguaglianza di Hausdorff-Young e spiegare perché gli esponenti $p > 2$ richiedono il Capitolo 8.

## Prerequisiti

Dal Capitolo 5 ti servono la trasformata su $L^1$ (@def:ftr-fourier-transform) con le sue regole (@prop:ftr-rules), la gaussiana (@thm:ftr-gaussian), lo spazio di Schwartz $\mathcal{S}(\mathbb{R}^n)$ (@def:ftr-schwartz) e la sua densità (@prop:ftr-schwartz-dense), la formula di moltiplicazione (@thm:ftr-multiplication) e la formula di inversione di Fourier (@thm:ftr-inversion). Da N6 servono la disuguaglianza di Hölder (@thm:lsp-holder) e la completezza di $L^p$ (@thm:lsp-riesz-fischer). Ti servono anche la convergenza dominata (@thm:mct-dominated), il teorema di Fubini (@thm:fub-fubini) e il teorema delle sottosuccessioni di Riesz (@prop:lsp-riesz-subsequence). Da N7 servono i sistemi ortonormali completi (@def:hilb-complete-system) e l'identità di Parseval (@thm:hilb-parseval). La Sezione 6.3 usa l'estensione di applicazioni uniformemente continue da N3 (@thm:cmpl-extension), e la Sezione 6.6 usa l'integrale di Dirichlet (@prop:res-dirichlet-integral) e i valori principali (@def:res-principal-value) da N5.

Come nella @def:ftr-fourier-transform, $\hat f(\xi) = \int f(x) e^{-2\pi i x \cdot \xi} \, dx$ per $f \in L^1(\mathbb{R}^n)$. Su $L^2(\mathbb{R}^n)$ il prodotto scalare è $\langle f, g \rangle = \int \overline{f} g$, semilineare in $f$ come in N7, e $\lVert f \rVert_2^2 = \langle f, f \rangle$.
