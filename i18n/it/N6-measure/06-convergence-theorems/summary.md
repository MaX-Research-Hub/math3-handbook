---
title: Riepilogo
source: content/N6-measure/06-convergence-theorems/summary.md
source_hash: "c9f972ab"
translator: agent
reviewed_by: ""
---

- La massa può sfuggire nel limite in tre modi: un gradino si allontana, un picco diventa più alto e più sottile, un altopiano si allarga (@sec:mct-escape). L'inviluppo più piccolo $\sup_n |f_n|$ di ciascuna di queste successioni ha integrale $\infty$.
- Se $0 \le f_1 \le f_2 \le \cdots$ tendono a $f$, allora $\int f_n \to \int f$ (@thm:mct-monotone). Quindi una serie di funzioni $g_k \ge 0$ può essere integrata termine a termine (@prop:mct-series), e $\nu(A) = \int_A g \, d\mu$ è una misura con $\int f \, d\nu = \int f g \, d\mu$ (@prop:mct-density-measure).
- Per $f_n \ge 0$, $\int \liminf_n f_n \le \liminf_n \int f_n$: la massa può perdersi nel limite ma non può mai crearsi (@thm:mct-fatou).
- Se $f_n \to f$ quasi ovunque e $|f_n| \le g$ con $g$ integrabile, allora $\int |f_n - f| \to 0$ e $\int f_n \to \int f$ (@thm:mct-dominated). Su uno spazio di misura finita basta una maggiorazione costante (@cor:mct-bounded).
- Con un inviluppo integrabile, un integrale con un parametro è continuo (@thm:mct-parameter-continuity), e un inviluppo per la derivata ci permette di derivare sotto il segno di integrale (@thm:mct-parameter-derivative). Così $\int_0^\infty e^{-tx} \frac{\sin x}{x} \, dx = \frac{\pi}{2} - \arctan t$ per $t > 0$ (@prop:mct-sinc-laplace), e la funzione gamma è derivabile.
- Una famiglia è uniformemente integrabile se $\sup_f \int_{\{|f| > M\}} |f| \to 0$ (@def:mct-uniformly-integrable). Su uno spazio di misura finita, l'integrabilità uniforme e la convergenza quasi ovunque danno $\int |f_n - f| \to 0$ senza bisogno di un inviluppo (@thm:mct-vitali).
- Una serie con $\sum_k \int |g_k| < \infty$ può essere integrata termine a termine (@cor:mct-series-signed). Questo dà $\int_0^1 x^{-x} \, dx = \sum_n n^{-n}$ (@prop:mct-sophomore, @alg:mct-sophomore) e il primo lemma di Borel-Cantelli (@prop:mct-borel-cantelli).
- Per i valori attesi, i tre teoremi dimostrano la formula della coda, l'identità di Wald per ogni legge dei termini e la regola della torre per una condizione discreta (@sec:mct-link-p1).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $g \cdot \mu$ | la misura con densità $g$ rispetto a $\mu$ | @sec:mct-monotone |
| $\tau(M)$ | la funzione di coda $\sup_{f \in \mathcal{F}} \int_{\{\lvert f \rvert > M\}} \lvert f \rvert \, d\mu$ di una famiglia | @sec:mct-uniform-integrability |
| $\varphi_M$ | il troncamento di un numero ai livelli $\pm M$ | @sec:mct-uniform-integrability |
