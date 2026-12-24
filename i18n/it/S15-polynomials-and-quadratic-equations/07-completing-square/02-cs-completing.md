---
title: Completamento del quadrato
source: content/S15-polynomials-and-quadratic-equations/07-completing-square/02-cs-completing.md
source_hash: "16660157"
translator: agent
reviewed_by: ""
---

Nella Sezione 1 abbiamo risolto $(x + h)^2 = k$. Molte equazioni non si presentano in questa forma. L'equazione $x^2 + 6x = 7$ contiene un $x^2$ e un $x$, ma nessun quadrato di una parentesi. Ora impariamo a costruire un quadrato di questo tipo.

## L'angolo mancante

Prendi una tessera quadrata di lato $x$ e sei strisce di $x$ per 1. La loro area è $x^2 + 6x$. Disponi tre strisce lungo il lato destro del quadrato e tre lungo quello superiore (@fig:cs-tiles). Il risultato è quasi un quadrato di lato $x + 3$: manca solo l'angolo, e l'angolo è un quadrato di $3$ per $3$.

::: figure fig:cs-tiles {fig=s15-cs-tiles width=0.8}
(a) Le tessere di $x^2 + 6x$: un quadrato di lato $x$, tre strisce a destra e tre in alto. L'angolo di $3$ per $3$ è vuoto. (b) Nove quadratini riempiono l'angolo e le tessere formano un quadrato di lato $x + 3$. Quindi $x^2 + 6x + 9 = (x + 3)^2$.
:::

Con nove quadratini nell'angolo, le tessere formano un quadrato di lato $x + 3$:
$$ x^2 + 6x + 9 = (x + 3)^2. $$
Quindi $x^2 + 6x + 9$ è un [[perfect-square-trinomial|trinomio quadrato perfetto]], come nel Capitolo 5. Senza i nove quadratini, l'area vale 9 in meno:
$$ x^2 + 6x = (x + 3)^2 - 9. $$
Questa è l'identità che ci serve. Trasforma $x^2 + 6x$ nel quadrato di una parentesi meno un numero. Il numero 3 è la metà di 6, e $9 = 3^2$.

Con un coefficiente generico $b$, dividi $bx$ in due strisce di $\frac{b}{2}$ per $x$. Metti una striscia a destra e una in alto. L'angolo mancante è un quadrato di lato $\frac{b}{2}$, con area $\left(\frac{b}{2}\right)^2$.

::: definition def:cs-complete (Completamento del quadrato)
**Completare il quadrato** è il passaggio che scrive $x^2 + bx$ come quadrato di una parentesi meno un numero:
$$ x^2 + bx = \left(x + \frac{b}{2}\right)^2 - \left(\frac{b}{2}\right)^2. $$
Il numero aggiunto $\left(\frac{b}{2}\right)^2$ è il quadrato della metà del coefficiente di $x$.
:::

Diciamo anche che *completiamo il quadrato* in $x^2 + bx$, oppure in $x^2 + bx + c$ quando è presente un termine noto. La figura richiede $b > 0$ e $x > 0$, perché le lunghezze sono positive. L'algebra funziona per tutti i numeri, e ora lo dimostriamo.

::: theorem thm:cs-complete (Completamento del quadrato)
Per tutti i numeri $b$ e $x$,
$$ x^2 + bx = \left(x + \frac{b}{2}\right)^2 - \frac{b^2}{4}. $$
Quindi per tutti i numeri $b$, $c$ e $x$,
$$ x^2 + bx + c = \left(x + \frac{b}{2}\right)^2 + c - \frac{b^2}{4}. $$ {#eq:cs-complete}
:::

::: proof
| Passaggio | Motivo |
|---|---|
| $\left(x + \frac{b}{2}\right)^2 = x^2 + 2 \cdot x \cdot \frac{b}{2} + \left(\frac{b}{2}\right)^2$ | il quadrato di una somma (@thm:sp-square-sum) |
| $= x^2 + bx + \frac{b^2}{4}$ | $2 \cdot \frac{b}{2} = b$ e $\left(\frac{b}{2}\right)^2 = \frac{b^2}{4}$ |
| $\left(x + \frac{b}{2}\right)^2 - \frac{b^2}{4} = x^2 + bx$ | sottrai $\frac{b^2}{4}$ da entrambi i membri |
| $x^2 + bx + c = \left(x + \frac{b}{2}\right)^2 + c - \frac{b^2}{4}$ | aggiungi $c$ a entrambi i membri |
:::

La dimostrazione sta in due righe e funziona anche con $b$ negativo e con le frazioni. Per verificare un quadrato completato, sviluppalo: il risultato deve essere il polinomio di partenza.

::: example ex:cs-complete
(a) $x^2 + 8x$. La metà di 8 è 4, e $4^2 = 16$. Quindi $x^2 + 8x = (x + 4)^2 - 16$.

(b) $x^2 - 10x + 3$. La metà di $-10$ è $-5$, e $(-5)^2 = 25$. Quindi $x^2 - 10x + 3 = (x - 5)^2 - 25 + 3 = (x - 5)^2 - 22$.

(c) $x^2 + 5x$. La metà di 5 è $\frac{5}{2}$, e $\left(\frac{5}{2}\right)^2 = \frac{25}{4}$. Quindi $x^2 + 5x = \left(x + \frac{5}{2}\right)^2 - \frac{25}{4}$.

(d) $x^2 - x + 1$. La metà di $-1$ è $-\frac{1}{2}$, e $\left(-\frac{1}{2}\right)^2 = \frac{1}{4}$. Quindi $x^2 - x + 1 = \left(x - \frac{1}{2}\right)^2 + \frac{3}{4}$.

Verifica la (b): $(x - 5)^2 - 22 = x^2 - 10x + 25 - 22 = x^2 - 10x + 3$.
:::

Quando $b$ è dispari, le strisce hanno larghezza $\frac{b}{2}$, che non è un numero intero. La figura resta la stessa (@fig:cs-odd). L'angolo è un quadrato di lato $\frac{5}{2}$ e area $\frac{25}{4} = 6\frac{1}{4}$, e lo riempiono sei quadratini e un quarto di quadratino.

::: figure fig:cs-odd {fig=s15-cs-odd width=0.55}
Completamento del quadrato in $x^2 + 5x$. Due strisce di $\frac{5}{2}$ per $x$ vanno su due lati del quadrato di lato $x$. L'angolo ha lato $\frac{5}{2}$ e area $\frac{25}{4}$, quindi $x^2 + 5x + \frac{25}{4} = \left(x + \frac{5}{2}\right)^2$.
:::

## Torniamo ad al-Khwārizmī

Ora risolviamo con l'algebra l'equazione dell'introduzione. In $x^2 + 10x = 39$, la metà di 10 è 5, quindi aggiungiamo $5^2 = 25$ a entrambi i membri:
$$ x^2 + 10x + 25 = 39 + 25, \quad\text{quindi}\quad (x + 5)^2 = 64. $$
Per la @prop:cs-shifted-square, $x + 5 = 8$ oppure $x + 5 = -8$. Quindi $x = 3$ oppure $x = -13$.

Al-Khwārizmī diede solo la soluzione positiva $x = 3$. Al suo tempo una soluzione era una lunghezza o una quantità di denaro, e i numeri negativi non erano ammessi. La sua figura è un po' diversa dalla nostra [@oconnor1999a]. Divise $10x$ in quattro strisce di $\frac{10}{4} = 2\frac{1}{2}$ per $x$ e ne mise una su ciascun lato del quadrato (@fig:cs-four-strips). A quel punto mancano quattro angoli, ciascuno di area $\left(2\frac{1}{2}\right)^2 = 6\frac{1}{4}$, in tutto 25. Il quadrato completato ha area $39 + 25 = 64$ e lato 8. Il suo lato è anche $x + 2\frac{1}{2} + 2\frac{1}{2} = x + 5$, quindi $x = 3$.

::: figure fig:cs-four-strips {fig=s15-cs-four-strips width=0.55}
La figura di al-Khwārizmī per $x^2 + 10x = 39$. Una striscia di $2\frac{1}{2}$ per $x$ giace su ciascun lato del quadrato. I quattro angoli di $2\frac{1}{2}$ per $2\frac{1}{2}$ hanno area totale 25. Il quadrato grande ha area $39 + 25 = 64$ e lato $x + 5 = 8$.
:::

Le due figure danno la stessa area aggiunta, 25. In entrambi i casi l'area aggiunta è il quadrato della metà del coefficiente di $x$: quattro angoli di lato $\frac{b}{4}$ hanno area $4 \cdot \frac{b^2}{16} = \frac{b^2}{4}$.

::: pitfall pit:cs-one-side
Quando completi il quadrato in un'equazione, devi aggiungere il numero a entrambi i membri. Da $x^2 + 6x = 7$, il passaggio $(x + 3)^2 = 7$ è falso: il membro di sinistra è aumentato di 9, quindi deve aumentare di 9 anche il membro di destra. Il passaggio corretto è $(x + 3)^2 = 16$, che dà $x = 1$ oppure $x = -7$.
:::

::: pitfall pit:cs-half
Il numero nella parentesi è la metà di $b$, non $b$. Il quadrato $(x + 6)^2 = x^2 + 12x + 36$ completa $x^2 + 12x$, non $x^2 + 6x$. E il numero aggiunto è $\left(\frac{b}{2}\right)^2$, non $\frac{b}{2}$ né $b^2$. Se sviluppi per controllo, trovi entrambi gli errori.
:::

## Completamento del quadrato con il segno meno

Quando $b$ è negativo, nella figura si ritaglia invece di aggiungere. Prendi il quadrato di lato $x$, con $x > 3$, e guarda $x^2 - 6x + 9 = (x - 3)^2$ (@fig:cs-minus). Ritaglia una striscia di larghezza 3 dal lato destro e una striscia di larghezza 3 da quello superiore. Ogni striscia ha area $3x$. Le due strisce si sovrappongono in un angolo di $3$ per $3$, quindi insieme coprono $3x + 3x - 9 = 6x - 9$. Ciò che resta è un quadrato di lato $x - 3$:
$$ (x - 3)^2 = x^2 - (6x - 9) = x^2 - 6x + 9. $$

::: figure fig:cs-minus {fig=s15-cs-minus width=0.55}
Il quadrato di lato $x$ con due strisce di larghezza 3 rimosse. Le strisce si sovrappongono in un angolo di $3$ per $3$, che viene rimosso due volte. Quindi $(x - 3)^2 = x^2 - 6x + 9$: il $+9$ rimette al suo posto l'angolo tolto due volte.
:::

L'algebra del @thm:cs-complete copre questo caso con $b = -6$: $x^2 - 6x = (x - 3)^2 - 9$. Con i numeri, $x = 10$ dà $100 - 60 = 40$ a sinistra e $49 - 9 = 40$ a destra.

## Completamento del quadrato con altre lettere

La lettera $x$ non ha nulla di speciale. Il teorema vale per qualsiasi lettera, e anche per un'espressione al posto di $x$. Questo è utile in due modi.

::: example ex:cs-letters
(a) $t^2 - 3t = \left(t - \frac{3}{2}\right)^2 - \frac{9}{4}$.

(b) $x^2 + 4xy$. Tratta $y$ come un numero. Allora $b = 4y$, la sua metà è $2y$, e $x^2 + 4xy = (x + 2y)^2 - 4y^2$.

(c) $x^4 + 6x^2 + 5$. Poni $u = x^2$. Allora $u^2 + 6u + 5 = (u + 3)^2 - 4$, quindi $x^4 + 6x^2 + 5 = \left(x^2 + 3\right)^2 - 4$.

(d) $4x^2 + 12x$. Qui $4x^2 = (2x)^2$ e $12x = 6 \cdot (2x)$. Poni $u = 2x$. Allora $u^2 + 6u = (u + 3)^2 - 9$, quindi $4x^2 + 12x = (2x + 3)^2 - 9$.
:::

Nella (c) il quadrato completato si scompose ulteriormente, perché $4 = 2^2$: $\left(x^2 + 3\right)^2 - 2^2 = \left(x^2 + 1\right)\left(x^2 + 5\right)$. Completare il quadrato è a volte una strada che porta a una scomposizione. L'@exr:cs-quartic usa questa strada per un polinomio che i metodi del Capitolo 5 non scompongono.

::: check chk:cs-completing
1. Completa il quadrato: (a) $x^2 + 12x$ (b) $x^2 - 4x + 7$ (c) $x^2 + 3x - 1$.
2. Quale numero si deve aggiungere a $x^2 - 14x$ per ottenere un quadrato perfetto? Scrivi il quadrato.
3. Risolvi $x^2 + 8x = 20$ completando il quadrato.
4. Uno studente scrive $x^2 - 6x = (x - 6)^2 - 36$. Trova l'errore con un valore di $x$.
:::
