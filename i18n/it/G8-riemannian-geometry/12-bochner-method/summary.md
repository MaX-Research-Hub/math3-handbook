---
title: Riepilogo
source: content/G8-riemannian-geometry/12-bochner-method/summary.md
source_hash: "77cc96e6"
translator: agent
reviewed_by: ""
---

- $\delta\omega = -\sum i_{e_i}\nabla_{e_i}\omega$ è l'aggiunta di $d$, anche senza orientamento (@prop:boch-adjoint). $\Delta_H = d\delta + \delta d$, e $\Delta_H f = -\Delta f$ sulle funzioni.
- Su una varietà compatta $M$ una forma è armonica esattamente quando è chiusa e cochiusa (@prop:boch-closed-coclosed). È l'unica forma minima della sua classe (@prop:boch-shortest). Ogni classe ne ha una (@thm:boch-hodge, esistenza enunciata).
- $\Delta_H\omega = \nabla^*\nabla\omega + \operatorname{Ric}(\omega)$ per le $1$-forme (@thm:boch-weitzenbock). Quindi $\frac12 \Delta|\omega|^2 = |\nabla\omega|^2 - \langle \Delta_H\omega, \omega \rangle + \operatorname{Ric}(\omega^\sharp, \omega^\sharp)$ (@cor:boch-formula).
- Sia $M$ compatta e connessa con $\operatorname{Ric} \ge 0$. Allora le $1$-forme armoniche sono parallele e $b_1 \le n$, con uguaglianza solo per i tori piatti. Se $\operatorname{Ric} > 0$ in un punto, allora $b_1 = 0$ (@thm:boch-bochner). La nilvarietà dell'@ex:boch-nil non ha una metrica con $\operatorname{Ric} \ge 0$.
- Sia $M$ compatta e connessa con $\operatorname{Ric} \le 0$. Allora i campi di Killing sono paralleli. Se $\operatorname{Ric} < 0$ in un punto, $\operatorname{Iso}(M)$ è finito (@thm:boch-killing).
- Se $M$ è compatta e connessa di dimensione $n \ge 2$ con $\operatorname{Ric} \ge (n-1)k > 0$, allora $\lambda \ge nk$ per ogni autovalore $\lambda > 0$ di $-\Delta$ (@thm:boch-lichnerowicz), con uguaglianza solo per la sfera di raggio $1/\sqrt{k}$ (@thm:boch-obata).
- Per le $k$-forme il termine di curvatura è $\sum \lambda_\alpha |\Xi_\alpha\omega|^2$ (@prop:boch-forms). Se $M$ è compatta e connessa e l'operatore di curvatura è non negativo e positivo in un punto, allora $b_k = 0$ per $0 < k < n$ (@thm:boch-meyer). $\mathbb{C}P^n$ con $n \ge 2$ ha $K > 0$ e una $2$-forma parallela.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\delta$ | il codifferenziale | @sec:boch-opening |
| $(\alpha, \beta)$, $\lVert\alpha\rVert$ | il prodotto scalare e la norma in $L^2$ | @sec:boch-opening |
| $\Delta_H$ | il laplaciano di Hodge $d\delta + \delta d$ | @sec:boch-opening |
| $\mathcal{H}^k(M)$ | le $k$-forme armoniche | @sec:boch-harmonic |
| $\nabla^2_{X,Y}$ | la derivata covariante seconda | @sec:boch-weitzenbock |
| $\nabla^*\nabla$ | il laplaciano grezzo | @sec:boch-weitzenbock |
| $\lambda_1$ | il più piccolo autovalore positivo di $-\Delta$ | @sec:boch-eigenvalue |
| $\mathcal{R}(\omega)$ | il termine di curvatura per le $k$-forme | @sec:boch-forms |
| $\Xi\omega$ | l'azione di $\Xi \in \Lambda^2 T_pM$ sulle forme | @sec:boch-forms |
