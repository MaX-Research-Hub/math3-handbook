---
title: Regola di Ruffini
source: content/S17-functions-and-graphs/07-dividing-polynomials/03-pdiv-synthetic.md
source_hash: "b6d3c119"
translator: agent
reviewed_by: ""
---

In S15, Capitolo 3 abbiamo trovato il valore di $p(x) = 2x^3 - 5x^2 + x - 4$ in $x = 3$ con lo schema di Horner (@ex:poly-value). Si parte da 2, si moltiplica per 3 e si aggiunge il coefficiente successivo, e così via:
$$ 2, \qquad 2 \cdot 3 - 5 = 1, \qquad 1 \cdot 3 + 1 = 4, \qquad 4 \cdot 3 - 4 = 8. $$
Ora dividiamo lo stesso $p(x)$ per $x - 3$ con la divisione tra polinomi. Il quoziente è $2x^2 + x + 4$ e il resto è 8:
$$ 2x^3 - 5x^2 + x - 4 = (x - 3)\left(2x^2 + x + 4\right) + 8. $$
I numeri 2, 1, 4 e 8 dello schema di Horner sono i coefficienti del quoziente e il resto (@fig:pdiv-compare). In questa sezione vediamo perché, e ricaviamo un modo rapido per dividere per $x - a$.

::: figure fig:pdiv-compare {fig=s17-pdiv-compare width=1}
La divisione di $2x^3 - 5x^2 + x - 4$ per $x - 3$, due volte. (a) Divisione tra polinomi: i termini evidenziati sono i termini di grado massimo dei resti parziali, con i coefficienti 2, 1, 4 e il resto 8. (b) La regola di Ruffini conserva solo questi numeri, su un'unica riga.
:::

## Un passo della divisione tra polinomi per $x - a$

Guardiamo un passo della divisione tra polinomi per $x - a$. Sia il resto parziale $c\,x^k + e\,x^{k-1} + (\text{termini di grado inferiore})$. Il nuovo termine del quoziente è $c\,x^{k-1}$, e il prodotto è $c\,x^{k-1}(x - a) = c\,x^k - ac\,x^{k-1}$. Lo sottraiamo:
$$ \left(c\,x^k + e\,x^{k-1} + \cdots\right) - \left(c\,x^k - ac\,x^{k-1}\right) = (e + ac)\,x^{k-1} + \cdots. $$
I termini di grado inferiore non cambiano. Quindi in ogni passo il nuovo coefficiente direttore è il vecchio coefficiente successivo più $a$ volte il vecchio coefficiente direttore. Questo è il passo dello schema di Horner: moltiplicare per $a$ e aggiungere il coefficiente successivo. Tutto il resto, nella divisione tra polinomi, è copiare termini, quindi possiamo farne a meno.

## Il metodo

::: definition def:pdiv-synthetic (Regola di Ruffini)
Sia $p(x) = a_nx^n + a_{n-1}x^{n-1} + \cdots + a_1x + a_0$ un polinomio di grado $n \ge 1$ e sia $a$ un numero. La **regola di Ruffini** per la divisione di $p$ per $x - a$ calcola i numeri $b_{n-1}, b_{n-2}, \ldots, b_0$ e $r$ secondo la regola
$$ b_{n-1} = a_n, \qquad b_{k-1} = a_k + a\,b_k \ \text{ per } k = n - 1, \ldots, 1, \qquad r = a_0 + a\,b_0. $$
:::

Su carta scriviamo i coefficienti di $p$ su una riga, con $a$ a sinistra (@fig:pdiv-synthetic). Il primo numero si abbassa. Poi moltiplichiamo ogni numero della riga inferiore per $a$, scriviamo il prodotto sotto il coefficiente successivo e sommiamo la colonna.

::: figure fig:pdiv-synthetic {fig=s17-pdiv-synthetic width=0.8}
Regola di Ruffini per dividere $2x^3 - 5x^2 + x - 4$ per $x - 3$. Ogni numero della riga inferiore viene moltiplicato per 3 e passa alla colonna successiva (le frecce oblique), e ogni colonna viene sommata. La riga inferiore 2, 1, 4 dà il quoziente $2x^2 + x + 4$, e l'ultimo numero, 8, è il resto.
:::

::: theorem thm:pdiv-synthetic (La regola di Ruffini dà il quoziente e il resto)
Siano $b_{n-1}, \ldots, b_0$ e $r$ ottenuti dalla regola di Ruffini per dividere $p(x) = a_nx^n + \cdots + a_0$ per $x - a$. Allora
$$ p(x) = (x - a)\left(b_{n-1}x^{n-1} + \cdots + b_1x + b_0\right) + r. $$
Quindi $q(x) = b_{n-1}x^{n-1} + \cdots + b_0$ è il quoziente e il numero $r$ è il resto della divisione di $p$ per $x - a$.
:::

::: proof
Moltiplichiamo $(x - a)\,q(x)$. Il prodotto $x \cdot q(x)$ dà i termini $b_{k-1}x^k$ per $k = 1, \ldots, n$, e $-a \cdot q(x)$ dà i termini $-a\,b_kx^k$ per $k = 0, \ldots, n - 1$. Quindi in $(x - a)\,q(x)$:

- il coefficiente di $x^n$ è $b_{n-1} = a_n$;
- per $1 \le k \le n - 1$, il coefficiente di $x^k$ è $b_{k-1} - a\,b_k$, e la regola $b_{k-1} = a_k + a\,b_k$ lo rende $a_k$;
- il termine noto è $-a\,b_0$, e la regola $r = a_0 + a\,b_0$ lo rende $a_0 - r$.

Quindi $(x - a)\,q(x) = p(x) - r$, cioè $p(x) = (x - a)\,q(x) + r$. Il resto $r$ è un numero, quindi è 0 oppure ha grado 0, che è minore del grado 1 di $x - a$. Per il @thm:pdiv-division, $q$ è il quoziente e $r$ è il resto.
:::

::: example ex:pdiv-synthetic-examples
(a) Dividi $x^4 - 16$ per $x - 2$. I coefficienti sono $1, 0, 0, 0, -16$, e $a = 2$. La riga inferiore è
$$ 1, \quad 0 + 2 \cdot 1 = 2, \quad 0 + 2 \cdot 2 = 4, \quad 0 + 2 \cdot 4 = 8, \quad -16 + 2 \cdot 8 = 0. $$
Quindi $x^4 - 16 = (x - 2)\left(x^3 + 2x^2 + 4x + 8\right)$, e il resto è 0.

(b) L'apertura del capitolo. Per $x^3 - 2x^2 - 5x + 6$ e $a = 3$, la riga inferiore è $1, 1, -2, 0$: il quoziente è $x^2 + x - 2$ e il resto è 0. Per $a = 2$, la riga inferiore è $1, 0, -5, -4$: il quoziente è $x^2 + 0x - 5 = x^2 - 5$ e il resto è $-4$.
:::

## Divisione per $ax - b$

Per dividere per $2x - 1$, scrivi $2x - 1 = 2\left(x - \frac{1}{2}\right)$. Dividiamo per $x - \frac{1}{2}$ con la regola di Ruffini, e poi teniamo conto del fattore 2.

::: proposition prop:pdiv-linear-divisor (Divisione per un polinomio di primo grado)
Sia $a \ne 0$, e siano $Q$ e $r$ il quoziente e il resto della divisione di $p$ per $x - \frac{b}{a}$. Allora il quoziente della divisione di $p$ per $ax - b$ è $\frac{1}{a}Q$, e il resto è lo stesso numero $r$.
:::

::: proof
Abbiamo $p = \left(x - \frac{b}{a}\right)Q + r$. Poiché $x - \frac{b}{a} = \frac{1}{a}(ax - b)$, questo diventa $p = (ax - b) \cdot \frac{1}{a}Q + r$. Il numero $r$ è 0 oppure ha grado 0, minore del grado 1 di $ax - b$. Per il @thm:pdiv-division, $\frac{1}{a}Q$ è il quoziente e $r$ è il resto.
:::

::: example ex:pdiv-synthetic-linear
Dividi $6x^3 + x^2 - 4x + 1$ per $2x - 1$. La regola di Ruffini con $x - \frac{1}{2}$ dà la riga inferiore
$$ 6, \quad 1 + \tfrac{1}{2} \cdot 6 = 4, \quad -4 + \tfrac{1}{2} \cdot 4 = -2, \quad 1 + \tfrac{1}{2}(-2) = 0. $$
Quindi $Q = 6x^2 + 4x - 2$ e $r = 0$. Il quoziente per $2x - 1$ è $\frac{1}{2}Q = 3x^2 + 2x - 1$.
:::

La regola di Ruffini funziona solo per un divisore della forma $x - a$, oppure $ax - b$ con il passo sopra. Per un divisore di grado 2, come $x^2 + 1$, si usa la divisione tra polinomi.

::: pitfall pit:pdiv-synthetic-sign
Per il divisore $x + 2$, il numero a sinistra è $-2$, non 2, perché $x + 2 = x - (-2)$. Con 2 dividi per $x - 2$. Scrivi anche uno 0 per ogni potenza mancante. Per $x^4 - 16$, la riga superiore è $1, 0, 0, 0, -16$, non $1, -16$.
:::

L'ultimo numero della riga inferiore è $r = a_0 + a\,b_0$. Nello schema di Horner, questo è il valore $p(a)$. Quindi il resto della divisione di $p$ per $x - a$ è il valore di $p$ in $a$. Il Capitolo 8 parte da questo fatto.

::: check chk:pdiv-synthetic
1. Dividi $x^3 + 4x^2 - 3x - 10$ per $x - 2$ con la regola di Ruffini.
2. Quale numero si scrive a sinistra quando si divide per $x + 5$?
3. Dividi $2x^3 - x + 3$ per $x + 1$ con la regola di Ruffini.
4. Dividi $3x^2 + 5x - 2$ per $3x - 1$.
:::
