---
title: Riepilogo
source: content/C5-data-analysis/08-mixture-models/summary.md
source_hash: "3088bbff"
translator: agent
reviewed_by: ""
---

- Una mistura finita è la legge di un esperimento a due stadi con un'etichetta latente (@def:gmm-mixture). Una mistura gaussiana ha $d = (k - 1) + kp + kp(p+1)/2$ parametri liberi (@def:gmm-gaussian-mixture, @eq:gmm-params).
- La verosimiglianza è la stessa per tutti i $k!$ ordini delle componenti (@prop:gmm-label-switching). Non è limitata, e una soglia minima $\varepsilon$ sugli autovalori la rende limitata (@thm:gmm-unbounded).
- EM massimizza la log-verosimiglianza attesa dei dati completi $Q(\theta \mid \theta_t)$ a ogni passo (@def:gmm-complete-likelihood, @def:gmm-em). Ogni passo aumenta $\ell$ almeno del guadagno in $Q$, per la disuguaglianza di Gibbs (@thm:gmm-em-ascent).
- EM è un'ascesa per coordinate sull'ELBO $F(q, \theta) \le \ell(\theta)$ (@def:gmm-elbo, @prop:gmm-elbo, @prop:gmm-coordinate-ascent).
- Per una mistura gaussiana il passo M è una media e una covarianza pesate per ciascuna componente (@thm:gmm-m-step, @alg:gmm-em).
- Con pesi uguali e covarianze $\sigma^2 I$, EM tende all'algoritmo di Lloyd per $\sigma \to 0$ (@thm:gmm-hard-limit). Le responsabilità misurano l'incertezza.
- I punti limite di EM sono punti critici nelle condizioni di Wu (@thm:gmm-wu). La convergenza è lineare. Il BIC sceglie $k$, dopo aver scartato gli adattamenti fermati dalla soglia (@eq:gmm-bic, @alg:gmm-bic).
- Per una coppia normale con valori mancanti a caso, EM converge alla stima di massima verosimiglianza. I suoi riempimenti stanno sulla retta di regressione dei casi completi (@thm:gmm-missing-normal, @alg:gmm-em-missing).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\pi_j$ | il peso della componente $j$ di una mistura | @sec:gmm-mixtures |
| $f(x; \mu, \Sigma)$ | la densità normale | @sec:gmm-mixtures |
| $f(x; \theta)$ | la densità di una mistura | @sec:gmm-mixtures |
| $\ell(\theta)$ | la log-verosimiglianza dei dati osservati | @sec:gmm-mixtures |
| $\gamma_{ij}$ | la responsabilità della componente $j$ per il punto $i$ | @sec:gmm-mixtures |
| $N_j$ | il conteggio morbido della componente $j$ | @sec:gmm-mixtures |
| $\varepsilon$ | la soglia minima per gli autovalori delle covarianze | @sec:gmm-mixtures |
| $\ell_c(\theta; z)$ | la log-verosimiglianza dei dati completi | @sec:gmm-em |
| $Q(\theta \mid \theta')$ | la log-verosimiglianza attesa dei dati completi | @sec:gmm-em |
| $F(q, \theta)$ | il limite inferiore dell'evidenza | @sec:gmm-em |
| $J$ | la derivata della mappa EM nel suo limite | @sec:gmm-convergence |
| $\tau^2$ | la varianza condizionale di $y$ dato $x$ | @sec:gmm-missing |
