---
title: Area sotto un grafico
source: content/N1-calculus/10-riemann-integral/01-ri-area.md
source_hash: "82119ea9"
translator: agent
reviewed_by: ""
---

Conosciamo l'area di un rettangolo: la sua larghezza per la sua altezza. Un triangolo è metà di un rettangolo, e un poligono è unione di triangoli, quindi anche i poligoni hanno un'area. La regione sotto il grafico di $x^2$ su $[0, 1]$ nella @fig:ri-area-problem ha un lato curvo, e nessun insieme finito di triangoli la riempie. Non cerchiamo di definire subito la sua area. Prima troviamo numeri troppo piccoli e numeri troppo grandi.

Dividiamo $[0, 1]$ in $n$ pezzi di larghezza $1/n$, con i punti $0, \tfrac1n, \tfrac2n, \dots, 1$. Sul pezzo $[\tfrac{k-1}{n}, \tfrac{k}{n}]$ la funzione $x^2$ cresce, quindi il suo valore minimo è $(\tfrac{k-1}{n})^2$ e il suo valore massimo è $(\tfrac kn)^2$. Un rettangolo con la prima altezza sta dentro la regione, e un rettangolo con la seconda altezza contiene la parte di regione sopra il pezzo. Con $n = 4$ i rettangoli interni hanno area totale
$$ \frac14 \Big( 0 + \frac1{16} + \frac4{16} + \frac9{16} \Big) = \frac{14}{64} = 0.21875 , $$
e i rettangoli esterni hanno area totale
$$ \frac14 \Big( \frac1{16} + \frac4{16} + \frac9{16} + \frac{16}{16} \Big) = \frac{30}{64} = 0.46875 . $$
Se la regione ha un'area, questa sta tra questi due numeri. Con $n = 10$ i due numeri sono $0.285$ e $0.385$, e l'intervallo è più corto.

::: example ex:ri-squares (Aree interne ed esterne per $x^2$)
Per $n$ generale l'area interna è
$$ L_n = \frac1n \sum_{k=1}^{n} \Big( \frac{k-1}{n} \Big)^2 = \frac{1}{n^3} \sum_{j=0}^{n-1} j^2 = \frac{(n-1)n(2n-1)}{6n^3} , $$
per la formula $1^2 + 2^2 + \dots + m^2 = m(m+1)(2m+1)/6$, che il Capitolo 7 del libro F1 dimostra per induzione. Allo stesso modo l'area esterna è
$$ U_n = \frac{1}{n^3} \sum_{k=1}^{n} k^2 = \frac{n(n+1)(2n+1)}{6n^3} . $$
Le due somme differiscono solo per il primo e l'ultimo termine, quindi $U_n - L_n = \frac{1}{n^3}(n^2 - 0) = \frac1n$. Sviluppando: $L_n = \frac13 - \frac{1}{2n} + \frac{1}{6n^2}$ e $U_n = \frac13 + \frac{1}{2n} + \frac{1}{6n^2}$. Quindi $L_n < \tfrac13 < U_n$ per ogni $n$.
:::

Il numero $\tfrac13$ sta tra ogni area interna e ogni area esterna. È l'unico numero con questa proprietà. Se anche un numero $A$ sta tra $L_n$ e $U_n$ per ogni $n$, allora $|A - \tfrac13| \le U_n - L_n = \frac1n$ per ogni $n$, e la proprietà archimedea (@cor:reals-one-over-n) dà $A = \tfrac13$. Ecco come il capitolo definisce l'area: l'area sotto il grafico è l'unico numero compreso tra tutte le aree interne e tutte le aree esterne delle scale a gradini, quando un tale numero esiste ed è uno solo. Il valore scolastico $\tfrac13$ è giusto, e ora sappiamo perché.

L'esempio ha usato tre fatti che ogni nozione sensata di area deve avere. Li elenchiamo, poiché anche l'integrale deve averli.

1. Un rettangolo di larghezza $w$ e altezza $h$ ha area $wh$.
2. Una regione che sta dentro un'altra regione ha un'area non maggiore.
3. Una regione tagliata da una retta verticale in due parti ha per area la somma delle aree delle parti.

Per il fatto 1 le scale a gradini hanno aree $L_n$ e $U_n$. Il fatto 2 colloca l'area della regione tra le due, e il fatto 3 ci permette di sommare i rettangoli pezzo per pezzo.

Due modifiche trasformano questo calcolo in una definizione generale. Prima di tutto, la funzione può non essere monotona. Su un pezzo dove $f$ sale e scende, l'altezza giusta per il rettangolo interno è l'estremo inferiore di $f$ sul pezzo, e per il rettangolo esterno è l'estremo superiore. L'estremo inferiore può non essere il valore in un estremo del pezzo, e quando $f$ non è continua può non essere affatto un valore di $f$. La completezza di $\mathbb{R}$ garantisce che l'estremo inferiore e l'estremo superiore esistano quando $f$ è limitata. In secondo luogo, i pezzi possono avere larghezze diverse. Per una curva ripida in una zona e piatta in un'altra convengono pezzi stretti dove è ripida. Quindi ammettiamo tutte le suddivisioni finite di $[a, b]$.

Una funzione può assumere valori negativi, come nella @fig:ri-area-problem (b). I rettangoli delle scale a gradini hanno allora altezze negative, e contano con segno $-$. L'integrale di una tale funzione è un'area con segno: l'area sopra l'asse meno l'area sotto di esso. Per la funzione $g(x) = 0.6(x - 1)(x - 2.6)$ su $[0, 3.4]$ della figura, le due parti positive e la parte negativa insieme danno $0.68$, un numero che calcoliamo nel Capitolo 11. L'area con segno è ciò che chiedono le applicazioni. Se $v(t)$ è la velocità di un'auto lungo una strada, l'integrale di $v$ su un intervallo di tempo è la variazione di posizione. Il tempo trascorso in retromarcia conta con segno $-$.

::: remark rem:ri-why-define (Perché serve una definizione)
A scuola l'integrale è definito come «la variazione di una primitiva». Quella definizione presuppone che esista una primitiva, e non dà alcun significato all'integrale di una funzione che non ne ha, come una funzione a gradini con un salto. Nasconde anche perché l'integrale sia un'area. La definizione a gradini funziona per ogni funzione limitata per la quale le scale a gradini si chiudono, e il Capitolo 11 dimostra allora la regola scolastica come teorema: il teorema fondamentale del calcolo.
:::

::: check chk:ri-area
1. Calcola l'area interna e l'area esterna per $x^2$ su $[0, 1]$ con $n = 5$ pezzi uguali, e verifica che $U_5 - L_5 = \tfrac15$.
2. Per $f(x) = 1 - x^2$ su $[0, 1]$, quale estremo di ogni pezzo dà il rettangolo interno? Esprimi le aree interna ed esterna tramite $L_n$ e $U_n$ dell'@ex:ri-squares.
3. Perché il ragionamento con $|A - \tfrac13| \le \tfrac1n$ mostra che $A = \tfrac13$, e non solo che $A$ è vicino a $\tfrac13$?
:::
