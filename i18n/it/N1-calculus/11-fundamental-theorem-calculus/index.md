---
title: Il teorema fondamentale del calcolo
source: content/N1-calculus/11-fundamental-theorem-calculus/index.md
source_hash: "6b141414"
translator: agent
reviewed_by: ""
---

Il Capitolo 7 ha definito la derivata come limite di rapporti incrementali e il Capitolo 10 ha definito l'integrale come il numero compreso tra le somme inferiori e superiori. Le due definizioni sembrano non avere nulla in comune. Una riguarda una pendenza in un punto, l'altra riguarda un'area su un intervallo. Il teorema fondamentale del calcolo dice che le due operazioni sono l'una l'inversa dell'altra. Questo spiega la regola scolastica: per integrare $x^2$ da 0 a 1, si trova una funzione con derivata $x^2$, come $x^3/3$, e si prende la variazione $\tfrac13 - 0$.

::: figure fig:ftc-area-function {fig=n1-area-function width=1}
(a) L'area $F(x)$ sotto il grafico di $f(t) = 0.7 + 0.9t - 0.2t^2$ da $a = 0.5$ a $x = 2.2$, e la striscia chiara che $F$ guadagna quando $x$ passa a $x + h$ con $h = 0.6$. (b) La funzione integrale $F$, con $F(a) = 0$. I suoi valori in $x$ e $x + h$ sono $F(x) \approx 2.554$ e $F(x + h) \approx 3.570$.
:::

La @fig:ftc-area-function mostra l'idea. Fai muovere l'estremo superiore $x$ dell'intervallo. L'area $F(x)$ sotto il grafico da $a$ a $x$ è allora una funzione di $x$. Quando $x$ si sposta di $h$, l'area cresce di una striscia sottile di larghezza $h$ e altezza circa $f(x)$. Quindi il tasso di variazione di $F$ è $f$: $F' = f$. Rendiamo precisa questa idea con ε e δ, e dimostriamo entrambe le forme del teorema. La prima forma dice che $F' = f$ in ogni punto in cui $f$ è continua. La seconda forma dice che $\int_a^b G' = G(b) - G(a)$ per ogni funzione derivabile $G$ con derivata integrabile. Dalla seconda forma ricaviamo i due strumenti principali di calcolo: l'integrazione per parti e la sostituzione. Il capitolo si conclude con la funzione $\ell(x) = \int_1^x dt/t$. Con l'integrale e le regole di questo capitolo, dimostriamo che trasforma prodotti in somme, come fa un logaritmo. Il Capitolo 16 mostra che è il logaritmo.

## Obiettivi

Dopo questo capitolo saprai:

- dimostrare che la funzione integrale $x \mapsto \int_a^x f$ è continua e derivabile con derivata $f(x)$ in ogni punto in cui $f$ è continua;
- calcolare integrali con le primitive e spiegare perché due primitive su un intervallo differiscono per una costante;
- derivare integrali con estremi che dipendono da $x$;
- integrare per parti e per sostituzione ed enunciare le condizioni sotto cui ciascuna regola vale;
- dimostrare le regole del logaritmo per $\ell(x) = \int_1^x dt/t$ e stimare $\ell(2)$ con le somme.

## Prerequisiti

Ti serve la derivata del Capitolo 7: la definizione (@def:derivative) con le derivate unilaterali agli estremi di un intervallo (@def:differentiable-on) e il fatto che una funzione derivabile è continua (@thm:differentiable-continuous). Ti servono anche le regole della somma, del prodotto e del quoziente (@thm:derivative-rules) e la regola della catena (@thm:chain-rule). Dal Capitolo 8 ti serve il teorema di Lagrange (@thm:mean-value) e una sua conseguenza: una funzione con derivata 0 su un intervallo è costante (@prop:zero-derivative-constant). Dal Capitolo 10 ti serve l'integrale (@def:riemann-integral), l'integrabilità delle funzioni continue (@thm:continuous-integrable), le proprietà dell'integrale (@thm:integral-properties) con la convenzione sull'orientamento (@eq:ri-additivity-any-order) e le stime dell'@eq:ri-integral-bounds.
