---
title: Riepilogo
source: content/N6-measure/09-radon-nikodym/summary.md
source_hash: "596ff1a5"
translator: agent
reviewed_by: ""
---

- Una misura con segno è una funzione d'insieme numerabilmente additiva a valori reali, come $\mu_1 - \mu_2$ oppure $f \cdot \mu$ per una funzione integrabile $f$ (@def:radn-signed). Un insieme è positivo quando tutti i suoi sottoinsiemi misurabili hanno $\nu \ge 0$ (@def:radn-positive-set).
- Ogni misura con segno scompone lo spazio in un insieme positivo $P$ e un insieme negativo $N$, unici a meno di insiemi di misura nulla (@thm:radn-hahn, @alg:radn-hahn).
- Ogni misura con segno si scrive come $\nu = \nu^+ - \nu^-$ con $\nu^+ \perp \nu^-$, in modo unico, e $|\nu| = \nu^+ + \nu^-$ (@thm:radn-jordan, @def:radn-total-variation). Per $\nu = f \cdot \mu$ le parti sono $f^+ \cdot \mu$ e $f^- \cdot \mu$ (@prop:radn-density-parts). Su $\mathbb{R}$ si tratta della decomposizione di Jordan di una funzione a variazione limitata (@prop:radn-distribution-jordan).
- $\nu \ll \mu$ quando gli insiemi di misura nulla per $\mu$ sono di misura nulla per $\nu$ (@def:radn-absolutely-continuous). Per una $\nu$ finita, questo equivale a una condizione ε-δ (@thm:radn-epsilon-delta).
- Se $\mu$ e $\nu$ sono σ-finite e $\nu \ll \mu$, allora $\nu = g \cdot \mu$, con $g = \frac{d\nu}{d\mu}$ unica quasi ovunque (@thm:radn-radon-nikodym, @def:radn-derivative). La dimostrazione di von Neumann usa la rappresentazione di Riesz su $L^2(\mu + \nu)$. Le derivate soddisfano la regola della catena (@prop:radn-chain-rule).
- Se $\mu$ e $\nu$ sono σ-finite, allora $\nu = \nu_a + \nu_s$ in modo unico, con $\nu_a \ll \mu$ e $\nu_s \perp \mu$ (@thm:radn-lebesgue-decomposition). Su $\mathbb{R}$ una misura finita sugli insiemi limitati si scrive come $\nu_{ac} + \nu_{sc} + \nu_d$, somma di una parte assolutamente continua, una parte singolare continua e una parte atomica (@prop:radn-line-decomposition).
- Se $\mu$ è σ-finita su $\mathcal{G}$, allora $\mathbb{E}[f \mid \mathcal{G}]$ è la funzione $\mathcal{G}$-misurabile che ha gli stessi integrali di $f$ sugli insiemi di $\mathcal{G}$ (@def:radn-conditional). Esiste come derivata di Radon-Nikodym e soddisfa la regola della torre (@thm:radn-conditional-exists, @prop:radn-tower).
- La densità di una variabile casuale è la derivata $\frac{d\mu_X}{dm}$, e $\mathbb{E}[Y \mid X]$ si ottiene dalla derivata di $B \mapsto \mathbb{E}[Y \mathbf{1}_{\{X \in B\}}]$ rispetto a $\mu_X$ (@sec:radn-link-p1).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $f \cdot \mu$ | la misura con segno $A \mapsto \int_A f \, d\mu$ | @sec:radn-signed |
| $\nu^+$ | la parte positiva di una misura con segno $\nu$ | @sec:radn-jordan |
| $\nu^-$ | la parte negativa di una misura con segno $\nu$ | @sec:radn-jordan |
| $\lvert \nu \rvert$ | la misura di variazione totale $\nu^+ + \nu^-$ di una misura con segno | @sec:radn-jordan |
| $\mu \perp \nu$ | le misure sono mutuamente singolari | @sec:radn-jordan |
| $\nu \ll \mu$ | la misura $\nu$ è assolutamente continua rispetto a $\mu$ | @sec:radn-absolute |
| $\frac{d\nu}{d\mu}$ | la derivata di Radon-Nikodym di $\nu$ rispetto a $\mu$ | @sec:radn-theorem |
| $\nu_a$ | la parte assolutamente continua di $\nu$ nella sua decomposizione di Lebesgue | @sec:radn-lebesgue-decomposition |
| $\nu_s$ | la parte singolare di $\nu$ nella sua decomposizione di Lebesgue | @sec:radn-lebesgue-decomposition |
| $\nu_{ac}$ | la parte assolutamente continua di una misura su $\mathbb{R}$ | @sec:radn-lebesgue-decomposition |
| $\nu_{sc}$ | la parte singolare continua di una misura su $\mathbb{R}$ | @sec:radn-lebesgue-decomposition |
| $\nu_d$ | la parte atomica di una misura su $\mathbb{R}$ | @sec:radn-lebesgue-decomposition |
| $\mathbb{E}[f \mid \mathcal{G}]$ | il valore atteso condizionato di $f$ rispetto a una σ-algebra | @sec:radn-conditional |
