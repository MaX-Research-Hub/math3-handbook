---
title: Riepilogo
source: content/P1-probability/11-central-limit-theorem/summary.md
source_hash: "c1f00cd3"
translator: agent
reviewed_by: ""
---

- Per variabili i.i.d. con media $\mu$ e varianza $\sigma^2 \in (0, \infty)$, la somma standardizzata $Z_n = \frac{S_n - n\mu}{\sigma\sqrt n}$ ha media 0 e varianza 1 (@def:standardized-sum).
- Il teorema del limite centrale: $Z_n$ converge in distribuzione a una variabile normale standard, quindi $\mathbb{P}(Z_n \le x) \to \Phi(x)$ per ogni $x$, uniformemente in $x$ (@thm:clt). Contano solo $\mu$ e $\sigma$ della legge di un addendo.
- La convergenza in distribuzione richiede $F_n(x) \to F(x)$ solo dove $F$ è continua. Con un limite continuo la convergenza è uniforme (@prop:clt-polya), e le trasformazioni affini $a_n Z_n + b_n$ con $a_n \to a > 0$ e $b_n \to b$ la preservano (@prop:clt-affine).
- Il teorema di de Moivre e Laplace: per la legge binomiale, $\mathbb{P}(S_n = k) \approx \frac{1}{\sqrt{npq}} \varphi(x_k)$ uniformemente per $|x_k| \le A$. La dimostrazione usa la formula di Stirling, e i termini lineari dello sviluppo si cancellano (@thm:de-moivre-laplace). Una tavola di Galton la mostra (@alg:galton-board).
- Se $M_{Z_n}(t) \to M_Z(t)$ vicino a 0, allora $Z_n \xrightarrow{d} Z$ (@thm:mgf-continuity). Con $M_Y(s) = 1 + \frac{s^2}{2} + o(s^2)$ e $(1 + \frac{c_n}{n})^n \to e^c$, questo dimostra il teorema per leggi con una funzione generatrice dei momenti (@thm:clt-mgf, @lem:clt-exp-limit). La dimostrazione generale usa le funzioni caratteristiche.
- La condizione di Lindeberg estende il teorema a addendi indipendenti con leggi diverse, quando nessun singolo addendo rappresenta una parte grande della varianza. Con varianza infinita, come per la legge di Cauchy, il teorema non vale.
- In pratica: $\mathbb{P}(a \le S \le b)$ per una variabile intera si approssima meglio con la correzione di continuità, a $a - \frac12$ e $b + \frac12$ (@prop:normal-approximation-binomial). L'intervallo $\overline{X}_n \pm 1.96 \frac{s_n}{\sqrt n}$ è un intervallo di confidenza con livello asintotico $0.95$ (@def:confidence-interval).
- La maggiorazione di Berry-Esseen: $\sup_x |\mathbb{P}(Z_n \le x) - \Phi(x)| \le \frac{0.4748 \rho}{\sigma^3\sqrt n}$, con $\rho = \mathbb{E}|X_1 - \mu|^3$ (@prop:berry-esseen). La velocità $\frac{1}{\sqrt n}$ è la migliore possibile per leggi su un reticolo. Le leggi asimmetriche richiedono un $n$ grande, soprattutto nelle code.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $Z_n$ | la somma standardizzata $\frac{S_n - n\mu}{\sigma\sqrt n}$ delle prime $n$ variabili | @sec:clt-statement |
