---
title: Note
source: content/S18-exponentials-and-logarithms/06-number-e/notes.md
source_hash: "280ff7a4"
translator: agent
reviewed_by: ""
---

## Storia

Il numero $e$ nasce da una domanda sul denaro. Nel 1683 Jakob Bernoulli di Basilea si chiese quanto cresce un capitale in un anno quando l'interesse viene accreditato a ogni istante. Studiò gli importi $\left(1 + \frac1n\right)^n$ e dimostrò che restano compresi tra 2 e 3. Nel 1690 pubblicò la domanda sulla rivista *Acta Eruditorum* [@maor1994]. La sua dimostrazione apriva le parentesi come nella @prop:enum-expand. La disuguaglianza della @prop:dbl-bernoulli, che porta il suo nome, compare anch'essa nel suo lavoro sulle serie, pubblicato con il libro *Ars conjectandi* nel 1713 [@bernoulli1713].

Leonhard Euler (Eulero) diede al numero la sua lettera. Scrisse $e$ in una lettera a Christian Goldbach nel 1731 e la usò a stampa nel suo libro *Mechanica* del 1736. Nessuno sa perché abbia scelto questa lettera. Nel 1737 Eulero dimostrò che $e$ non è una frazione, con le frazioni continue. Nella sua *Introductio* del 1748 diede la serie del @thm:enum-series e molte cifre decimali di $e$ [@euler1748, Capitolo 7]. Scrisse anche $e^x = \left(1 + \frac{x}{n}\right)^n$ per un $n$ «infinitamente grande». L'@exr:enum-not-fraction dà una dimostrazione più breve con la serie. Nel 1873 Charles Hermite dimostrò di più: $e$ non è radice di nessun polinomio a coefficienti interi (@fig:enum-history).

::: figure fig:enum-history {fig=s18-enum-history width=0.95}
La storia di $e$. Le tavole dei logaritmi di Nepero (1614) nascondono il numero, e la domanda di Bernoulli (1683) lo colloca tra 2 e 3. Eulero gli dà il nome (1731), dimostra che non è una frazione (1737) e ne dà la serie (1748). Hermite dimostra che non è radice di nessun polinomio a coefficienti interi (1873).
:::

I logaritmi di John Napier (Nepero), stampati nel 1614, precedettero il numero. Le sue tavole sono vicine ai logaritmi in base $\frac1e$, ma Nepero non lo sapeva. Maor racconta tutta la storia, da Nepero e Bernoulli a Eulero [@maor1994].

## Dove porta questo capitolo

Il Capitolo 7 definisce il logaritmo, e il logaritmo in base $e$ è il logaritmo naturale $\ln$. Allora $b^x = e^{x \ln b}$, quindi ogni funzione esponenziale è quella naturale con un cambio di scala su $x$. Le pendenze $0.693$ e $1.099$ della @sec:enum-natural-exp sono $\ln 2$ e $\ln 3$. Il Capitolo 10 usa $e^{rt}$ per la crescita e il decadimento in natura, e l'@exr:enum-doubling-time è la sua regola del 70.

Questo capitolo tratta i limiti di $a_n$ e $s_j$ con intervalli uno dentro l'altro. N1, *Analisi*, definisce limiti e derivate in modo completo. Dimostra che $a_n$ e $s_j$ hanno lo stesso limite, che $e^x$ è la derivata di sé stessa e che $e^x \ge 1 + x$ per ogni $x$ reale. La serie del @thm:enum-series è il primo esempio di serie di Taylor. L'apertura delle parentesi della @prop:enum-expand è un caso del teorema binomiale di S21, e S20, *Successioni e serie*, studia somme come $s_j$. Simmons [@simmons1981] e Axler [@axler2012] trattano $e$ e l'interesse composto in un corso di precalcolo.
