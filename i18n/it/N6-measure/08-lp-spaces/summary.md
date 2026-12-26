---
title: Riepilogo
source: content/N6-measure/08-lp-spaces/summary.md
source_hash: "3bfa5ce2"
translator: agent
reviewed_by: ""
---

- Per $1 \le p < \infty$ la grandezza di $f$ è $\lVert f \rVert_p = (\int |f|^p \, d\mu)^{1/p}$, e $\lVert f \rVert_\infty$ è l'estremo superiore essenziale di $|f|$ (@def:lsp-norm, @def:lsp-ess-sup). Lo spazio $L^p(\mu)$ contiene le funzioni con $\lVert f \rVert_p < \infty$, e due funzioni si considerano uguali quando coincidono quasi ovunque (@def:lsp-space). Per la misura di conteggio si ottiene $\ell^p$.
- Per $p$ e $q$ coniugati con $1 < p < \infty$, la disuguaglianza di Young $ab \le \frac{a^p}{p} + \frac{b^q}{q}$ dà la disuguaglianza di Hölder $\int |fg| \le \lVert f \rVert_p \lVert g \rVert_q$, e da essa segue la disuguaglianza di Minkowski $\lVert f + g \rVert_p \le \lVert f \rVert_p + \lVert g \rVert_p$ (@prop:lsp-young-ab, @thm:lsp-holder, @thm:lsp-minkowski). La disuguaglianza di Jensen vale per una misura di probabilità (@prop:lsp-jensen). Su uno spazio di misura finita si ha $L^r \subseteq L^p$ per $p < r$, e $\ell^p \subseteq \ell^r$ (@prop:lsp-inclusions).
- Ogni $L^p$ è completo, e una successione convergente in $L^p$ ammette una sottosuccessione convergente quasi ovunque (@thm:lsp-riesz-fischer). Per $p < \infty$, le funzioni semplici, le funzioni a gradini e le funzioni continue a supporto compatto sono dense in $L^p(\mathbb{R}^n)$, e la traslazione è continua (@thm:lsp-dense, @prop:lsp-translation).
- La convergenza in $L^p$ implica la convergenza in misura, e su uno spazio di misura finita la implica anche la convergenza quasi ovunque. La convergenza in misura dà una sottosuccessione convergente quasi ovunque, e la convergenza quasi ovunque con una funzione dominante in $L^p$ dà la convergenza in $L^p$. La macchina da scrivere, i picchi, gli altopiani e i gradini in fuga mostrano che in generale nessuna delle altre frecce vale (@def:lsp-in-measure, @prop:lsp-modes, @prop:lsp-riesz-subsequence).
- $\lVert f * g \rVert_p \le \lVert f \rVert_1 \lVert g \rVert_p$ (@prop:lsp-young-convolution). Un mollificatore $\varphi_\varepsilon$ regolarizza $g$, e $g * \varphi_\varepsilon \to g$ in $L^p$ per $p < \infty$ (@def:lsp-mollifier, @prop:lsp-mollify, @alg:lsp-mollify).
- $L^2$ è uno spazio di Hilbert. Ogni punto ha un solo punto più vicino in un insieme convesso chiuso non vuoto (@thm:lsp-projection), e ogni funzionale lineare limitato su $L^2$ è della forma $f \mapsto \langle f, g \rangle$ (@prop:lsp-l2-functional).
- Un insieme di $L^p(\mathbb{R}^n)$, $p < \infty$, è totalmente limitato esattamente quando è limitato, le sue traslazioni sono uniformemente vicine e le sue code sono uniformemente piccole (@thm:lsp-kolmogorov-riesz).
- Per una probabilità, le norme $\lVert X \rVert_p$ crescono con $p$, la convergenza in probabilità è convergenza in misura, e la legge debole dei grandi numeri è convergenza in $L^2$ (@sec:lsp-link-p1).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\lVert f \rVert_p$ | la norma $L^p$ di $f$, per $1 \le p \le \infty$ | @sec:lsp-norms |
| $\operatorname*{ess\,sup} \lvert f \rvert$ | l'estremo superiore essenziale di $\lvert f \rvert$ | @sec:lsp-norms |
| $L^p(\mu)$ | lo spazio delle funzioni con $\lVert f \rVert_p < \infty$, a meno di uguaglianza quasi ovunque | @sec:lsp-norms |
| $\tau_h f$ | la traslazione $x \mapsto f(x + h)$ | @sec:lsp-dense |
| $\varphi_\varepsilon$ | il mollificatore $\varepsilon^{-n} \varphi(x / \varepsilon)$ | @sec:lsp-convolution |
| $\langle f, g \rangle$ | il prodotto scalare $\int f g \, d\mu$ di $L^2(\mu)$ | @sec:lsp-hilbert |
