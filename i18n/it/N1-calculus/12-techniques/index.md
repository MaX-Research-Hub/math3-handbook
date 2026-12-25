---
title: Tecniche di integrazione e integrali impropri
source: content/N1-calculus/12-techniques/index.md
source_hash: "a2540543"
translator: agent
reviewed_by: ""
---

Il Capitolo 11 ha fornito due strumenti per la ricerca di una primitiva: l'integrazione per parti e la sostituzione. Questo capitolo mette in pratica questi strumenti e poi estende l'integrale in due direzioni. Prima raccogliamo una tabella di primitive e dimostriamo ciascuna voce. Mostriamo che ogni funzione razionale ammette una primitiva costruita con funzioni razionali, il logaritmo e l'arcotangente. Infine integriamo potenze del seno e del coseno.

La seconda metà abbandona le funzioni limitate su intervalli chiusi. La regione sotto $1/x^2$ da 1 a infinito non ha un confine a destra, eppure ha area finita, mentre la regione sotto $1/x$ ha area infinita (@fig:tech-improper-tail). Definiamo tali integrali impropri come limiti e li confrontiamo con le serie. Il confronto dà il criterio dell'integrale, e con esso la costante di Eulero $\gamma = \lim (H_n - \ln n)$, dove $H_n$ è la somma armonica $n$-esima.

::: figure fig:tech-improper-tail {fig=n1-improper-tail width=1}
I grafici di $1/x^2$ (scuro) e $1/x$ (chiaro) su $[1, 8]$. La regione colorata sotto $1/x^2$ da 1 a $b = 6$ ha area $1 - 1/6 \approx 0.833$, e l'area fino a $b$ resta sotto 1 per ogni $b$. La regione sotto $1/x$ da 1 a $b$ ha area $\ln b$, che qui vale $\ln 6 \approx 1.792$ e cresce senza limite.
:::

Il capitolo si chiude con tre risultati classici. L'integrale gaussiano $\int_{-\infty}^{\infty} e^{-x^2} \, dx$ vale $\sqrt \pi$, e lo dimostriamo lavorando con una sola variabile. La funzione gamma estende il fattoriale dagli interi ai reali positivi. Il prodotto di Wallis $\frac21 \cdot \frac23 \cdot \frac43 \cdot \frac45 \cdots = \frac\pi2$ e la formula di Stirling $n! \approx \sqrt{2\pi n} \, (n/e)^n$ derivano dagli integrali di potenze del seno.

## Obiettivi

Dopo questo capitolo saprai:

- calcolare integrali con una tabella di primitive, per parti e per sostituzione, e dimostrare ciascuna voce della tabella;
- scomporre una funzione razionale in fratti semplici e integrarla;
- integrare potenze del seno e del coseno, e usare la sostituzione $x = \sin \theta$;
- stabilire se un integrale improprio converge, con la definizione e con il criterio di confronto;
- usare il criterio dell'integrale e stimare $H_n$ con $\ln n + \gamma$;
- dimostrare che $\int_{-\infty}^{\infty} e^{-x^2} \, dx = \sqrt \pi$, che $\Gamma(n + 1) = n!$, il prodotto di Wallis e la formula di Stirling.

## Prerequisiti

Ti servono la seconda forma del teorema fondamentale (@thm:ftc-second), l'integrazione per parti (@thm:integration-by-parts) e la sostituzione (@thm:substitution) del Capitolo 11, e la sostituzione lineare del @cor:ftc-linear-substitution. Dal Capitolo 10 ti servono le proprietà dell'integrale (@thm:integral-properties) e l'integrabilità delle funzioni monotone (@thm:monotone-integrable). Dal Capitolo 8 ti servono il teorema di Lagrange (@thm:mean-value), la sua conseguenza (@prop:mvt-lipschitz) e le funzioni convesse (@def:convex-function, @prop:convex-second-derivative). Dal Capitolo 5 ti servono i limiti all'infinito (@def:limit-at-infinity). Dal Capitolo 16 usiamo la funzione esponenziale (@def:exp), il logaritmo naturale (@def:log), il seno e il coseno (@def:sin, @def:cos), il numero $\pi$ (@def:pi) e le derivate di queste funzioni. Gli esempi che le usano lo dicono.
