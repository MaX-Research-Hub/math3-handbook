---
title: Riepilogo
source: content/G12-lie-groups/09-weyl-formulas/summary.md
source_hash: "406a62ee"
translator: agent
reviewed_by: ""
---

- L'integrale di una funzione di classe su $G$ è $\frac{1}{|W|}\int_T fJ \, dt$ (@thm:wint-integration). Per $U(n)$ la densità degli autovalori è proporzionale a $\prod_{j<k} |e^{i\theta_j} - e^{i\theta_k}|^2$ (@cor:wint-eigenvalues).
- Per un $G$ semisemplice si ha $\mathbb{Z}\Phi \subseteq X^*(T) \subseteq P$ (@prop:wint-lattices).
- Un carattere irriducibile è $A_{\lambda + \rho}/A_\rho$ (@thm:wint-character-formula).
- Le rappresentazioni irriducibili corrispondono ai pesi dominanti in $X^*(T)$ (@thm:wint-highest-weight).
- La dimensione è un prodotto sulle radici positive (@cor:wint-dimension).
- Rispetto a $U(n - 1)$ la rappresentazione $V(\lambda)$ si scompone nelle $V(\mu)$ i cui pesi stanno tra le componenti di $\lambda$ (@thm:wint-branching). La sua dimensione è il numero degli schemi.
- I coefficienti matriciali di $V(\lambda)$ sono autofunzioni di $-\Omega$ con autovalore $c_\lambda$ (@prop:wint-laplacian). $V(\lambda)$ è lo spazio $\Gamma(\lambda)$ delle funzioni su $G$ (@thm:wint-borel-weil).
- Caratteri e prodotti tensoriali si calcolano con numeri interi (@alg:wint-character, @alg:wint-tensor).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $M_k(n)$ | la media di $\lvert\operatorname{tr} g\rvert^{2k}$ su $U(n)$ | @sec:wint-opening |
| $\rho$ | la metà della somma delle radici positive | @sec:wint-opening |
| $J$ | la funzione di peso su $T$ | @sec:wint-integration |
| $P$ | i pesi a valori interi sulle coradici | @sec:wint-weights |
| $V_\mu$ | lo spazio di peso $\mu$ in $V$ | @sec:wint-weights |
| $\mu \le \lambda$ | $\lambda - \mu$ è una somma di radici positive | @sec:wint-weights |
| $A_\nu$ | la somma alternata degli $e^{w\nu}$ | @sec:wint-character |
| $V(\lambda)$, $\chi_\lambda$ | la rappresentazione irriducibile di peso massimo $\lambda$, e il suo carattere | @sec:wint-highest-weight |
| $f^\lambda$ | la molteplicità di $V(\lambda)$ in una potenza tensoriale di $\mathbb{C}^n$ | @sec:wint-unitary |
| $\Omega$, $c_\lambda$ | l'operatore di Casimir, e il suo autovalore cambiato di segno | @sec:wint-laplacian |
| $\Gamma(\lambda)$ | le funzioni su $G$ nel teorema di Borel e Weil | @sec:wint-laplacian |
