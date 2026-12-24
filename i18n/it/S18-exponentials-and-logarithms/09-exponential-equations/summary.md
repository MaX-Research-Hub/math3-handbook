---
title: Riepilogo
source: content/S18-exponentials-and-logarithms/09-exponential-equations/summary.md
source_hash: "2e748e4d"
translator: agent
reviewed_by: ""
---

1. Un'equazione esponenziale ha l'incognita in un esponente. Per $b > 0$ con $b \ne 1$, $b^s = b^t$ esattamente quando $s = t$ (@prop:xeq-compare). Quindi se entrambi i membri hanno la stessa base, confronta gli esponenti.
2. L'equazione $a \cdot b^x = c$ ha esattamente una soluzione $x = \log_b \frac{c}{a} = \frac{\log \frac{c}{a}}{\log b}$ quando $\frac{c}{a} > 0$, e nessuna altrimenti (@thm:xeq-solve). Dai prima la risposta esatta, poi un valore decimale.
3. Con due basi, prendi il logaritmo di entrambi i membri. Entrambi i membri devono essere positivi. Il risultato è un'equazione di primo grado in $x$.
4. La sostituzione $u = b^x$ trasforma $A b^{2x} + B b^x + C = 0$ in un'equazione di secondo grado. Ogni radice positiva $u$ dà una soluzione, e una radice $u \le 0$ non ne dà nessuna (@prop:xeq-substitution). Non fermarti a $u$.
5. Un'equazione logaritmica ha l'incognita dentro un logaritmo. Trova prima il dominio, unisci i logaritmi, risolvi e tieni solo le radici nel dominio (@prop:xeq-log-method). Le altre sono radici spurie.
6. Per $b > 1$, $b^s < b^t$ esattamente quando $s < t$. Per $0 < b < 1$ il verso si inverte (@prop:xeq-compare-ineq). Quando dividi per $\log b < 0$, inverti il verso.
7. Una disequazione logaritmica richiede anch'essa il dominio. L'insieme delle soluzioni è la parte del dominio in cui la disequazione è verificata.
