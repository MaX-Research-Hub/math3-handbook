---
title: Riepilogo
source: content/C5-data-analysis/02-linear-models/summary.md
source_hash: "2c8a7192"
translator: agent
reviewed_by: ""
---

- La retta dei minimi quadrati della percorrenza in funzione del peso delle 392 automobili è $\hat y = 46.217 - 7.647\, x$, con $x$ in 1000 libbre e $R^2 = 0.693$. Il suo vettore dei residui è ortogonale allo spazio delle colonne.
- QR ha un errore dell'ordine di $u\,\kappa$ per un adattamento buono, mentre le equazioni normali elevano $\kappa$ al quadrato. La centratura dà il numero di condizionamento più piccolo tra tutte le traslazioni (@thm:linm-centring).
- Un'espansione in una base mantiene il modello lineare in $\beta$. Le potenze semplici danno $\kappa_2 \ge m^d$ per $\lvert x_i \rvert \ge m \ge 1$, e $\kappa_2 \ge 2^{d-1}$ su $[-1, 1]$ (@prop:linm-vandermonde).
- Le spline di grado $k$ con $K$ nodi formano uno spazio di dimensione $k + 1 + K$ (@prop:linm-spline-dimension). Le B-spline sono una base locale, non negativa e ben condizionata di tale spazio.
- Un predittore categorico entra con le indicatrici, e un termine di interazione lascia che la pendenza vari per livello. Con le indicatrici l'adattamento è la retta separata di ciascun livello (@prop:linm-interaction).
- I grafici dei residui mostrano la curvatura e la dispersione crescente delle automobili. I valori di leva e le distanze di Cook individuano le automobili che tirano di più.
- I minimi quadrati cedono con un solo punto anomalo, mentre la mediana resiste a metà dei dati (@thm:linm-breakdown). La perdita di Huber è convessa con derivata limitata (@prop:linm-huber-convex), e IRLS riduce la sua funzione obiettivo a ogni passo (@thm:linm-irls-descent).
- La perdita quantilica $\rho_\tau$ ha come punti di minimo i quantili campionari (@thm:linm-quantile-minimizer). La regressione quantilica è un problema di programmazione lineare con un adattamento ottimo per $p$ punti (@thm:linm-quantile-lp).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\kappa_2(X)$ | il numero di condizionamento della matrice del disegno | @sec:linm-computing |
| $B_{j,k}(x)$ | la B-spline di grado $k$ che inizia nel nodo $t_j$ | @sec:linm-basis |
| $\varepsilon^*$ | il punto di rottura per un campione finito di uno stimatore | @sec:linm-robust |
| $\rho_c$ | la perdita di Huber con soglia $c$ | @sec:linm-robust |
| $\psi_c$ | la derivata della perdita di Huber, $\max(-c, \min(c, r))$ | @sec:linm-robust |
| $w_i$ | il peso $\min(1, c/\lvert r_i \rvert)$ dell'osservazione $i$ in un passo dei minimi quadrati a pesi ricalcolati | @sec:linm-robust |
| $\rho_\tau$ | la perdita quantilica al livello $\tau$ | @sec:linm-quantile |
| $F_\tau$ | la funzione obiettivo della regressione quantilica al livello $\tau$ | @sec:linm-quantile |
