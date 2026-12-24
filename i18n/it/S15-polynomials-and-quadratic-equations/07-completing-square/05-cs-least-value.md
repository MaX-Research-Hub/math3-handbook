---
title: Che cosa ci dice il quadrato completo
source: content/S15-polynomials-and-quadratic-equations/07-completing-square/05-cs-least-value.md
source_hash: "0e0be361"
translator: agent
reviewed_by: ""
---

La forma del quadrato completo non serve solo a risolvere equazioni. Mostra subito quanto è piccolo o quanto è grande un polinomio di secondo grado, e dove.

## Il valore minimo

Prendi il [[quadratic-polynomial|polinomio di secondo grado]] $p(x) = x^2 - 6x + 11$. Completa il quadrato:
$$ p(x) = (x - 3)^2 + 2. $$
Un quadrato non è mai negativo, quindi $(x - 3)^2 \ge 0$, e $p(x) \ge 2$ per ogni $x$. Per $x = 3$ il quadrato vale 0 e $p(3) = 2$. Per ogni altro $x$ il quadrato è positivo e $p(x) > 2$. Dunque 2 è il valore minimo di $p$, e $p$ lo assume solo per $x = 3$ (@fig:cs-lowest).

::: figure fig:cs-lowest {fig=s15-cs-lowest width=0.75}
Il grafico di $y = x^2 - 6x + 11 = (x - 3)^2 + 2$. Il punto più basso è $(3, 2)$. I punti alla stessa distanza da 3 hanno la stessa altezza: $p(2) = p(4) = 3$ e $p(1) = p(5) = 6$.
:::

La forma con le lettere originali, $x^2 - 6x + 11$, non lo mostra. Una tabella di valori lo suggerisce, ma una tabella contiene solo pochi valori. Il quadrato completo lo dimostra per tutti gli $x$ in una volta sola. Il grafico ha il suo punto più basso in $(3, 2)$.

::: proposition prop:cs-least (Valori minimo e massimo)
Sia $a \ne 0$ e sia $p(x) = a(x - h)^2 + k$.

1. Se $a > 0$, allora $p(x) \ge k$ per ogni $x$, con uguaglianza esattamente quando $x = h$.
2. Se $a < 0$, allora $p(x) \le k$ per ogni $x$, con uguaglianza esattamente quando $x = h$.
:::

::: proof
Per ogni $x$ si ha $(x - h)^2 \ge 0$, con uguaglianza esattamente quando $x = h$ (un quadrato vale 0 solo quando la sua base vale 0).

Se $a > 0$, moltiplica per $a$: $a(x - h)^2 \ge 0$, con uguaglianza esattamente quando $x = h$. Aggiungi $k$: $p(x) \ge k$, con uguaglianza esattamente quando $x = h$.

Se $a < 0$, moltiplicare per $a$ cambia il verso della disuguaglianza: $a(x - h)^2 \le 0$, con uguaglianza esattamente quando $x = h$. Aggiungi $k$: $p(x) \le k$, con uguaglianza esattamente quando $x = h$.
:::

Grazie alla @prop:cs-general-form, ogni polinomio di secondo grado $ax^2 + bx + c$ si scrive in forma di quadrato completo, con $h = -\frac{b}{2a}$ e $k = c - \frac{b^2}{4a}$. Quindi quando $a > 0$ il polinomio ha un valore minimo $k$, assunto per $x = h$. Quando $a < 0$ ha un valore massimo $k$, sempre per $x = h$. Il Capitolo 10 studia questi valori e il loro uso in dettaglio. Qui vediamo qualche primo esempio.

::: example ex:cs-least
(a) $x^2 + 8x + 20 = (x + 4)^2 + 4$. Il valore minimo è 4, per $x = -4$.

(b) $2x^2 - 4x + 7 = 2(x - 1)^2 + 5$. Il valore minimo è 5, per $x = 1$.

(c) $-x^2 + 6x - 4 = -(x - 3)^2 + 5$. Qui $a = -1 < 0$, quindi il valore massimo è 5, per $x = 3$. Non c'è un valore minimo: quando $x$ cresce, i valori scendono sotto qualunque numero.

(d) $x^2 - 3x + 1 = \left(x - \frac{3}{2}\right)^2 - \frac{5}{4}$. Il valore minimo è $-\frac{5}{4}$, per $x = \frac{3}{2}$.
:::

::: pitfall pit:cs-sign-h
In $(x - 3)^2 + 2$ il valore minimo si assume per $x = 3$, dove la parentesi vale 0. Non si assume per $x = -3$: lì $(-6)^2 + 2 = 38$. In $(x + 4)^2 + 4$ la parentesi vale 0 per $x = -4$. Chiediti dove la parentesi vale 0 e non leggere il segno dalla parentesi.
:::

## Sempre positivo

Un polinomio con valore minimo positivo è positivo per ogni $x$. Quindi il quadrato completo dimostra delle disuguaglianze.

::: example ex:cs-positive
Dimostra che $x^2 + 4x + 7 > 0$ per ogni numero $x$.

$x^2 + 4x + 7 = (x + 2)^2 + 3 \ge 3 > 0$.
:::

Lo stesso ragionamento mostra che $x^2 + 4x + 7 = 0$ non ha soluzioni. Allo stesso modo, $x^2 + x + 1 = \left(x + \frac{1}{2}\right)^2 + \frac{3}{4} > 0$ per ogni $x$. Il Capitolo 5 ha dimostrato che questo polinomio non si scompone con coefficienti interi. Il quadrato completo dice di più. Il polinomio non vale mai 0, quindi non ha un fattore $x - r$ per nessun numero $r$: un fattore di questo tipo gli darebbe valore 0 per $x = r$.

## Simmetria

Guarda i valori di $p(x) = (x - 3)^2 + 2$ in due punti alla stessa distanza $t$ da 3:
$$ p(3 + t) = t^2 + 2 \quad\text{e}\quad p(3 - t) = (-t)^2 + 2 = t^2 + 2. $$
Sono uguali. Quindi i valori di $p$ si ripetono in modo speculare dai due lati di 3: $p(2) = p(4) = 3$ e $p(1) = p(5) = 6$ (@fig:cs-lowest). In generale, se $p(x) = a(x - h)^2 + k$, allora $p(h + t) = p(h - t)$ per ogni $t$. La retta verticale $x = h$ è uno specchio per il grafico. Nel Capitolo 9 la chiamiamo asse di simmetria.

La simmetria dà un modo veloce di trovare $h$. Se $p$ ha lo stesso valore in due numeri, allora $h$ è la loro media. Per esempio, le radici $6$ e $-2$ di $x^2 - 4x - 12$ danno entrambe 0, quindi $h = \frac{6 + (-2)}{2} = 2$. Infatti $x^2 - 4x - 12 = (x - 2)^2 - 16$.

## Due numeri con somma assegnata

Quali due numeri di somma 10 hanno il prodotto più grande? Chiamiamoli $x$ e $10 - x$. Il loro prodotto è
$$ x(10 - x) = -x^2 + 10x = -\left(x^2 - 10x\right) = -\left[(x - 5)^2 - 25\right] = 25 - (x - 5)^2. $$
Quindi il prodotto vale al massimo 25, e vale 25 esattamente quando $x = 5$. La scelta migliore è 5 e 5.

In termini di rettangoli: fra tutti i rettangoli di perimetro 20 m, il quadrato di lato 5 m ha l'area più grande (@fig:cs-product). I lati $x$ e $10 - x$ hanno somma 10, e l'area è $25 - (x - 5)^2$. Più il lato $x$ si allontana da 5, più l'area è piccola.

::: figure fig:cs-product {fig=s15-cs-product width=0.9}
Tre rettangoli di perimetro 20 m. (a) $2 \times 8$, area 16. (b) $4 \times 6$, area 24. (c) $5 \times 5$, area 25. L'area è $25 - (x - 5)^2$, dove $x$ è un lato.
:::

Il Capitolo 4 ha dato una seconda dimostrazione dello stesso fatto: $a^2 + b^2 \ge 2ab$ (@prop:sp-square-nonneg-sum). Le due dimostrazioni si basano sullo stesso fatto: un quadrato non è mai negativo.

## Completare il quadrato con due lettere

Il metodo funziona anche con due lettere. Completa il quadrato in $x$ e in $y$ separatamente.

::: example ex:cs-two-letters
Trova il valore minimo di $q = x^2 + y^2 - 2x + 4y + 7$, e i valori di $x$ e $y$ per cui $q$ lo assume.

Raggruppa i termini: $q = \left(x^2 - 2x\right) + \left(y^2 + 4y\right) + 7$. Completa ogni quadrato:
$$ q = (x - 1)^2 - 1 + (y + 2)^2 - 4 + 7 = (x - 1)^2 + (y + 2)^2 + 2. $$
Entrambi i quadrati sono almeno 0, quindi $q \ge 2$. L'uguaglianza richiede che entrambi i quadrati valgano 0, dunque $x = 1$ e $y = -2$. Il valore minimo è 2.
:::

Una somma di quadrati vale 0 solo quando ogni quadrato vale 0. Quindi l'equazione $x^2 + y^2 - 2x + 4y + 5 = 0$, cioè $(x - 1)^2 + (y + 2)^2 = 0$, ha esattamente una soluzione: $x = 1$, $y = -2$. Di solito un'equazione in due incognite ha molte soluzioni, ma questa ne ha una sola.

::: check chk:cs-least-value
1. Trova il valore minimo di $x^2 - 10x + 30$ e il valore di $x$ per cui si assume.
2. Trova il valore massimo di $-2x^2 + 8x + 1$.
3. Dimostra che $x^2 - 6x + 10 > 0$ per ogni $x$.
4. Un polinomio $p(x) = x^2 + bx + c$ soddisfa $p(1) = p(9)$. Trova $b$.
:::
