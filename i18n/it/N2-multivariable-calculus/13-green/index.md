---
title: Il teorema di Green
source: content/N2-multivariable-calculus/13-green/index.md
source_hash: "6f09f7b3"
translator: agent
reviewed_by: ""
---

Il teorema fondamentale del calcolo dice che $\int_a^b f'(x) \, dx = f(b) - f(a)$. L'integrale di una derivata su un intervallo dipende solo dai valori della funzione nei due estremi, che formano il bordo dell'intervallo. Il teorema di Green è lo stesso enunciato con una dimensione in più. L'integrale doppio di una combinazione di derivate parziali su una regione del piano dipende solo dai valori del campo sulla curva di bordo della regione:
$$ \int_{\partial D} P \, dx + Q \, dy = \iint_D \Big( \frac{\partial Q}{\partial x} - \frac{\partial P}{\partial y} \Big) \, dA . $$

La @fig:green-circulation-cells illustra l'idea. Dividiamo la regione in quadratini e percorriamo ogni quadratino in senso antiorario. Ogni lato interno viene usato due volte, una volta in ciascun senso, quindi i suoi contributi si annullano a vicenda. Restano solo i lati sul bordo della regione. Per ogni quadratino piccolo l'integrale di linea lungo il suo contorno è vicino alla sua area moltiplicata per il numero $\partial Q / \partial x - \partial P / \partial y$ nel suo centro, e la somma di questi termini è una somma di Riemann dell'integrale doppio.

::: figure fig:green-circulation-cells {fig=n2-circulation-cells width=0.8}
Una regione divisa nei quadratini di una griglia di lato $1/2$. Ogni quadratino porta un piccolo cerchio di frecce in senso antiorario. Su un lato condiviso da due quadratini, le due frecce puntano in versi opposti e i loro integrali di linea si annullano a vicenda. La curva in grassetto è il bordo dell'unione dei quadratini, con le frecce che restano.
:::

Dimostriamo il teorema prima per un rettangolo, dove segue dal teorema di Fubini e dal teorema fondamentale del calcolo. Poi lo dimostriamo per le regioni del Capitolo 10 che sono limitate da due grafici in entrambe le direzioni. Lo dimostriamo anche per le regioni che si possono dividere in un numero finito di pezzi di questo tipo, incluse le regioni con buchi. Il teorema generale per una regione limitata da una curva chiusa semplice di classe $C^1$ a tratti richiede il teorema della curva di Jordan, che enunciamo senza dimostrazione. Poi calcoliamo aree tramite integrali di linea, come fanno un planimetro e la formula dei lacci delle scarpe. Alla fine leggiamo il teorema come un enunciato sul flusso di un campo attraverso una curva.

## Obiettivi

Dopo questo capitolo sai:

- enunciare il teorema di Green e orientare il bordo di una regione, anche quando la regione ha buchi;
- dimostrare il teorema per un rettangolo e per una regione elementare, e spiegare perché i lati interni si annullano a vicenda;
- usare il teorema in entrambe le direzioni, per calcolare integrali di linea tramite integrali doppi e integrali doppi tramite integrali di linea;
- calcolare l'area di una regione tramite un integrale di linea, e l'area di un poligono tramite la formula dei lacci delle scarpe;
- calcolare la circolazione di un campo lungo una curva e il suo flusso attraverso la curva, e metterli in relazione con il rotore scalare e la divergenza.

## Prerequisiti

Da N1 ti servono il teorema fondamentale del calcolo e la regola di sostituzione (@thm:ftc-second, @thm:substitution). Dal Capitolo 4 ti servono le derivate parziali (@def:partial-derivative).

Dal Capitolo 10 ti servono l'integrale doppio su un rettangolo e su una regione, il teorema di Fubini in entrambi i casi, e l'additività dell'integrale (@def:riemann-integral-box, @def:integral-over-region, @thm:fubini-box, @thm:fubini-region, @prop:volume-additive). Dal Capitolo 12 ti servono i campi vettoriali e i loro integrali di linea lungo curve di classe $C^1$ a tratti (@def:vector-field, @def:line-integral-vector), l'effetto di una riparametrizzazione e di un cambio di verso (@thm:line-integral-reparametrization), e il numero di avvolgimento (@def:winding-number).
