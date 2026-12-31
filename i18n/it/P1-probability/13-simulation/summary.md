---
title: Riepilogo
source: content/P1-probability/13-simulation/summary.md
source_hash: "1901e3a9"
translator: agent
reviewed_by: ""
---

- Un generatore pseudocasuale è una macchina a stati finiti che imita con le sue uscite numeri uniformi indipendenti (@def:pseudorandom-generator). Il suo periodo è al massimo il numero dei suoi stati (@prop:sim-period). Go usa PCG e ChaCha8, e un seme fisso rende riproducibile un'esecuzione.
- La trasformazione inversa: se $U$ è uniforme su $(0, 1)$, allora $F^{-1}(U)$ ha funzione di ripartizione $F$. Se $F$ è continua e $X$ ha legge $F$, allora $F(X)$ è uniforme (@thm:inverse-transform).
- Una legge finita si può campionare con una ricerca nella tabella delle somme parziali. Una tabella dell'alias con $n$ colonne, ognuna con al più due valori, la campiona in tempo costante (@def:alias-table, @prop:alias-correct, @alg:alias-method).
- Metodo del rifiuto: se $f \le M g$, proponi $Y \sim g$ e accettalo con probabilità $f(Y)/(M g(Y))$. L'uscita ha densità $f$, e il numero di tentativi è geometrico con media $M$ (@thm:rejection-correct). Il metodo richiede $f$ solo a meno di una costante.
- La trasformazione di Box-Muller produce due numeri normali standard indipendenti a partire da due numeri uniformi (@thm:box-muller). Il metodo polare evita il seno e il coseno usando il rifiuto dal quadrato al disco.
- Lo stimatore Monte Carlo è non distorto, converge per la legge forte e ha errore standard $\sigma/\sqrt n$, stimato da $s/\sqrt n$ (@def:monte-carlo-estimator, @thm:monte-carlo-error). Le coppie antitetiche riducono la varianza per una funzione monotona $h$ (@prop:sim-antithetic), e una variabile di controllo con media nota ne elimina la frazione $\rho_{hc}^2$ (@eq:sim-control).
- L'algoritmo di Metropolis propone un passo simmetrico e lo accetta con probabilità $\min(1, \pi(j)/\pi(i))$. La distribuzione bersaglio $\pi$ soddisfa il bilancio dettagliato ed è stazionaria (@thm:metropolis-stationary), quindi il teorema ergodico garantisce la convergenza delle medie a lungo termine. Gli stati sono dipendenti, e le medie a blocchi danno barre d'errore oneste.
- La statistica chi-quadrato ha media $k - 1$ (@prop:sim-chi-squared-mean) e tende alla legge $\chi^2(k - 1)$. La distanza di Kolmogorov-Smirnov $D_n$ ha la stessa legge per ogni $F$ continua (@prop:sim-ks-free), e il test rifiuta al livello $0.05$ quando $D_n > 1.36/\sqrt n$. RANDU mette le sue terne su 15 piani (@eq:sim-randu-planes). Superare i test è un indizio, non una dimostrazione.
