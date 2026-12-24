---
title: Riepilogo
source: content/S20-sequences-and-series/06-sigma-notation/summary.md
source_hash: "dda049ce"
translator: agent
reviewed_by: ""
---

1. Nella notazione di sommatoria, $\sum_{k=m}^{n} a_k = a_m + a_{m+1} + \dots + a_n$. La lettera $k$ è l'indice di sommatoria, $m$ è il limite inferiore e $n$ è il limite superiore.
2. L'indice è una lettera muta: qualsiasi lettera che non abbia altro significato nella somma dà la stessa somma. La lettera che cambia da termine a termine deve essere l'indice.
3. Per scrivere una somma con il segno, trova una regola per il termine in posizione $k$, poi la prima e l'ultima posizione.
4. La somma $\sum_{k=m}^{n} a_k$ ha $n - m + 1$ termini. Una somma senza termini, la somma vuota, è 0.
5. Uno spostamento sostituisce $j + p$ a $k$ nel termine e sottrae $p$ a entrambi i limiti. Un'inversione sostituisce $n + 1 - k$ a $k$. Nessuna delle due cambia la somma.
6. Le somme sono lineari: $\sum (c\,a_k + d\,b_k) = c\sum a_k + d\sum b_k$, e $\sum_{k=1}^{n} c = nc$.
7. Un intervallo si spezza: $\sum_{k=p+1}^{n} a_k = \sum_{k=1}^{n} a_k - \sum_{k=1}^{p} a_k$. La seconda somma si ferma un posto prima dell'inizio.
8. Non esiste una regola per prodotti, quadrati o quozienti: $\sum a_k b_k$ non è $\left(\sum a_k\right)\left(\sum b_k\right)$.
9. Le somme note sono $\sum_{k=1}^{n} k = \frac{n(n + 1)}{2}$, $\sum_{k=1}^{n} (2k - 1) = n^2$ e $\sum_{k=0}^{n-1} r^k = \frac{r^n - 1}{r - 1}$ per $r \ne 1$. Con le regole si ottiene la somma di ogni termine lineare.
10. Una somma telescopica si ripiega: $\sum_{k=1}^{n} (b_{k+1} - b_k) = b_{n+1} - b_1$. Per esempio, $\sum_{k=1}^{n} \frac{1}{k(k + 1)} = 1 - \frac{1}{n + 1}$.
11. Somma e differenza sono operazioni inverse. Se $F(0) = 0$ e $F(k) - F(k - 1) = a_k$ per ogni $k \ge 1$, allora $\sum_{k=1}^{n} a_k = F(n)$.
