---
title: Il teorema del resto
source: content/S17-functions-and-graphs/08-remainder-factor/01-rft-remainder.md
source_hash: "6cd1d24b"
translator: agent
reviewed_by: ""
---

Alla fine del Capitolo 7 abbiamo visto un legame tra due procedimenti di calcolo. La regola di Ruffini applicata a $p(x) = 2x^3 - 5x^2 + x - 4$ con divisore $x - 3$ dà la riga inferiore $2, 1, 4, 8$, e l'ultimo numero 8 è il resto (@thm:pdiv-synthetic). Lo schema di Horner di S15, Capitolo 3 calcola il valore $p(3)$ con gli stessi passi, e anche questo termina con 8 (@ex:poly-value). Quindi il resto di $p$ nella divisione per $x - 3$ è il valore $p(3)$. In questa sezione dimostriamo che questo vale per ogni polinomio e ogni numero, con una dimostrazione di due righe.

## Il teorema

Per il teorema della divisione (@thm:pdiv-division), un polinomio $p$ e il divisore $x - a$ danno un quoziente $q$ e un resto $r$ con
$$ p(x) = (x - a)\,q(x) + r. $$
Il resto è 0 oppure ha grado minore di 1, quindi è un numero. Ora poniamo $x = a$ in questa uguaglianza.

::: theorem thm:rft-remainder (Teorema del resto)
Sia $p$ un polinomio e sia $a$ un numero. Allora il resto della divisione di $p$ per $x - a$ è il valore $p(a)$. In altre parole, esiste un polinomio $q$ tale che
$$ p(x) = (x - a)\,q(x) + p(a). $$
Questo enunciato è il **teorema del resto**.
:::

::: proof
Per il @thm:pdiv-division esistono un polinomio $q$ e un resto $r$ tali che $p(x) = (x - a)\,q(x) + r$, con $r = 0$ oppure con grado di $r$ minore di 1. Quindi $r$ è un numero. Due polinomi uguali hanno lo stesso valore in ogni numero, così possiamo porre $x = a$ in entrambi i membri:
$$ p(a) = (a - a)\,q(a) + r = 0 \cdot q(a) + r = r. $$
Quindi il resto $r$ è $p(a)$.
:::

La dimostrazione non ci dice qual è il quoziente $q$. Per il quoziente serve ancora una divisione tra polinomi. Per il resto invece basta un solo valore, e un valore spesso si trova più facilmente di una divisione.

La @fig:rft-shift illustra il teorema per $p(x) = x^3 - 4x^2 + x + 6$ e $a = 4$. Il resto è $p(4) = 10$, e $p(x) - 10 = (x - 4)\left(x^2 + 1\right)$. Quindi, se trasliamo il grafico di $p$ di 10 unità verso il basso, il nuovo grafico interseca l'asse delle $x$ in 4.

::: figure fig:rft-shift {fig=s17-rft-shift width=0.8}
Il grafico di $p(x) = x^3 - 4x^2 + x + 6$ e il grafico di $p(x) - 10 = (x - 4)\left(x^2 + 1\right)$. Ogni punto del grafico superiore si trova 10 unità sopra il punto del grafico inferiore. Il grafico inferiore interseca l'asse delle $x$ in 4, e 10 è il resto $p(4)$.
:::

::: example ex:rft-remainder-examples
(a) Il resto di $x^{100} - 2x^{51} + 3$ nella divisione per $x - 1$ è il valore in 1: $1 - 2 + 3 = 2$. La divisione tra polinomi richiederebbe 100 passi.

(b) Il resto dello stesso polinomio nella divisione per $x + 1$ è il valore in $-1$, perché $x + 1 = x - (-1)$. Qui $(-1)^{100} = 1$ e $(-1)^{51} = -1$, quindi il resto è $1 - 2(-1) + 3 = 6$.

(c) Il resto di $2x^3 - 5x^2 + x - 4$ nella divisione per $x - 3$ è $p(3) = 54 - 45 + 3 - 4 = 8$, come nella regola di Ruffini.

(d) Il resto di $x^3 - 4x^2 + x + 6$ nella divisione per $x$ è $p(0) = 6$, il termine noto. In generale, il resto di un polinomio nella divisione per $x$ è il suo termine noto.
:::

## Divisione per $ax - b$

Con un divisore $ax - b$ dove $a \ne 0$, usiamo la @prop:pdiv-linear-divisor del Capitolo 7. Il resto nella divisione per $ax - b$ è lo stesso numero del resto nella divisione per $x - \frac{b}{a}$.

::: corollary cor:rft-linear (Il resto della divisione per un polinomio di primo grado)
Sia $a \ne 0$. Il resto della divisione di un polinomio $p$ per $ax - b$ è $p\left(\frac{b}{a}\right)$.
:::

::: proof
Per la @prop:pdiv-linear-divisor, il resto nella divisione per $ax - b$ è il resto nella divisione per $x - \frac{b}{a}$. Per il @thm:rft-remainder, questo resto è $p\left(\frac{b}{a}\right)$.
:::

Il numero $\frac{b}{a}$ è la radice del divisore $ax - b$. Quindi in tutti i casi, il resto della divisione per un polinomio di primo grado è il valore di $p$ nella radice del divisore.

::: example ex:rft-linear
Trova il resto di $p(x) = 4x^3 - 2x^2 + 6x - 1$ nella divisione per $2x - 1$. La radice di $2x - 1$ è $\frac{1}{2}$, quindi il resto è
$$ p\left(\tfrac{1}{2}\right) = 4 \cdot \tfrac{1}{8} - 2 \cdot \tfrac{1}{4} + 6 \cdot \tfrac{1}{2} - 1 = \tfrac{1}{2} - \tfrac{1}{2} + 3 - 1 = 2. $$
:::

## Coefficienti incogniti

Il teorema funziona anche nella direzione opposta. Se conosciamo un resto, conosciamo un valore di $p$, e questo ci dà un'equazione per un coefficiente incognito.

::: example ex:rft-find-k
Per quale numero $k$ il polinomio $x^3 + kx + 4$ lascia resto 10 nella divisione per $x - 2$? Per il @thm:rft-remainder, il resto è il valore in 2:
$$ 2^3 + 2k + 4 = 12 + 2k. $$
Quindi $12 + 2k = 10$, e $k = -1$. Verifica: la regola di Ruffini applicata a $x^3 + 0x^2 - x + 4$ con divisore $x - 2$ dà la riga inferiore $1, 2, 3, 10$.
:::

## Divisori di grado superiore

Il teorema del resto riguarda un divisore di grado 1. Per un divisore di grado 2 il resto in generale non è un numero e non è un valore di $p$.

::: example ex:rft-not-number
Questo è un controesempio. Il resto di $x^3$ nella divisione per $x^2 - 1$ non è un numero. La divisione tra polinomi dà
$$ x^3 = x\left(x^2 - 1\right) + x, $$
e il resto è $x$, di grado 1. Le radici di $x^2 - 1$ sono 1 e $-1$, e i valori $p(1) = 1$ e $p(-1) = -1$ sono due numeri diversi. Quindi «il resto è il valore nella radice» qui non ha senso.
:::

I valori nelle radici ci dicono comunque molto. Supponiamo di sapere che $p(1) = 3$ e $p(2) = 5$ per un polinomio $p$, e che vogliamo il suo resto per $(x - 1)(x - 2)$. Il divisore ha grado 2, quindi il resto è $cx + d$ per due costanti opportune $c$ e $d$:
$$ p(x) = (x - 1)(x - 2)\,q(x) + cx + d. $$
In $x = 1$ e in $x = 2$ il primo prodotto è 0. Quindi $c + d = p(1) = 3$ e $2c + d = p(2) = 5$. Sottraiamo la prima equazione dalla seconda: $c = 2$, e poi $d = 1$. Il resto è $2x + 1$.

::: example ex:rft-two-remainders
Per $p(x) = x^3 - 3x^2 + 4x + 1$ si ha $p(1) = 1 - 3 + 4 + 1 = 3$ e $p(2) = 8 - 12 + 8 + 1 = 5$. Per il calcolo qui sopra, il suo resto nella divisione per $(x - 1)(x - 2) = x^2 - 3x + 2$ è $2x + 1$. La divisione tra polinomi conferma:
$$ x^3 - 3x^2 + 4x + 1 = x\left(x^2 - 3x + 2\right) + 2x + 1. $$
Nella @fig:rft-two-remainders, la retta $y = 2x + 1$ passa per i punti $(1, 3)$ e $(2, 5)$ del grafico di $p$.
:::

::: figure fig:rft-two-remainders {fig=s17-rft-two-remainders width=0.8}
Il grafico di $p(x) = x^3 - 3x^2 + 4x + 1$ e la retta $y = 2x + 1$, il resto di $p$ nella divisione per $(x - 1)(x - 2)$. La retta passa per i punti del grafico corrispondenti a 1 e 2.
:::

Quindi per un divisore $(x - a)(x - b)$ con $a \ne b$, il resto è la retta che passa per i punti $(a, p(a))$ e $(b, p(b))$. La Sezione 5 estende questa idea a più punti.

::: pitfall pit:rft-sign
Il divisore $x + 2$ è $x - (-2)$, quindi il resto di $p$ nella divisione per $x + 2$ è $p(-2)$, non $p(2)$. Allo stesso modo, il resto nella divisione per $3x + 1$ è $p\left(-\frac{1}{3}\right)$. Prima di sostituire, risolvi l'equazione «divisore $= 0$» e usa la sua radice.
:::

::: check chk:rft-remainder
1. Trova il resto di $x^4 - 3x^2 + 5$ nella divisione per $x - 2$ e nella divisione per $x + 2$.
2. Trova il resto di $x^{20} + x^{10} + 1$ nella divisione per $x + 1$.
3. Trova il resto di $3x^2 - x + 2$ nella divisione per $3x - 2$.
4. Il polinomio $x^2 + kx - 3$ lascia resto 7 nella divisione per $x - 2$. Trova $k$.
:::
