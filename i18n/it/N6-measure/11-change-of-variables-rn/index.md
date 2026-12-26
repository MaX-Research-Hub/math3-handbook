---
title: "Cambio di variabili in $\\mathbb{R}^n$"
source: content/N6-measure/11-change-of-variables-rn/index.md
source_hash: "d9132b83"
translator: agent
reviewed_by: ""
---

Considera l'applicazione $\varphi(x, y) = (x^2 - y^2, 2xy)$, che eleva al quadrato il numero complesso $x + iy$. Piega la griglia del quadrato $Q = [0.5, 1.5] \times [0, 1]$ in celle curve, disegnate nella @fig:cvar-opening. Ciascuna cella piccola va in una regione che è quasi un parallelogramma. La derivata $D\varphi$ dà questo parallelogramma, e la sua area è $|\det D\varphi|$ volte l'area della cella. Sommando queste aree, l'area di $\varphi(Q)$ è $\int_Q |\det D\varphi| \, dm = \int_Q 4(x^2 + y^2) \, dm = \frac{17}{3}$.

::: figure fig:cvar-opening {fig=n6-cvar-opening width=0.95}
A sinistra: il quadrato $Q$ con una griglia $5 \times 5$, e il quadratino $S = [1.1, 1.3] \times [0.6, 0.8]$ in ombra. A destra: le immagini delle linee della griglia tramite $\varphi$, e $\varphi(S)$ in ombra. Il parallelogramma tratteggiato è l'immagine di $S$ tramite la derivata nel centro di $S$. La sua area $0.309$ è vicina all'area $0.310$ di $\varphi(S)$.
:::

N2 ha dimostrato questa regola per funzioni continue su insiemi misurabili secondo Jordan (@thm:change-of-variables). In questo capitolo la si dimostra per ogni funzione integrabile, con la misura del Capitolo 3 e il teorema di differenziazione del Capitolo 10. Si comincia con le applicazioni lineari e il fattore $|\det T|$ (@sec:cvar-linear). Poi si confronta un cubo piccolo con la sua immagine tramite un'applicazione di classe $C^1$, e si dimostra che applicazioni di questo tipo mandano insiemi di misura nulla in insiemi di misura nulla (@sec:cvar-cubes). Il teorema di cambio di variabili si ottiene derivando la misura $E \mapsto m(\varphi(E))$ (@sec:cvar-theorem). Le coordinate polari danno la misura sulla sfera (@sec:cvar-polar). Con queste coordinate si trova l'area della sfera e si vede dove sta un vettore gaussiano in dimensione elevata (@sec:cvar-gaussian). Infine si trova la densità di un vettore casuale trasformato (@sec:cvar-link-p1).

## Obiettivi

Dopo questo capitolo potrai:

- dimostrare $m(T(E)) = |\det T| \, m(E)$ per un'applicazione lineare $T$ e un insieme misurabile $E$;
- stimare la misura dell'immagine di un cubo piccolo, e dimostrare che le applicazioni di Lipschitz mandano insiemi di misura nulla in insiemi di misura nulla;
- dimostrare la formula di cambio di variabili per un diffeomorfismo di classe $C^1$ e ogni funzione integrabile;
- integrare in coordinate polari in $\mathbb{R}^n$, e stabilire quando $|x|^{-a}$ è integrabile;
- calcolare $\int e^{-|x|^2} \, dm$ e l'area della sfera unitaria in ogni dimensione;
- trovare la densità di $\varphi(X)$ per un vettore casuale $X$ con densità.

## Prerequisiti

Da N2 servono la derivata, le applicazioni di classe $C^1$, la disuguaglianza del valor medio, i diffeomorfismi, il determinante jacobiano e il teorema della funzione inversa (@def:class-c1-rn, @thm:mean-value-inequality, @def:diffeomorphism, @def:jacobian-determinant, @thm:inverse-function). Da A1 servono le matrici elementari e la regola del prodotto per i determinanti (@thm:invertible-elementary, @thm:det-product). Dal Capitolo 2 servono le scatole diadiche e l'unicità delle misure (@prop:salg-dyadic, @prop:salg-sigma-finite-uniqueness). Dai Capitoli 4, 5 e 6 servono le misure immagine, gli integrali rispetto alle misure immagine e alle traslazioni, e il teorema della convergenza monotona (@def:mfn-image, @prop:lint-translation, @thm:mct-monotone). Dai Capitoli 3 e 7 servono la misura di Lebesgue su $\mathbb{R}^n$ e il teorema di Tonelli (@thm:omeas-translation-unique, @prop:omeas-dilation, @thm:fub-tonelli). Dai Capitoli 9 e 10 servono il teorema di Radon-Nikodym e le medie su insiemi che si restringono bene (@thm:radn-radon-nikodym, @prop:ldiff-nicely).
