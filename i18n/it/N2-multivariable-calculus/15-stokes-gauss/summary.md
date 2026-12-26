---
title: Riepilogo
source: content/N2-multivariable-calculus/15-stokes-gauss/summary.md
source_hash: "a4e94b3d"
translator: agent
reviewed_by: ""
---

- Il rotore di $\mathbf{F} = (P, Q, R)$ è $(R_y - Q_z, \ P_z - R_x, \ Q_x - P_y)$ e la divergenza è $P_x + Q_y + R_z$ (@def:curl, @def:divergence). Con $\nabla = (\partial_x, \partial_y, \partial_z)$ sono $\nabla \times \mathbf{F}$ e $\nabla \cdot \mathbf{F}$. Una rotazione con velocità angolare $\boldsymbol{\omega}$ ha rotore $2\boldsymbol{\omega}$, e il campo $\mathbf{x}$ ha divergenza 3.
- La componente del rotore lungo $\mathbf{n}$ è la circolazione per unità di area attorno a piccoli dischi ortogonali a $\mathbf{n}$, e la divergenza è il flusso per unità di volume uscente da piccoli cubi (@eq:sg-curl-limit, @eq:sg-div-limit).
- Il teorema di Stokes per un pezzo di superficie: $\oint_{\partial S} \mathbf{F} \cdot d\mathbf{r} = \iint_S \operatorname{curl} \mathbf{F} \cdot d\mathbf{S}$, dove il bordo è l'immagine del bordo del rettangolo (@thm:stokes-patch). La dimostrazione riporta l'integrale di linea al rettangolo e applica il teorema di Green.
- Il bordo di una superficie orientata riceve l'orientazione indotta: se cammini lungo il bordo con la testa lungo $\mathbf{n}$, la superficie è alla tua sinistra (@def:sg-induced-orientation). Il teorema di Stokes vale per superfici composte da pezzi, perché i bordi interni si annullano a vicenda (@thm:stokes-surface). Superfici con lo stesso bordo hanno lo stesso flusso di un rotore, e il flusso di un rotore uscente da una superficie chiusa è 0.
- Il teorema di Gauss per una scatola segue dal teorema fondamentale del calcolo e dal teorema di Fubini (@thm:gauss-box). La stessa dimostrazione funziona per i solidi elementari, che sono regioni comprese tra due grafici in ciascuna delle tre direzioni (@thm:gauss-elementary).
- Il teorema della divergenza $\iint_{\partial E} \mathbf{F} \cdot \mathbf{n} \, dS = \iiint_E \operatorname{div} \mathbf{F} \, dV$ vale per solidi il cui bordo è composto da pezzi con la normale esterna, per campi di classe $C^1$ sull'intero solido (@thm:gauss-general). Un campo con un punto singolare all'interno, come il campo inversamente proporzionale al quadrato della distanza, può avere un flusso che la divergenza non vede.
- Legge di Gauss: il flusso del campo elettrico uscente da una superficie chiusa è $4\pi$ volte la carica interna (@prop:sg-gauss-law). In forma locale si scrive $\operatorname{div} \mathbf{E} = 4\pi\rho$. La conservazione della massa dà l'equazione di continuità $\rho_t + \operatorname{div}(\rho \mathbf{u}) = 0$, e il flusso di calore dà l'equazione del calore $\kappa T_t = k \Delta T$ (@eq:sg-continuity, @eq:sg-heat).
- Il rotore di un gradiente è $\mathbf{0}$, e la divergenza di un rotore è 0 (@prop:curl-grad-zero, @prop:div-curl-zero). Su una scatola ogni campo con rotore $\mathbf{0}$ è un gradiente, e ogni campo con divergenza 0 è un rotore (@thm:poincare-lemma, @prop:sg-vector-potential). Su insiemi con buchi questo non vale, come mostrano il campo angolare e il campo inversamente proporzionale al quadrato della distanza.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\operatorname{curl} \mathbf{F}$ | il rotore di un campo vettoriale nello spazio, $(R_y - Q_z, P_z - R_x, Q_x - P_y)$ | @sec:sg-curl-div |
| $\nabla \times \mathbf{F}$ | il rotore di un campo vettoriale $\mathbf{F}$ nello spazio, scritto con l'operatore nabla | @sec:sg-curl-div |
| $\nabla \cdot \mathbf{F}$ | la divergenza di un campo vettoriale $\mathbf{F}$, scritta con l'operatore nabla | @sec:sg-curl-div |
