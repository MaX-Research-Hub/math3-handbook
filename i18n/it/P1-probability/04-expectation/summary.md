---
title: Riepilogo
source: content/P1-probability/04-expectation/summary.md
source_hash: "b74175ae"
translator: agent
reviewed_by: ""
---

- Il valore atteso di una variabile aleatoria discreta è $\mathbb{E}[X] = \sum_x x \, p_X(x)$, quando questa serie converge assolutamente (@def:expectation-discrete). La convergenza assoluta rende la somma indipendente dall'ordine dei valori.
- Il valore atteso di una variabile aleatoria con densità è $\mathbb{E}[X] = \int x \, f_X(x) \, dx$, quando $\int |x| f_X(x) \, dx < \infty$ (@def:expectation-density). La legge di Cauchy non ha media, e le sue medie mobili non convergono.
- Per ogni variabile aleatoria, il valore atteso è il limite delle medie della variabile arrotondata per difetto su griglie sempre più fini. Una variabile è integrabile quando $\mathbb{E}[|X|] < \infty$ (@def:expectation-general). Questa definizione coincide con i due casi precedenti (@thm:exp-general-agrees).
- Il valore atteso è lineare e monotono, senza bisogno dell'indipendenza (@thm:linearity-expectation). Le somme di indicatrici danno molte medie con poco lavoro. La media di $g(X)$ è $\sum g(x) p_X(x)$ oppure $\int g(x) f_X(x) \, dx$ (@thm:lotus).
- La varianza $\operatorname{Var}(X) = \mathbb{E}[(X - \mu)^2] = \mathbb{E}[X^2] - \mu^2$ misura la dispersione, e $\operatorname{Var}(aX + b) = a^2 \operatorname{Var}(X)$ (@prop:variance-formula). La deviazione standard è la sua radice quadrata, e i momenti sono le medie $\mathbb{E}[X^k]$.
- Markov: $\mathbb{P}(X \ge a) \le \mathbb{E}[X]/a$ per $X \ge 0$. Chebyshev: $\mathbb{P}(|X - \mu| \ge k\sigma) \le 1/k^2$ (@thm:markov-inequality, @thm:chebyshev-inequality).
- Jensen: $\varphi(\mathbb{E}[X]) \le \mathbb{E}[\varphi(X)]$ per una funzione $\varphi$ convessa (@thm:jensen). La dimostrazione usa una retta di supporto nella media.
- La formula della coda: $\mathbb{E}[N] = \sum_{n \ge 1} \mathbb{P}(N \ge n)$ per $N$ a valori in $\{0, 1, 2, \ldots\}$, e $\mathbb{E}[X] = \int_0^\infty \mathbb{P}(X > x) \, dx$ per $X \ge 0$ (@prop:tail-formula). Il gioco di San Pietroburgo ha media infinita.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mathbb{E}[X]$ | il valore atteso della variabile aleatoria $X$ | @sec:exp-discrete |
| $\operatorname{Var}(X)$ | la varianza della variabile aleatoria $X$ | @sec:exp-variance |
| $\sigma$ | la deviazione standard di una variabile aleatoria, radice quadrata della sua varianza | @sec:exp-variance |
