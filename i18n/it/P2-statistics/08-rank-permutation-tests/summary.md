---
title: Riepilogo
source: content/P2-statistics/08-rank-permutation-tests/summary.md
source_hash: "818f0e62"
translator: agent
reviewed_by: ""
---

- Le variabili sono interscambiabili quando ogni riordinamento ha la stessa legge (@def:perm-exchangeable). Un campione i.i.d. è interscambiabile e per una legge continua i suoi ranghi sono uniformi sulle $n!$ permutazioni (@thm:perm-ranks-uniform). Perciò la legge sotto l'ipotesi nulla di una statistica di rango è la stessa per ogni legge continua (@def:perm-rank).
- Il test dei segni conta i valori maggiori di $m_0$, e sotto $H_0$ il conteggio ha legge $\operatorname{Bin}(n, \frac12)$ (@def:perm-sign-test). Gli basta una mediana, e le statistiche d'ordine danno un intervallo per la mediana con una confidenza binomiale esatta (@prop:perm-sign-interval). Una legge sotto l'ipotesi nulla discreta offre pochi livelli (@pit:perm-discrete-level).
- La statistica dei ranghi con segno $W^+$ somma i ranghi dei valori assoluti $|X_i|$ sugli $X_i$ positivi (@def:perm-signed-rank). Per una legge simmetrica rispetto a 0 la sua funzione generatrice è $2^{-n} \prod_k (1 + z^k)$ (@thm:perm-signed-rank-null), con media $\frac{n(n+1)}{4}$ e varianza $\frac{n(n+1)(2n+1)}{24}$ (@prop:perm-signed-rank-moments). Lo stimatore di Hodges-Lehmann è la mediana delle medie di Walsh (@def:perm-hodges-lehmann).
- La statistica della somma dei ranghi $W$ somma i ranghi di un campione nel campione complessivo, e $W = U + \frac{n(n+1)}{2}$ con $U$ il numero di coppie $X_i < Y_j$ (@def:perm-rank-sum, @prop:perm-u-pairs). La sua legge sotto l'ipotesi nulla si ottiene da una ricorsione (@alg:perm-rank-sum-null), con media $\frac{n(N+1)}{2}$ e varianza $\frac{mn(N+1)}{12}$ (@prop:perm-rank-sum-moments).
- Un test di permutazione confronta la statistica con i suoi valori su tutti i riordinamenti dei dati (@def:perm-permutation-test). Ha livello esatto quando i dati sono interscambiabili sotto $H_0$ (@thm:perm-exact-level). Il valore p di Monte Carlo $\frac{1 + \#\{b : T_b \ge t\}}{B + 1}$ mantiene il livello per ogni $B$ (@alg:perm-monte-carlo, @prop:perm-monte-carlo-valid). Dispersioni diverse violano l'interscambiabilità (@pit:perm-unequal-spread).
- La statistica di Kruskal-Wallis $H$ confronta i ranghi medi di $k$ gruppi e ha una legge vicina a $\chi^2(k-1)$ sotto $H_0$ (@def:perm-kruskal-wallis, @prop:perm-kruskal-wallis-limit). Il $\rho_s$ di Spearman e il $\tau$ di Kendall misurano una relazione monotona (@def:perm-spearman, @eq:perm-spearman-d), e permutare una coordinata permette di verificare l'indipendenza.
- La statistica di Kolmogorov-Smirnov $D_n$ è la distanza massima tra $F_n$ e $F_0$ (@def:perm-ks). La sua legge sotto l'ipotesi nulla non dipende da $F_0$, se è continua (@thm:perm-ks-distribution-free), e $\sqrt n \, D_n$ tende alla legge di Kolmogorov (@eq:perm-kolmogorov). I parametri stimati cambiano la legge (@pit:perm-ks-estimated). La statistica a due campioni $D_{m,n}$ è una statistica di rango.
- L'efficienza relativa asintotica è il rapporto limite tra le dimensioni dei campioni che due test richiedono per la stessa potenza (@def:perm-are). Il test dei segni ha $\frac{2}{\pi} = 0.637$ per dati normali (@prop:perm-are-sign), e il test di Wilcoxon $\frac{3}{\pi} = 0.955$ (@eq:perm-are-wilcoxon). Il test di Wilcoxon non scende mai sotto $0.864$ (@thm:perm-hodges-lehmann-bound) e vince per code pesanti.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $W^{+}$ | la statistica dei ranghi con segno, la somma dei ranghi dei valori assoluti $\lvert X_i \rvert$ sugli $X_i$ positivi | @sec:perm-signed-rank |
| $\rho_{s}$ | la correlazione tra ranghi di Spearman, la correlazione dei ranghi delle due coordinate | @sec:perm-kruskal |
| $D_{m,n}$ | la statistica di Kolmogorov-Smirnov a due campioni, la distanza massima tra due funzioni di ripartizione empiriche | @sec:perm-ks |
