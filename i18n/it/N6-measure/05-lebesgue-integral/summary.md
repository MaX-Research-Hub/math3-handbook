---
title: Riepilogo
source: content/N6-measure/05-lebesgue-integral/summary.md
source_hash: "21eb11ac"
translator: agent
reviewed_by: ""
---

- L'integrale di una funzione semplice $\varphi = \sum a_i \mathbf{1}_{A_i} \ge 0$ è $\sum a_i \mu(A_i)$, con $0 \cdot \infty = 0$ (@def:lint-simple-integral). Non dipende dalla forma, ed è lineare e monotono (@prop:lint-well-defined, @alg:lint-simple).
- L'integrale di una funzione misurabile $f \ge 0$ è l'estremo superiore di $\int \varphi \, d\mu$ al variare delle funzioni semplici $0 \le \varphi \le f$ (@def:lint-nonnegative). Le funzioni semplici che crescono verso $f$ hanno integrali che crescono verso $\int f \, d\mu$ (@thm:lint-simple-increasing), e quindi l'integrale è additivo (@thm:lint-additive).
- Per $\mu = \sum w_k \delta_{x_k}$ l'integrale è la somma $\sum w_k f(x_k)$, dunque le serie sono integrali rispetto alla misura di conteggio (@prop:lint-counting).
- Una funzione misurabile $f$ è integrabile quando $\int |f| \, d\mu < \infty$ (@def:lint-integrable), e allora $\int f = \int f^+ - \int f^-$ (@def:lint-integral). L'integrale è lineare e monotono (@thm:lint-linear). La disuguaglianza di Markov maggiora $\mu\{|f| \ge t\}$ (@prop:lint-markov), le funzioni integrabili sono finite quasi ovunque (@prop:lint-finite-ae) e una modifica su un insieme di misura nulla non cambia l'integrale (@prop:lint-zero-ae).
- Le funzioni integrabili secondo Riemann sono integrabili secondo Lebesgue con lo stesso integrale (@thm:lint-riemann), e anche l'integrale di N3 è lo stesso. Un integrale improprio è un integrale di Lebesgue esattamente quando converge assolutamente (@thm:lint-improper), quindi $\sin x / x$ non è integrabile su $(0, \infty)$ (@prop:lint-sinc). Le somme di Lebesgue tagliano l'immagine (@alg:lint-level-sum).
- L'integrale su un insieme è $\int_A f = \int f \mathbf{1}_A$ (@def:lint-set-integral). Gli integrali si trasportano lungo le applicazioni mediante $\int g \, d(T_*\mu) = \int g \circ T \, d\mu$, e la misura di Lebesgue dà le regole per traslazioni e dilatazioni (@prop:lint-translation). Una funzione integrabile ha integrale piccolo su ogni insieme di misura piccola (@thm:lint-absolute-continuity).
- Il valore atteso di P1 è l'integrale $\int X \, d\mathbb{P}$, e il passo che P1 ha lasciato a questo volume è il @thm:lint-simple-increasing (@sec:lint-link-p1).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\int f \, d\mu$ | l'integrale di $f$ rispetto a $\mu$ | @sec:lint-nonnegative |
| $\int_A f \, d\mu$ | l'integrale di $f$ su un insieme misurabile $A$ | @sec:lint-functional |
| $f^{+}$ | la parte positiva $\max(f, 0)$ | @sec:lint-integrable |
| $f^{-}$ | la parte negativa $\max(-f, 0)$ | @sec:lint-integrable |
