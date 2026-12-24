---
title: Riepilogo
source: content/S20-sequences-and-series/09-squares-and-cubes/summary.md
source_hash: "7caa09c6"
translator: agent
reviewed_by: ""
---

1. La somma dei primi $n$ quadrati è il numero piramidale quadrato $P_n = 1^2 + 2^2 + \dots + n^2 = \frac{n(n + 1)(2n + 1)}{6}$. Conta le palline di una piramide con $n$ strati quadrati.
2. Una tabella suggerisce la formula in due modi: i rapporti $\frac{P_n}{T_n}$ sono $\frac{2n + 1}{3}$ e le terze differenze di $(P_n)$ sono tutte uguali a 2. Una tabella non è una dimostrazione.
3. La dimostrazione per induzione conferma la formula: il passo aggiunge $(n + 1)^2$ e raccoglie il fattore comune $n + 1$. Tre triangoli di numeri ruotati danno $3P_n = (2n + 1)T_n$ e spiegano il fattore $2n + 1$.
4. La somma telescopica di $(k + 1)^3 - k^3 = 3k^2 + 3k + 1$ dà $(n + 1)^3 - 1 = 3P_n + 3T_n + n$, e così la formula senza doverla indovinare. Lo stesso metodo dà la somma di ogni potenza.
5. La somma dei quadrati è compresa tra due piramidi: $\frac{n^3}{3} < P_n < \frac{(n + 1)^3}{3}$.
6. La somma dei primi $n$ cubi è il quadrato del numero triangolare: $1^3 + 2^3 + \dots + n^3 = T_n^2 = \left(\frac{n(n + 1)}{2}\right)^2$. I numeri dispari disposti in righe di $1, 2, 3, \dots$ numeri hanno per somme delle righe $1^3, 2^3, 3^3, \dots$, e un quadrato di lato $T_n$ si divide in strisce a L di area $k^3$.
7. La regola $\sum k^3 = \left(\sum k\right)^2$ vale solo per i numeri $1, 2, \dots, n$. Non è una regola per altre somme.
8. Con le regole per le somme, le tre formule danno la somma di qualsiasi termine polinomiale di grado minore o uguale a 3. Per esempio, $\sum_{k=1}^{n} k(k + 1) = \frac{n(n + 1)(n + 2)}{3}$.
9. Il numero tetraedrico $\mathrm{Te}_n = T_1 + \dots + T_n = \frac{n(n + 1)(n + 2)}{6}$ conta una pila di $n$ strati triangolari. Una piramide quadrata è composta da due pile triangolari: $P_n = \mathrm{Te}_n + \mathrm{Te}_{n-1}$.
