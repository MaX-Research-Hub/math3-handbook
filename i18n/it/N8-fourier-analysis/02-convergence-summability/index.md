---
title: "Convergenza e sommabilità: i nuclei di Dirichlet e di Fejér"
source: content/N8-fourier-analysis/02-convergence-summability/index.md
source_hash: "b8eae8dc"
translator: agent
reviewed_by: ""
---

L'onda quadra vale $1$ su $(0, \pi)$ e $-1$ su $(-\pi, 0)$. La sua serie di Fourier è $\frac{4}{\pi} \big( \sin\theta + \frac13 \sin 3\theta + \frac15 \sin 5\theta + \cdots \big)$. In $\theta = 0$ ogni termine è $0$, quindi la serie dà $0$, la media dei due lati del salto. La @fig:fejr-opening mostra che $S_9$ supera $1$ arrivando a $1.18233$ prima di stabilizzarsi. Se aggiungi altri termini, avvicini questo picco al salto, ma non lo abbassa.

::: figure fig:fejr-opening {fig=n8-fejr-opening width=0.95}
L'onda quadra e la sua somma parziale $S_9$ su $[-\pi, \pi]$. Nel punto di salto la somma parziale assume il valore medio $0$. Il suo valore massimo è $1.18233$, in $\theta = \pi/10$, sopra il livello $1$ dell'onda.
:::

Nel Capitolo 1 abbiamo scritto la somma parziale $S_N f$ come convoluzione di $f$ con il nucleo di Dirichlet $D_N$. Questo nucleo ha media $1$, ma cambia segno, e il suo valore assoluto ha una media che cresce come $\log N$. Per questa ragione le somme parziali di alcune funzioni continue divergono. Le medie delle somme parziali usano invece il nucleo di Fejér, che è positivo. Le loro medie convergono per ogni funzione continua e non superano mai il livello della funzione.

## Obiettivi

Dopo questo capitolo potrai:

- scrivere $S_N f$ con il nucleo di Dirichlet e stimare le sue costanti di Lebesgue;
- stabilire la convergenza in un punto con il principio di localizzazione, il criterio di Dini e il criterio di Dirichlet-Jordan;
- dimostrare che un buon nucleo garantisce la convergenza uniforme per le funzioni continue e la convergenza in $L^p$;
- dimostrare il teorema di Fejér e dedurne che i polinomi trigonometrici sono densi in $C(\mathbb{T})$;
- sommare una serie di Fourier con il metodo di Abel e collegarla al problema di Dirichlet sul disco;
- calcolare il picco del fenomeno di Gibbs, $\frac{2}{\pi} \operatorname{Si}(\pi) = 1.17898$ per un salto da $-1$ a $1$;
- costruire una funzione continua la cui serie di Fourier diverge in un punto.

## Prerequisiti

Dal Capitolo 1 ti servono i coefficienti di Fourier $\hat f(n)$, le somme parziali $S_N f$, la convoluzione sulla circonferenza e il lemma di Riemann-Lebesgue. Da N3, *Analisi reale*, servono il nucleo di Dirichlet e le costanti di Lebesgue (@eq:baire-dirichlet-kernel, @prop:baire-lebesgue-constants), le funzioni a variazione limitata (@thm:bv-jordan) e il teorema di Weierstrass (@lem:sw-landau-kernel, @cor:sw-trigonometric). Da N5, *Analisi complessa*, servono il nucleo di Poisson e il problema di Dirichlet sul disco (@def:harm-poisson-kernel, @thm:harm-dirichlet-disc). Da N6, *Misura*, servono gli spazi $L^p$, i punti di Lebesgue e la disuguaglianza massimale (@def:ldiff-lebesgue-point, @thm:ldiff-maximal-inequality). La Sezione 2.8 usa il teorema di Banach-Steinhaus (@thm:omap-banach-steinhaus).

Le funzioni sulla circonferenza $\mathbb{T}$ sono funzioni su $\mathbb{R}$ di periodo $2\pi$. Gli integrali sulla circonferenza si calcolano su $[-\pi, \pi]$ e $\lVert f \rVert_p$ è la norma con la misura $d\theta / 2\pi$. Gli scalari sono complessi.
