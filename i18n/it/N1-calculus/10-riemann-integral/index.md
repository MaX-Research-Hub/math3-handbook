---
title: L'integrale di Riemann
source: content/N1-calculus/10-riemann-integral/index.md
source_hash: "f93e9fe3"
translator: agent
reviewed_by: ""
---

A scuola l'integrale di $x^2$ da 0 a 1 è $\tfrac13$, e la regola lo dà in una riga: una primitiva di $x^2$ è $x^3/3$, e $\tfrac13 - 0 = \tfrac13$. La regola risponde a una domanda che non pone mai: che numero è «l'area sotto il grafico», e perché esiste un tale numero? La @fig:ri-area-problem mostra la regione. I suoi lati non sono rettilinei, quindi nessuna formula per rettangoli o triangoli ne dà l'area.

::: figure fig:ri-area-problem {fig=n1-area-problem width=1}
(a) La regione compresa tra il grafico di una funzione positiva $f$ e l'asse $x$, su $[a, b]$. La sua area $A$ è il numero che questo capitolo definisce. (b) Per una funzione che cambia segno, l'integrale conta le regioni sopra l'asse con segno $+$ e la regione sotto con segno $-$.
:::

Questo capitolo definisce l'integrale senza derivate. L'idea è antica: Archimede trovò l'area di un segmento di parabola stringendolo tra figure fatte di triangoli. Noi stringiamo la regione tra due scale di rettangoli, una interna e una esterna. Quando le due scale si possono rendere vicine quanto si vuole, esiste esattamente un numero compreso tra tutte le aree interne e tutte quelle esterne, e quel numero è l'integrale. Questa è la definizione di Darboux, e le dimostrazioni usano la completezza di $\mathbb{R}$ del Capitolo 1 a ogni passo. Dimostriamo che le funzioni monotone e le funzioni continue sono integrabili, stabiliamo le regole dell'integrale e mostriamo che le somme di Riemann, con un valore di $f$ per ogni pezzo, danno lo stesso integrale. Il capitolo si chiude con una funzione che non ha integrale. Il Capitolo 11 mette in relazione l'integrale con la derivata del Capitolo 7.

## Obiettivi

Dopo questo capitolo saprai:

- calcolare le somme inferiori e superiori di una funzione rispetto a una partizione e usarle per trovare un integrale dalla definizione, come per $x$ e $x^2$;
- dimostrare che una funzione limitata è integrabile con il criterio di Riemann, con una partizione le cui somme superiore e inferiore differiscono meno di $\varepsilon$;
- dimostrare che le funzioni monotone e le funzioni continue su $[a, b]$ sono integrabili;
- usare la linearità, l'additività rispetto agli intervalli, il confronto tra integrali e il teorema del valor medio per gli integrali per calcolare e stimare integrali;
- calcolare un limite di somme come integrale con le somme di Riemann, e mostrare che la funzione di Dirichlet non ha integrale.

## Prerequisiti

Ti servono l'estremo superiore e l'estremo inferiore (@def:reals-supremum) con la proprietà di approssimazione (@prop:reals-sup-approx), la proprietà archimedea (@thm:reals-archimedean) e la densità dei razionali (@thm:reals-rationals-dense), tutti del Capitolo 1. Dal Capitolo 5 ti serve la continuità (@def:continuous-on), dal Capitolo 6 il teorema di Weierstrass (@thm:extreme-value), il teorema dei valori intermedi (@thm:intermediate-value) e il teorema di Heine-Cantor (@thm:heine-cantor). Le somme con $\sum$ e le dimostrazioni per induzione sono quelle di F1, Capitolo 7. Il capitolo non usa derivate.
