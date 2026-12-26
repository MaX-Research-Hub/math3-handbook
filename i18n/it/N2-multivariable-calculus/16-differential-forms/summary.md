---
title: Riepilogo
source: content/N2-multivariable-calculus/16-differential-forms/summary.md
source_hash: "607d69f1"
translator: agent
reviewed_by: ""
---

- I quattro teoremi di questo volume, il teorema fondamentale del calcolo per gli integrali di linea, il teorema di Green, il teorema di Stokes e il teorema di Gauss, hanno tutti la stessa forma: $\int_{\partial M} \omega = \int_M d\omega$ (@eq:df-stokes-general).
- Una 1-forma su un aperto $U$ assegna a ogni punto una funzione lineare sui vettori, $\omega = a_1 \, dx_1 + \dots + a_n \, dx_n$ (@def:differential-1-form). Il differenziale di una funzione è la 1-forma $df = \sum_i \partial_i f \, dx_i$. Una 1-forma si integra lungo una curva con l'@eq:df-line-integral, e $\int_{\boldsymbol{\gamma}} df = f(\boldsymbol{\gamma}(b)) - f(\boldsymbol{\gamma}(a))$.
- Una $k$-forma è una somma $\sum_I a_I \, dx_I$ su elenchi crescenti $I$ (@def:k-form). Il valore di $dx_I$ su $k$ vettori è un determinante $k \times k$, un volume con segno (@eq:df-dx-list). Il prodotto esterno è bilineare e associativo, e cambia segno quando due 1-forme si scambiano, quindi $\alpha \wedge \alpha = 0$ per una 1-forma $\alpha$ (@prop:df-wedge-rules).
- La derivata esterna è $d(a \, dx_I) = da \wedge dx_I$ (@def:exterior-derivative). Nello spazio dà il gradiente, il rotore e la divergenza (@eq:df-grad-curl-div). Soddisfa la regola del prodotto dell'@eq:df-d-product e $d(d\omega) = 0$ (@thm:d-squared-zero), che contiene $\operatorname{curl} \nabla f = \mathbf{0}$ e $\operatorname{div} \operatorname{curl} \mathbf{F} = 0$.
- Una forma è chiusa quando $d\omega = 0$ ed esatta quando $\omega = d\eta$ (@def:closed-form, @def:exact-form). Ogni forma esatta è chiusa.
- Il pullback $\boldsymbol{\varphi}^{*} \omega$ mette $\boldsymbol{\varphi}$ nei coefficienti e $d\varphi_i$ al posto di $dy_i$ (@def:pullback-form). Commuta con il prodotto esterno e con $d$ (@thm:pullback-commutes-d). Sulle forme di grado massimo moltiplica per il determinante jacobiano (@eq:df-pullback-det), e questo dà la formula di cambio di variabili nel linguaggio delle forme (@eq:df-cov-forms).
- Un $k$-cubo singolare è un'applicazione liscia $c$ su $[0, 1]^k$, e $\int_c \omega = \int_{[0,1]^k} c^{*} \omega$ (@def:singular-cube, @def:integral-form-cube). Il bordo $\partial c$ è la catena delle $2k$ facce con i segni $(-1)^{i + \alpha}$ (@eq:df-cube-boundary).
- Il teorema di Stokes per catene di cubi: $\int_{\partial c} \omega = \int_c d\omega$ (@thm:stokes-cube). La dimostrazione usa solo il teorema di Fubini, il teorema fondamentale del calcolo e il pullback.
- Lemma di Poincaré: su un aperto stellato, ogni forma chiusa è esatta. L'operatore cono $K$ dà una forma $\eta$ con $d\eta = \omega$ (@thm:poincare-lemma-forms, @eq:df-homotopy-formula). Sugli insiemi con buchi questo non vale: la forma angolare $d\theta$ sul piano privato dell'origine e la forma di flusso del campo inversamente proporzionale al quadrato della distanza sullo spazio privato dell'origine sono chiuse ma non esatte.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $dx_{i}$ | la 1-forma che manda un vettore nella sua $i$-esima coordinata, come $dx_i$; per un elenco crescente $I$, $dx_I$ è il prodotto esterno delle $dx_i$ con $i$ in $I$ | @sec:df-one-forms |
| $\alpha \wedge \beta$ | il prodotto esterno di due forme differenziali | @sec:df-k-forms |
| $d\omega$ | la derivata esterna di una forma differenziale $\omega$ | @sec:df-exterior-derivative |
| $\boldsymbol{\varphi}^{*} \omega$ | il pullback di una forma differenziale $\omega$ tramite un'applicazione liscia $\boldsymbol{\varphi}$ | @sec:df-pullback |
| $\partial A$ | il bordo di un cubo singolare $A$, la catena delle sue facce con i segni $(-1)^{i + \alpha}$ | @sec:df-stokes-cubes |
