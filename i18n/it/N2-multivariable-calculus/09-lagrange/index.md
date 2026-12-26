---
title: Moltiplicatori di Lagrange
source: content/N2-multivariable-calculus/09-lagrange/index.md
source_hash: "10177667"
translator: agent
reviewed_by: ""
---

Dove, sulla circonferenza $x^2 + y^2 = 2$, è massimo il prodotto $xy$? Il punto deve stare sulla circonferenza, quindi non si tratta dei punti critici del Capitolo 7: il gradiente di $xy$ è nullo solo nell'origine, che non sta sulla circonferenza. La @fig:lag-tangency mostra che cosa succede invece. Le curve di livello $xy = c$ sono iperboli. Per $c$ piccolo intersecano la circonferenza, per $c$ grande non la toccano. Il valore massimo di $c$ che la circonferenza raggiunge è $c = 1$ e, nei punti in cui viene raggiunto, l'iperbole $xy = 1$ tocca la circonferenza.

::: figure fig:lag-tangency {fig=n2-lagrange-tangency width=0.5}
La circonferenza $x^2 + y^2 = 2$ e le curve di livello di $f(x, y) = xy$. Le curve tratteggiate $xy = \pm\tfrac12$ intersecano la circonferenza. Le curve $xy = 1$ e $xy = -1$ la toccano in $(\pm 1, \pm 1)$, dove $f$ ha il suo valore massimo 1 e il suo valore minimo $-1$ sulla circonferenza.
:::

Dove due curve si toccano hanno la stessa retta tangente, quindi coincidono anche le loro rette normali. La normale a una curva di livello è la direzione del gradiente, per la @prop:chain-gradient-level-set. Così nel punto ottimale il gradiente di $xy$ e il gradiente di $x^2 + y^2$ stanno su una stessa retta: uno è multiplo $\lambda$ dell'altro. Joseph-Louis Lagrange trasformò questa immagine in un metodo. Per trovare gli estremi di $f$ sull'insieme $g = c$ si risolvono le equazioni $\nabla f = \lambda \nabla g$ e $g = c$ rispetto al punto e al numero $\lambda$, il moltiplicatore. Il metodo non richiede una parametrizzazione dell'insieme e funziona in qualsiasi dimensione e con più vincoli.

Questo capitolo dimostra il metodo a partire dal teorema delle funzioni implicite del Capitolo 8, prima con un vincolo e poi con più vincoli. Mostra dove il metodo non funziona: nei punti in cui il gradiente del vincolo è nullo. Poi usa il metodo per trovare la scatola di volume massimo dentro un ellissoide e il punto più vicino a una curva, e per dimostrare la disuguaglianza tra medie. Gli autovalori di una matrice simmetrica compaiono come valori estremi di una forma quadratica sulla sfera. Il capitolo si conclude con vincoli che sono disuguaglianze, $g \le c$, e con il segno del moltiplicatore.

## Obiettivi

Dopo questo capitolo sai:

- trovare gli estremi di una funzione su una curva, una superficie o un insieme di livello, con un vincolo o più vincoli, con il metodo di Lagrange;
- dimostrare il teorema di Lagrange a partire dal teorema delle funzioni implicite e spiegare la condizione sui gradienti dei vincoli;
- riconoscere i punti in cui il metodo può non funzionare e affrontarli;
- usare i moltiplicatori per dimostrare disuguaglianze e per trovare gli autovalori di una matrice simmetrica;
- trovare gli estremi su una regione $g \le c$ dall'interno e dal bordo, tenendo conto del segno del moltiplicatore.

## Prerequisiti

Da questo volume ti servono il gradiente (@def:gradient), la regola della catena (@thm:chain-rule-rn), la classe $C^1$ (@def:class-c1-rn), i punti critici e la regola di Fermat in $\mathbb{R}^n$ (@def:critical-point, @thm:fermat-rn). Ti servono inoltre il teorema delle funzioni implicite in due variabili e in generale (@thm:implicit-function-two-variables, @thm:implicit-function) e il teorema di Weierstrass sugli insiemi compatti (@thm:extreme-value-rn). Da N1 ti serve la regola di Fermat in una variabile (@thm:fermat-extremum). Da A1 ti servono lo spazio delle righe, il nucleo e la loro ortogonalità (@prop:fundamental-orthogonality, @thm:complement), le matrici simmetriche e le forme quadratiche (@def:symmetric-matrix, @def:quadratic-form, @thm:spectral-real).
