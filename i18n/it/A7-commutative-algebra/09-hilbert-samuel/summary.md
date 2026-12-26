---
title: Riepilogo
source: content/A7-commutative-algebra/09-hilbert-samuel/summary.md
source_hash: "b5c22bed"
translator: agent
reviewed_by: ""
---

- Un anello graduato $S = \bigoplus S_n$ è noetheriano esattamente quando $S_0$ è noetheriano e $S$ è un'algebra finitamente generata su $S_0$ (@prop:hsam-graded-noetherian).
- L'anello graduato associato $\operatorname{gr}_I(A)$ ha come strati $I^n/I^{n + 1}$. Per un'ipersuperficie nell'origine è l'anello dei polinomi modulo la forma iniziale $f_s$, l'anello del cono tangente (@lem:hsam-lowest-form).
- Su un anello graduato generato da $r$ elementi di grado $1$ su un anello artiniano, la serie di Hilbert è $N(t)/(1 - t)^r$ con un polinomio $N$, e la funzione di Hilbert è un polinomio per $n$ sufficientemente grande (@thm:hsam-hilbert). Il cono ha $2n + 1$ e la cubica gobba $3n + 1$.
- Per un ideale di definizione $\mathfrak{q}$ di un anello locale noetheriano, $\ell(M/\mathfrak{q}^nM)$ è un polinomio per $n$ sufficientemente grande (@thm:hsam-samuel). Il suo grado $d(M)$ non dipende da $\mathfrak{q}$ (@prop:hsam-independent). Il nodo e la cuspide hanno $2n - 1$ per $n \ge 1$.
- $\dim A = d(A) = \delta(A)$: catene di primi, crescita e numero minimo di equazioni coincidono (@thm:hsam-dimension).
- Il completamento conserva la dimensione (@cor:hsam-completion). Dividendo per $f \in \mathfrak{m}$ la dimensione diminuisce al più di $1$, ed esattamente di $1$ se $f$ non è un divisore dello zero (@prop:hsam-hypersurface).
- Un sistema di parametri è una successione di $\dim A$ elementi che generano un ideale di definizione. Ne esiste sempre uno, e le sue parti iniziali sono le successioni che a ogni passo abbassano la dimensione di uno (@prop:hsam-parameters-exist).
- La molteplicità è $d!$ volte il coefficiente di $n^d$. È un intero, è additiva (@prop:hsam-multiplicity-rules), e per un'ipersuperficie è l'ordine dell'equazione (@prop:hsam-plane-curve).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\ell(M)$ | la lunghezza di un modulo $M$, la lunghezza di una serie di composizione | @sec:hsam-opening |
| $\operatorname{gr}_I(A)$ | l'anello graduato associato a un ideale $I$ di $A$, la somma degli strati $I^n/I^{n+1}$ | @sec:hsam-graded |
| $S_+$ | l'ideale di un anello graduato $S$ generato dagli elementi di grado positivo, la somma degli $S_n$ con $n \ge 1$ | @sec:hsam-graded |
| $\operatorname{ord}(g)$ | l'ordine di $g$ nell'origine, il grado minimo di un termine del suo numeratore | @sec:hsam-graded |
| $\mathfrak{M}$ | l'ideale massimale dell'anello locale di $k[x_1, \dots, x_r]$ nell'origine | @sec:hsam-graded |
| $H_M(n)$ | la funzione di Hilbert di un modulo graduato $M$, la lunghezza della componente di grado $n$ | @sec:hsam-hilbert |
| $P_M$ | il polinomio di Hilbert di un modulo graduato $M$ | @sec:hsam-hilbert |
| $\operatorname{HS}_M(t)$ | la serie di Hilbert di un modulo graduato $M$, la somma degli $H_M(n) t^n$ | @sec:hsam-hilbert |
| $\chi_{\mathfrak{q}, M}$ | il polinomio di Hilbert-Samuel di $M$ rispetto all'ideale di definizione $\mathfrak{q}$ | @sec:hsam-samuel |
| $d(M)$ | il grado del polinomio di Hilbert-Samuel di un modulo $M$ | @sec:hsam-samuel |
| $\delta(A)$ | il numero minimo di generatori di un ideale di definizione di un anello locale $A$ | @sec:hsam-three |
| $e(\mathfrak{q}, M)$ | la molteplicità di $M$ rispetto all'ideale di definizione $\mathfrak{q}$ | @sec:hsam-multiplicity |
| $e(A)$ | la molteplicità di un anello locale $A$ | @sec:hsam-multiplicity |
