---
title: Derivazione numerica e quadratura
source: content/C1-numerical-analysis/06-quadrature/index.md
source_hash: "ad279bec"
translator: agent
reviewed_by: ""
---

Una derivata è un limite e un integrale è un limite, e un calcolatore può solo valutare una funzione in un numero finito di punti. In questo capitolo trasformiamo i due limiti in formule finite e chiediamo quanto siano accurate. La @fig:qdr-opening mostra la prima sorpresa. La differenza in avanti $(f(x + h) - f(x))/h$ tende a $f'(x)$ al diminuire di $h$, ma solo fino a $h \approx 10^{-8}$. Sotto quel valore l'errore ricomincia a crescere, perché si sottraggono due valori vicini di $f$ e gli errori di arrotondamento del Capitolo 1 vengono divisi per $h$.

::: figure fig:qdr-opening {fig=c1-qdr-opening width=0.95}
L'errore di tre approssimazioni della derivata di $e^{x}$ in $x = 1$, in funzione del passo $h$, in doppia precisione. La differenza in avanti (in nero) è più accurata vicino a $h = 10^{-8}$, con un errore vicino a $10^{-8}$. La differenza centrale (linea tratteggiata) è più accurata vicino a $h = 10^{-5}$, con un errore vicino a $10^{-10}$. Per $h$ più piccoli entrambi gli errori crescono come $u/h$. Il passo complesso (in colore) non ha sottrazioni: il suo errore cala come $h^{2}$ finché non raggiunge il livello di arrotondamento, e lì resta. Gli errori esattamente pari a 0 sono disegnati a $10^{-16}$.
:::

L'integrazione si comporta meglio: una somma pesata di valori non comporta sottrazioni tra numeri vicini quando i pesi sono positivi. Qui le domande sono come collocare i punti e come scegliere i pesi. Punti equispaziati danno le formule di Newton-Cotes, che falliscono per ordini elevati come gli interpolanti equispaziati del Capitolo 3. Punti liberi danno la quadratura di Gauss, e i punti di Chebyshev danno la quadratura di Clenshaw-Curtis. I metodi adattivi concentrano i valori dove la funzione integranda ne ha bisogno.

I programmi sono in `examples/C1/quad/`, e ogni figura è disegnata da un programma in `figs/C1/` che ne verifica i numeri.

## Obiettivi

Dopo questo capitolo potrai:

- ricavare formule alle differenze finite, scegliere il passo e usare il passo complesso;
- trovare i pesi e il grado di esattezza di una regola interpolatoria, e spiegare perché le regole di Newton-Cotes di ordine elevato sono instabili;
- scrivere l'errore di una regola con il suo nucleo di Peano, e ottenere le costanti esatte delle regole del trapezoide e di Simpson;
- dimostrare la formula di Eulero-Maclaurin e usarla per spiegare il metodo di Romberg e la regola dei trapezi per funzioni periodiche;
- costruire regole di Gauss, dimostrarne esattezza, positività, formula dell'errore e convergenza, e calcolarle dalla matrice di Jacobi;
- calcolare le regole di Clenshaw-Curtis con la FFT e confrontarle con le regole di Gauss;
- scrivere un programma adattivo di Simpson, e riconoscere gli integrali che lo mettono in difficoltà.

## Prerequisiti

Da N1 ti servono la [[trapezoidal-rule|regola dei trapezi]] e la [[simpson-rule|regola di Simpson]] con i loro errori (@thm:trapezoidal-error, @thm:simpson-error), l'[[richardson-extrapolation|estrapolazione di Richardson]] e il [[romberg-method|metodo di Romberg]] (@alg:romberg), e il teorema di Taylor con il [[taylor-remainder|resto]] (@thm:taylor-lagrange). Il Capitolo 1 dà l'[[unit-roundoff|unità di arrotondamento]] $u$ (@def:flp-unit-roundoff) e la [[catastrophic-cancellation|cancellazione catastrofica]]. Il Capitolo 3 dà l'errore di interpolazione (@thm:itp-error) e l'[[hermite-interpolation|interpolazione di Hermite]] (@thm:itp-hermite). Il Capitolo 4 dà i [[orthogonal-polynomial|polinomi ortogonali]] (@def:bap-orthogonal-polynomials), la loro [[three-term-recurrence|ricorrenza a tre termini]] (@thm:bap-three-term) e i coefficienti di Chebyshev (@eq:bap-coeff-sum). Il Capitolo 5 dà la [[discrete-cosine-transform|trasformata discreta dei coseni]] (@def:tgi-dct) e la regola dei trapezi per funzioni periodiche (@prop:tgi-trapezoid-periodic).
