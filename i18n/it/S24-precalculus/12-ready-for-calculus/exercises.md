---
title: Esercizi
source: content/S24-precalculus/12-ready-for-calculus/exercises.md
source_hash: "ea98b2f7"
translator: agent
reviewed_by: ""
---

::: exercise exr:rfc-sketch-xex {level=1}
Disegna $y = x e^{-x}$ a partire dalle sue parti, con una tabella per $x = -1, 0, 0.5, 1, 2, 3, 5$.
:::

::: exercise exr:rfc-sketch-rational {level=2}
Disegna $y = \frac{x}{x^2 + 1}$. Dimostra che è una funzione dispari, che tende a 0 a entrambi gli estremità e che $|y| \le \frac12$ con uguaglianza solo per $x = \pm 1$.
:::

::: exercise exr:rfc-domain-hunt {level=2}
Nella @sec:nfo-domain-hunt abbiamo trovato il dominio di $f(x) = \frac{\ln(4 - x^2)}{x - 1}$. Completa lo schizzo: trova gli zeri e il segno di $f$, e che cosa succede vicino a $x = -2$, $x = 1$ e $x = 2$.
:::

::: exercise exr:rfc-ellipse-hyperbola {level=1}
Disegna $\frac{x^2}{9} - \frac{y^2}{4} = 1$ a partire dalle sue parti, con una tabella per $x = 3, 4, 5, 6$, e confronta con la @fig:rfc-ellipse.
:::

::: exercise exr:rfc-bisect-cubic {level=1}
Dimostra che $x^3 = x + 1$ ha una soluzione in $[1, 2]$, e fai cinque passi del metodo di bisezione.
:::

::: exercise exr:rfc-steps {level=1}
Quanti passi del metodo di bisezione su $[0, 4]$ garantiscono che il punto medio disti da uno zero meno di $10^{-4}$? E meno di $10^{-8}$?
:::

::: exercise exr:rfc-count-roots {level=2}
Quante soluzioni ha $e^x = 3x$? Trova intervalli di lunghezza $0.1$ che le contengano.
:::

::: exercise exr:rfc-iterate {level=2}
L'equazione $x e^x = 1$ si può scrivere come $x = e^{-x}$. Calcola sei passi dell'iterazione $x_{n+1} = e^{-x_n}$ a partire da $x_0 = 0.5$. I termini si avvicinano a $0.567$ da un solo lato o da entrambi? Spiega con un diagramma a ragnatela.
:::

::: exercise exr:rfc-secant-3x {level=1}
Calcola le pendenze delle rette secanti $\frac{3^h - 1}{h}$ per $h = \pm 0.1$ e $h = \pm 0.01$. Tra quali due numeri sta la pendenza di $y = 3^x$ in 0?
:::

::: exercise exr:rfc-secant-sym {level=2}
Dimostra che la pendenza simmetrica $\frac{2^h - 2^{-h}}{2h}$ è la media di $s(h)$ e $s(-h)$. Calcolala per $h = 0.1$. Perché è più vicina a $\ln 2$ di ciascuna delle due?
:::

::: exercise exr:rfc-area-x2 {level=2}
Usa $1^2 + 2^2 + \cdots + n^2 = \frac{n(n + 1)(2n + 1)}{6}$ per trovare la somma destra $R_n$ dell'area sotto $y = x^2$ su $[0, 1]$, e il suo limite. Poi verifica che la funzione area $A(x) = \frac{x^3}{3}$ ha pendenza $x^2$, usando le pendenze delle sue rette secanti.
:::

::: exercise exr:rfc-area-ex {level=3}
Dimostra che la somma sinistra dell'area sotto $y = e^x$ su $[0, 1]$ con $n$ strisce è $\frac{e - 1}{n\left(e^{1/n} - 1\right)}$. Usa il @thm:rfc-five per dimostrare che tende a $e - 1$.
:::

::: exercise exr:rfc-approx-mental {level=1}
Stima con un'approssimazione lineare e confronta con una calcolatrice: $\sqrt{4.2}$, $\sqrt{8.9}$, $1.003^{10}$, $e^{-0.02}$, $\ln 0.97$, $\sin 0.05$.
:::

::: exercise exr:rfc-cube-root {level=2}
Dimostra che $(1 + x)^{1/3} \approx 1 + \frac{x}{3}$ vicino a 0, elevando al cubo $1 + \frac{x}{3}$. Usa questo risultato per stimare $\sqrt[3]{28}$ e $\sqrt[3]{1.06}$.
:::

::: exercise exr:rfc-tangent-at-4 {level=2}
Trova l'approssimazione lineare di $\sqrt{x}$ in $x = 4$. Dimostra che l'errore è al massimo $\frac{h^2}{64}$ per $x = 4 + h$ con $h \ge 0$, e usala per stimare $\sqrt{4.41}$.
:::

::: exercise exr:rfc-rule-70 {level=3}
Il denaro cresce del $r\%$ all'anno. La regola del 70 dice che raddoppia in circa $\frac{70}{r}$ anni. Usa il punto 5 del @thm:rfc-five per dimostrare che il vero tempo di raddoppio $n = \frac{\ln 2}{\ln(1 + r/100)}$ soddisfa $\frac{69.3}{r} \le n \le \frac{69.3}{r} + 0.7$. Verifica per $r = 2, 5, 10$.
:::

::: exercise exr:rfc-hump-general {level=3}
Sia $k \ge 1$ un numero intero. Dimostra che $x^k e^{-x}$ cresce su $[0, k]$ e decresce su $[k, \infty)$, così che il suo valore massimo per $x \ge 0$ è $\frac{k^k}{e^k}$. Disegna le curve per $k = 1, 2, 3$ sugli stessi assi.
:::

::: exercise exr:rfc-log-area {level=4}
Dividi $[1, 2]$ in $n$ strisce nei punti $1, q, q^2, \ldots, q^n = 2$, con $q = 2^{1/n}$. Dimostra che i rettangoli sotto $y = \frac1x$ con le altezze destre hanno area totale $n\left(1 - 2^{-1/n}\right) = s(-\tfrac1n)$, e quelli con le altezze sinistre hanno area totale $s(\tfrac1n)$. Concludi che l'area sotto $\frac1x$ da 1 a 2 è $\ln 2$.
:::

## Parliamone

1. Un programma di grafica disegna $x^2 e^{-x}$ in un secondo. Che cosa ti dà lo schizzo fatto a mano che lo schermo non ti dà?
2. Il metodo di bisezione non fallisce mai, mentre l'iterazione a volte sì. Perché allora si usa l'iterazione?
3. Gli ingegneri scrivono $\sin\theta \approx \theta$ sotto i $10^\circ$. Quanto è piccolo l'errore?

Progetto: la curva $y = x^x = e^{x\ln x}$ per $x > 0$. Disegnala e trova il suo punto più basso con una tabella (si trova in $x = \frac1e$, con valore $0.6922$). Risolvi $x^x = 2$ per bisezione, stima l'area su $[0, 1]$ con i rettangoli (è $0.78343$) e stima la pendenza in $x = 1$.
