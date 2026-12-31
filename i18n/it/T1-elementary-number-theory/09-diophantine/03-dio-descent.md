---
title: Discesa infinita
source: content/T1-elementary-number-theory/09-diophantine/03-dio-descent.md
source_hash: "cde56ae3"
translator: agent
reviewed_by: ""
---

Fermat chiamava il suo metodo preferito **discesa infinita**. Per mostrare che un'equazione non ha soluzioni in interi positivi, si mostra che ogni soluzione ne dà un'altra a cui è associato un intero positivo più piccolo. Le soluzioni formerebbero allora una catena infinita di interi positivi sempre più piccoli, come nella @fig:dio-descent, e una catena di questo tipo non esiste.

::: figure fig:dio-descent {fig=t1-dio-descent width=0.7}
La discesa in un'immagine. Una soluzione con $z_0$ dà una soluzione con $z_1 < z_0$, che dà $z_2 < z_1$, e così via. I passi non possono scendere sotto $z = 1$, quindi la prima soluzione non può esistere.
:::

::: proposition prop:dio-descent (Il principio di discesa)
Sia $S$ un insieme di soluzioni di un'equazione e sia $h$ un'applicazione che associa un intero positivo a ogni soluzione in $S$. Se per ogni soluzione $s \in S$ esiste una soluzione $s' \in S$ con $h(s') < h(s)$, allora $S$ è vuoto.
:::

::: proof
Se $S$ non fosse vuoto, l'insieme dei valori $h(s)$ avrebbe un elemento minimo per il [[well-ordering-principle|principio del buon ordinamento]], diciamo $h(s_0)$. La soluzione $s_0'$ avrebbe un valore minore, una contraddizione.
:::

Un primo esempio: $\sqrt 2$ è irrazionale. Supponi $\sqrt 2 = p/q$ con $p$ e $q$ interi positivi. Poiché $1 < \sqrt 2 < 2$, si ha $q < p < 2q$. Un breve calcolo dà
$$
\sqrt 2 = \frac{2q - p}{p - q} ,
$$
e $0 < p - q < q$. Quindi ogni rappresentazione ne dà un'altra con denominatore più piccolo, e la @prop:dio-descent conclude la dimostrazione.

## L'equazione $x^4 + y^4 = z^2$

::: theorem thm:dio-fermat-four (Fermat)
L'equazione $x^4 + y^4 = z^2$ non ha soluzioni in interi positivi.
:::

::: proof
Supponi che $(x, y, z)$ sia una soluzione in interi positivi. Basta costruire una soluzione con $z$ più piccolo, e la @prop:dio-descent conclude la dimostrazione.

Se un primo $p$ divide $x$ e $y$, allora $p^4$ divide $z^2$, quindi $p^2$ divide $z$, e $(x/p, y/p, z/p^2)$ è una soluzione con $z$ più piccolo. Puoi quindi supporre $\gcd(x, y) = 1$. Allora $(x^2, y^2, z)$ è una terna pitagorica primitiva. Scambiando $x$ e $y$ se necessario, $y$ è pari, e per il @thm:dio-pythagorean
$$
x^2 = m^2 - n^2, \qquad y^2 = 2mn, \qquad z = m^2 + n^2
$$
con $m > n > 0$ coprimi e di parità opposta. Se $m$ fosse pari e $n$ dispari, allora $x^2 = m^2 - n^2 \equiv -1 \pmod 4$, il che è impossibile. Quindi $m$ è dispari e $n$ è pari.

Ora $x^2 + n^2 = m^2$ con $\gcd(m, n) = 1$, quindi $(x, n, m)$ è una terna primitiva con $n$ pari. Ancora per il @thm:dio-pythagorean, $n = 2rs$ e $m = r^2 + s^2$ con $r > s > 0$ coprimi. Allora
$$
y^2 = 2mn = 4 rs (r^2 + s^2) .
$$
I tre fattori $r$, $s$ e $r^2 + s^2$ sono coprimi a due a due, e il loro prodotto è il quadrato $(y/2)^2$. Ognuno è quindi un quadrato: $r = u^2$, $s = v^2$ e $r^2 + s^2 = w^2$ con $u, v, w$ interi positivi. Questo dà $u^4 + v^4 = w^2$, una nuova soluzione. La sua grandezza è $w \leq w^2 = m \leq m^2 < m^2 + n^2 = z$.
:::

Poiché $x^4 + y^4 = z^4 = (z^2)^2$ sarebbe una soluzione di $x^4 + y^4 = Z^2$, si ottiene il caso $n = 4$ dell'ultimo teorema di Fermat (@sec:dio-flt).

::: proposition prop:dio-flt4 (Ultimo teorema di Fermat per $n = 4$)
L'equazione $x^4 + y^4 = z^4$ non ha soluzioni in interi positivi. Lo stesso vale per $x^n + y^n = z^n$ ogni volta che $4$ divide $n$.
:::

::: proof
La prima affermazione segue dal @thm:dio-fermat-four con $Z = z^2$. Se $n = 4k$, allora una soluzione di $x^n + y^n = z^n$ dà la soluzione $(x^k, y^k, z^k)$ della prima equazione.
:::

## Il teorema di Fermat sul triangolo rettangolo

Un intero positivo $n$ è un **numero congruente** se è l'area di un triangolo rettangolo i cui tre lati sono razionali. Il triangolo $3, 4, 5$ mostra che 6 è congruente. Dividere per $k$ i lati di un triangolo divide l'area per $k^2$, quindi $n$ e $nk^2$ sono tutti e due congruenti o tutti e due non congruenti. La @fig:dio-right-triangle mostra che anche 5 e 7 sono congruenti, con triangoli più difficili da trovare.

::: figure fig:dio-right-triangle {fig=t1-dio-right-triangle width=0.95}
Triangoli rettangoli con lati razionali e aree 6, 5 e 7, disegnati in scala. I cateti del secondo sono $3/2$ e $20/3$, e quelli del terzo sono $24/5$ e $35/12$.
:::

Il numero 1 è congruente? Fermat dimostrò che non lo è, in una nota sulla sua copia di Diofanto. È l'unica dimostrazione completa per discesa che abbia lasciato [@weil1984]. La dimostrazione richiede un lemma che affianca il @thm:dio-fermat-four.

::: lemma lem:dio-four-minus
L'equazione $x^4 - y^4 = z^2$ non ha soluzioni in interi positivi.
:::

::: proof
Sia $(x, y, z)$ una soluzione in interi positivi. Come prima, puoi supporre $\gcd(x, y) = 1$, e allora $(z, y^2, x^2)$ è una terna primitiva: $z^2 + (y^2)^2 = (x^2)^2$. Bisogna trovare una soluzione con $x$ più piccolo.

Se $y$ è dispari, allora per il @thm:dio-pythagorean $y^2 = m^2 - n^2$ e $x^2 = m^2 + n^2$ per certi $m > n > 0$. Moltiplicando, $m^4 - n^4 = (xy)^2$. Questa è una soluzione con $m < x$.

Se $y$ è pari, allora $y^2 = 2mn$ e $x^2 = m^2 + n^2$, con $m$ e $n$ coprimi e di parità opposta. Poiché $2mn$ è un quadrato, il dispari tra $m, n$ è un quadrato $P^2$ e il pari è il doppio di un quadrato. Ora $(m, n, x)$ è una terna primitiva, quindi il suo cateto pari è $2pq$ e il suo cateto dispari è $p^2 - q^2$, con $p$ e $q$ coprimi. Il cateto pari è il doppio di un quadrato, quindi $pq$ è un quadrato e $p = P_1^2$, $q = Q_1^2$. Il cateto dispari dà $P^2 = P_1^4 - Q_1^4$, una soluzione con $P_1 \leq p < p^2 + q^2 = x$.
:::

::: theorem thm:dio-right-triangle (Teorema di Fermat sul triangolo rettangolo)
Nessun triangolo rettangolo con lati razionali ha area uguale al quadrato di un numero razionale. In particolare, nessun quadrato è un numero congruente.
:::

::: proof
Supponi che un triangolo rettangolo con lati razionali abbia area $r^2$ con $r$ razionale. Moltiplicando i lati per un denominatore comune, e poi dividendo per il loro massimo comune divisore, si moltiplica l'area per un quadrato razionale. Puoi quindi supporre che i lati formino una terna primitiva $(a, b, c)$ con $ab/2$ uguale a un quadrato. Per il @thm:dio-pythagorean,
$$
\frac{ab}{2} = mn(m - n)(m + n) .
$$
I quattro fattori sono coprimi a due a due: $m$ e $n$ sono coprimi e di parità opposta, quindi $m \pm n$ sono dispari, e un divisore comune di $m + n$ e $m - n$ divide $2m$ e $2n$. Il loro prodotto è un quadrato, quindi ognuno è un quadrato: $m = X^2$, $n = Y^2$ e $m^2 - n^2 = (m + n)(m - n) = W^2$. Allora $X^4 - Y^4 = W^2$ con interi positivi, il che è escluso dal @lem:dio-four-minus.
:::

Decidere quali interi sono congruenti è un problema difficile. È legato ai punti razionali della curva $y^2 = x^3 - n^2 x$, un tema di T4.

::: check chk:dio-descent
1. Verifica l'identità $\sqrt 2 = (2q - p)/(p - q)$ per $p/q = \sqrt 2$.
2. Verifica che il triangolo con cateti $24/5$ e $35/12$ ha ipotenusa $337/60$ e area 7.
3. Perché la @prop:dio-flt4 riduce l'ultimo teorema di Fermat agli esponenti $n = 4$ e $n$ primo dispari?
:::
