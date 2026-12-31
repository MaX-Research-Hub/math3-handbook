---
title: Una curva senza spazio ambiente
source: content/G7-algebraic-varieties/12-spaces-with-functions/01-vspc-opening.md
source_hash: "9e890178"
translator: agent
reviewed_by: ""
---

Che cosa resta di una curva proiettiva irriducibile quando dimentichiamo lo spazio che la circonda? Restano i punti. Restano gli insiemi chiusi, che sono gli insiemi finiti e la curva intera. E su ogni insieme aperto restano le funzioni regolari. L'affermazione di questo capitolo è che questo basta.

## La retta, da due pagine

Siano $U_0$ e $U_1$ i pezzi affini $x_0 \ne 0$ e $x_1 \ne 0$ di $\mathbb{P}^1$, con le coordinate $t = x_1/x_0$ e $s = x_0/x_1$. Ogni punto di $\mathbb{P}^1$ sta su una pagina, e un punto con $t \ne 0$ sta su tutte e due le pagine, con $s = 1/t$. Una funzione regolare su $\mathbb{P}^1$ è una coppia di polinomi $f(t)$ e $g(s)$ che coincidono sull'intersezione, quindi $f(t) = g(1/t)$. Il primo membro non ha potenze negative di $t$, e il secondo non ha potenze positive. Quindi tutti e due sono la stessa costante. Abbiamo dimostrato questo fatto nel Capitolo 3 con le forme su $\mathbb{P}^1$ (@cor:mrat-constant). Questa volta le due pagine e la regola $s = 1/t$ sono bastate.

::: example ex:vspc-origins (Due incollamenti della retta)
Prendi due copie $X_1$ e $X_2$ di $\mathbb{A}^1$ con le coordinate $t$ e $s$. In tutte e due le copie l'insieme aperto sia la retta senza l'origine.

1. Incolla con $s = 1/t$. Un punto $t \to 0$ sulla prima pagina è un punto $s \to \infty$ sulla seconda. Le due origini sono lontane l'una dall'altra, e il risultato è $\mathbb{P}^1$.
2. Incolla con $s = t$. Ogni punto $t \ne 0$ sta su tutte e due le pagine nello stesso posto, e solo le due origini $o_1$ e $o_2$ restano distinte. Questa è la *retta con due origini*.

Nello spazio secondo le funzioni regolari non separano $o_1$ da $o_2$. Una funzione vicino a $o_1$ è un quoziente $a/b$ di polinomi con $b(0) \ne 0$. Lo stesso quoziente è una funzione vicino a $o_2$ con lo stesso valore.
:::

::: check chk:vspc-opening
1. Incolla due copie di $\mathbb{A}^1$ fuori dalle loro origini con $s = 2/t$, per $\operatorname{char} k \ne 2$. Il risultato è isomorfo a $\mathbb{P}^1$?
2. Quali coppie di polinomi $f(t)$, $g(s)$ coincidono sull'intersezione per la retta con due origini?
3. Trova una funzione che sia regolare nei punti $t = 0$ e $s = 0$ di $\mathbb{P}^1$ e che abbia valori diversi in questi due punti.
:::
