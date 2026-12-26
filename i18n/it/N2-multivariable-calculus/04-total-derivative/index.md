---
title: Derivate parziali e derivata totale
source: content/N2-multivariable-calculus/04-total-derivative/index.md
source_hash: "84f98928"
translator: agent
reviewed_by: ""
---

Una funzione di una variabile ha una derivata, un singolo numero che dà la pendenza del suo grafico. Una funzione di due variabili ha un grafico che è una superficie, e una superficie ha una pendenza in ogni direzione. In questo capitolo troviamo la nozione giusta di derivata per un'applicazione da $\mathbb{R}^n$ a $\mathbb{R}^m$.

La @fig:tot-tangent-plane mostra il grafico di una funzione di due variabili e il piano che gli è più vicino intorno a un punto. Questo piano è il grafico dell'approssimazione lineare della funzione, e l'applicazione lineare che lo definisce è la derivata della funzione nel punto.

::: figure fig:tot-tangent-plane {fig=n2-tangent-plane width=0.75}
Il grafico di $f(x, y) = 1.8 - x^2/2 - 0.4\,y^2$ e il suo piano tangente nel punto $(0.4, -0.5)$, che è $z = 1.62 - 0.4\,(x - 0.4) + 0.4\,(y + 0.5)$. Vicino al punto il piano e il grafico sono vicini, e si separano man mano che ci si allontana.
:::

La prima idea è muoversi lungo un asse alla volta. Questo porta alle derivate parziali e, più in generale, alle derivate direzionali. Sono facili da calcolare, ma dicono troppo poco: una funzione può avere tutte le sue derivate parziali in un punto e comunque saltare in quel punto. La nozione giusta viene da N1, dove $f'(a)$ è il numero che rende $f(a) + f'(a)h$ la migliore approssimazione lineare di $f(a + h)$. Per un'applicazione di $\mathbb{R}^n$ manteniamo l'approssimazione e sostituiamo il numero con un'applicazione lineare. Questa applicazione lineare è la derivata totale. La sua matrice è la matrice delle derivate parziali e, per una funzione a valori in $\mathbb{R}$, è il gradiente, il vettore che indica la direzione di massima crescita.

## Obiettivi

Dopo questo capitolo sai:

- calcolare derivate parziali, derivate direzionali, gradienti e matrici jacobiane;
- spiegare con un esempio perché le derivate parziali non rendono una funzione differenziabile;
- dimostrare dalla definizione che un'applicazione è differenziabile, e usare il fatto che derivate parziali continue la rendono differenziabile;
- trovare la direzione di massima crescita di una funzione e il piano tangente a un grafico.

## Prerequisiti

Da N1 ti servono la derivata e la sua approssimazione lineare (@def:derivative, @prop:linear-approximation), e il teorema di Lagrange (@thm:mean-value). Da A1 ti servono le applicazioni lineari e le loro matrici (@def:linear-map, @thm:matrix-of-map) e il prodotto scalare (@def:dot-product).

Dal Capitolo 1 ti servono la norma, la disuguaglianza di Cauchy-Schwarz e la norma operatore (@def:euclidean-norm, @eq:rn-cauchy-schwarz, @def:operator-norm). Dal Capitolo 2 ti servono gli insiemi aperti, i limiti e la continuità in $\mathbb{R}^n$ (@def:open-set, @def:top-function-limit, @def:continuous-rn).
