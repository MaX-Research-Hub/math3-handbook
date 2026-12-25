---
title: Riepilogo
source: content/N1-calculus/04-series/summary.md
source_hash: "5f53a926"
translator: agent
reviewed_by: ""
---

- Una serie $\sum a_n$ converge quando le sue somme parziali $s_n = a_1 + \dots + a_n$ convergono; il limite è la sua somma (@def:series-converges). I primi termini cambiano la somma ma non la convergenza (@prop:ser-tail).
- La serie geometrica $\sum r^n$ converge a $1/(1 - r)$ quando $|r| < 1$ e diverge quando $|r| \ge 1$ (@prop:ser-geometric). Le serie telescopiche sono l'altro tipo di serie la cui somma si calcola a mano.
- Se $\sum a_n$ converge, allora $a_n \to 0$ (@prop:ser-terms-to-zero). Il viceversa è falso: la serie armonica $\sum 1/n$ diverge, con $s_{2^k} \ge 1 + k/2$ (@prop:harmonic-diverges).
- Una serie con $a_n \ge 0$ converge esattamente quando le sue somme parziali sono limitate. Il criterio di confronto (@thm:comparison-test), il criterio di confronto asintotico e il criterio di condensazione decidono molte di queste serie.
- La serie $p$, $\sum 1/n^p$ converge esattamente quando $p > 1$ (@prop:p-series).
- Il criterio del rapporto (@thm:ratio-test) e il criterio della radice: un limite $q < 1$ dà la convergenza, $q > 1$ dà la divergenza, e $q = 1$ non dà risposta. La coda dopo $n$ è al massimo $a_{n+1}/(1 - q)$, e questo dà una regola di arresto per un programma (@alg:series-sum).
- Una serie a segni alterni con termini che decrescono a 0 converge, e la sua somma dista da $s_n$ al massimo $a_{n+1}$ (@thm:alternating-series-test).
- La convergenza assoluta implica la convergenza (@prop:absolute-implies-convergent). Una serie convergente che non converge assolutamente converge condizionalmente.
- Ogni riordinamento di una serie assolutamente convergente ha la stessa somma. Una serie convergente condizionalmente può essere riordinata in modo da avere una somma qualsiasi (@thm:riemann-rearrangement).
- Il prodotto di Cauchy $c_n = \sum_{k=0}^n a_k b_{n-k}$ di due serie assolutamente convergenti converge al prodotto delle loro somme (@thm:cauchy-product).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\sum_{n=1}^{\infty} a_n$ | la serie con termini $a_n$, oppure la sua somma | @sec:series-partial-sums |
| $\sum_{n=1}^{\infty} a_n = \infty$ | le somme parziali tendono a $\infty$ | @sec:series-partial-sums |
| $\sum_{n=1}^{\infty} a_{\sigma(n)}$ | il riordinamento di $\sum a_n$ tramite la bigezione $\sigma$ | @sec:series-absolute |
