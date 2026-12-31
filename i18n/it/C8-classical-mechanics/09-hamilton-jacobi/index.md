---
title: Teoria di Hamilton-Jacobi
source: content/C8-classical-mechanics/09-hamilton-jacobi/index.md
source_hash: "ada12618"
translator: agent
reviewed_by: ""
---

Per l'oscillatore, nel Capitolo 8 abbiamo trovato le coordinate canoniche $(\varphi, I)$ in cui $H = I$ (@ex:cano-polar). Allora $I$ è costante, $\varphi$ cresce con rapidità costante e non resta nulla da risolvere. Come possiamo trovare coordinate canoniche in cui $H$ dipenda solo dalle nuovi momenti?

La @fig:hjac-opening mostra l'idea per un punto in un campo uniforme. I suoi moti ascendenti con una sola energia e un solo momento orizzontale sono i raggi di un'unica funzione $S$. Attraversano perpendicolarmente le curve di livello di $S$, come i raggi luminosi attraversano i fronti d'onda.

::: figure fig:hjac-opening {fig=c8-hjac-opening width=0.8}
Una massa unitaria nell'energia potenziale $U = y$, con $E = 1$ e il momento orizzontale $0.8$. I moti ascendenti (in colore) sono i raggi di $S = 0.8x - \frac13(1.36 - 2y)^{3/2}$. Le curve nere sono i livelli $S = -1.2, -0.8, \dots, 2.4$. I moti tornano indietro sulla linea tratteggiata $y = 0.68$, dove questa $S$ termina.
:::

Un'unica funzione di $n$ variabili e $n$ costanti contiene tutti i moti vicino a un punto. Risolve un'equazione alle derivate parziali del primo ordine, l'equazione di Hamilton-Jacobi. In diversi problemi celebri questa equazione si separa in equazioni con una sola variabile, e gli integrali le risolvono. Risolviamo così per la seconda volta il problema di Keplero, e poi il problema di un punto attratto da due centri fissi.

## Obiettivi

Dopo questo capitolo potrai:

- costruire un'applicazione canonica a partire da una funzione;
- scrivere l'equazione di Hamilton-Jacobi di un sistema e verificare se una soluzione è un integrale completo;
- ottenere i moti da un integrale completo con il teorema di Jacobi;
- calcolare l'azione come funzione dell'estremo finale;
- separare le variabili per campi centrali, per il problema di Keplero e per due centri fissi;
- calcolare le variabili di Delaunay di un'orbita;
- spiegare fronti d'onda e raggi.

## Prerequisiti

Dal Capitolo 8 servono le applicazioni canoniche (@def:cano-canonical-transformation, @prop:cano-fields), e dal Capitolo 7 la [[hamiltonian-function|funzione hamiltoniana]] e le equazioni di Hamilton (@def:hmec-hamiltonian-function, @thm:hmec-hamilton-equations). Dal Capitolo 1 serve il problema di Keplero (@thm:nwtn-kepler-orbit, @prop:nwtn-kepler-equation). La Sezione 9.3 usa la prima variazione dell'azione (@thm:varp-first-variation), e la Sezione 9.7 usa la metrica di Jacobi (@def:varp-jacobi-metric). Da G4 usiamo la forma canonica $\omega$ (@thm:dfm-symplectic-canonical) e il lemma di Poincaré (@thm:drc-poincare-lemma). Da N2 usiamo il teorema della funzione inversa (@thm:inverse-function) e il teorema della funzione implicita (@thm:implicit-function).
