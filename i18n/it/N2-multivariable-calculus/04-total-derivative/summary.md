---
title: Riepilogo
source: content/N2-multivariable-calculus/04-total-derivative/summary.md
source_hash: "9fe7d1fe"
translator: agent
reviewed_by: ""
---

- La derivata parziale $\partial_i f(\mathbf{a})$ è la derivata di $t \mapsto f(\mathbf{a} + t\mathbf{e}_i)$ in 0, e la derivata direzionale $D_{\mathbf{u}} f(\mathbf{a})$ è la derivata di $t \mapsto f(\mathbf{a} + t\mathbf{u})$ in 0 (@def:partial-derivative, @def:directional-derivative). Si calcola $\partial f / \partial x$ tenendo costanti le altre variabili.
- Una funzione può avere tutte le derivate parziali in un punto e non essere continua lì, come $xy/(x^2 + y^2)$ nell'origine (@ex:tot-bad-function). Può anche avere tutte le derivate direzionali e non essere continua, come $x^2y/(x^4 + y^2)$ (@ex:tot-all-directions).
- Un'applicazione $\mathbf{f}$ è differenziabile in $\mathbf{a}$ se un'applicazione lineare $D\mathbf{f}(\mathbf{a})$ soddisfa $\mathbf{f}(\mathbf{a} + \mathbf{h}) = \mathbf{f}(\mathbf{a}) + D\mathbf{f}(\mathbf{a})\mathbf{h} + \lVert \mathbf{h} \rVert \, \boldsymbol{\varepsilon}(\mathbf{h})$ con $\boldsymbol{\varepsilon}(\mathbf{h}) \to \mathbf{0}$ (@def:total-derivative). Questa applicazione lineare è unica (@thm:total-derivative-unique) e un'applicazione differenziabile è continua (@prop:differentiable-continuous-rn).
- Un'applicazione differenziabile ha tutte le derivate direzionali, e $D_{\mathbf{u}} \mathbf{f}(\mathbf{a}) = D\mathbf{f}(\mathbf{a})\mathbf{u}$ è lineare in $\mathbf{u}$ (@prop:tot-directional-linear). Un'applicazione è differenziabile se e solo se ogni componente è differenziabile (@prop:tot-coordinates).
- La matrice di $D\mathbf{f}(\mathbf{a})$ è la matrice jacobiana $J_{\mathbf{f}}(\mathbf{a})$, con elementi $\partial_j f_i(\mathbf{a})$ (@def:jacobian-matrix, @thm:jacobian-represents-derivative). In coordinate polari il suo determinante è $r$.
- Se tutte le derivate parziali esistono e sono continue su $U$, l'applicazione è differenziabile su $U$ (@thm:c1-implies-differentiable). La dimostrazione si svolge lungo gli assi e usa il teorema di Lagrange su ogni pezzo. Il viceversa è falso (@pit:tot-c1-not-necessary).
- Il gradiente $\nabla f(\mathbf{a})$ è il vettore delle derivate parziali, e $D_{\mathbf{u}} f(\mathbf{a}) = \nabla f(\mathbf{a}) \cdot \mathbf{u}$ (@def:gradient, @prop:directional-from-gradient). Il gradiente indica la direzione di massima crescita, con pendenza $\lVert \nabla f(\mathbf{a}) \rVert$ (@thm:gradient-steepest), ed è ortogonale alle curve di livello.
- Il piano tangente al grafico $z = f(x, y)$ nel punto $(a, b, f(a, b))$ è $z = f(a, b) + f_x(a, b)(x - a) + f_y(a, b)(y - b)$ (@def:tangent-plane).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\partial_i f(\mathbf{a})$ | la derivata parziale di $f$ rispetto alla $i$-esima variabile in un punto | @sec:tot-partial |
| $D_{\mathbf{u}} f(\mathbf{a})$ | la derivata direzionale di $f$ in un punto lungo un vettore $\mathbf{u}$ | @sec:tot-partial |
| $D\mathbf{f}(\mathbf{a})$ | la derivata totale di un'applicazione in un punto, un'applicazione lineare | @sec:tot-derivative |
| $J_{\mathbf{f}}(\mathbf{a})$ | la matrice jacobiana di un'applicazione in un punto, la matrice delle sue derivate parziali | @sec:tot-jacobian |
| $\nabla f(\mathbf{a})$ | il gradiente di una funzione reale in un punto, il vettore delle sue derivate parziali | @sec:tot-gradient |
