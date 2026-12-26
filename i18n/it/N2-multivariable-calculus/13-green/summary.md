---
title: Riepilogo
source: content/N2-multivariable-calculus/13-green/summary.md
source_hash: "3aed3009"
translator: agent
reviewed_by: ""
---

- Il bordo $\partial D$ orientato positivamente di una regione è percorso con $D$ alla sua sinistra: la curva esterna in senso antiorario e le curve attorno ai buchi in senso orario (@def:positively-oriented-boundary). Il rotore scalare di $\mathbf{F} = (P, Q)$ è $\operatorname{curl} \mathbf{F} = Q_x - P_y$ (@def:scalar-curl).
- Il teorema di Green afferma che $\int_{\partial D} P \, dx + Q \, dy = \iint_D (Q_x - P_y) \, dA$ per un campo di classe $C^1$ su un insieme aperto che contiene $D$. Per un rettangolo questo segue dal teorema fondamentale del calcolo su ciascuna retta e dal teorema di Fubini (@thm:green-rectangle).
- La stessa dimostrazione funziona per una regione elementare, che sta tra due grafici rispetto all'asse $x$ e tra due grafici rispetto all'asse $y$ (@def:elementary-region, @thm:green-elementary).
- Per una regione suddivisa in pezzi elementari, gli integrali di linea sui bordi interni si annullano a vicenda, perché i due pezzi percorrono ciascun bordo in versi opposti (@prop:green-pieces). Per una corona circolare si ottiene $\int_{C_2} - \int_{C_1} = \iint_A \operatorname{curl} \mathbf{F} \, dA$.
- Una curva chiusa semplice divide il piano in un interno e un esterno (@thm:jordan-curve), e il teorema di Green vale per l'interno di una curva chiusa semplice di classe $C^1$ a tratti, ammettendo anche buchi (@thm:green-general).
- Il campo angolare ha rotore scalare 0 ma l'integrale $2\pi$ attorno a ogni curva chiusa semplice che circonda l'origine; non è definito nell'origine, quindi il teorema di Green non si applica (@prop:green-angle-field).
- L'area di una regione è $\int_{\partial D} x \, dy = -\int_{\partial D} y \, dx = \tfrac{1}{2} \int_{\partial D} x \, dy - y \, dx$ (@prop:area-line-integral). Per un poligono questo dà la formula dei lacci delle scarpe (@prop:shoelace, @alg:shoelace) $\tfrac{1}{2} \sum (x_i y_{i+1} - x_{i+1} y_i)$, e un planimetro calcola meccanicamente lo stesso tipo di integrale di linea.
- La circolazione $\int_{\partial D} \mathbf{F} \cdot \mathbf{T} \, ds$ è l'integrale del rotore scalare, e il flusso $\int_{\partial D} \mathbf{F} \cdot \mathbf{n} \, ds$ è l'integrale della divergenza $\operatorname{div} \mathbf{F} = P_x + Q_y$ (@def:flux-plane, @def:divergence-plane, @prop:green-flux-form). Il rotore scalare è la circolazione per unità di area, e la divergenza è il flusso per unità di area.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\operatorname{curl} \mathbf{F}$ | il rotore di un campo vettoriale $\mathbf{F}$; nel piano la funzione $Q_x - P_y$ per $\mathbf{F} = (P, Q)$ | @sec:green-rectangle |
| $\operatorname{div} \mathbf{F}$ | la divergenza di un campo vettoriale $\mathbf{F}$, la somma delle derivate parziali delle sue componenti | @sec:green-flux |
