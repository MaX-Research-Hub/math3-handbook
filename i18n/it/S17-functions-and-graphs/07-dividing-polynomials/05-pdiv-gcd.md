---
title: Il massimo comun divisore
source: content/S17-functions-and-graphs/07-dividing-polynomials/05-pdiv-gcd.md
source_hash: "5a35687a"
translator: agent
reviewed_by: ""
---

I polinomi
$$ p(x) = x^3 - 2x^2 - 5x + 6 \qquad \text{e} \qquad s(x) = x^3 - 6x^2 + 11x - 6 $$
hanno una radice comune? Esiste un metodo che non richiede la scomposizione. Se un numero $a$ è una radice di entrambi, allora è anche una radice della loro differenza:
$$ p(x) - s(x) = 4x^2 - 16x + 12 = 4\left(x^2 - 4x + 3\right) = 4(x - 1)(x - 3). $$
Quindi un'eventuale radice comune può essere solo 1 oppure 3. Una semplice verifica mostra che $p$ e $s$ si annullano in entrambi i numeri, quindi le radici comuni sono 1 e 3.

La stessa idea permette di trovare il massimo comun divisore di due numeri interi. Un divisore comune di 91 e 35 divide anche $91 - 2 \cdot 35 = 21$. Possiamo così sostituire la coppia 91, 35 con la coppia più piccola 35, 21, e così via. In questa sezione facciamo lo stesso con i polinomi.

## Divisori comuni

Un polinomio $g \ne 0$ *divide* un polinomio $p$ se $p = g\,u$ per un polinomio $u$, cioè se $p$ è divisibile per $g$. Un *divisore comune* di $p$ e $s$ è un polinomio che divide entrambi. Ogni numero $c \ne 0$ divide ogni polinomio, poiché $p = c \cdot \frac{1}{c}p$. E se $g$ divide $p$, lo divide anche $c\,g$. Fissiamo quindi un divisore comune per ogni grado con una regola: il suo coefficiente direttore è 1.

::: definition def:pdiv-gcd (Massimo comun divisore)
Siano $p$ e $s$ polinomi, non entrambi nulli. Il **massimo comun divisore di due polinomi** $p$ e $s$ è il divisore comune monico di $p$ e $s$ di grado massimo. Lo scriviamo $\gcd(p, s)$.
:::

«Massimo» qui significa «di grado massimo». Il @thm:pdiv-euclid mostra che un solo polinomio ha questa proprietà.

Per la coppia iniziale, $x - 1$, $x - 3$ e $x^2 - 4x + 3$ sono divisori comuni monici, poiché $p = \left(x^2 - 4x + 3\right)(x + 2)$ e $s = \left(x^2 - 4x + 3\right)(x - 2)$. Un divisore comune di grado 3 sarebbe sia $p$ sia $s$ moltiplicati per un numero, ma $p$ non è $s$ moltiplicato per un numero. Quindi $\gcd(p, s) = x^2 - 4x + 3$.

::: example ex:pdiv-not-gcd
Il polinomio $2x^2 - 8x + 6$ divide $p$ e $s$ e ha il grado massimo 2. Ma non è il massimo comun divisore, perché non è monico.
:::

## L'algoritmo di Euclide

Il lemma seguente è il passo dell'algoritmo. Vale per polinomi qualsiasi, anche quando $r$ non è il resto.

::: lemma lem:pdiv-same-divisors (La divisione conserva i divisori comuni)
Siano $p$, $s$, $q$ e $r$ polinomi con $p = s\,q + r$. Allora i divisori comuni di $p$ e $s$ sono gli stessi di $s$ e $r$.
:::

::: proof
Sia $g$ un divisore di $p$ e $s$: $p = g\,u$ e $s = g\,v$. Allora $r = p - s\,q = g\,u - g\,v\,q = g\,(u - v\,q)$, quindi $g$ divide $r$. Quindi $g$ è un divisore comune di $s$ e $r$.

Ora sia $g$ un divisore di $s$ e $r$: $s = g\,v$ e $r = g\,w$. Allora $p = s\,q + r = g\,(v\,q + w)$, quindi $g$ divide $p$. Quindi $g$ è un divisore comune di $p$ e $s$.
:::

::: theorem thm:pdiv-euclid (L'algoritmo di Euclide)
Siano $p$ e $s$ polinomi con $s \ne 0$. Dividi $p$ per $s$ con resto $r_1$. Se $r_1 \ne 0$, dividi $s$ per $r_1$ con resto $r_2$. Se $r_2 \ne 0$, dividi $r_1$ per $r_2$ con resto $r_3$, e così via.

1. Dopo al più (grado di $s$) $+ 1$ divisioni, un resto è 0.
2. Sia $g$ l'ultimo resto diverso da 0 (oppure $g = s$ se $r_1 = 0$). Allora $g$ divide $p$ e $s$, e ogni divisore comune di $p$ e $s$ divide $g$.
3. $\gcd(p, s)$ è $g$ diviso per il suo coefficiente direttore, ed è l'unico divisore comune monico di grado massimo.
:::

::: proof
1. Per il @thm:pdiv-division, i gradi di $s$, $r_1$, $r_2$, ... diminuiscono almeno di 1 a ogni passo, finché i resti non sono nulli. Un grado è maggiore o uguale a 0, quindi dopo al più (grado di $s$) $+ 1$ passi un resto è 0.

2. Scrivi $r_{-1} = p$ e $r_0 = s$. Allora le divisioni sono $r_{j-2} = r_{j-1}\,q_j + r_j$ per $j = 1, 2, \ldots$, e $g = r_k$ è l'ultimo resto non nullo, quindi $r_{k-1} = g\,q_{k+1} + 0$. Per il @lem:pdiv-same-divisors, usato una volta per ogni divisione, le coppie
$$ (p, s), \ (s, r_1), \ (r_1, r_2), \ \ldots, \ (r_{k-1}, g) $$
hanno tutte gli stessi divisori comuni. Poiché $r_{k-1} = g\,q_{k+1}$, un polinomio divide sia $r_{k-1}$ sia $g$ esattamente quando divide $g$. Quindi i divisori comuni di $p$ e $s$ sono i polinomi che dividono $g$. Poiché $g = g \cdot 1$, anche $g$ è uno di loro.

3. Sia $h$ un divisore comune di $p$ e $s$. Per la parte 2, $g = h\,u$ per un polinomio $u$, e $u \ne 0$ perché $g \ne 0$. Per la @prop:poly-degree-product, il grado di $g$ è il grado di $h$ più il grado di $u$. Quindi il grado di $h$ è minore o uguale al grado di $g$, e $g$ ha il grado massimo tra i divisori comuni. Se anche $h$ ha questo grado massimo, allora $u$ è un numero $c \ne 0$ e $h = \frac{1}{c}g$. Questo $h$ è monico solo quando $c$ è il coefficiente direttore di $g$. Quindi esattamente un divisore comune di grado massimo è monico.
:::

Possiamo moltiplicare un resto per un numero non nullo prima della divisione successiva. Questo conserva i divisori comuni e può eliminare le frazioni.

::: example ex:pdiv-euclid-cubics
Per $p(x) = x^3 - 2x^2 - 5x + 6$ e $s(x) = x^3 - 6x^2 + 11x - 6$, la prima divisione è
$$ p = 1 \cdot s + \left(4x^2 - 16x + 12\right). $$
La seconda divisione è $s$ per $4x^2 - 16x + 12$:
$$ s = \left(\tfrac{1}{4}x - \tfrac{1}{2}\right)\left(4x^2 - 16x + 12\right) + 0. $$
Quindi $g = 4x^2 - 16x + 12$ e $\gcd(p, s) = x^2 - 4x + 3$. La @fig:pdiv-euclid mostra i gradi decrescenti accanto all'algoritmo per 91 e 35.
:::

::: figure fig:pdiv-euclid {fig=s17-pdiv-euclid width=1}
L'algoritmo di Euclide. (a) Per 91 e 35, i resti 21, 14, 7 e 0 diventano sempre più piccoli, e l'ultimo che non è 0 è $\gcd(91, 35) = 7$. (b) Per $p$ e $s$ dell'@ex:pdiv-euclid-cubics, i gradi 3, 3, 2 decrescono, e il resto successivo è 0.
:::

::: example ex:pdiv-euclid-coprime
Siano $p(x) = x^3 + x + 1$ e $s(x) = x^2 + 1$. Allora $x^3 + x + 1 = \left(x^2 + 1\right)x + 1$, quindi $r_1 = 1$. Poi, $x^2 + 1 = 1 \cdot \left(x^2 + 1\right) + 0$. Quindi $g = 1$ e $\gcd(p, s) = 1$. I due polinomi non hanno divisori comuni di grado 1 o superiore.
:::

## Radici comuni

Ora dimostriamo ciò che suggeriva l'inizio della sezione.

::: proposition prop:pdiv-common-roots (Radici comuni)
Siano $p$ e $s$ polinomi, con $s \ne 0$. Un numero $a$ è radice sia di $p$ sia di $s$ esattamente quando $a$ è radice di $\gcd(p, s)$.
:::

::: proof
Sia $g$ l'ultimo resto non nullo nel @thm:pdiv-euclid. Il massimo comun divisore è $g$ diviso per un numero, quindi ha le stesse radici di $g$.

Sia $a$ una radice di $g$. Per il @thm:pdiv-euclid, $g$ divide $p$: $p = g\,u$. Per la @prop:poly-value-product, $p(a) = g(a)\,u(a) = 0 \cdot u(a) = 0$. Allo stesso modo $s(a) = 0$.

Ora sia $a$ una radice di $p$ e di $s$. La prima divisione dà $r_1 = p - s\,q_1$, quindi $r_1(a) = p(a) - s(a)\,q_1(a) = 0$. La seconda divisione dà $r_2 = s - r_1\,q_2$, quindi anche $r_2(a) = 0$. In questo modo ogni resto dell'algoritmo vale 0 in $a$, e lo stesso vale per l'ultimo resto non nullo, che è $g$.
:::

La @fig:pdiv-gcd-roots mostra i grafici della coppia iniziale e del loro massimo comun divisore. Nell'@ex:pdiv-euclid-coprime il massimo comun divisore è 1, che non ha radici, quindi $x^3 + x + 1$ e $x^2 + 1$ non hanno radici comuni.

::: figure fig:pdiv-gcd-roots {fig=s17-pdiv-gcd-roots width=0.8}
I grafici di $p(x) = x^3 - 2x^2 - 5x + 6$ e $s(x) = x^3 - 6x^2 + 11x - 6$ e, tratteggiato, il grafico del loro massimo comun divisore $x^2 - 4x + 3$. Le radici comuni indicate, 1 e 3, sono le radici del massimo comun divisore.
:::

::: pitfall pit:pdiv-gcd-values
Il massimo comun divisore di due polinomi non è il massimo comun divisore dei loro valori. I polinomi $x^2 + 1$ e $x^2 + 3$ hanno massimo comun divisore 1, poiché $x^2 + 3 = 1 \cdot \left(x^2 + 1\right) + 2$ e il numero 2 divide $x^2 + 1$. Ma in $x = 1$ i loro valori 2 e 4 hanno massimo comun divisore 2.
:::

::: check chk:pdiv-gcd
1. Trova $\gcd\left(x^2 - 1, \ x^2 + x - 2\right)$ con l'algoritmo di Euclide.
2. Trova le radici comuni di $x^2 - 5x + 6$ e $x^2 - 7x + 12$.
3. Vero o falso: se $\gcd(p, s) = 1$, allora $p$ e $s$ non hanno radici comuni.
4. Il polinomio $2x - 2$ è il massimo comun divisore di $x^2 - 1$ e $x^2 + x - 2$?
:::
