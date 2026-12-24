---
title: Il teorema della divisione
source: content/S17-functions-and-graphs/07-dividing-polynomials/02-pdiv-theorem.md
source_hash: "9719f85e"
translator: agent
reviewed_by: ""
---

Entrambe le uguaglianze
$$ 47 = 5 \cdot 9 + 2 \qquad \text{e} \qquad 47 = 5 \cdot 8 + 7 $$
sono vere. Ma solo la prima rappresenta la divisione di 47 per 5 con resto. Nella seconda, 7 non è minore di 5, quindi nella parte che avanza ci sta ancora un 5 (@fig:pdiv-number-line). Per i numeri interi, la regola è: il resto è maggiore o uguale a 0 e minore del divisore. Con questa regola, il quoziente e il resto sono unici.

::: figure fig:pdiv-number-line {fig=s17-pdiv-number-line width=1}
Due modi di scrivere 47 con salti di 5. Nove salti lasciano 2, che è minore di 5. Otto salti lasciano 7, che contiene ancora un salto.
:::

Per i polinomi, la grandezza della parte che avanza è il suo grado. In questa sezione dimostriamo che la regola della Sezione 1 dà una risposta unica, qualunque sia il metodo che si usa per trovarla.

## Quoziente e resto

::: definition def:pdiv-quotient (Quoziente e resto)
Siano $p$ e $d$ polinomi, con $d \ne 0$. Supponiamo che $q$ e $r$ siano polinomi tali che
$$ p = d\,q + r, \qquad r = 0 \ \text{ oppure } \ \text{(grado di } r) < (\text{grado di } d). $$
Allora $q$ è il **quoziente** e $r$ è il **resto** della divisione di $p$ per $d$. Chiamiamo $p$ il *dividendo* e $d$ il *divisore*. Se $r = 0$, allora $p$ è *divisibile* per $d$, e $d$ è un *fattore* di $p$.
:::

Il resto può essere un numero, come il resto 3 della prima divisione della Sezione 1. Per un divisore di grado 2, il resto può avere grado 1, come il resto $7 - 2x$ nell'@ex:pdiv-long-examples[(b)].

::: example ex:pdiv-not-remainder
L'uguaglianza
$$ x^3 - 2x^2 - 5x + 6 = (x - 2)\left(x^2 - 4\right) + (-x - 2) $$
è vera per ogni $x$. Ma $-x - 2$ non è il resto della divisione per $x - 2$, perché il suo grado 1 non è minore del grado 1 di $x - 2$. Quindi $x^2 - 4$ non è il quoziente. Il quoziente è $x^2 - 5$ e il resto è $-4$.
:::

La @fig:pdiv-graphs mostra il resto come una distanza tra due grafici. Se $p = d\,q + r$, allora il grafico di $p$ si trova all'altezza $r(x)$ sopra il grafico di $d\,q$, per ogni numero $x$ (sotto, se $r(x) < 0$).

::: figure fig:pdiv-graphs {fig=s17-pdiv-graphs width=1}
(a) I grafici di $p(x) = x^3 - 2x^2 - 5x + 6$ e $(x - 2)\left(x^2 - 5\right)$. Il resto è $-4$, quindi il primo grafico è il secondo traslato di 4 verso il basso. (b) I grafici di $2x^3 - 3x^2 + 4$ e $\left(x^2 + 1\right)(2x - 3)$. Il resto è $7 - 2x$, quindi la distanza varia con $x$: vale 9 in $x = -1$ e 3 in $x = 2$.
:::

## Il teorema della divisione

::: theorem thm:pdiv-division (Il teorema della divisione)
Siano $p$ e $d$ polinomi, con $d \ne 0$. Esistono polinomi $q$ e $r$ tali che
$$ p = d\,q + r, \qquad r = 0 \ \text{ oppure } \ \text{(grado di } r) < (\text{grado di } d). $$
Questa coppia $q$, $r$ è unica.
:::

::: proof
L'esistenza segue dalla divisione tra polinomi. Per la @prop:pdiv-stops, la divisione tra polinomi di $p$ per $d$ termina e alla fine si ha $p = d\,q + r$ con $r = 0$ oppure con grado di $r$ minore del grado di $d$.

Per l'unicità, sia $n$ il grado di $d$ e supponiamo che due coppie vadano bene:
$$ p = d\,q_1 + r_1 \qquad \text{e} \qquad p = d\,q_2 + r_2, $$
dove sia $r_1$ sia $r_2$ è 0 oppure ha grado minore di $n$. Sottraiamo le due uguaglianze e otteniamo $0 = d\,(q_1 - q_2) + r_1 - r_2$, cioè
$$ d\,(q_1 - q_2) = r_2 - r_1. $$
Supponiamo che $q_1 \ne q_2$. Allora $q_1 - q_2 \ne 0$. Per la @prop:poly-degree-product, il membro di sinistra non è 0 e il suo grado è $n + (\text{grado di } q_1 - q_2)$, che è maggiore o uguale a $n$. Nel membro di destra, $r_1$ e $r_2$ non hanno termini di grado $n$ o superiore, quindi per la @prop:poly-degree-sum $r_2 - r_1$ è 0 oppure ha grado minore di $n$. Quindi i due membri non possono essere uguali: una contraddizione.

Quindi $q_1 = q_2$. Allora il membro di sinistra è $d \cdot 0 = 0$, quindi $r_2 - r_1 = 0$ e $r_1 = r_2$.
:::

L'unicità è utile. Qualsiasi metodo che dia $p = d\,q + r$ con un resto del grado giusto fornisce il quoziente e il resto. Possiamo anche indovinarli.

::: example ex:pdiv-guess
Trova il quoziente e il resto di $x^4 + 1$ diviso per $x^2 + 1$. Sappiamo che $\left(x^2 + 1\right)\left(x^2 - 1\right) = x^4 - 1$. Quindi
$$ x^4 + 1 = \left(x^2 + 1\right)\left(x^2 - 1\right) + 2. $$
Il numero 2 ha grado 0, che è minore di 2. Per il @thm:pdiv-division, il quoziente è $x^2 - 1$ e il resto è 2.
:::

::: pitfall pit:pdiv-remainder-degree
La regola sul resto riguarda i gradi. Quando dividi per $x^2 + 1$, un resto come $7 - 2x$ è corretto. Quando dividi per $x + 2$, il resto deve essere un numero: se ottieni $x + 5$, ti sei fermato un passo troppo presto.
:::

## Il grado del quoziente

Se il dividendo ha grado minore del divisore, non c'è nulla da fare: $p = d \cdot 0 + p$, quindi il quoziente è 0 e il resto è $p$. Nell'altro caso, il grado del quoziente è la differenza dei gradi.

::: proposition prop:pdiv-quotient-degree (Il grado del quoziente)
Siano $p$ e $d$ polinomi non nulli, di gradi $k$ e $n$ e con coefficienti direttori $a$ e $b$. Sia $q$ il quoziente di $p$ per $d$.

1. Se $k < n$, allora $q = 0$ e il resto è $p$.
2. Se $k \ge n$, allora $q$ ha grado $k - n$ e coefficiente direttore $\frac{a}{b}$.
:::

::: proof
1. L'uguaglianza $p = d \cdot 0 + p$ è vera, e $p$ ha grado $k < n$. Quindi $q = 0$ e $r = p$ sono un quoziente e un resto, e per l'unicità nel @thm:pdiv-division sono gli unici.

2. Sia $r$ il resto. Allora $p - r = d\,q$. Il polinomio $r$ è 0 oppure ha grado minore di $n$, e $n \le k$. Quindi $r$ non ha un termine di grado $k$, e $p - r$ ha lo stesso termine di grado massimo $ax^k$ di $p$. In particolare $d\,q = p - r \ne 0$, quindi $q \ne 0$. Per la @prop:poly-degree-product, il grado di $d\,q$ è $n + (\text{grado di } q)$ e il suo coefficiente direttore è $b$ volte il coefficiente direttore di $q$. Questi devono essere $k$ e $a$. Quindi $q$ ha grado $k - n$ e coefficiente direttore $\frac{a}{b}$.
:::

## Coefficienti interi

Nell'@ex:pdiv-long-examples[(c)], la divisione di $x^2 + 1$ per $2x + 1$ ha dato un quoziente con frazioni. Le frazioni vengono dal coefficiente direttore 2 del divisore.

::: definition def:pdiv-monic (Polinomio monico)
Un polinomio è **monico** se il suo coefficiente direttore è 1.
:::

Quindi $x - 3$, $x^2 + 1$ e $x^3 - 2x^2 - 5x + 6$ sono monici. I polinomi $2x - 1$ e $-x^2 + 4$ non sono monici, e nemmeno il polinomio 0, che non ha coefficiente direttore.

::: proposition prop:pdiv-integer (Un divisore monico conserva i numeri interi)
Siano $p$ e $d$ polinomi a coefficienti interi, e sia $d$ monico. Allora il quoziente e il resto di $p$ per $d$ hanno coefficienti interi.
:::

::: proof
Consideriamo la divisione tra polinomi di $p$ per $d$. All'inizio, il resto parziale è $r = p$, che ha coefficienti interi. Supponiamo che prima di un passo $r$ abbia coefficienti interi, e sia $ax^k$ il suo termine di grado massimo. Allora $a$ è un intero. Il termine di grado massimo di $d$ è $x^n$, quindi il nuovo termine del quoziente è $m = \frac{a}{1}x^{k - n} = ax^{k - n}$, con coefficiente intero. Il prodotto $m\,d$ ha coefficienti interi, perché ciascuno dei suoi coefficienti è una somma di prodotti di interi. Quindi anche il nuovo resto parziale $r - m\,d$ ha coefficienti interi.

Quindi ogni resto parziale e ogni nuovo termine del quoziente ha coefficienti interi. Per il @thm:pdiv-division, il $q$ e il $r$ finali sono il quoziente e il resto.
:::

La condizione è sufficiente, ma non è necessaria: $6x^3 + x^2 - 4x + 1 = (2x - 1)\left(3x^2 + 2x - 1\right)$, anche se $2x - 1$ non è monico. Il Capitolo 9 usa la @prop:pdiv-integer per trovare le radici dei polinomi a coefficienti interi.

::: check chk:pdiv-theorem
1. È $x^3 + x = \left(x^2 + 1\right) \cdot x + 0$ una divisione con resto? Quali sono il quoziente e il resto di $x^3 + x$ per $x^2 + 1$?
2. Trova il quoziente e il resto di $x^4 + 3$ per $x^2 - 1$ senza fare la divisione tra polinomi.
3. Un polinomio di grado 7 con coefficiente direttore 6 è diviso per un polinomio di grado 3 con coefficiente direttore 2. Indica il grado e il coefficiente direttore del quoziente.
4. Può $x + 5$ essere il resto di una divisione per $x^2 + 1$? Può essere il resto di una divisione per $x - 1$?
:::
