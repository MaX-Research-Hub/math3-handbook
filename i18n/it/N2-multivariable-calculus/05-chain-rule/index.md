---
title: La regola della catena
source: content/N2-multivariable-calculus/05-chain-rule/index.md
source_hash: "3ff0f1c1"
translator: agent
reviewed_by: ""
---

Un escursionista cammina lungo un sentiero su un pendio. L'altezza del terreno è una funzione $f(x, y)$ della posizione, e la posizione è una funzione $\boldsymbol{\gamma}(t)$ del tempo. Con quale velocità sale l'escursionista? In una variabile la regola della catena di N1 risponde a domande di questo tipo con un prodotto di due derivate. In più variabili le derivate sono applicazioni lineari, e il prodotto diventa una composizione. La @fig:chain-curve mostra la risposta per un sentiero: la velocità di salita è il prodotto scalare del gradiente dell'altezza per la velocità dell'escursionista.

::: figure fig:chain-curve {fig=n2-chain-curve width=0.95}
Una funzione lungo una curva. (a) Curve di livello $x^2 + 2y^2 = c$ (ellissi), la circonferenza unitaria $\boldsymbol{\gamma}(t) = (\cos t, \sin t)$, e in $\boldsymbol{\gamma}(\pi/4)$ il gradiente $\nabla f$ e la velocità $\boldsymbol{\gamma}'$. Lì la circonferenza attraversa le curve di livello verso l'esterno, quindi $f$ cresce. (b) Il grafico di $\varphi(t) = f(\boldsymbol{\gamma}(t)) = 1 + \sin^2 t$, con la sua tangente di pendenza $\nabla f \cdot \boldsymbol{\gamma}' = 1$ in $t = \pi/4$.
:::

In questo capitolo dimostriamo la regola della catena per le derivate totali. Enunciamo la regola in tre modi: come composizione di applicazioni lineari, come prodotto di matrici jacobiane e nella forma classica con le somme sulle variabili intermedie. Con essa calcoliamo derivate lungo curve e dimostriamo che il gradiente è ortogonale agli insiemi di livello. Il teorema di Lagrange di N1 si estende alle funzioni a valori reali, ma per le applicazioni a valori in $\mathbb{R}^m$ resta solo una disuguaglianza, e questa disuguaglianza è lo strumento che useremo nei capitoli successivi. L'identità di Eulero per le funzioni omogenee è una prima applicazione. Il capitolo si conclude con le coordinate polari, cilindriche e sferiche e le loro matrici jacobiane.

## Obiettivi

Dopo questo capitolo sai:

- calcolare la derivata di una composizione come composizione di applicazioni lineari e come prodotto di matrici jacobiane;
- usare la forma classica della regola della catena con un albero delle variabili, e derivare una funzione lungo una curva;
- stimare la variazione di un'applicazione con la disuguaglianza del valor medio, e sapere quando la stima non vale;
- verificare se una funzione è omogenea con l'identità di Eulero;
- passare dalle coordinate cartesiane a quelle polari, cilindriche e sferiche, e trasformare le derivate parziali.

## Prerequisiti

Dal Capitolo 4 servono la derivata totale e la matrice jacobiana (@def:total-derivative, @def:jacobian-matrix, @thm:jacobian-represents-derivative), il gradiente (@def:gradient) e il fatto che le derivate parziali continue danno una derivata (@thm:c1-implies-differentiable). Dal Capitolo 1 servono la norma operatore (@def:operator-norm) e la sua disuguaglianza dell'@eq:rn-operator-inequality, e dal Capitolo 2 servono gli insiemi convessi e connessi per cammini (@def:path-connected). Da A1 servono il prodotto tra matrici e il suo legame con la composizione (@def:matrix-product, @thm:composition-matrix), e il determinante di un prodotto (@thm:det-product). Da N1 servono la regola della catena e il teorema di Lagrange (@thm:chain-rule, @thm:mean-value, @prop:zero-derivative-constant).
