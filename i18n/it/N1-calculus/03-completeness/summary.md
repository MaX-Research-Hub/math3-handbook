---
title: Riepilogo
source: content/N1-calculus/03-completeness/summary.md
source_hash: "7078b185"
translator: agent
reviewed_by: ""
---

- Una successione monotona converge esattamente quando è limitata. Una successione crescente limitata superiormente tende all'estremo superiore dei suoi termini (@thm:monotone-convergence), e una non limitata superiormente tende a $\infty$.
- Per una ricorsione $a_{n+1} = f(a_n)$, dimostra prima che è limitata e monotona, poi trova il limite da $L = f(L)$. L'equazione da sola non dimostra nulla.
- L'iterazione di Erone $x_{n+1} = \tfrac12 (x_n + c/x_n)$ decresce verso $\sqrt{c}$ a partire dal secondo passo, e ogni passo eleva l'errore al quadrato, a meno di un fattore. I suoi termini sono razionali, il suo limite può non esserlo.
- $(1 + 1/n)^n$ cresce, $(1 + 1/n)^{n+1}$ decresce, ed entrambi tendono al numero di Eulero $e \approx 2.71828$ (@prop:e-limit-exists, @def:euler-number). Ogni $n$ dà le stime $e_n < e < f_n$.
- Una sottosuccessione conserva l'ordine e usa ogni termine al massimo una volta. Le sottosuccessioni di una successione convergente hanno lo stesso limite, quindi due sottosuccessioni con limiti diversi dimostrano la divergenza.
- Ogni successione limitata ha una sottosuccessione convergente (@thm:bolzano-weierstrass): si dimostra dimezzando intervalli oppure con una sottosuccessione monotona, tramite le vette.
- Una successione di reali converge se e solo se è una successione di Cauchy (@thm:cauchy-criterion). Il criterio non richiede un limite. Passi maggiorati da $C r^n$ con $r < 1$ danno una successione di Cauchy, ma non basta che i passi tendano a 0. In $\mathbb{Q}$ il criterio non vale.
- Il limite superiore e il limite inferiore sono i limiti degli estremi superiori e degli estremi inferiori delle code. Sono il massimo e il minimo dei limiti delle sottosuccessioni, e una successione limitata converge esattamente quando coincidono.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $e$ | numero di Eulero, il limite di $(1 + 1/n)^n$, circa 2.71828 | @sec:cpl-number-e |
| $\limsup a_n$ | il limite superiore di una successione, il limite degli estremi superiori delle sue code | @sec:cpl-limsup |
| $\liminf a_n$ | il limite inferiore di una successione, il limite degli estremi inferiori delle sue code | @sec:cpl-limsup |
