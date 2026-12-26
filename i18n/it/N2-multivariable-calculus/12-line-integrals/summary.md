---
title: Riepilogo
source: content/N2-multivariable-calculus/12-line-integrals/summary.md
source_hash: "4707bfae"
translator: agent
reviewed_by: ""
---

- Un campo vettoriale su un insieme aperto $U \subseteq \mathbb{R}^n$ è un'applicazione $\mathbf{F} \colon U \to \mathbb{R}^n$ che associa una freccia a ogni punto (@def:vector-field). Una linea di flusso è una curva la cui velocità in ogni istante è la freccia nella sua posizione (@def:flow-line). La gravità è un campo centrale: punta verso il centro e la sua lunghezza dipende solo dalla distanza (@ex:li-gravity).
- Una curva è liscia a tratti se è continua e di classe $C^1$ su ogni tratto di una partizione (@def:piecewise-smooth-curve). L'integrale di linea rispetto alla lunghezza d'arco è $\int_{\boldsymbol{\gamma}} f \, ds = \int_a^b f(\boldsymbol{\gamma}(t)) \lVert \boldsymbol{\gamma}'(t) \rVert \, dt$ (@def:line-integral-scalar). Dà l'area di una staccionata e la massa di un filo.
- L'integrale di linea di un campo vettoriale è $\int_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r} = \int_a^b \mathbf{F}(\boldsymbol{\gamma}(t)) \cdot \boldsymbol{\gamma}'(t) \, dt$ (@def:line-integral-vector). È il lavoro della forza $\mathbf{F}$ lungo la curva. È lineare in $\mathbf{F}$ e si somma sui tratti della curva (@prop:li-rules). Due cammini con gli stessi estremi possono dare valori diversi (@ex:li-two-paths). Non confondere $ds$ con $d\mathbf{r}$ (@pit:li-ds-or-dr).
- Un cambio di parametro che conserva il verso non cambia nessuno dei due integrali. Un cambio che inverte il verso cambia il segno di $\int \mathbf{F} \cdot d\mathbf{r}$ ma non di $\int f \, ds$ (@thm:line-integral-reparametrization). Due curve diverse con la stessa immagine non danno per forza lo stesso valore (@pit:li-not-reparametrization).
- Il teorema del gradiente: $\int_{\boldsymbol{\gamma}} \nabla f \cdot d\mathbf{r} = f(\boldsymbol{\gamma}(b)) - f(\boldsymbol{\gamma}(a))$ (@thm:gradient-theorem). Un campo centrale $g(\lVert \mathbf{x} \rVert) \, \mathbf{x} / \lVert \mathbf{x} \rVert$ è un gradiente (@prop:li-central). Per una forza con un potenziale, l'energia cinetica più l'energia potenziale resta costante (@rem:li-energy).
- Un campo è conservativo se è il gradiente di una funzione potenziale (@def:conservative-field). Su un insieme aperto connesso per cammini questo vale esattamente quando gli integrali di linea dipendono solo dagli estremi, oppure quando ogni curva chiusa dà 0 (@thm:conservative-iff-path-independent). Un campo conservativo di classe $C^1$ è chiuso: $\partial F_i / \partial x_j = \partial F_j / \partial x_i$ (@prop:li-conservative-closed). Su un insieme stellato un campo chiuso è conservativo, e l'integrale lungo i segmenti dal centro dà un potenziale (@thm:poincare-lemma).
- Il campo angolare $\mathbf{A} = (-y, x) / (x^2 + y^2)$ è chiuso sul piano privato dell'origine, ma il suo integrale lungo la circonferenza unitaria è $2\pi$, quindi non è conservativo (@prop:angle-form-not-exact). Un campo chiuso non è sempre conservativo quando l'insieme ha un buco (@pit:li-closed-not-enough).
- Il numero di avvolgimento $w(\boldsymbol{\gamma}, \mathbf{p}) = \frac{1}{2\pi} \oint_{\boldsymbol{\gamma}} \mathbf{A}_{\mathbf{p}} \cdot d\mathbf{r}$ conta quante volte una curva chiusa si avvolge attorno a $\mathbf{p}$ (@def:winding-number). È un numero intero (@thm:winding-integer). Cambia segno quando la curva viene invertita, ed è 0 per i punti lontani dalla curva (@prop:li-winding-rules).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $ds$ | l'elemento di lunghezza d'arco di una curva, la velocità scalare moltiplicata per $dt$ | @sec:li-integrals |
| $d\mathbf{r}$ | l'elemento vettoriale di linea di una curva, la velocità moltiplicata per $dt$ | @sec:li-integrals |
| $\oint$ | un integrale di linea lungo una curva chiusa | @sec:li-reparametrization |
| $\mathbf{A}$ | il campo angolare $(-y, x)/(x^2 + y^2)$ sul piano privato dell'origine | @sec:li-winding |
| $w(\gamma, \mathbf{p})$ | il numero di avvolgimento di una curva chiusa attorno a un punto | @sec:li-winding |
