---
title: Metodi numerici
source: content/N1-calculus/13-numerical/index.md
source_hash: "cd44d3aa"
translator: agent
reviewed_by: ""
---

L'equazione $x^3 = x + 1$ ha una radice reale $p$, e nessuna formula con radici quadrate la esprime in una forma che una persona possa usare. L'integrale $\int_1^2 dx/x$ vale $\ln 2$, un numero che conosciamo per nome ma non per le sue cifre. In entrambi i casi un computer ci dà le cifre: $p = 1.324717957244746$ e $\ln 2 = 0.6931471805599453$. In questo capitolo ci chiediamo come un programma trova queste cifre e come possiamo sapere che sono giuste. La @fig:num-digits confronta tre metodi per $p$ in base al numero di cifre esatte dopo ogni passo.

::: figure fig:num-digits {fig=n1-newton-error-log width=0.8}
Cifre esatte $-\log_{10} \lvert x_n - p \rvert$ di tre metodi per la radice $p$ di $x^3 = x + 1$, in `float64`. La bisezione su $[1, 2]$ guadagna circa $0.3$ cifre a ogni passo, e non in modo regolare. L'iterazione di punto fisso $x_{n+1} = \sqrt[3]{x_n + 1}$ guadagna circa $0.72$ cifre a ogni passo. Il metodo di Newton partendo da $1.5$ raddoppia il numero di cifre esatte a ogni passo e raggiunge le 16 cifre di `float64` dopo 5 passi.
:::

Dopo una sezione sui numeri che usa un computer, il capitolo dimostra le tre velocità della figura. La bisezione guadagna una cifra binaria a ogni passo, un'iterazione di punto fisso guadagna un numero fisso di cifre, e il metodo di Newton raddoppia il numero di cifre esatte vicino a una radice semplice. La seconda parte riguarda gli integrali: la regola dei trapezi e la regola di Simpson, e l'estrapolazione di Richardson, che combina due risultati scarsi in uno molto migliore. Ogni metodo ha una stima dimostrata, un breve programma in Go e il suo risultato.

## Obiettivi

Dopo questo capitolo saprai:

- spiegare come `float64` memorizza un numero e che cosa dice la stima $\lvert \operatorname{fl}(x) - x \rvert \le u \lvert x \rvert$;
- distinguere la convergenza lineare da quella quadratica e contare i passi che servono a un metodo per una data precisione;
- dimostrare il teorema delle contrazioni su un intervallo, con le sue stime dell'errore;
- dimostrare che il metodo di Newton converge quadraticamente vicino a una radice semplice e riconoscere i casi in cui fallisce;
- dimostrare le stime dell'errore della regola dei trapezi e della regola di Simpson, e scegliere il numero di pannelli;
- migliorare un risultato con l'estrapolazione di Richardson e costruire una tabella di Romberg.

## Prerequisiti

Ti servono la bisezione (@alg:bisection) con il conteggio dei passi (@eq:int-bisection-steps), il teorema dei valori intermedi (@thm:intermediate-value) e i punti fissi (@def:int-fixed-point), tutti del Capitolo 6, e l'iterazione di Erone (@alg:cpl-heron) e la stima geometrica (@prop:cpl-geometric-steps) del Capitolo 3. Dai Capitoli da 7 a 9 ti servono la derivata (@def:derivative), il teorema di Lagrange (@thm:mean-value) e il teorema di Taylor con il resto di Lagrange (@thm:taylor-lagrange). Dai Capitoli 10 e 11 ti servono l'integrale di Riemann (@def:riemann-integral), le sue proprietà (@thm:integral-properties), il teorema fondamentale del calcolo (@thm:ftc-first, @thm:ftc-second) e l'integrazione per parti (@thm:integration-by-parts). La funzione $\ln$ compare solo nei valori esatti degli integrali di prova; il Capitolo 16 la definisce.
