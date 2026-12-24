---
title: Riepilogo
source: content/S21-counting-and-probability/12-binomial-distribution/summary.md
source_hash: "5e7027c6"
translator: agent
reviewed_by: ""
---

1. Una prova di Bernoulli ha due risultati, successo con probabilità $p$ e insuccesso con probabilità $q = 1 - p$. Le prove di Bernoulli sono $n$ ripetizioni indipendenti con la stessa $p$, per un $n$ fissato.
2. In $n$ prove di Bernoulli, ogni sequenza di risultati con $k$ successi ha probabilità $p^k q^{n-k}$, ovunque si trovino i successi.
3. Il numero $X$ di successi ha distribuzione binomiale $\operatorname{Bin}(n, p)$: $P(X = k) = \binom{n}{k} p^k q^{n-k}$ per $k = 0, \dots, n$. Il coefficiente $\binom{n}{k}$ conta le sequenze con $k$ successi.
4. Per il teorema binomiale, le probabilità sono i termini di $(q + p)^n = 1$, quindi la loro somma è 1.
5. Il rapporto tra due barre consecutive è $\frac{P(X = k + 1)}{P(X = k)} = \frac{n - k}{k + 1} \cdot \frac{p}{q}$. Le barre crescono e poi decrescono. Il valore più probabile è $\lfloor (n + 1)p \rfloor$, e ci sono due valori più probabili quando $(n + 1)p$ è un numero intero.
6. Il grafico di $\operatorname{Bin}(n, \frac{1}{2})$ è simmetrico. Il grafico di $\operatorname{Bin}(n, q)$ è l'immagine allo specchio del grafico di $\operatorname{Bin}(n, p)$.
7. Come somma di $n$ variabili indicatrici indipendenti, $X$ ha $E(X) = np$, $\operatorname{Var}(X) = np(1 - p)$ e $\sigma = \sqrt{np(1 - p)}$. La proporzione $\frac{X}{n}$ ha media $p$ e deviazione standard $\sqrt{\frac{p(1 - p)}{n}}$, che diventa piccola al crescere di $n$.
8. Per valutare un'affermazione come «la moneta è equilibrata», calcola la probabilità, sotto l'ipotesi dell'affermazione, di un risultato distante dalla media almeno quanto quello osservato. Una probabilità piccola dà un motivo per dubitare dell'affermazione. Non è la probabilità che l'affermazione sia vera.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\binom{.}{.}$ | il coefficiente binomiale, il numero di sequenze con $k$ successi | @sec:bdi-formula |
| $\operatorname{Bin}(.)$ | la distribuzione binomiale $\operatorname{Bin}(n, p)$ | @sec:bdi-formula |
| $\lfloor . \rfloor$ | il massimo intero non superiore a un numero | @sec:bdi-shape |
| $\operatorname{Var}(.)$ | la varianza, qui $np(1 - p)$ | @sec:bdi-mean |
