---
title: Il teorema di Ruffini
source: content/S17-functions-and-graphs/08-remainder-factor/02-rft-factor.md
source_hash: "30477c95"
translator: agent
reviewed_by: ""
---

Il polinomio $p(x) = x^3 - 4x^2 + x + 6$ dell'apertura del capitolo vale 0 in 2: $p(2) = 8 - 16 + 2 + 6 = 0$. Per il teorema del resto, il resto della divisione di $p$ per $x - 2$ è 0, quindi $x - 2$ è un fattore di $p$. La regola di Ruffini con $x - 2$ dà la riga inferiore $1, -2, -3, 0$, quindi
$$ x^3 - 4x^2 + x + 6 = (x - 2)\left(x^2 - 2x - 3\right) = (x - 2)(x - 3)(x + 1). $$
Una radice ha dato un fattore di grado 1, e quello che rimane è un polinomio di secondo grado che sappiamo scomporre. In questa sezione dimostriamo che ogni radice dà un fattore in questo modo, e che ogni fattore $x - a$ dà una radice.

## Il teorema

Ricorda dal Capitolo 7 che $d$ è un *fattore* di $p$ quando $p = d\,q$ per un certo polinomio $q$ (@def:pdiv-quotient). In altre parole, il resto della divisione di $p$ per $d$ è 0.

::: theorem thm:rft-factor (Il teorema di Ruffini)
Sia $p$ un polinomio e sia $a$ un numero. Allora $x - a$ è un fattore di $p$ esattamente quando $p(a) = 0$, cioè quando $a$ è una radice di $p$. Questo enunciato è il **teorema di Ruffini**.
:::

::: proof
Ci sono due versi da dimostrare.

Supponiamo che $x - a$ sia un fattore di $p$, quindi $p(x) = (x - a)\,q(x)$ per un polinomio $q$. Poniamo $x = a$: $p(a) = (a - a)\,q(a) = 0$. Quindi $a$ è una radice.

Supponiamo che $p(a) = 0$. Per il teorema del resto (@thm:rft-remainder), $p(x) = (x - a)\,q(x) + p(a) = (x - a)\,q(x)$. Quindi $x - a$ è un fattore di $p$.
:::

Il teorema unisce due modi di guardare un polinomio. Una radice riguarda un valore: il grafico attraversa o tocca l'asse $x$ in $a$. Un fattore riguarda l'algebra: $p$ è un prodotto. Ogni radice di $p$ dà un fattore, e ogni fattore $x - a$ dà una radice.

Per un fattore $ax - b$ con $a \ne 0$ il teorema dà lo stesso risultato: $ax - b$ è un fattore di $p$ esattamente quando $p\left(\frac{b}{a}\right) = 0$. Il motivo è che $ax - b = a\left(x - \frac{b}{a}\right)$, quindi i due divisori hanno gli stessi multipli.

## Scomporre con le radici

Il teorema di Ruffini dà un metodo per scomporre un polinomio. Si cerca una radice $a$ per tentativi, si verifica che $p(a) = 0$ e si divide per $x - a$. Il quoziente ha grado minore, e si ripete il procedimento. Il Capitolo 9 mostra dove cercare le radici. Qui proviamo numeri interi piccoli.

::: example ex:rft-factor-cubic
Scomponi $p(x) = x^3 - 6x^2 + 11x - 6$. Prova con $x = 1$: $p(1) = 1 - 6 + 11 - 6 = 0$. Quindi $x - 1$ è un fattore. La regola di Ruffini con $x - 1$ dà la riga inferiore $1, -5, 6, 0$, quindi
$$ p(x) = (x - 1)\left(x^2 - 5x + 6\right) = (x - 1)(x - 2)(x - 3). $$
La @fig:rft-cubic-factors mostra il grafico, che attraversa l'asse $x$ in 1, 2 e 3, e ciascuna di queste radici dà un fattore.
:::

::: figure fig:rft-cubic-factors {fig=s17-rft-cubic-factors width=0.8}
Il grafico di $y = x^3 - 6x^2 + 11x - 6$. Ogni radice $a$ dà il fattore $x - a$, e i tre fattori danno $(x - 1)(x - 2)(x - 3)$.
:::

Il teorema permette di riconoscere un fattore anche quando la divisione sarebbe lunga.

::: example ex:rft-powers
(a) Per ogni numero intero $n \ge 1$ e ogni numero $a$, il polinomio $x^n - a^n$ ha la radice $a$. Quindi $x - a$ è un fattore di $x^n - a^n$. Per $a = 1$ si ha $x^n - 1$ (@fig:rft-powers (a)), con
$$ x^n - 1 = (x - 1)\left(x^{n-1} + x^{n-2} + \cdots + x + 1\right). $$
(b) Sia $n$ dispari. Allora $(-1)^n = -1$, quindi $x^n + 1$ ha la radice $-1$, e $x + 1$ è un fattore di $x^n + 1$. Per esempio, $x^3 + 1 = (x + 1)\left(x^2 - x + 1\right)$. Per $n$ pari, il valore in $-1$ è 2, e $x + 1$ non è un fattore (@fig:rft-powers (b)).
:::

::: figure fig:rft-powers {fig=s17-rft-powers width=1}
(a) I grafici di $y = x^n - 1$ per $n = 2, 3, 4, 5$ passano tutti per il punto $(1, 0)$, quindi $x - 1$ è un fattore di ciascuno. (b) I grafici di $y = x^n + 1$: per $n$ dispari passano per $(-1, 0)$, mentre per $n$ pari restano sopra l'asse $x$.
:::

Verifichiamo la formula di (a) moltiplicando. Il prodotto $(x - 1)\left(x^{n-1} + \cdots + x + 1\right)$ è $\left(x^n + x^{n-1} + \cdots + x\right) - \left(x^{n-1} + \cdots + x + 1\right)$, e tutti i termini si annullano tranne $x^n - 1$.

## Più radici

Se $p$ ha due radici diverse $a$ e $b$, allora sia $x - a$ sia $x - b$ sono fattori. Il loro prodotto è un fattore? Sì. Scrivi $p(x) = (x - a)\,q(x)$. In $b$ si ottiene $0 = p(b) = (b - a)\,q(b)$, e $b - a \ne 0$, quindi $q(b) = 0$. Quindi $b$ è una radice di $q$, e $q(x) = (x - b)\,s(x)$. Allora $p(x) = (x - a)(x - b)\,s(x)$. Lo stesso passo funziona per un numero qualsiasi di radici.

::: corollary cor:rft-distinct-roots (Radici diverse danno un prodotto di fattori)
Siano $a_1, a_2, \ldots, a_k$ radici diverse di un polinomio $p$. Allora esiste un polinomio $s$ tale che
$$ p(x) = (x - a_1)(x - a_2) \cdots (x - a_k)\,s(x). $$
:::

::: proof
Usiamo l'induzione su $k$. Per $k = 1$ è il teorema di Ruffini (@thm:rft-factor).

Supponiamo che l'enunciato sia vero per $k - 1$ radici diverse. Allora $p(x) = (x - a_1) \cdots (x - a_{k-1})\,t(x)$ per un polinomio $t$. Poniamo $x = a_k$. Poiché $p(a_k) = 0$,
$$ (a_k - a_1)(a_k - a_2) \cdots (a_k - a_{k-1})\,t(a_k) = 0. $$
Le radici sono diverse, quindi nessun numero $a_k - a_i$ con $i < k$ è 0. Per la legge di annullamento del prodotto (@thm:zp-zero-product), applicata più volte, si ha $t(a_k) = 0$. Per il teorema di Ruffini, $t(x) = (x - a_k)\,s(x)$ per un polinomio $s$. Quindi $p(x) = (x - a_1) \cdots (x - a_k)\,s(x)$.
:::

Le radici nel corollario devono essere diverse. Il polinomio $x^2 - 1$ ha la radice 1, ma $(x - 1)(x - 1)$ non è un suo fattore: $x^2 - 1 = (x - 1)(x + 1)$. Il Capitolo 10 studia le radici che compaiono con un fattore al quadrato, come 1 in $(x - 1)^2(x + 1)$.

::: example ex:rft-build
Trova un polinomio di grado 3 con radici 1, 2 e $-3$ e valore 12 in 0. Per il corollario, un polinomio di questo tipo è $(x - 1)(x - 2)(x + 3)\,s(x)$, e il grado 3 impone che $s$ sia un numero $c$. In 0 il valore è $(-1)(-2)(3)\,c = 6c$, quindi $c = 2$. Il polinomio è $2(x - 1)(x - 2)(x + 3)$.
:::

## Polinomi senza fattori di primo grado

Il teorema di Ruffini trova solo fattori di grado 1. Un polinomio senza radici reali non ha alcun fattore $x - a$, ma può comunque avere fattori di grado superiore.

::: example ex:rft-no-linear
Questo esempio mostra un limite del metodo. Il polinomio $x^2 + 1$ è positivo per ogni numero $x$, quindi non ha radici. Per il teorema di Ruffini non ha alcun fattore $x - a$, e il metodo non trova nulla.

Il polinomio $x^4 + 4$ non ha radici neanche lui, poiché $x^4 + 4 \ge 4$. Ma è il prodotto di due polinomi di secondo grado:
$$ x^4 + 4 = \left(x^4 + 4x^2 + 4\right) - 4x^2 = \left(x^2 + 2\right)^2 - (2x)^2 = \left(x^2 + 2x + 2\right)\left(x^2 - 2x + 2\right). $$
Quindi «nessuna radice» significa «nessun fattore di grado 1». Non significa «nessun fattore».
:::

::: pitfall pit:rft-root-sign
La radice $-3$ dà il fattore $x + 3$, non $x - 3$: il fattore è $x - a$ con $a = -3$, e $x - (-3) = x + 3$. Una verifica aiuta: sostituendo la radice nel fattore si deve ottenere 0. Qui $-3 + 3 = 0$, ma $-3 - 3 \ne 0$.
:::

::: check chk:rft-factor
1. Il polinomio $x - 2$ è un fattore di $x^3 - 3x^2 + 4$? E $x + 1$?
2. Scomponi $x^3 - 7x + 6$. Suggerimento: prova con $x = 1$.
3. Per quali numeri $k$ il polinomio $x - 1$ è un fattore di $x^3 + kx^2 + kx - 6$?
4. Per un polinomio $p$ si ha $p(3) = 0$ e $p(-1) = 0$. Quale polinomio di grado 2 è un fattore di $p$?
:::
