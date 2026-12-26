---
title: Cambio di variabili
source: content/N2-multivariable-calculus/11-change-of-variables/index.md
source_hash: "509f9f2e"
translator: agent
reviewed_by: ""
---

L'area di un disco di raggio $R$ è un integrale doppio, e il teorema di Fubini la dà come $\int_{-R}^{R} 2\sqrt{R^2 - x^2} \, dx$, un integrale che richiede una sostituzione trigonometrica. In coordinate polari il disco è il rettangolo $0 \le r \le R$, $0 \le \theta \le 2\pi$, e l'area è $\int_0^{2\pi} \int_0^R r \, dr \, d\theta = \pi R^2$ in una riga. Il fattore $r$ è la novità. Un piccolo rettangolo di lati $dr$ e $d\theta$ nel piano $(r, \theta)$ diventa una piccola regione curva nel piano $(x, y)$ con lati $dr$ e $r \, d\theta$, quindi la sua area è $r$ volte più grande (@fig:cov-polar-area-element).

::: figure fig:cov-polar-area-element {fig=n2-polar-area-element width=0.6}
La griglia di coordinate polari, con le circonferenze $r = \text{cost}$ e i raggi $\theta = \text{cost}$. Il rettangolo polare ombreggiato $r \le \rho \le r + \Delta r$, $\theta \le \phi \le \theta + \Delta\theta$ ha lati $\Delta r$ e circa $r \, \Delta\theta$, quindi la sua area è circa $r \, \Delta r \, \Delta\theta$. I rettangoli polari lontani dall'origine sono più grandi, a parità di $\Delta r$ e $\Delta\theta$.
:::

In una variabile la regola di sostituzione dice $\int_{\varphi(a)}^{\varphi(b)} f(x) \, dx = \int_a^b f(\varphi(t)) \, \varphi'(t) \, dt$. Il fattore $\varphi'(t)$ è il tasso con cui $\varphi$ dilata le lunghezze vicino a $t$. In più variabili un'applicazione $\boldsymbol{\Phi}$ manda piccole scatole in quasi parallelogrammi, e il fattore che misura la variazione di volume è $|\det J_{\boldsymbol{\Phi}}|$, il valore assoluto del determinante jacobiano. Il teorema di questo capitolo dice che
$$ \int_{\boldsymbol{\Phi}(D)} f = \int_D (f \circ \boldsymbol{\Phi}) \, |\det J_{\boldsymbol{\Phi}}| . $$

Cominciamo dalle applicazioni lineari, dove in A1 si è già dimostrato che i volumi vengono moltiplicati per $|\det A|$, e passiamo agli integrali. Poi enunciamo il teorema per applicazioni di classe $C^1$ con inversa di classe $C^1$, e lo dimostriamo: le piccole scatole vanno in insiemi vicini ai parallelogrammi della derivata. Il resto del capitolo usa il teorema. Le coordinate polari danno l'integrale di $e^{-x^2 - y^2}$ sul piano in poche righe, e così una seconda dimostrazione di $\int e^{-x^2} \, dx = \sqrt\pi$. Le coordinate cilindriche e sferiche servono per cilindri, coni e palle. Una ricorsione dà il volume della palla in $\mathbb{R}^n$, che cresce fino alla dimensione 5 e poi decresce a 0. Infine, i cambi lineari danno l'integrale di $e^{-\mathbf{x} \cdot A \mathbf{x}}$ su $\mathbb{R}^n$, la costante della distribuzione normale in $n$ dimensioni.

## Obiettivi

Dopo questo capitolo sai:

- calcolare il volume dell'immagine di un insieme tramite un'applicazione lineare, ed eseguire un cambio lineare di variabili in un integrale;
- enunciare il teorema del cambio di variabili, spiegare il fattore $|\det J_{\boldsymbol{\Phi}}|$ e seguire la dimostrazione;
- calcolare integrali doppi e tripli in coordinate polari, cilindriche e sferiche;
- calcolare l'integrale di $e^{-x^2}$ sulla retta mediante un integrale doppio in coordinate polari;
- calcolare il volume della palla unitaria in $\mathbb{R}^n$, e spiegare perché tende a 0;
- calcolare integrali gaussiani su $\mathbb{R}^n$ con una matrice simmetrica definita positiva.

## Prerequisiti

Ti servono l'integrale su insiemi di Jordan misurabili e il teorema di Fubini (@def:jordan-measurable, @def:integral-over-region, @thm:fubini-box, @thm:fubini-region) e gli integrali impropri (@sec:mult-improper) del Capitolo 10. Dal Capitolo 4 ti serve la matrice jacobiana (@def:jacobian-matrix), e dal Capitolo 5 la regola della catena (@thm:chain-rule-rn) e le applicazioni polari e sferiche (@def:polar-map, @def:spherical-map). La dimostrazione nella @sec:cov-theorem usa il teorema della funzione inversa del Capitolo 8 (@thm:inverse-function) e la disuguaglianza del valor medio (@thm:mean-value-inequality). Da A1 ti servono il determinante come volume (@thm:det-volume) e la forma diagonale di una matrice simmetrica (@thm:spectral-real).
