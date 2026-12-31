---
title: Punti razionali sulle coniche
source: content/T1-elementary-number-theory/09-diophantine/04-dio-conics.md
source_hash: "934a0493"
translator: agent
reviewed_by: ""
---

Una curva $C$ data da $f(x, y) = 0$, dove $f$ ha coefficienti razionali, ha un **punto razionale** $(x, y)$ se tutte e due le coordinate sono razionali e $f(x, y) = 0$. Si indica con $C(\mathbb{Q})$ l'insieme dei punti razionali. Una conica è una curva di grado 2. Il metodo della @prop:dio-rational-circle funziona per ogni conica.

::: proposition prop:dio-conic-line (Le rette per un punto)
Sia $C$ una conica $f(x, y) = 0$ a coefficienti razionali che non è unione di due rette, e sia $P \in C(\mathbb{Q})$. Allora ogni retta per $P$ con pendenza razionale, o verticale, incontra $C$ in al più un altro punto, e quel punto è razionale. Ogni punto di $C(\mathbb{Q})$ diverso da $P$ si ottiene così.
:::

::: proof
Sia $P = (x_0, y_0)$ e prendi la retta $x = x_0 + s$, $y = y_0 + ts$ con $t$ razionale. Poiché $f(x_0, y_0) = 0$, il polinomio $g(s) = f(x_0 + s, y_0 + ts)$ non ha termine noto. Ha grado al più 2, quindi $g(s) = s\bigl(A(t)s + B(t)\bigr)$ con $A(t)$ e $B(t)$ razionali. Se $A(t) \neq 0$, il secondo punto ha $s = -B(t)/A(t)$, che è razionale. Se $A(t) = 0$, non c'è un secondo punto, oppure la retta sta su $C$, caso che l'ipotesi esclude. La retta verticale si tratta nello stesso modo. Viceversa, la retta per $P$ e un punto razionale $Q$ ha pendenza razionale oppure è verticale.
:::

Quindi una conica con un punto razionale ne ha infiniti, dati da funzioni razionali di un parametro $t$. Per esempio, $x^2 - 2y^2 = 1$ ha il punto $(-1, 0)$, e le rette per questo punto danno tutti i suoi punti razionali (@exr:dio-rational-slope).

## Quando esiste un primo punto?

Eliminare i denominatori trasforma un punto razionale di $x^2 + y^2 = 3$ in una soluzione intera di $x^2 + y^2 = 3z^2$ con $z \neq 0$. Ogni conica porta nello stesso modo, dopo un cambio di variabili, a un'equazione $ax^2 + by^2 + cz^2 = 0$. Dividendo quadrati e fattori comuni, puoi supporre $a$, $b$, $c$ privi di quadrati e a due a due coprimi. Legendre trovò le condizioni esatte perché esista una soluzione diversa da $(0, 0, 0)$. Le dimostrò in una memoria per l'anno 1785 e le riprese nel suo Essai del 1798 [@legendre1798; @weil1984].

::: theorem thm:dio-legendre (Teorema di Legendre)
Siano $a$, $b$, $c$ interi non nulli, privi di quadrati e a due a due coprimi. Allora $ax^2 + by^2 + cz^2 = 0$ ha una soluzione in interi, non tutti nulli, se e solo se

1. $a$, $b$, $c$ non hanno tutti lo stesso segno, e
2. $-bc$ è un quadrato modulo $|a|$, $-ca$ è un quadrato modulo $|b|$, e $-ab$ è un quadrato modulo $|c|$.
:::

::: proof
Ecco perché le condizioni sono necessarie. Se $a, b, c$ hanno lo stesso segno, il primo membro è zero solo in $(0, 0, 0)$. Ora sia $(x, y, z)$ una soluzione, non tutta nulla, e dividi per il massimo comune divisore in modo che $\gcd(x, y, z) = 1$. Sia $p$ un primo che divide $a$. Allora $by^2 + cz^2 \equiv 0 \pmod p$. Se $p \mid z$, allora $p \mid by^2$, e $p \nmid b$, quindi $p \mid y$. Allora $p^2$ divide $by^2 + cz^2 = -ax^2$. Poiché $a$ è privo di quadrati, $p \mid x$, contro $\gcd(x, y, z) = 1$. Quindi $p \nmid z$, e posto $w \equiv byz^{-1} \pmod p$ si ottiene
$$
w^2 \equiv b^2 y^2 z^{-2} \equiv b \cdot (-c) \pmod p .
$$
Quindi $-bc$ è un quadrato modulo ogni fattore primo di $a$. Poiché $a$ è privo di quadrati, il teorema cinese dei resti implica che è un quadrato modulo $|a|$. Le altre due condizioni seguono per simmetria. Che le condizioni sono sufficienti è dimostrato in [@irelandrosen1990].
:::

Le condizioni dicono che l'equazione ha una soluzione non nulla sui numeri reali e modulo ogni potenza di ogni primo. La @fig:dio-conic-local verifica sei equazioni.

::: figure fig:dio-conic-local {fig=t1-dio-conic-local width=0.95}
Le condizioni del @thm:dio-legendre per sei equazioni. Una condizione non soddisfatta è colorata. Quando valgono tutte e quattro le condizioni, una ricerca trova una soluzione piccola, come promette il teorema.
:::

Per esempio, $x^2 + y^2 - 3z^2 = 0$ non soddisfa la condizione su $-ab = -1$ modulo 3, poiché $-1$ non è un quadrato modulo 3. Quindi $x^2 + y^2 = 3z^2$ ha solo la soluzione $(0, 0, 0)$, e la circonferenza $x^2 + y^2 = 3$ non ha punti razionali. L'equazione $x^2 + y^2 = 5z^2$ soddisfa la condizione, poiché $-1 \equiv 2^2 \pmod 5$, e infatti $1 + 4 = 5$.

L'enunciato secondo cui una soluzione sui reali e modulo tutte le potenze dei primi implica una soluzione razionale è il principio di Hasse per le coniche. Vale per forme quadratiche in un numero qualsiasi di variabili, e non vale per alcune curve di grado 3.

::: check chk:dio-conics
1. Usa il punto $(1, 1)$ di $x^2 + y^2 = 2$ e la retta di pendenza $t$ per esso per trovare un altro punto razionale.
2. $x^2 + y^2 = 7z^2$ ha una soluzione non nulla?
3. Perché $a$, $b$, $c$ non possono avere tutti lo stesso segno?
:::
