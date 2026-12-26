---
title: Dualità
source: content/A2-advanced-linear-algebra/03-duality/index.md
source_hash: "14cd03d4"
translator: agent
reviewed_by: ""
---

Un funzionale lineare $\varphi(x, y) = x + 2y$ sul piano è uno strumento di misura. Prende un vettore e restituisce un numero. La @fig:dual-opening lo rappresenta come un fascio di rette parallele, le rette su cui $\varphi$ assume i valori $\dots, -1, 0, 1, 2, \dots$. Per leggere $\varphi(v)$, conta le rette che la freccia $v$ attraversa. Questi strumenti si possono sommare e moltiplicare per uno scalare, quindi formano uno spazio vettoriale tutto loro, lo spazio duale $V^{*}$.

::: figure fig:dual-opening {fig=a2-dual-opening width=0.8}
Il funzionale lineare $\varphi(x, y) = x + 2y$ con le sue linee di livello $\varphi = k$ per gli interi $k$. La freccia $v = (1, 1)$ termina sulla retta 3, quindi $\varphi(v) = 3$. La freccia $u = (2, -1)$ sta sulla retta 0, il nucleo di $\varphi$, quindi $\varphi(u) = 0$.
:::

La dualità trasforma le domande sui vettori in domande sulle funzioni che li misurano. Un sottospazio diventa l'insieme delle misurazioni nulle su di esso. Un'applicazione lineare $T$ diventa un'applicazione $T'$ che va nella direzione opposta. La trasposta di una matrice, che A1 usava come operazione formale su righe e colonne, acquista un significato: è la matrice di $T'$. Con questo punto di vista l'uguaglianza tra rango per righe e rango per colonne ha una dimostrazione breve.

La dualità è anche uno strumento pratico. La valutazione in un punto, l'integrale su un intervallo e la traccia di una matrice sono tutti funzionali. L'ultima sezione mostra che l'interpolazione di Lagrange è una base duale, e che una regola di quadratura come la regola di Simpson è un funzionale scritto in quella base.

## Obiettivi

Dopo questo capitolo saprai:

- dare esempi di funzionali lineari e calcolare con essi come con righe;
- trovare la base duale di una base di $F^n$ a partire da una singola matrice inversa;
- descrivere l'applicazione da $V$ al suo doppio duale, e spiegare perché non richiede una base e perché non è suriettiva in dimensione infinita;
- calcolare gli annullatori e usare la formula $\dim W + \dim W^0 = \dim V$;
- definire l'applicazione duale, trovarne la matrice e dimostrare con essa che il rango per righe è uguale al rango per colonne;
- vedere l'interpolazione di Lagrange e le regole di quadratura come enunciati su una base duale.

## Prerequisiti

Da A1 servono le [[linear-map|applicazioni lineari]] e le loro [[matrix-of-map|matrici]] (Capitolo 6), la [[transpose|trasposta]] (Capitolo 3), lo [[row-space|spazio delle righe]] e il teorema per cui il rango per righe è uguale al rango per colonne (Capitolo 5), e la [[trace|traccia]] (Capitolo 8). Dal Capitolo 1 servono lo [[hom-space|spazio delle applicazioni lineari]], le basi di spazi a dimensione infinita e il @thm:fld-free-on-basis. Dal Capitolo 2 servono gli [[quotient-space|spazi quoziente]] e il primo teorema di isomorfismo. L'ultima sezione usa il [[interpolating-polynomial>|polinomio interpolante]] e la [[simpson-rule>|regola di Simpson]] dei volumi sulle funzioni e sull'analisi.
