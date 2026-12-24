---
title: Usare le identità
source: content/S15-polynomials-and-quadratic-equations/04-special-products/04-sp-using.md
source_hash: "accab3f6"
translator: agent
reviewed_by: ""
---

I prodotti notevoli di questo capitolo sono strumenti. In questa sezione li usiamo in tre modi: per fare calcoli a mente, per dimostrare che due espressioni sono uguali e per dimostrare che un'espressione non è mai minore di un'altra.

## Scegliere l'identità

Prima di sviluppare, guarda la forma del prodotto. Un quadrato di una somma o di una differenza, una somma per una differenza, un cubo: ciascuno ha la sua identità. Se nessuna si adatta, usa la griglia del Capitolo 3.

::: example ex:sp-choose
(a) $(3x - 4)^2 = 9x^2 - 24x + 16$, per il quadrato di una differenza.

(b) $(3x - 4)(3x + 4) = 9x^2 - 16$, per la differenza di due quadrati.

(c) $(3x - 4)(4 + 3x) = 9x^2 - 16$ anche qui: il secondo fattore è $3x + 4$ con i termini nell'altro ordine.

(d) $(3x - 4)(4 - 3x) = -(3x - 4)^2 = -9x^2 + 24x - 16$, poiché $4 - 3x = -(3x - 4)$.

(e) $(x + 1)^2 - (x - 1)^2 = \left(x^2 + 2x + 1\right) - \left(x^2 - 2x + 1\right) = 4x$. La differenza di due quadrati dà lo stesso risultato più velocemente: $\left((x + 1) + (x - 1)\right)\left((x + 1) - (x - 1)\right) = 2x \cdot 2 = 4x$.
:::

## Dimostrare identità

Per dimostrare che un'uguaglianza è un'identità, mostriamo che i due membri hanno la stessa forma normale. Spesso sviluppiamo un membro e arriviamo all'altro. Una verifica numerica non è una dimostrazione: può solo trovare un errore (Capitolo 3, Sezione 5).

::: example ex:sp-identity
Dimostra che $(a + b)^2 - (a - b)^2 = 4ab$ per tutti i numeri $a$ e $b$.

Dimostrazione. Per il @thm:sp-square-sum, il membro di sinistra è $\left(a^2 + 2ab + b^2\right) - \left(a^2 - 2ab + b^2\right) = 4ab$.

Quindi un prodotto $ab$ è una differenza di due quadrati: $ab = \left(\frac{a + b}{2}\right)^2 - \left(\frac{a - b}{2}\right)^2$. Per esempio $47 \cdot 53 = 50^2 - 3^2 = 2491$.
:::

::: example ex:sp-brahmagupta
Dimostra che, per tutti i numeri $a$, $b$, $c$ e $d$,
$$ \left(a^2 + b^2\right)\left(c^2 + d^2\right) = (ac - bd)^2 + (ad + bc)^2. $$

Dimostrazione. Il membro di sinistra è $a^2c^2 + a^2d^2 + b^2c^2 + b^2d^2$. Nel membro di destra, $(ac - bd)^2 = a^2c^2 - 2abcd + b^2d^2$ e $(ad + bc)^2 = a^2d^2 + 2abcd + b^2c^2$. La loro somma è $a^2c^2 + b^2d^2 + a^2d^2 + b^2c^2$, poiché i termini $\pm 2abcd$ si annullano. I due membri sono uguali.

Quindi un prodotto di due somme di due quadrati è ancora una somma di due quadrati. Per esempio $5 = 1^2 + 2^2$ e $13 = 2^2 + 3^2$, quindi $65 = (2 - 6)^2 + (3 + 4)^2 = 16 + 49$. Diofanto di Alessandria usò questa identità nella sua *Arithmetica*, intorno al 250, e il matematico indiano Brahmagupta trovò una forma più generale nel VII secolo [@stillwell2010].
:::

## Un quadrato non è mai negativo

Il quadrato di ogni numero è 0 o positivo: $t^2 \ge 0$, e $t^2 = 0$ solo per $t = 0$. Con il quadrato di una differenza, questo fatto semplice ci dà la nostra prima disuguaglianza.

::: proposition prop:sp-square-nonneg-sum (La somma di due quadrati e il doppio prodotto)
Per tutti i numeri $a$ e $b$,
$$ a^2 + b^2 \ge 2ab, $$
con uguaglianza esattamente quando $a = b$.
:::

::: proof
| Passo | Motivo |
| --- | --- |
| $a^2 + b^2 - 2ab = (a - b)^2$ | @thm:sp-square-sum |
| $(a - b)^2 \ge 0$ | un quadrato non è mai negativo |
| $a^2 + b^2 - 2ab \ge 0$ | le prime due righe |
| $a^2 + b^2 \ge 2ab$ | aggiungi $2ab$ a entrambi i membri |

L'uguaglianza vale esattamente quando $(a - b)^2 = 0$, cioè quando $a - b = 0$, ovvero $a = b$.
:::

La @fig:sp-four-rect illustra una forma di questa disuguaglianza per $a$ e $b$ positivi. Quattro rettangoli $a$ per $b$ entrano in un quadrato di lato $a + b$, attorno a un piccolo quadrato vuoto di lato $a - b$. Quindi $4ab \le (a + b)^2$, con uguaglianza solo quando il buco sparisce, cioè quando $a = b$. Poiché $(a + b)^2 - 4ab = a^2 - 2ab + b^2$, questa è la stessa disuguaglianza.

::: figure fig:sp-four-rect {fig=s15-sp-four-rect width=0.45}
Quattro rettangoli $a$ per $b$ (in ombra) disposti dentro un quadrato di lato $a + b$. Al centro resta un quadrato vuoto di lato $a - b$. Quindi $(a + b)^2 = 4ab + (a - b)^2 \ge 4ab$.
:::

::: example ex:sp-mean
Siano $x$ e $y$ numeri positivi. Poniamo $a = \sqrt{x}$ e $b = \sqrt{y}$ nella @prop:sp-square-nonneg-sum. Allora $x + y \ge 2\sqrt{xy}$, cioè
$$ \frac{x + y}{2} \ge \sqrt{xy}, $$
con uguaglianza esattamente quando $x = y$. Il membro di sinistra è la media di $x$ e $y$. Il membro di destra è la loro media geometrica, il lato di un quadrato che ha la stessa area del rettangolo di lati $x$ e $y$. Per $x = 4$ e $y = 9$: la media è 6.5 e la media geometrica è $\sqrt{36} = 6$.
:::

La disuguaglianza risponde a una domanda sui rettangoli. Fra tutti i rettangoli con perimetro 20 cm, quale ha area massima? I lati $x$ e $y$ hanno somma 10, quindi $\sqrt{xy} \le 5$ e l'area $xy \le 25$ cm². L'area di 25 cm² si ottiene solo per $x = y = 5$, il quadrato. Il Capitolo 10 riprende questa domanda.

::: example ex:sp-reciprocal
Per ogni numero positivo $x$, $x + \frac{1}{x} \ge 2$, con uguaglianza solo per $x = 1$. Dimostrazione: per l'@ex:sp-mean con $y = \frac{1}{x}$, si ottiene $\frac{1}{2}\left(x + \frac{1}{x}\right) \ge \sqrt{x \cdot \frac{1}{x}} = 1$. Per esempio $3 + \frac{1}{3} = 3\frac{1}{3} > 2$.
:::

::: pitfall pit:sp-inequality-sign
La disuguaglianza $a^2 + b^2 \ge 2ab$ vale per tutti i numeri. La disuguaglianza $x + y \ge 2\sqrt{xy}$ richiede $x \ge 0$ e $y \ge 0$, perché $\sqrt{xy}$ richiede $xy \ge 0$ e la dimostrazione richiede $\sqrt{x}$ e $\sqrt{y}$. Per $x = y = -1$ non vale: $-2 \ge 2$ è falso.
:::

::: check chk:sp-using
1. Sviluppa $(2x + 5)^2 - (2x - 5)^2$ in due modi.
2. Dimostra che $(x + 2)(x - 2) + 4 = x^2$.
3. Per quali numeri $a$ si ha $a^2 + 9 = 6a$?
4. Dimostra che $a^2 + 4 \ge 4a$ per ogni numero $a$.
:::
